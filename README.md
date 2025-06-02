
# Wireshark Packet Analysis Report

**Internship Task 5: Capture and Analyze Network Traffic**  
**Name**: [Your Name]  
**Date**: 02 June 2025  
**Tool Used**: Wireshark  
**Captured File**: Capture.pcapng  
**Total Packets Captured**: 5450

---

## 1. Objective
To perform live packet capture using Wireshark, identify network protocols, analyze packet structure, and understand the fundamentals of packet-based communication.

---

## 2. Protocols Identified

### HTTP (HyperText Transfer Protocol)
- **Description**: Used for web browsing and data exchange over the internet.
- **Captured Packets**: Plain text GET requests and responses.
- **Example**:
  - URL Accessed: `http://connecttest.txt`
  - Response: `HTTP/1.1 200 OK` with content:
    ```
    Microsoft Connect Test
    ```
- **Insight**: Typically Windows checking network connectivity.

### DNS (Domain Name System)
- **Description**: Resolves domain names to IP addresses.
- **Captured Packets**: Queries and responses.
- **Example**:
  - Query: `crl3.digicert.com`
  - Response: CNAME records like `cac-ocsp.digicert.com.edgekey.net`
- **Insight**: Related to SSL validation.

### TCP (Transmission Control Protocol)
- **Description**: Reliable, ordered packet delivery.
- **Captured Packets**: TCP Dup ACKs and retransmissions.
- **Example**: Port 443 (HTTPS)
- **Insight**: Indicates congestion or packet loss.

### Bonus Protocols
- **ICMPv6**: Ping over IPv6.
- **OCSP**: Certificate validation protocol.

---

## 3. Analysis Highlights

- **HTTP**: Exposes plain text; useful but insecure.
- **DNS**: Reveals domains accessed.
- **TCP**: Dup ACKs signal packet loss.
- **ICMPv6**: Confirms IPv6 connectivity.

---

## 4. Technical Insights

- Filters used: `http`, `dns`, `tcp`, `icmpv6`
- Tools mastered: Hex view, packet details, stream tracking
- Security: HTTP and DNS may leak sensitive data.

---

## 5. Screenshots (Included)
- HTTP response with 200 OK
- DNS response highlighting CNAME
- ICMPv6 echo reply
- TCP retransmissions

---

## 6. Outcome

- Real-time capture experience
- Understood protocol behavior
- Packet inspection and filtering
- Strengthened cybersecurity basics

---

## 7. GitHub Submission

**Repository Link**: [Insert your GitHub Repo URL here]  
Includes:
- `.pcapng` capture file
- This README.md report
- Screenshots

---

## 8. Conclusion

Wireshark offers deep insight into network activity and is essential for cybersecurity professionals. This task built foundational skills in traffic analysis, protocol inspection, and real-world network troubleshooting.
