# Nmap Scanning Lab

**Goal:** Use Nmap to find open ports, identify services and save scan results.

**Tools:** Nmap, Kali Linux (VMware)

**Target:** scanme.nmap.org, a host Nmap provides for practice scanning

## Nmap Basics


<img width="639" height="406" alt="Screenshot 2026-12-24 at 5 38 41 PM" src="https://github.com/user-attachments/assets/a8118e99-02e7-4ae1-9c93-ebf3daddb265" />

*The Nmap help menu, showing command syntax and scan options.*

## Aggressive Scan
Ran `nmap -v -A scanme.nmap.org` to detect services, versions and the operating system.


<img width="640" height="404" alt="Screenshot 2026-12-24 at 5 39 32 PM" src="https://github.com/user-attachments/assets/46080c5d-0daa-4d56-97bc-4ca56b2b3793" />



*Open ports discovered: 22, 80, 9929 and 31337.*


<img width="638" height="403" alt="Screenshot 2026-12-24 at 5 40 06 PM" src="https://github.com/user-attachments/assets/b477f526-78bb-4460-8a21-7c9f5cee3aaf" />

*Service details, including OpenSSH on port 22 and Apache on port 80.*

## Saving Results
Saved scans as normal text (`-oN`) and XML (`-oX`). Text is easier to read, while XML works better with other tools.

<img width="638" height="405" alt="Screenshot 2026-12-24 at 5 45 21 PM" src="https://github.com/user-attachments/assets/10b17c63-850b-41b5-b5c1-b2249de163ec" />


<img width="631" height="405" alt="Screenshot 2026-12-24 at 5 45 40 PM" src="https://github.com/user-attachments/assets/df4b16f0-014f-4cce-bb82-4e82c8749187" />

*Running a scan and saving the output to a text file.*

## What I Learned
Nmap helps defenders find exposed ports and outdated services. Attackers can use the same information, so it's important to close what isn't needed and only scan systems you have permission to test.
