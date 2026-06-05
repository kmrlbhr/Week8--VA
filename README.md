| Details | Information |
|---|---|
| Name | Kamarul Bahri Bin Kamarulzaman |
| Student ID | 52215225082 |
| Programme | Bachelor Of Information Technology (Hons) In Computer System Security |
| Course | IKB21403 - Vulnerability Analysis |
| Lecturer | Nor Adani Kamal Mohamad Nasir |

---

# Introduction

Enumeration is the process of gathering detailed information from a target system. In cybersecurity, enumeration helps identify open ports, operating systems, users, services, protocols, and possible vulnerabilities. The purpose of this lab is to perform different enumeration techniques against a vulnerable machine using Kali Linux tools.

The victim machine used in this lab was Metasploitable2 running on VirtualBox. Kali Linux was used as the attacker machine.

---

# Lab Environment

| Component | Description |
|---|---|
| Attacker Machine | Kali Linux |
| Victim Machine | Metasploitable2 |
| Network Type | VirtualBox Host-Only Network |
| Victim IP Address | 192.168.56.105 |

---

# Challenge 2 — Fast Nmap Scan

## Objective

To quickly identify common open ports and services running on the target machine.

## Command Used

```bash
nmap -F 192.168.56.105
```

## Explanation of Command

- `nmap` = Network scanning tool
- `-F` = Fast scan mode that scans the top 100 common ports
- `192.168.56.105` = Target victim machine IP address

## Findings

The scan identified several open ports including:

- FTP (21)
- SSH (22)
- Telnet (23)
- HTTP (80)
- SMB (445)

## Analysis

The target machine exposes multiple network services. These services may be vulnerable to attacks if outdated or misconfigured.

## Screenshot

<p align="center">
  <img width="526" height="501" alt="image" src="https://github.com/user-attachments/assets/fecccc3b-9c5e-47ab-a9ac-2ba3a38a6383" />

</p>

---

# Challenge 5 — TTL OS Fingerprinting

## Objective

To identify the target operating system using TTL values.

## Command Used

```bash
ping 192.168.56.105
```

## Findings

```bash
TTL=64
```

## Analysis

TTL value 64 commonly indicates a Linux or Unix operating system. This suggests the target machine is running Linux.

## Screenshot

<p align="center">
<img width="502" height="136" alt="image" src="https://github.com/user-attachments/assets/d636e9b2-5498-4c49-b233-d4d15f14a96c" />

</p>

---

# Challenge 9 — FTP Banner Enumeration

## Objective

To identify the FTP service version running on the target machine.

## Command Used

```bash
nc 192.168.56.105 21
```

## Findings

```bash
220 (vsFTPd 2.3.4)
```

## Analysis

The target machine is running vsFTPd version 2.3.4. Older versions of FTP services may contain known vulnerabilities.

## Screenshot

<p align="center">
  <img width="208" height="62" alt="image" src="https://github.com/user-attachments/assets/1a782706-57aa-4f8c-ac19-77179ab4c6c6" />

</p>

---

# Challenge 10 — Anonymous FTP Login

## Objective

To determine whether the FTP server allows login access and directory enumeration.

## Command Used

```bash
ftp 192.168.56.105
```

## Findings

The FTP login was successful using credentials:

```bash
Username: msfadmin
Password: msfadmin
```

Directory listing showed:

```bash
vulnerable
```

## Analysis

The FTP server allows authenticated access and exposes accessible directories. Attackers may use FTP enumeration to identify sensitive files or upload malicious content.

## Screenshot

<p align="center">
  <img width="539" height="334" alt="image" src="https://github.com/user-attachments/assets/084b47ed-ed81-4147-8276-a5a426a83e3a" />

</p>

---

# Challenge 11 — SMB NSE Enumeration

## Objective

To enumerate SMB information using Nmap NSE scripts.

## Commands Used

```bash
nmap --script smb-os-discovery -p445 192.168.56.105
```

```bash
nmap --script smb-enum-users -p445 192.168.56.105
```

## Findings

The scan revealed:

- Samba server
- Workgroup information
- SMB-related services

## Analysis

SMB enumeration can expose usernames, shares, and operating system information that may assist attackers during later attacks.

## Screenshot

<p align="center">
  <img width="536" height="334" alt="image" src="https://github.com/user-attachments/assets/2e492d5f-15d2-4cab-ae67-84c3e2ade068" />

</p>

<p align="center">
  <img width="403" height="826" alt="image" src="https://github.com/user-attachments/assets/bdc1966a-76e2-4536-9019-d4bd6216419e" />

</p>

---

# Challenge 12 — Enum4linux

## Objective

To enumerate SMB shares, users, groups, and NetBIOS information.

## Command Used

```bash
enum4linux -a 192.168.56.105
```

## Findings

The scan discovered:

- Users
- Groups
- NetBIOS names
- SMB shares
- Workgroup information

## Analysis

