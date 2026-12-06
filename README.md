# Network Traffic Investigation & Packet Analysis Lab

## Overview
A hands-on packet capture and root-cause analysis lab simulating network reconnaissance, transport-layer packet loss, and Layer 2/Layer 7 name and address resolution using **tcpdump**, **Wireshark**, **Nmap**, and Linux **Traffic Control (`tc netem`)**.

## Lab Environment
* **Investigator / Client:** Kali Linux (`172.17.0.1`)
* **Target Service:** Docker `nginx:alpine` container (`172.17.0.2`) over `docker0` bridge
* **Tools:** `tcpdump`, `Wireshark`, `Nmap`, `iproute2 (tc)`, `dig`

## Case Studies & Findings

### 1. Port Scan Signature Analysis (`pcaps/01_nmap_scans.pcap`)
* **Display Filters:** `tcp.port == 80`, `tcp.flags.reset == 1`, `icmp.type == 3 && icmp.code == 3`
* **Findings:**
  * **TCP SYN Scan (`-sS`) on Port 80:** Completed `SYN` → `SYN, ACK`, then immediately sent `RST` (`Win=1024`) without completing the 3-way handshake.
  * **TCP Connect Scan (`-sT`) on Port 80:** Completed the full 3-way handshake (`SYN` → `SYN, ACK` → `ACK`) via OS sockets before closing.
  * **Closed TCP Port (`22`):** Target replied directly with `RST, ACK`.
  * **Closed UDP Port (`53`):** Target returned `ICMP Type 3, Code 3 (Destination Unreachable: Port Unreachable)`.

### 2. TCP Performance Degradation & Packet Loss (`pcaps/02_tcp_retransmissions.pcap`)
* **Display Filters:** `tcp.analysis.flags`, `tcp.analysis.retransmission`
* **Findings:**
  * Injected `15%` packet loss and `50ms` delay using `tc netem` during a 5MB HTTP download.
  * Observed `[TCP Window Full]`, `[TCP Out-Of-Order]`, and `[TCP Dup ACK]` packets holding the cumulative acknowledgment number steady at the missing byte offset until `[TCP Retransmission]` recovered the dropped segment.

### 3. Layer 2 ARP & Layer 7 DNS Troubleshooting (`pcaps/03_dns_and_arp.pcap`)
* **Display Filters:** `arp`, `dns`, `dns.flags.rcode != 0`
* **Findings:**
  * **ARP:** Flushing the neighbor cache forced an Ethernet broadcast (`ff:ff:ff:ff:ff:ff`) ARP Request (`Who has 172.17.0.2?`) followed by a unicast ARP Reply.
  * **DNS (`UDP/53`):** Valid queries (`cisco.com`) returned `No error (0x8180)`, while invalid domains returned `NXDOMAIN (Reply code 3)`, confirming DNS server reachability while isolating the failure to a non-existent record.
