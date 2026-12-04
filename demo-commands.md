# Live Demo Commands: WireGuard vs OpenVPN

Type these one at a time, in order. One value per concept, no full matrix. Everything you create goes into `~/captures2` and `~/results2`.

## 0. Prepare

```bash
mkdir -p ~/captures2 ~/results2
cp ~/results/results.csv ~/results2/        # full-run data, shown at the end
```

## 1. Start the network and show that the sites can't reach each other

```bash
bash ~/setup-network.sh
sudo ip netns exec hA traceroute -m 4 10.2.2.10
```

**Say:** hop 1 answers, then `* * *`. R-INET has no route to the site LANs.

## 2. WireGuard: start, pings, handshake

```bash
sudo timeout 12 ip netns exec gwA tcpdump -i gwA-wan -n -w ~/captures2/wg-handshake.pcap >/dev/null 2>&1 &
sleep 1
bash ~/wg-up.sh
sudo ip netns exec hA ping -c 3 10.2.2.10
sudo ip netns exec rc ping -c 3 10.2.2.10
sudo ip netns exec gwA wg show wg0 latest-handshakes
```

Wait for the capture to finish (about 12 s), then:

```bash
tcpdump -r ~/captures2/wg-handshake.pcap -n -tt 2>/dev/null | awk '/length 148/ && !i {t1=$1; i=1} /length 92/ && !r {tr=$1; r=1} /length 128/ && r && !d {td=$1; d=1} END {printf "round trip %.2f ms, handshake time %.2f ms\n", (tr-t1)*1000, (td-t1)*1000}'
```

**Say:** about 1 ms, one round trip.

## 3. WireGuard overhead (one value: 64 B ping)

```bash
S=64
sudo timeout 8 ip netns exec gwA tcpdump -i gwA-wan -n -v -w ~/captures2/wg-outside-$S.pcap 'udp and src host 192.0.2.1 and dst port 51820' >/dev/null 2>&1 &
sudo timeout 8 ip netns exec gwA tcpdump -i wg0 -n -v -w ~/captures2/wg-inside-$S.pcap 'icmp and icmp[icmptype] = icmp-echo' >/dev/null 2>&1 &
sleep 1
sudo ip netns exec hA ping -c 5 -s $S 10.2.2.10
wait
echo -n "inside:  "; tcpdump -r ~/captures2/wg-inside-$S.pcap -n -v 2>/dev/null | grep -o 'length [0-9]*' | head -1
echo -n "outside: "; tcpdump -r ~/captures2/wg-outside-$S.pcap -n -v 2>/dev/null | grep -o 'length [0-9]*' | head -1
```

**Say:** inside 92, outside 156, so the overhead is 64 B (60 fixed + 4 padding).

## 4. MTU

### Correct MTU (1440)

```bash
sudo ip netns exec hA ping -c 2 -M do -s 1412 10.2.2.10
sudo ip netns exec hA ip route flush cache
sudo timeout 8 ip netns exec gwA tcpdump -i gwA-lan -n -w ~/captures2/icmp-fragneeded.pcap icmp >/dev/null 2>&1 &
sleep 2
sudo ip netns exec hA ping -c 1 -M do -s 1413 10.2.2.10
wait
```

**Say:** "Frag needed and DF set (mtu = 1440)". Path MTU Discovery works.

### Wrong MTU (1500)

```bash
sudo ip netns exec gwA ip link set wg0 mtu 1500
sudo ip netns exec gwB ip link set wg0 mtu 1500
sudo timeout 8 ip netns exec gwA tcpdump -l -i gwA-wan -n 'ip[6:2] & 0x3fff != 0' &
sleep 1
sudo ip netns exec hA ping -c 2 -M do -s 1472 10.2.2.10
wait
```

**Say:** the ping succeeds, but fragments appear on the wire and the sender is never told.

### Black hole

```bash
sudo ip netns exec hB pkill iperf3 2>/dev/null || true
sudo ip netns exec hB iperf3 -s -D
sudo ip netns exec rinet iptables -A FORWARD -f -j DROP
sudo ip netns exec hA iperf3 -c 10.2.2.10 -t 6
```

**Say:** 0.00 bits/sec in every row, with no error.

### Fix

```bash
sudo ip netns exec rinet iptables -F FORWARD
sudo ip netns exec gwA ip link set wg0 mtu 1440
sudo ip netns exec gwB ip link set wg0 mtu 1440
sudo ip netns exec hA iperf3 -c 10.2.2.10 -t 5
```

**Say:** throughput is back.

## 5. Packet loss (one value: 5%)

```bash
sudo ip netns exec rinet tc qdisc add dev rinet-a root netem loss 5%
sudo ip netns exec rinet tc qdisc add dev rinet-b root netem loss 5%
sudo ip netns exec hA ping -c 50 -i 0.2 -q 10.2.2.10
sudo ip netns exec hA iperf3 -c 10.2.2.10 -t 5
sudo ip netns exec rinet tc qdisc del dev rinet-a root
sudo ip netns exec rinet tc qdisc del dev rinet-b root
```

**Say:** about 10% of pings are lost (two lossy links), and TCP throughput collapses compared with step 4.

If the interface names are wrong, `sudo ip netns exec rinet ip -br link` shows the real ones.

