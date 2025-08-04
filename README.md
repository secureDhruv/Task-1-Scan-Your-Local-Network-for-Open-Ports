# 🔍 Local Network Port Scan – Task 1

This repository contains the output and analysis of a local network port scan using **Nmap**, as part of a cybersecurity learning project.

---

## 📌 Objective

To discover open ports on devices in the local network, understand potential security exposures, and build basic reconnaissance skills.

---

## 🛠 Tools Used

- **Nmap**: Network scanning tool for port and host discovery
- *(Optional)* Wireshark: Packet analysis tool

---

## 🖥️ Scan Details

- **Scan Date**: August 4, 2025
- **Command Used**:
  ```bash
  nmap -sS 192.168.31.77 -oN scan_results.txt
  ```
- **Scan Type**: TCP SYN Scan
- **Target IP**: `192.168.31.77`
- **Total Ports Scanned**: 1000 (default)
- **Open Ports Found**: 7

---

## 📊 Scan Summary

| Port | State | Service        | Description                       |
|------|-------|----------------|-----------------------------------|
| 135  | open  | msrpc          | Microsoft RPC service             |
| 139  | open  | netbios-ssn    | NetBIOS session service           |
| 445  | open  | microsoft-ds   | SMB file sharing                  |
| 554  | open  | rtsp           | Real Time Streaming Protocol      |
| 2869 | open  | icslap         | Internet Connection Sharing (ICS) |
| 5357 | open  | wsdapi         | Web Services for Devices API      |
| 10243| open  | unknown        | Unidentified service              |

---

## 🚨 Potential Security Observations

- **Ports 139 & 445**: Commonly used for file sharing (SMB); vulnerable if exposed to the internet or misconfigured.
- **RTSP (554)**: Often used by IP cameras or streaming devices.
- **Port 10243**: Unrecognized — further investigation recommended.
- Ensure that exposed services are secured and access-controlled.

---

## 🗂 Files in this Repository

- `scan_results.txt`: Raw output of Nmap scan
- `README.md`: Report and summary of findings

---

## ✅ Recommendations

- Disable unused services on the scanned host.
- Use a local firewall to restrict access to SMB and RTSP.
- Identify the unknown service on port `10243` and determine if it is necessary.

---

## 📚 Learning Outcome

- Learned how to scan a local IP for open ports using Nmap.
- Understood common services and the risks of exposed ports.
- Practiced documenting and analyzing real scan data.

---
