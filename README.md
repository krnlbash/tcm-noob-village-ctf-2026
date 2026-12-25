# TCM Security CTF @ DEF CON 2026: Writeups

My writeups for the Noob Village track of TCM Security's CTF at DEF CON 2026. I played as **krnlbash** and solved 18 challenges.

It's a beginner track, so these are beginner challenges. Each writeup covers the challenge, the steps, the tools and what I took away from it. Flags are included.

## Writeups

### Log Analysis
- [Anomalous Login Detection](./Log-Analysis/anomalous-login-detection/writeup.md)

### Network Analysis
- [Cleartext Credentials in a PCAP](./Network-Analysis/cleartext-credentials-pcap/writeup.md)
- [Exfiltrated File Recovery](./Network-Analysis/exfiltrated-file-recovery/writeup.md)
- [DNS Exfiltration: Beacon in the Noise](./Network-Analysis/dns-exfiltration-chunks/writeup.md)

### Cryptography
- [ROT13 Decoding](./Cryptography/rot13-decode/writeup.md)
- [Vigenère Cipher with Contextual Key](./Cryptography/vigenere-cipher/writeup.md)

### Reverse Engineering
- [Binary String Extraction](./Reverse-Engineering/binary-string-extraction/writeup.md)

### OSINT / DNS
- [Flag Hidden in a DNS TXT Record](./OSINT-DNS/dns-txt-record-flag/writeup.md)

### OSINT / Web Reconnaissance
- [robots.txt Leaking a Staging Environment](./OSINT-Web/robots-txt-staging-exposure/writeup.md)
- [Recovering a Beta Code via the Wayback Machine](./OSINT-Web/wayback-machine-beta-code/writeup.md)

### Digital Forensics
- [Disk Image File Carving](./Forensics/disk-image-file-carving/writeup.md)
- [PDF Hidden Metadata](./Forensics/pdf-hidden-metadata/writeup.md)

### Web Exploitation
- [Cookie-Based Access Control Bypass](./Web-Exploitation/cookie-based-access-control/writeup.md)
- [JWT Forgery via Leaked Signing Secret](./Web-Exploitation/jwt-secret-disclosure/writeup.md)

### Git Forensics
- [Recovering a Deleted Secret from Git History](./Git-Forensics/deleted-secrets-in-history/writeup.md)

### Malware Analysis
- [Macro Aggression: Deobfuscating a Hidden VBA Payload](./Malware-Analysis/macro-aggression-docx-deobfuscation/writeup.md)

### Password Cracking
- [Cracking a Weak Password from an NTLM Hash Dump](./Password-Cracking/ntlm-hash-dump/writeup.md)

### Memory Forensics
- [Ghost Process Beacon: Identifying a Masquerading Process](./Memory-Forensics/ghost-process-beacon/writeup.md)

## Tools used

`dig` · `curl` · `git` · Python 3 (`scapy`, `pyjwt`, `pikepdf`, `pycryptodome`) · `strings` · `od` · `base64` · `oletools` (`olevba`) · Wayback Machine CDX/Availability APIs

## About me

I'm Muhammad Abdullah Maaz (krnlbash), a cybersecurity student at Air University's NCSA, still finding my footing in the field. I'm comfortable with C++ and Linux, and picking up Python and Bash along the way. Most of my time goes into hands-on stuff: practice platforms, CTFs and small projects.

I've been interested in the cyber side of air warfare since school: radar systems, air defence networks, avionics, and how someone would actually go about breaking them.

## Note

This repo is for learning. Every target in it was a training environment set up by TCM Security for this CTF, not a live system.

## License

This work © 2026 Muhammad Abdullah Maaz is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
