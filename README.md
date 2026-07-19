# HoneyBOT Lab Write-up | CyberDefenders

> **Category:** Network Forensics  
> **Difficulty:** Medium  
> **Platform:** CyberDefenders  
> **Tools Used:** Wireshark, NetworkMiner, VirusTotal, scdbg, IP Lookup

---

# Introduction

In this write-up, we will investigate the **HoneyBOT** lab from CyberDefenders. The objective is to reconstruct a complete network intrusion by analyzing a packet capture (PCAP) file, identifying the exploited vulnerability, recovering the downloaded malware, and examining the shellcode used by the attacker.

Throughout this investigation, we will follow the attack from the initial exploitation phase until malware execution while extracting valuable Indicators of Compromise (IOCs) and understanding the attacker's techniques.

By the end of this analysis we will have answered all **14 challenge questions** and reconstructed the complete attack timeline.

---

# Scenario

A network capture was collected from a honeypot after a successful compromise. Your task is to analyze the captured traffic and determine:

- Who attacked the victim
- Which vulnerability was exploited
- How the malware was delivered
- What the malware attempted to do
- Which Indicators of Compromise (IOCs) can be extracted

---

# Tools Used

During this investigation I used the following tools:

- Wireshark
- NetworkMiner
- VirusTotal
- scdbg
- IP Lookup
- Windows Command Prompt

---

# Question 1

## What is the attacker's IP address?

---

## Analysis

The first step was opening the PCAP file in **Wireshark**.

To quickly identify the communicating hosts I navigated to:

```
Statistics
    → Endpoints
```

The IPv4 endpoints immediately revealed two interesting systems communicating over multiple TCP sessions.

One host initiated every connection toward the victim.

This behavior strongly indicates the attacker.

> **Insert Screenshot**
>
> Statistics → Endpoints

The source IP repeatedly initiating the attack was:

```
98.114.205.102
```

---

## Answer

```
98.114.205.102
```

---

# Question 2

## What is the target's IP address?

---

## Analysis

Since we already identified the attacking machine, the destination receiving the exploit traffic becomes our victim.

The destination host consistently accepted inbound SMB connections from the attacker.

Its address is:

```
192.150.11.111
```

> **Insert Screenshot**
>
> Endpoint list showing attacker and victim.

---

## Answer

```
192.150.11.111
```

---

# Question 3

## Provide the country code for the attacker's IP address.

---

## Analysis

To determine the geographical location of the attacker, I performed an IP lookup using one of several public intelligence services.

Examples include:

- ipinfo.io
- iplocation.net
- AbuseIPDB

The lookup identified the source IP as belonging to the United States.

Country Code:

```
US
```

> **Insert Screenshot**
>
> IP lookup result.

---

## Answer

```
US
```

---

# Question 4

## How many TCP sessions are present in the captured traffic?

---

## Analysis

To determine the number of TCP sessions, Wireshark provides several methods.

The easiest is:

```
Statistics
    → Conversations
```

Selecting the **TCP** tab lists every TCP conversation captured in the PCAP.

The capture contains exactly:

```
5
```

TCP conversations.

> **Insert Screenshot**
>
> Statistics → Conversations → TCP

These sessions represent different stages of the intrusion, including exploitation and malware transfer.

---

## Answer

```
5
```

---

# Question 5

## How long did it take to perform the attack (in seconds)?

---

## Analysis

To calculate the duration of the attack, I followed the TCP stream associated with the intrusion.

A quick way is to inspect the **Time** column in Wireshark and compare:

- The timestamp of the first malicious packet.
- The timestamp of the final packet related to the attack.

Another approach is using:

```
Statistics
    → Conversations
```

and examining the **Start Time** and **Duration** columns for the attack session.

After comparing the timestamps, the entire intrusion—from the first exploit attempt until the malware transfer completed—lasted approximately:

```
16 seconds
```

Although the attack was short, it was enough to compromise the target and deploy malware automatically.

> **Insert Screenshot**
>
> Wireshark timestamps showing the first and last malicious packets.

---

## Answer

```
16
```

---

# Question 6

## Provide the CVE number of the exploited vulnerability.

---

## Analysis

With the attack timeline established, the next step was identifying the exploited vulnerability.

