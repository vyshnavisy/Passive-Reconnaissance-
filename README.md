# Passive Reconnaissance: Web Scraping & Network Discovery

## Project Overview

This project documents my work in a cybersecurity lab focused on passive reconnaissance, web scraping, and network discovery using Kali Linux.

The objective was to explore how security professionals and penetration testers gather information about systems and networks, analyze web traffic, collect publicly available information, and identify network devices.

This lab was completed as part of CS 5713 – Practical Attack & Defense Techniques at the University of Texas at San Antonio (UTSA).

**Environment:** Kali Linux  
**Category:** Network Security / Reconnaissance  
**Project Type:** Academic Cybersecurity Lab

---

## Objectives

- Understand passive reconnaissance techniques.
- Analyze network traffic to identify a web server.
- Examine HTTP response headers.
- Extract website-related words using web scraping tools.
- Understand password wordlist generation and password auditing.
- Explore SSH authentication and remote access.
- Examine network interfaces and ARP neighbor information.
- Identify network devices through passive network discovery.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Linux environment used for cybersecurity activities |
| TShark | Command-line network protocol analyzer used to inspect network traffic |
| cURL | Retrieved HTTP response headers from a web server |
| CeWL | Extracted words from website content to create a wordlist |
| John the Ripper | Generated word variations using wordlist rules |
| Hydra | Used in the authorized lab environment for password auditing |
| SSH | Established a remote connection to the lab server |
| ip addr | Examined network interface configurations |
| ip neighbor | Examined the local neighbor table and IP-to-MAC mappings |

---

## Part 1: Web Server Identification & Web Scraping

### 1. Network Traffic Analysis

I used TShark to monitor HTTP traffic on the network and identify the IP address of the target web server.

This demonstrated how network traffic analysis can help identify communicating devices without initiating additional active network scans.

### 2. HTTP Header Analysis

I used cURL with the `-I` option to retrieve the HTTP response headers from the target web server.

The server returned an HTTP `200 OK` response, indicating that it was responding successfully to the request.

### 3. Web Scraping with CeWL

I used CeWL to extract words from the target website.

The extracted words were saved into a text file called `raw_wordlist.txt`.

This demonstrated how information available on a website can be collected and organized for security auditing.

### 4. Wordlist Generation with John the Ripper

I used John the Ripper's wordlist rules to generate variations of the extracted words.

The resulting wordlist demonstrated how password variations can include:
- Capitalized letters
- Numbers
- Common suffixes
- Different word combinations

### 5. Password Auditing and SSH Access

Within the authorized academic lab environment, Hydra was used to test the generated wordlist against the designated SSH account.

After successful authentication, I established an SSH connection and used `whoami` and `hostname` to verify the account and remote host.

The recovered password and private lab connection information have intentionally been excluded from this public portfolio.

---

## Part 2: Passive Network Discovery

After obtaining access to the lab server, I examined network configuration information and neighbor discovery data.

### 1. Network Interface Inspection

I used:

`ip addr show`

This command displayed network interface information, including IP addresses and network configurations.

### 2. Neighbor Table Inspection

I used:

`ip neighbor show`

This command displayed entries in the local neighbor table, including IP-to-MAC address mappings and neighbor states.

### 3. Hidden Host Discovery

The lab included a hidden network host that needed to be identified through network discovery.

I examined the available network information and documented the discovered host in my original lab report.

Specific lab network addresses have been excluded from this public portfolio.

---

## Skills Demonstrated

Through this lab, I gained experience with:

- Linux command-line operations
- Network traffic analysis
- HTTP protocol fundamentals
- Web scraping
- Wordlist generation
- Password security auditing
- SSH remote access
- Network interface analysis
- ARP and neighbor discovery
- Cybersecurity reconnaissance techniques

---

## Key Takeaways

This lab helped me understand how reconnaissance contributes to the broader penetration-testing process.

I learned how information can be collected from network traffic and website content, how password auditing works in an authorized environment, and how network configuration information can help identify connected devices.

I also gained practical exposure to several Kali Linux tools and their applications in cybersecurity.

---

## Academic Information

**Course:** CS 5713 – Practical Attack & Defense Techniques  
**University:** University of Texas at San Antonio (UTSA)  
**Lab:** Lab 2 – Passive Reconnaissance (Web Scraping & Network Discovery)

**Note:** This project was completed in an instructor-authorized academic lab environment. All security testing activities were restricted to the assigned lab systems and network.# Passive-Reconnaissance-
Web scraping and network discovery
