# Network Traffic Analysis 

## 📌 Problem Statement
As a Security Operations Center (SOC) analyst, monitoring network traffic is crucial to detect malicious activities, unauthorized access, or data exfiltration. This project documents the analysis of network packet capture (PCAP) files using Wireshark to identify suspicious behaviors.

## 🛠️ Tools Used
- **Wireshark:** For capturing and analyzing network packets.
- **Sample PCAP Files:** For simulating real-world network traffic scenarios.

## 🔍 Steps & Analysis
1. **Captured / Loaded PCAP:** Imported network packet captures into Wireshark.
2. **Applied Filters:** Used display filters (like `http`, `tcp.flags.syn==1`, or `ip.addr`) to isolate specific traffic.
3. **Identified Anomalies:** Examined packet headers, payloads, and protocol behaviors to spot suspicious patterns (e.g., cleartext credentials or port scanning).

## 💡 What I Learned
- How to filter and inspect network protocols (TCP/IP, HTTP, DNS).
- Identifying indicators of compromise (IoCs) from raw network packets.
- Documenting findings clearly for incident reporting.