The attacker communicates with the victim over **SMB**, which immediately suggests inspecting SMB packets for abnormal requests.

Applying the display filter:

```
smb
```

reveals several SMB transactions. Following the TCP stream shows crafted requests characteristic of the classic **Microsoft Windows Workstation Service Buffer Overflow**.

The payload structure matches the exploit associated with:

```
CVE-2003-0533
```

This vulnerability affected older Windows systems and allowed attackers to execute arbitrary code remotely via specially crafted SMB requests.

> **Insert Screenshot**
>
> SMB packets carrying the exploit.

---

## About CVE-2003-0533

This vulnerability targets the Windows Workstation Service. By sending a malicious SMB request, an attacker can trigger a buffer overflow and execute shellcode on the victim system without requiring valid credentials.

Once successful, the injected shellcode downloads and executes additional malware, which is exactly what happens in this capture.

---

## Answer

```
CVE-2003-0533
```

---

# Question 7

## Which protocol was used to carry over the exploit?

---

## Analysis

While reviewing the packet capture, every malicious request before code execution travels over the **Server Message Block (SMB)** protocol.

Applying the filter:

```
smb
```

shows the exploit packets clearly.

SMB is commonly used for:

- File sharing
- Printer sharing
- Remote administration
- Windows network services

Because it is heavily integrated into Windows systems, it has historically been a frequent target for remote code execution exploits.

In this case, the exploit is delivered entirely through SMB traffic.

> **Insert Screenshot**
>
> Wireshark filtered using `smb`.

---

## Answer

```
SMB
```

---

# Question 8

## Which protocol did the attacker use to download additional malicious files to the target system?

---

## Analysis

After successful exploitation, I continued following the TCP stream.

Instead of stopping after shellcode execution, a new network connection appears.

Applying the display filter:

```
ftp
```

immediately reveals an FTP session between the victim and the attacker's server.

The packets include familiar FTP commands such as:

```
USER
PASS
TYPE
PORT
RETR
```

The **RETR** command is especially important because it instructs the FTP server to send a file to the client.

This indicates that the shellcode successfully launched an FTP client on the compromised machine to retrieve the second-stage malware.

> **Insert Screenshot**
>
> FTP conversation showing the RETR command.

---

## Why FTP?

At the time this malware was developed, FTP was commonly used to distribute malware because:

- It is simple to automate.
- Most operating systems included an FTP client by default.
- Firewalls often allowed outbound FTP connections.

Instead of embedding a large executable inside the exploit, attackers frequently downloaded the malware after obtaining remote code execution.

---

## Answer

```
FTP
```

---

# Question 9

## What is the name of the downloaded malware?

---

## Analysis

Since we already identified an FTP session, the next step was to inspect the FTP commands exchanged between the victim and the attacker's server.

Applying the following display filter:

```text
ftp
```

reveals the complete FTP conversation.

Following the TCP stream shows the authentication process, followed by several FTP commands. The most important command is:

```text
RETR ssms.exe
```

The `RETR` command instructs the FTP server to send a file to the client. This tells us that the malware downloaded to the compromised machine is named:

```text
ssms.exe
```

As an alternative approach, **NetworkMiner** can also reconstruct transferred files automatically, making it easy to identify downloaded executables.

> **Insert Screenshot**
>
> FTP stream showing the `RETR ssms.exe` command.

---

## Answer

```text
ssms.exe
```

---

# Question 10

## The attacker's server was listening on a specific port. Provide the port number.

---

## Analysis

Continuing to inspect the FTP session, we can identify the destination port used by the victim to connect to the attacker's FTP service.

Although FTP commonly uses port **21**, malware authors often configure services on non-standard ports to evade basic network monitoring.

Reviewing the packet details in Wireshark shows that the FTP connection is established to:

```text
8884
```

This custom port is used by the attacker's server to host the malicious executable.

> **Insert Screenshot**
>
> Packet details showing destination port **8884**.

---

## Answer

```text
8884
```

---

# Question 11

## When was the involved malware first submitted to VirusTotal for analysis?

**Format:** `YYYY-MM-DD`

---

## Analysis

Now that we know the malware filename (`ssms.exe`), the next step is to identify its hash.