## 6. OpenVPN-UDP

```bash
sudo timeout 25 ip netns exec gwA tcpdump -i gwA-wan -n -w ~/captures2/udp-handshake.pcap >/dev/null 2>&1 &
sleep 1
bash ~/tunnel.sh udp
sudo ip netns exec hA ping -c 3 10.2.2.10
sudo ip netns exec rc ping -c 3 10.2.2.10
sudo ip netns exec hB ping -c 3 10.200.0.3
```

Wait for the capture to end (about 25 s), then:

```bash
tshark -r ~/captures2/udp-handshake.pcap -Y "openvpn" -T fields -e frame.time_epoch -e ip.src -e _ws.col.info 2>/dev/null | awk -F'\t' '$2=="192.0.2.6" && !s && ($3 ~ /HARD_RESET_CLIENT/) {s=$1} $2=="192.0.2.6" && s && !d && $3 ~ /P_DATA_V2/ {d=1; printf "handshake time %.2f ms\n", ($1-s)*1000}'
```

Overhead (`S` is still 64):

```bash
sudo timeout 8 ip netns exec gwA tcpdump -i gwA-wan -n -v -w ~/captures2/udp-outside-$S.pcap 'src host 192.0.2.1 and dst host 192.0.2.6 and udp port 1194' >/dev/null 2>&1 &
sudo timeout 8 ip netns exec gwA tcpdump -i tun0 -n -v -w ~/captures2/udp-inside-$S.pcap 'icmp and icmp[icmptype] = icmp-echo' >/dev/null 2>&1 &
sleep 1
sudo ip netns exec hA ping -c 5 -s $S 10.2.2.10
wait
echo -n "inside:  "; tcpdump -r ~/captures2/udp-inside-$S.pcap -n -v 2>/dev/null | grep -o 'length [0-9]*' | head -1
echo -n "outside: "; tcpdump -r ~/captures2/udp-outside-$S.pcap -n -v 2>/dev/null | grep -o 'length [0-9]*' | head -1
```

**Say:** inside 92, outside 144, so the overhead is 52 B.

## 7. OpenVPN-TCP

```bash
sudo timeout 25 ip netns exec gwA tcpdump -i gwA-wan -n -w ~/captures2/tcp-handshake.pcap >/dev/null 2>&1 &
sleep 1
bash ~/tunnel.sh tcp
sudo ip netns exec hA ping -c 3 10.2.2.10
```

Wait for the capture to end, then:

```bash
tshark -d tcp.port==1195,openvpn -r ~/captures2/tcp-handshake.pcap -Y "openvpn || tcp.flags.syn==1" -T fields -e frame.time_epoch -e ip.src -e _ws.col.info 2>/dev/null | awk -F'\t' '$2=="192.0.2.6" && !s && ($3 ~ /\[SYN\]|HARD_RESET_CLIENT/) {s=$1} $2=="192.0.2.6" && s && !d && $3 ~ /P_DATA_V2/ {d=1; printf "handshake time %.2f ms\n", ($1-s)*1000}'
```

Overhead:

```bash
sudo timeout 8 ip netns exec gwA tcpdump -i gwA-wan -n -v -w ~/captures2/tcp-outside-$S.pcap 'src host 192.0.2.1 and dst host 192.0.2.6 and tcp port 1195' >/dev/null 2>&1 &
sudo timeout 8 ip netns exec gwA tcpdump -i tun0 -n -v -w ~/captures2/tcp-inside-$S.pcap 'icmp and icmp[icmptype] = icmp-echo' >/dev/null 2>&1 &
sleep 1
sudo ip netns exec hA ping -c 5 -s $S 10.2.2.10
wait
echo -n "inside:  "; tcpdump -r ~/captures2/tcp-inside-$S.pcap -n -v 2>/dev/null | grep -o 'length [0-9]*' | head -1
```

For the TCP outside capture, the first packet may be a handshake or ACK packet, so list the most common lengths and pick the one that shows up 5 times:

```bash
tcpdump -r ~/captures2/tcp-outside-$S.pcap -n -v 2>/dev/null | grep -o 'length [0-9]*)' | sort | uniq -c | sort -rn | head -3
```

**Say:** outside 170, so the overhead is 78 B.

## 8. Final results (recorded from the full run)

```bash
column -s, -t ~/results2/results.csv | cut -c1-110 | head -13
```

**Say:** this is the 36-run matrix, which takes about 1.5 hours, so we show the saved data. The report's tables are summaries of this file.

## Quick reference: expected values

| Check | Expected |
|---|---|
| Traceroute without a tunnel | hop 1 = 10.1.1.1, then `* * *` |
| WireGuard handshake | about 1 ms |
| WireGuard overhead, 64 B ping | inner 92, outer 156, overhead 64 B (69.6%) |
| `ping -M do -s 1412` (MTU 1440) | succeeds |
| `ping -M do -s 1413` (MTU 1440) | "Frag needed and DF set (mtu = 1440)" |
| MTU 1500 + fragment-dropping rule | iperf3 shows 0.00 bits/sec |
| OpenVPN-UDP overhead | 52 B (56.5%) |
| OpenVPN-TCP overhead | 78 B (84.8%) |
