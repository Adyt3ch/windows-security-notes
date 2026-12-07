# Windows Internals & Security Notes (Beginner to Advanced VAPT)

> **🌐 Read Online (GitHub Pages):** [https://adyt3ch.github.io/windows-security-notes/windows-security-notes.html](https://adyt3ch.github.io/windows-security-notes/windows-security-notes.html)

A complete, beginner-friendly, plain-English handbook on **Windows Internals, Security Architecture, Networking, Active Directory, Privilege Escalation, Detection Engineering, and Reverse Engineering** — written specifically from a **Vulnerability Assessment and Penetration Testing (VAPT)** and defensive security perspective.

> **⚠️ Lab Only / Authorized Use Notice**
> All tools, commands, and attack techniques documented in this repository are strictly for **isolated lab environments and authorized security testing / defensive learning**. Never run enumeration, exploitation, credential access, or lateral movement techniques against systems you do not own or do not have explicit written permission to test.

---

## How to Use These Notes

1. Clone or download this repository.
2. Open [`windows-security-notes.html`](windows-security-notes.html) directly in any modern web browser (works 100% offline — no server or internet connection required).
3. Use the left sidebar to jump between phases and chapters, the search bar to filter topics, and the **Mark Complete** button on each chapter to track your learning progress.

Every chapter follows a consistent 9-part learning template:
1. **What is it?** (plain English + real-life analogy)
2. **Why does it exist?**
3. **How it works in the background** (step-by-step + flow/ASCII diagrams)
4. **Commands to try** (labeled `CMD`, `PowerShell`, or `WinDbg`, with explanation, sample output, and what to look for)
5. **Security view** (how attackers abuse it, how defenders detect it, how to harden it)
6. **Event logs & artifacts**
7. **Common mistakes and misconceptions**
8. **Quick summary** (5 key takeaways)
9. **Practice questions** (with expandable answers)

---

## Table of Contents

<!-- TOC_START -->
### Phase 1: Fundamentals
1. [Windows Editions & Architecture Overview](windows-security-notes.html#p1-editions-arch)
2. [NTFS File System (Permissions, ADS, VSS, Links & MFT)](windows-security-notes.html#p1-ntfs)
3. [Windows Registry (Hives, Critical Keys, Inspect & Backup)](windows-security-notes.html#p1-registry)
4. [Users, Groups, SIDs & Built-in Accounts](windows-security-notes.html#p1-users-sids)
5. [Services, Scheduled Tasks, Startup Locations & WMI](windows-security-notes.html#p1-services-tasks-wmi)
6. [Command Line Basics (CMD, PowerShell, Built-in Admin Tools)](windows-security-notes.html#p1-cli-basics)
7. [Environment Variables, PATH & How Windows Finds Executables](windows-security-notes.html#p1-env-path)
8. [Windows Event Logs (.evtx, Key Event IDs, Event Viewer, wevtutil & Get-WinEvent)](windows-security-notes.html#p1-event-logs)

### Phase 2: What Happens in the Background
9. [What Happens When I Double-Click an Application Icon](windows-security-notes.html#p2-double-click)
10. [What Happens When I Log In](windows-security-notes.html#p2-login)
11. [What Happens When Windows Boots](windows-security-notes.html#p2-boot)
12. [What Happens When I Uninstall an Application (Leftovers, Secure Deletion & TRIM)](windows-security-notes.html#p2-uninstall)
13. [What Happens When I Delete a File, Empty the Recycle Bin, or Format a Drive](windows-security-notes.html#p2-delete-format)
14. [What Happens When I Plug in a USB, Open a Network Share, or Run a Command](windows-security-notes.html#p2-usb-share-cmd)

### Phase 3: Windows Internals
15. [Processes, Threads, Handles, Objects & Object Manager](windows-security-notes.html#p3-proc-thread-obj)
16. [Virtual Memory, Paging, PE File Format, DLLs & DLL Hijacking](windows-security-notes.html#p3-vmem-pe-dll)
17. [System Calls, NTDLL, Win32 API & WOW64](windows-security-notes.html#p3-syscalls-wow64)
18. [Services and the Service Control Manager (services.exe)](windows-security-notes.html#p3-scm)
19. [Inter-Process Communication (IPC): Named Pipes, RPC, COM/DCOM & ALPC](windows-security-notes.html#p3-ipc)
20. [Sessions, Session 0 Isolation & Window Stations](windows-security-notes.html#p3-sessions-winstation)

### Phase 4: Windows Security Architecture
21. [Access Control Model (Tokens, Security Descriptors, DACL, SACL, Integrity & UAC)](windows-security-notes.html#p4-access-control)
22. [Windows Privileges & whoami /priv Deep Dive](windows-security-notes.html#p4-privileges)
23. [Authentication: LSASS, SAM, LSA Secrets, Cached Creds, DPAPI & Credential Manager](windows-security-notes.html#p4-auth-creds)
24. [Windows Defender Firewall Deep Dive (WFP, Profiles, Rule Order, Commands & Hardening)](windows-security-notes.html#p4-firewall)
25. [Microsoft Defender Antivirus Deep Dive (Engines, ASR, Tamper Protection, Commands & Detection)](windows-security-notes.html#p4-defender)
26. [Platform Defenses: AMSI, ETW, AppLocker, WDAC, VBS/HVCI, Credential Guard, PPL, BitLocker, Secure Boot & TPM](windows-security-notes.html#p4-protections)
27. [SMB Signing, LDAP Signing & Channel Binding (CBT)](windows-security-notes.html#p4-signing-cbt)

### Phase 5: Networking and Protocols
28. [Core Windows Protocols: SMB, RPC, WinRM, RDP, WMI, DCOM, LDAP, DNS, DHCP, NetBIOS & LLMNR](windows-security-notes.html#p5-core-protocols)
29. [NTLM & Kerberos Authentication Flows Step by Step](windows-security-notes.html#p5-ntlm-kerberos-flows)
30. [Essential Windows Networking Commands](windows-security-notes.html#p5-net-commands)

### Phase 6: Active Directory
31. [Active Directory Structure, FSMO Roles & Domain Controllers](windows-security-notes.html#p6-ad-structure)
32. [Active Directory Enumeration (net, nltest, dsquery, PowerView, BloodHound & LDAP)](windows-security-notes.html#p6-ad-enum)
33. [Active Directory Attacks: Kerberos, ACLs, GPO, DCSync, AD CS (ESC1–ESC13), Trusts & Persistence](windows-security-notes.html#p6-ad-attacks)
34. [Entra ID (Azure AD) & Hybrid Identity Basics](windows-security-notes.html#p6-entra-hybrid)

### Phase 7: Privilege Escalation & Post-Exploitation
35. [Local Privilege Escalation (Services, Unquoted Paths, Permissions, DLL, Tokens, AlwaysInstallElevated, Creds & BYOVD)](windows-security-notes.html#p7-local-privesc)
36. [Lateral Movement, Credential Access & Persistence (Concept, Lab Command, Detection & Mitigation)](windows-security-notes.html#p7-lateral-cred-persist)

### Phase 8: Detection & Defense
37. [Sysmon, Auditing Policies, PowerShell Logging, Sigma Rules, EDR & Attack Hunting Playbook](windows-security-notes.html#p8-detection-hunting)
38. [Windows Client & Server Hardening Checklist](windows-security-notes.html#p8-hardening)

### Phase 9: Advanced
39. [Reverse Engineering Basics & WinDbg Fundamentals](windows-security-notes.html#p9-re-windbg)
40. [Exploit Mitigations (DEP, ASLR, CFG, CET, Stack Cookies & SEHOP)](windows-security-notes.html#p9-exploit-mitigations)
41. [Windows Kernel & Driver Basics (ntoskrnl, IRPs, IOCTLs, Callbacks, DSE & BYOVD)](windows-security-notes.html#p9-kernel-drivers)
<!-- TOC_END -->

---

## License

This project is licensed under the [MIT License](LICENSE).