Enum4linux provides detailed information about SMB configurations and may expose sensitive system information useful for attackers.

## Screenshot

<p align="center">
  <img width="796" height="719" alt="image" src="https://github.com/user-attachments/assets/aa2868c2-43f3-4068-8ada-a473de8287c2" />

</p>

<p align="center">
  <img width="822" height="821" alt="image" src="https://github.com/user-attachments/assets/208d51f0-9b96-4257-8173-24300e135df6" />

</p>

<p align="center">
  <img width="742" height="833" alt="image" src="https://github.com/user-attachments/assets/2450babc-d219-4e0e-8a2a-a87e22b81924" />

</p>

<p align="center">
  <img width="746" height="846" alt="image" src="https://github.com/user-attachments/assets/e3deb089-48d6-4860-906e-542a82463fec" />

</p>

<p align="center">
  <img width="763" height="834" alt="image" src="https://github.com/user-attachments/assets/b2954b6f-4e52-435a-a0f7-423a8d88d54e" />

</p>

<p align="center">
  <img width="759" height="821" alt="image" src="https://github.com/user-attachments/assets/964b754f-420a-46d4-83c0-0b50d8c51764" />

</p>
---

# Challenge 13 — NFS Exports

## Objective

To identify NFS shared directories available on the target machine.

## Command Used

```bash
showmount -e 192.168.56.105
```

## Findings

```bash
/ *
```

## Analysis

The target machine exposes NFS shared directories to all hosts. Improperly secured NFS shares may allow unauthorized access to files.

## Screenshot

<p align="center">
  <img width="234" height="77" alt="image" src="https://github.com/user-attachments/assets/0f38e536-87ad-4404-9711-20bff6de9e77" />

</p>

---

# Challenge 16 — Version Detection

## Objective

To identify service versions running on the target machine.

## Command Used

```bash
nmap -sV 192.168.56.105
```

## Findings

Detected services included:

- vsFTPd 2.3.4
- OpenSSH
- Apache HTTP Server
- Samba

## Analysis

Version detection helps identify outdated software that may contain vulnerabilities.

## Screenshot

<p align="center">
  <img width="864" height="579" alt="image" src="https://github.com/user-attachments/assets/6fa53520-1b48-4324-8551-52ed4c9b5906" />

</p>

---

# Challenge 17 — OS Detection

## Objective

To identify the target operating system.

## Command Used

```bash
sudo nmap -O 192.168.56.105
```

## Findings

Nmap identified the target as Linux-based operating system.

## Analysis

Operating system detection helps attackers determine suitable exploitation methods.

## Screenshot

<p align="center">
  <img width="629" height="655" alt="image" src="https://github.com/user-attachments/assets/f83ec228-1187-45ce-b305-4a505cc4dcb5" />
p>

---

# Challenge 18 — Finger Enumeration

## Objective

To determine whether the Finger service is enabled on the target machine.

## Command Used

```bash
finger @192.168.56.105
```

## Findings

```bash
finger: connect: Connection refused
```

## Analysis

The Finger service is disabled or unavailable on the target machine. This reduces information leakage because attackers cannot enumerate users through the Finger protocol.

## Screenshot

<p align="center">
  <img width="268" height="68" alt="image" src="https://github.com/user-attachments/assets/61dec1ad-5114-4539-b959-4c7c2d750e45" />

</p>

---

# Challenge 19 — RPC Information Enumeration

## Objective

To enumerate RPC services running on the target machine.

## Command Used

```bash
rpcinfo -p 192.168.56.105
```

## Findings

The scan identified:

- portmapper
- nfs
- mountd
- status services

## Analysis

RPC services provide useful information about NFS and network file-sharing configurations.

## Screenshot

<p align="center">
  <img width="297" height="430" alt="image" src="https://github.com/user-attachments/assets/92556740-53f0-436e-9b18-8c9314ea3085" />

</p>

---

# Challenge 29 — SMTP Enumeration via Nmap

## Objective

To enumerate SMTP users using Nmap scripts.

## Command Used

```bash
nmap -p25 --script=smtp-enum-users 192.168.56.105
```

## Findings

The SMTP service responded successfully and enumeration attempts were performed.

## Analysis

SMTP enumeration may reveal valid usernames that attackers can use during brute-force or phishing attacks.

## Screenshot

<p align="center">
  <img width="469" height="254" alt="image" src="https://github.com/user-attachments/assets/004423d9-ec5c-44f5-b480-5d7ece00310b" />

</p>

---

# Conclusion

In this lab, multiple enumeration techniques were successfully performed against the target machine. Information gathered included open ports, operating system details, service versions, SMB information, FTP access, NFS exports, and RPC services. Enumeration is an important phase in vulnerability analysis because it helps security professionals identify exposed services and possible security weaknesses.

---

# References

- Nmap Documentation
- Kali Linux Tools
- Metasploitable2
- SMB Enumeration Techniques
- FTP Enumeration Techniques
