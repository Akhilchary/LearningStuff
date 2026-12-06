# Computer Networks (CN)

Concise revision notes for network layers, transport protocols, DNS/HTTP/TLS, and traffic routing.

---

## OSI & TCP/IP Models

### Layer Mapping & What Operates Where
```text
OSI Model              TCP/IP      Unit       Key Protocols / Devices / Concepts
-----------------------------------------------------------------------------------------
7. Application   \                 Data       HTTP/1.1/2/3, DNS, TLS, gRPC, SSH, L7 LB (Envoy/ALB)
6. Presentation   |-- Application  Data       (Encryption/encoding: TLS sits between L4 & L7)
5. Session       /                 Data       (Session state, RPC)
4. Transport     ---- Transport    Segment/   TCP, UDP, QUIC, Ports (0-65535), L4 LB (NLB/IPVS)
                                   Datagram
3. Network       ---- Internet     Packet     IPv4/IPv6, Routers, ICMP, BGP/OSPF, NAT (L3+L4)
2. Data Link     \                 Frame      Ethernet, Wi-Fi, MAC addr, Switches, ARP, VLANs
1. Physical      /--- Link         Bit        Fiber, Cat6, RF, Hubs/Repeaters
```
- **Encapsulation & MTU**: L7 payload $\to$ +TCP (20B) $\to$ +IP (20B) $\to$ +Ethernet (14B + 4B FCS). Standard Ethernet **MTU = 1500 B** $\implies$ TCP **MSS = 1460 B** (avoids IP fragmentation).
- **L4 vs. L7 Load Balancing**: L4 routes on `(IP, Port)` at line rate without terminating TLS; L7 terminates TCP/TLS to inspect URLs, headers, cookies, and HTTP methods.

---

## TCP vs. UDP

### Side-by-Side Comparison
| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Model** | Connection-oriented, ordered **byte stream** | Connectionless, independent **datagrams** (boundaries kept) |
| **Header size** | 20–60 bytes | **8 bytes** (src port, dst port, length, checksum) |
| **Setup / Teardown** | 3-way handshake / 4-way FIN | None (0-RTT) |
| **Reliability** | ACKs, sequence numbers, retransmissions | Best-effort (no ACKs, reordering, or retransmission) |
| **Flow & Congestion** | Sliding window (`rwnd`) + `cwnd` | None built in (app/QUIC must implement) |
| **HoL Blocking** | Yes (1 lost packet stalls entire stream) | No |

### TCP Mechanics
1. **3-Way Handshake**: `Client --SYN(seq=x)--> Server --SYN-ACK(seq=y, ack=x+1)--> Client --ACK(ack=y+1)-->`
   - Randomizes Initial Sequence Numbers (ISN) to prevent spoofing/stale packets; negotiates MSS, Window Scale, SACK.
   - *SYN Flood defense*: **SYN Cookies** encode state in the `SYN-ACK` sequence number instead of allocating half-open queue memory.
2. **4-Way Teardown**: `FIN -> ACK`, then `FIN -> ACK` (full-duplex: each direction closes independently).
   - **`TIME_WAIT` (2 * MSL, ~60–120s)** on the *active closer*: (a) catches retransmitted `FIN` if final `ACK` was lost, (b) lets delayed packets expire before reusing the same 4-tuple.
3. **Flow Control (`rwnd`)**: *Protects the receiver.* Receiver advertises free buffer space (`rwnd`) in every ACK; sender never sends more unacked bytes than `rwnd`.
4. **Congestion Control (`cwnd`)**: *Protects the network.* Effective send limit = $\min(\text{cwnd}, \text{rwnd})$.
   - **Slow Start**: `cwnd` grows exponentially (+1 MSS per ACK $\approx$ doubles every RTT) until `ssthresh` or packet loss.
   - **Congestion Avoidance (AIMD)**: Linear growth (+1 MSS per RTT).
   - **Loss response**: **3 Duplicate ACKs** (Fast Retransmit/Recovery) $\to$ halve `cwnd`; **RTO Timeout** (severe loss) $\to$ `ssthresh = cwnd/2`, reset `cwnd = 1 MSS`.
   - *Modern variants*: **CUBIC** (Linux default, loss-based) and **BBR** (Google, models bottleneck bandwidth & min RTT to avoid bufferbloat).

### Gotchas & Practical Use Cases
- **Nagle + Delayed ACK trap**: Nagle buffers small writes; Delayed ACK stalls ACKs ~40–200 ms $\to$ latency spikes on RPC/HTTP! Fix: set `TCP_NODELAY`.
- **TCP HoL Blocking $\to$ HTTP/3 (QUIC)**: HTTP/2 multiplexes streams over 1 TCP connection, so 1 lost packet stalls *all* HTTP/2 streams. **QUIC** runs over **UDP** with per-stream reliability, 0/1-RTT TLS 1.3 handshake, and Connection IDs (survives Wi-Fi $\to$ 5G IP switch!).
- **UDP use cases**: **DNS** (tiny single-packet lookup), **VoIP / WebRTC / Multiplayer Games** (stale packets shouldn't stall live media), **QUIC / HTTP/3**.
- **TCP use cases**: HTTP/1.1 & HTTP/2, REST/gRPC, Postgres/Redis/Kafka, SSH, file transfers.

### Interview Prompts
1. **Why does TCP require a 3-way handshake instead of 2-way, and why does the active closer enter `TIME_WAIT` on teardown?**
   <details>
   <summary>Key takeaway</summary>
   A 3-way handshake verifies <b>bidirectional</b> sequence-number reachability (the server needs the final <code>ACK</code> to know the client received its ISN and that the <code>SYN</code> wasn't an old duplicate). <code>TIME_WAIT</code> (2*MSL) ensures the peer receives the final <code>ACK</code> (retransmitting if needed) and lets stale network packets expire before the same <code>(srcIP, srcPort, dstIP, dstPort)</code> 4-tuple is reused.
   </details>

2. **Contrast TCP Flow Control vs. Congestion Control, and explain how a sender reacts differently to 3 Duplicate ACKs vs. an RTO Timeout.**
   <details>
   <summary>Key takeaway</summary>
   <b>Flow Control (<code>rwnd</code>)</b> prevents a fast sender from overflowing the <i>receiver's</i> buffer; <b>Congestion Control (<code>cwnd</code>)</b> prevents overwhelming <i>intermediate routers/links</i> (sender caps unacked data at $\min(\text{cwnd}, \text{rwnd})$). <b>3 Duplicate ACKs</b> signal mild loss (packets are still flowing!), triggering Fast Retransmit and halving <code>cwnd</code>; an <b>RTO Timeout</b> signals severe congestion, slashing <code>cwnd</code> back to 1 MSS and restarting Slow Start.
   </details>

3. **Why did HTTP/3 move from TCP to UDP (via QUIC) if it still needs reliable, ordered delivery?**
   <details>
   <summary>Key takeaway</summary>
   HTTP/2 multiplexed many streams over one TCP socket, causing <b>TCP Head-of-Line blocking</b>: one dropped packet froze every stream in the OS kernel buffer. Running <b>QUIC over UDP</b> lets streams recover lost packets independently in userspace, fuses transport + TLS 1.3 into a 1-RTT (or 0-RTT) handshake, and uses Connection IDs so mobile clients survive IP changes without reconnecting.
   </details>
