# Task 5 - Network Traffic Capture and Analysis

## Cybersecurity Internship - Elevate Labs
**Author:** Prajwal P Rao

## 1. Objective
Capture live network traffic using Wireshark, identify network protocols, analyze packet communication, and understand network security risks.

## 2. Tools Used
- Wireshark 4.6.8
- Windows
- Kali Linux
- VMware
- Python HTTP Server
- Windows CMD and curl

## 3. Lab Environment
| Device | IP Address |
|---|---|
| Windows VMnet8 | 192.168.238.1 |
| Kali Linux | 192.168.238.130 |
| HTTP Server Port | 8080 |

All experiments were performed within an authorized local virtual network.

## 4. Capture Filter
```text
host 192.168.238.130 and host 192.168.238.1
```

## 5. Traffic Generation
A temporary Python HTTP server was created on Kali Linux.

```bash
python3 -m http.server 8080 --bind 192.168.238.130
```

Windows commands:

```cmd
ping 192.168.238.130
curl.exe --noproxy "*" http://192.168.238.130:8080/
```

## 6. Capture Results
| Metric | Result |
|---|---|
| Total Packets | 22 |
| Total Captured Bytes | 1678 |
| Reported Capture Drops | 0 |
| Ping Packet Loss | 0% |
| IPv4 Conversations | 1 |

## 7. Protocol Analysis
| Protocol | Packets | Percentage | Purpose |
|---|---:|---:|---|
| ARP | 4 | 18.2% | IP-to-MAC resolution |
| ICMP | 8 | 36.4% | Connectivity testing |
| TCP | 10 | 45.5% | Reliable communication |
| HTTP | 2 | 9.1% | Web communication |

HTTP packets are included in the TCP count.

## 8. TCP Three-Way Handshake
- Packet 13: SYN
- Packet 14: SYN-ACK
- Packet 15: ACK

The TCP connection was established successfully.

## 9. HTTP Security Analysis
The Follow TCP Stream feature revealed readable HTTP headers and webpage content.

The captured test message was:
Task 5 - Wireshark Network Analysis

This demonstrates the confidentiality risks of unencrypted HTTP communication.

Recommendation: Use HTTPS with properly validated TLS certificates to protect sensitive information.

## 10. Network Conversation Analysis
- Windows to Kali: 9 packets, 662 bytes
- Kali to Windows: 9 packets, 812 bytes
- Total IPv4 conversation: 18 packets
- Total conversation bytes: 1474
- Conversation duration: 8.6353 seconds

## 11. Additional Experiments
- Controlled local HTTP traffic generation
- TCP handshake verification
- HTTP plaintext inspection
- Protocol hierarchy statistics
- Bidirectional network conversation analysis

## 12. Security and Ethics
Only authorized laboratory traffic was captured.
No personal credentials were collected.
No firewall settings were modified.
The temporary HTTP server was stopped after testing.

## 13. Deliverables
- Task5-Network-Capture.pcap
- README.md
- Network analysis report
- Supporting screenshots

## 14. Limitations
The experiment used a small controlled capture.
DNS, UDP and TLS were not tested.
The results do not represent a complete network security assessment.

## 15. Conclusion
Successfully captured and analyzed four network protocols, verified TCP connection establishment, and demonstrated the security risks of plaintext HTTP communication.

## Skills Gained
Wireshark, Packet Analysis, Network Monitoring, TCP/IP, Protocol Analysis, Network Security, Traffic Filtering and Security Documentation.
