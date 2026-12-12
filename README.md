# Network Traffic Analysis using Wireshark

## Project Overview
This project demonstrates practical network traffic analysis and security investigation using Wireshark. A mixed-protocol sample capture was analysed to identify network communication patterns, insecure protocols and authentication-related security concerns.

## Tools Used
- Wireshark
- Windows 11
- Sample capture file (Mixed1.cap)

## Investigation Methodology
- Protocol hierarchy analysis
- IPv4 endpoint identification
- TCP conversation analysis
- Wireshark display filtering
- TCP stream analysis
- Application-layer protocol investigation
- SSL handshake and cipher suite inspection

## Key Findings
- Analysed 117 network packets and 12 TCP conversations.
- Identified localhost communication using 127.0.0.1.
- Examined IMAP, FTP, SSL/TLS and POP3 traffic.
- Identified readable FTP directory-listing data.
- Detected legacy SSL 3.0 and the insecure RC4-based cipher suite.
- Identified two failed POP3 authentication attempts.

## Security Recommendations
- Replace unencrypted FTP with SFTP or FTPS.
- Disable obsolete SSL versions and insecure cipher suites.
- Monitor repeated authentication failures.
- Use encrypted email communication.

## Skills Demonstrated
- Network traffic analysis
- PCAP investigation
- Protocol analysis
- Security event investigation
- Evidence collection
- Security reporting

## Investigation Limitations
The dataset is a historical localhost sample capture. No confirmed attack, brute-force activity or system compromise was established.
