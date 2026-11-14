# Cybersecurity Internship -- Week 2

## Overview

This README documents the tasks and practical activities completed
during Week 2 of my Cybersecurity Internship. The primary focus was on
Open Source Intelligence (OSINT), Google Dorking, Maltego configuration,
and DNS Enumeration.

The objective was to understand how publicly available information can
be gathered and analyzed to identify potential security exposures.

## Tasks Completed

### 1. Maltego Graph Setup and Configuration

-   Installed and configured Maltego Graph Desktop (Version 4.14.0).
-   Completed the initial setup and license agreement.
-   Configured Maltego ID activation.
-   Selected and downloaded available data sources.
-   Explored the Maltego Data Hub and investigation environment.

**Objective:** To understand how Maltego can be used for OSINT
investigations and relationship mapping.

### 2. Google Dorking -- Mathematics PDF Search

-   Practiced advanced Google search operators.
-   Identified publicly indexed mathematics PDF resources.
-   Used search operators such as:
    -   `intitle:"index of" "parent directory"`
    -   `filetype:pdf`
    -   `site:openstax.org`
-   Identified publicly accessible mathematics textbooks and PDF
    resources.

**Objective:** To understand how search engines index files and
directories on websites.

### 3. Google Dorking -- Security Camera Exposure Research

-   Studied Google Hacking Database (GHDB) search queries.
-   Explored publicly indexed webcam pages.
-   Reviewed search operators such as `intitle:`, `inurl:`, and
    `intext:`.

**Objective:** To understand the risks associated with exposed
Internet-connected devices and improper access controls.

*Note: Camera links and credentials are intentionally excluded from this
README to protect privacy.*

### 4. Exploit-DB and Google Hacking Database

-   Explored Exploit Database (Exploit-DB).
-   Accessed the Google Hacking Database (GHDB).
-   Reviewed different categories of Google Dorks.
-   Studied search patterns related to login portals, webcams, and
    indexed files.

**Objective:** To understand how Google Dorks can support security
research and reconnaissance.

### 5. DNS Enumeration Using DNSRecon

-   Performed DNS enumeration on the domain `networkwalks.com` using
    Kali Linux.
-   Used the DNSRecon tool.
-   Enumerated different DNS record types.

**Command Used:**

``` bash
dnsrecon -d networkwalks.com
```

**DNS Records Identified:** - A Record - NS Record - MX Record - TXT
Record - SRV Record

The enumeration output reported 8 records found.

**Objective:** To understand DNS infrastructure, domain information
gathering, and reconnaissance techniques.

## Tools Used

  Tool                      Purpose
  ------------------------- ------------------------------------
  Maltego Graph             OSINT and relationship mapping
  Google Search             Advanced search and Google Dorking
  Exploit-DB                Security research
  Google Hacking Database   Google Dork reference
  Kali Linux                Cybersecurity testing environment
  DNSRecon                  DNS Enumeration
  Brave Browser             Research and web exploration

## Key Learnings

-   Understanding the fundamentals of OSINT.
-   Learning advanced Google search operators.
-   Identifying publicly indexed files and resources.
-   Understanding risks related to exposed IP cameras.
-   Exploring Maltego for graphical investigations.
-   Understanding DNS records and domain reconnaissance.
-   Using DNSRecon for practical DNS enumeration.
-   Learning the importance of responsible and ethical cybersecurity
    practices.

## Conclusion

During Week 2 of my Cybersecurity Internship, I gained practical
experience in OSINT, Google Dorking, Maltego configuration, and DNS
Enumeration.

These activities improved my understanding of information gathering and
reconnaissance techniques used in cybersecurity. I also learned the
importance of conducting security research responsibly and only on
authorized targets.

## Disclaimer

All activities documented here are intended for educational and
authorized cybersecurity research purposes only. No unauthorized access,
exploitation, or misuse of sensitive information is intended.