There are two common ways to obtain it:

- Export the transferred file from NetworkMiner.
- Recover the executable from the FTP stream and calculate its hash.

Once the hash is available, search for it on **VirusTotal**.

The VirusTotal report provides valuable threat intelligence, including:

- Detection results
- File hashes
- Behavioral analysis
- Community comments
- First submission date

Reviewing the report shows that the malware was **first submitted** on:

```text
2007-06-27
```

> **Insert Screenshot**
>
> VirusTotal report highlighting the **First Submission** field.

---

## Answer

```text
2007-06-27
```

---

# Question 12

## What is the key used to encode the shellcode?

---

## Analysis

After identifying the exploit, the shellcode can be extracted from the malicious SMB payload using Wireshark.

The extracted bytes were then analyzed using **scdbg**, a shellcode analysis and emulation tool.

Example command:

```bash
scdbg.exe -f shellcode.bin
```

During execution, **scdbg** automatically detects the decoder stub and displays information about the XOR decoding routine.

One of the first observations is the XOR key used to decode the shellcode before execution.

The emulator reports:

```text
XOR Key = 0x99
```

This technique is commonly used by attackers to obfuscate shellcode and evade simple signature-based detection.

> **Insert Screenshot**
>
> scdbg output showing the XOR decoding routine.

---

## Why Encode Shellcode?

Encoding shellcode provides several advantages:

- Evades simple IDS signatures.
- Avoids null bytes that could terminate strings.
- Makes payloads harder to recognize in network traffic.
- Requires decoding only after successful exploitation.

The decoder stub runs first, restores the original shellcode in memory, and then transfers execution to it.

---

## Answer

```text
0x99
```

---

# Question 13

## What is the port number the shellcode binds to?

---

## Analysis

Continuing the shellcode emulation, **scdbg** displays the Windows API calls executed by the payload.

Among them are networking functions such as:

- `socket()`
- `bind()`
- `listen()`
- `accept()`

The emulator output clearly indicates that the shellcode creates a **bind shell** listening on:

```text
1957
```

A bind shell opens a listening port on the compromised machine, allowing the attacker to connect back later and gain interactive command execution.

Unlike a reverse shell, the victim waits for incoming connections instead of initiating one.

> **Insert Screenshot**
>
> scdbg output highlighting the `bind()` call and port **1957**.

---

## Answer

```text
1957
```

---

# Question 14

## The shellcode used a specific technique to determine its location in memory. What is the OS file being queried during this process?

---

## Analysis

Modern shellcode cannot rely on fixed memory addresses because of operating system differences and memory randomization techniques.

Instead, shellcode dynamically resolves the addresses of required Windows API functions.

During emulation, **scdbg** shows the shellcode traversing loaded modules to locate:

```text
kernel32.dll
```

This DLL contains many essential Windows APIs such as:

- `LoadLibraryA`
- `GetProcAddress`
- `CreateProcessA`
- `WinExec`
- `ExitProcess`

By locating `kernel32.dll`, the shellcode can resolve these functions dynamically and continue execution without hardcoded addresses.

This technique is commonly used in Windows shellcode and is a key component of position-independent code.

> **Insert Screenshot**
>
> scdbg output showing access to `kernel32.dll`.

---

## Answer

```text
kernel32.dll
```

---

# Conclusion

The **HoneyBOT** lab provides an excellent introduction to network forensics by combining packet analysis, exploit identification, malware extraction, and shellcode emulation into a single investigation.

Starting with a simple PCAP file, we successfully reconstructed the complete intrusion—from the initial SMB exploit to malware delivery and shellcode execution. Along the way, we identified the attacker, confirmed the exploited vulnerability, recovered the malicious executable, and extracted actionable Indicators of Compromise.

This challenge highlights the importance of correlating network evidence with malware analysis to fully understand an attacker's tactics, techniques, and procedures (TTPs). By following a structured investigative methodology, defenders can transform raw packet captures into meaningful intelligence that supports incident response and threat hunting.

Thank you for reading! If you found this write-up helpful, feel free to share it or connect with me for more CyberDefenders and DFIR write-ups.

---
**Author:** *Abdulrahman Atef*  
**Platform:** CyberDefenders  
**Category:** Network Forensics
