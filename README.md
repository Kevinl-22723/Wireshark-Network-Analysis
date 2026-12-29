# Wireshark-Network-Analysis
Packet capture analysis with Wireshark: DNS, TCP handshake, TLS metadata, and HTTP vs HTTPS
Wireshark Network Traffic Analysis
Author: Kevin Li
Tools: Wireshark
Goal: Capture network traffic, use display filters to isolate DNS, TCP, and TLS activity, and explain what each finding means for security monitoring.
Method
I captured traffic from my own computer on my home network while visiting neutral websites (example.com, wikipedia.org), then analyzed it with Wireshark display filters. For unencrypted HTTP, I used the public http.cap sample capture from the Wireshark Wiki instead of my own traffic. The raw capture file is not published; screenshots are cropped and identifiers (MAC addresses, session IDs) are redacted.
Finding 1 — DNS lookups (filter: dns)
!DNS query and response
Before loading a website, my computer sent DNS queries asking for example.com's HTTPS, AAAA (IPv6), and A (IPv4) records, and my router (192.168.1.1) answered within milliseconds. Matching transaction IDs link each response to its query. DNS uses UDP port 53.
Security relevance: Unusual DNS activity — lookups for strange domains, very high query volume, or long encoded subdomains — can indicate malware command-and-control or data exfiltration, so SOC teams monitor DNS closely.
Finding 2 — TCP three-way handshake (filter: tcp.flags.syn==1 && tcp.flags.ack==0)
!TCP handshake
Every TCP connection begins with SYN (client requests connection), SYN-ACK (server accepts), and ACK (client confirms) before any data flows. In my capture the handshake to port 443 completed in about 4 milliseconds, followed by the TLS handshake, encrypted application data, keep-alives, and FIN packets closing the connection.
Security relevance: Many SYNs that never complete a handshake can indicate port scanning or a SYN flood. Analysts use handshake patterns to distinguish normal connections from reconnaissance.
Finding 3 — TLS metadata is visible, content is not (Client Hello, SNI)
!TLS Client Hello SNI
In the TLS Client Hello, the server_name extension shows the domain (www.googleadservices.com) in plain text, along with supported TLS versions and protocol negotiation. Everything after the handshake is encrypted Application Data and unreadable in the capture.
Security relevance: HTTPS protects content, but metadata — domain, destination IP, timing, packet sizes — remains visible. SOC analysts rely on this metadata, plus DNS logs, to investigate encrypted traffic.
Finding 4 — Unencrypted HTTP is fully readable (sample capture http.cap)
!HTTP stream
Following the HTTP stream in the sample capture shows the complete exchange in plain text: the exact page requested (GET /download.html), the host, the browser's User-Agent, the referring page, and the server's full HTML response.
Security relevance: Anyone on the network path can read unencrypted HTTP, including any data submitted in forms. This is why HTTPS and VPNs matter, and why SOC teams alert on sensitive traffic over HTTP.
Lessons learned
Display filters turn thousands of packets into a few relevant ones; dns, TCP flag filters, and tcp.stream/ip.addr filters were the most useful.
DNS (UDP/53), TCP handshakes, and TLS Client Hello metadata together tell the story of a connection even when content is encrypted.
Privacy matters when publishing analysis: crop screenshots, redact MAC addresses and session IDs, and never publish raw captures of personal traffic.
Skills demonstrated
Wireshark packet capture and display filters · DNS · TCP/IP · HTTP vs HTTPS/TLS · network traffic analysis · security documentation
