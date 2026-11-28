```
███████╗██╗  ██╗ ██████╗ ██████╗  █████╗ ███╗   ██╗       ██████╗ ███████╗██╗███╗   ██╗████████╗
██╔════╝██║  ██║██╔═══██╗██╔══██╗██╔══██╗████╗  ██║      ██╔═══██╗██╔════╝██║████╗  ██║╚══██╔══╝
███████╗███████║██║   ██║██║  ██║███████║██╔██╗ ██║█████╗██║   ██║███████╗██║██╔██╗ ██║   ██║   
╚════██║██╔══██║██║   ██║██║  ██║██╔══██║██║╚██╗██║╚════╝██║   ██║╚════██║██║██║╚██╗██║   ██║   
███████║██║  ██║╚██████╔╝██████╔╝██║  ██║██║ ╚████║      ╚██████╔╝███████║██║██║ ╚████║   ██║   
╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═══╝       ╚═════╝ ╚══════╝╚═╝╚═╝  ╚═══╝   ╚═╝   
```

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Shodan](https://img.shields.io/badge/Shodan-InternetDB-C9252A?logo=shodan&logoColor=white)



# Shodan Threat Intelligence & Vulnerability Analysis

## 🚀 Overview

The purpose of this project was to understand how much information can be collected about publicly accessible systems using open-source intelligence (OSINT).

Throughout this project, I leveraged Shodan InternetDB to identify publicly exposed ports, hostnames, software, and potential vulnerabilities associated with IP addresses. I also utilized the National Vulnerability Database (NVD) to gain a better understanding of the vulnerabilities that Shodan returned.

Towards the end of the project, I developed a Python script that automated the process of collecting this information instead of having to manually search for each IP address and vulnerability.

## 💻 Technologies Used

- Kali Linux
- Python 3
- Shodan InternetDB
- NIST National Vulnerability Database (NVD)
- CIRCL Vulnerability Lookup
- DIG
- cURL
- JSON
- Nano

## 🧠 Skills Demonstrated

- Open-Source Intelligence (OSINT)
- Threat Intelligence Collection
- Network Reconnaissance
- Vulnerability Analysis
- Python Automation
- API Integration
- JSON Data Parsing
- CVE Research
- CVSS Score Interpretation

## 🚀 Objective

The main objective of this project was to understand how a cybersecurity analyst can identify potential security risks using information that is already publicly available.

I wanted to understand the process of going from a domain name to an IP address, identifying what services are exposed, and determining what potential vulnerabilities may be associated with those services.

Another objective was to automate this process using Python to make vulnerability research more efficient.

## Project Setup

I initially began the project by verifying that the necessary tools were available within my Kali Linux environment.

```bash
curl --version && dig -v && whois --version
```

<img width="1435" height="895" alt="pic1" src="https://github.com/user-attachments/assets/86802e6d-8536-4b99-ab86-d737d402890c" />


The purpose of each tool was:

- DIG: Used to identify IP addresses associated with domain names.
- cURL: Used to send requests to external APIs and retrieve information.
- WHOIS: Verified as an available tool for researching domain registration information.

## DNS Reconnaissance

The first step of my investigation was to understand how domain names are associated with IP addresses.

I leveraged the DIG command to perform DNS lookups on several publicly accessible websites.

<img width="1435" height="895" alt="pic2" src="https://github.com/user-attachments/assets/d7ca3702-9922-4849-8531-cce5d83e00fe" />


One of the things I noticed was that some websites returned a single IP address while others returned multiple IP addresses and additional domain names.

This helped me understand that the IP address returned from a DNS lookup may not necessarily belong to the actual web server. Organizations can leverage services such as content delivery networks (CDNs) and reverse proxies to sit between users and their infrastructure.

## Shodan InternetDB Investigation

After identifying the IP addresses, I wanted to understand what additional information could be collected about them.

I leveraged Shodan InternetDB, which provides publicly indexed information about internet-facing systems.

<img width="1435" height="895" alt="pic3" src="https://github.com/user-attachments/assets/a87e4d54-2598-4ff9-9f73-41c7d87db253" />

The information returned included:

- Open ports
- Associated hostnames
- Software identifiers
- Potential vulnerabilities
- Additional information about the IP address

One thing I noticed throughout this process was that not every IP address returned vulnerabilities.

However, this does not necessarily mean that the system is secure. It simply means that Shodan did not return any associated vulnerabilities within the information it had available.

This helped me understand some of the limitations of relying on a single threat intelligence source.

## Identifying Potential Vulnerabilities

To further understand how Shodan identifies vulnerabilities, I used scanme.nmap.org as a public test host.

I initially identified its IP address using DIG.

```bash
dig +short scanme.nmap.org
```

I then used cURL to retrieve information from Shodan InternetDB and Python to format the JSON response.

```bash
curl -s https://internetdb.shodan.io/45.33.32.156 | python3 -m json.tool
```

<img width="1435" height="895" alt="pic4" src="https://github.com/user-attachments/assets/63e91b75-30e2-46c0-8fdc-4a9f6ab892ff" />

From the information returned, I was able to identify four reported open ports and software identifiers associated with Apache HTTP Server, NTP, and Ubuntu Linux.

| Port | Commonly Associated Service |
|------|-----------------------------|
| 22 | SSH |
| 80 | HTTP |
| 123 | NTP |
| 31337 | Unknown / Requires further investigation |

Shodan also returned 138 potential CVEs associated with the IP address.

At this point, I wanted to understand what these vulnerabilities actually meant rather than just collecting a list of CVE identifiers.

## Vulnerability Analysis Using NIST

I leveraged the National Vulnerability Database to further investigate three of the vulnerabilities returned by Shodan.

The purpose of this was to understand what caused each vulnerability, what software was affected, and what impact it could have on a system.

### CVE-2014-0231 — Denial of Service Vulnerability

<img width="1824" height="1038" alt="pic5" src="https://github.com/user-attachments/assets/2e4f27e7-a0d8-486a-91f5-83440116cfe4" />

The first vulnerability I investigated was associated with the mod_cgid module within Apache HTTP Server.

The vulnerability was caused by the lack of a timeout mechanism in affected versions of Apache.

From my understanding, this could cause a process to hang and potentially affect the availability of the web server.

In regards to the CIA Triad, this vulnerability primarily affects availability because it could prevent legitimate users from accessing a service.

- CVSS Version: 2.0
- Base Score: 5.0
- Severity: Medium
- Vulnerability Type: Denial of Service

### CVE-2015-3183 — HTTP Request Smuggling

<img width="1824" height="1038" alt="pic6" src="https://github.com/user-attachments/assets/fa4c5c7d-3659-4fa1-9cef-2b5fb7d095cc" />

The second vulnerability I investigated was associated with how Apache HTTP Server processes HTTP requests.

The vulnerability was caused by improper parsing of chunked HTTP requests.

HTTP request smuggling can occur when different components responsible for processing HTTP traffic interpret a request differently.

This helped me understand the importance of properly validating and processing incoming requests, especially when multiple components such as web servers and reverse proxies are involved.

- CVSS Version: 2.0
- Base Score: 5.0
- Severity: Medium
- Vulnerability Type: HTTP Request Smuggling

### CVE-2009-2299 — Denial of Service

<img width="1824" height="1038" alt="pic7" src="https://github.com/user-attachments/assets/ab78bd5d-f212-4ff2-970f-a1fd29a63c08" />

The third vulnerability I investigated was associated with the Hyperguard Web Application Firewall module for Apache HTTP Server.

The vulnerability could result in excessive memory consumption within the affected system, potentially causing a denial of service.

This helped me understand that even software designed to protect a system, such as a web application firewall, can contain vulnerabilities of its own.

However, just because Shodan returned this vulnerability does not necessarily mean that the affected module was installed on the system.

Additional investigation would be needed to determine whether the vulnerability actually applies.

- CVSS Version: 2.0
- Base Score: 5.0
- Severity: Medium
- Vulnerability Type: Denial of Service

## Automating Threat Intelligence Using Python

After manually collecting IP address information and researching CVEs, I wanted to find a way to make this process more efficient.

Instead of having to repeatedly use cURL and manually search for vulnerabilities, I developed a Python script called threat_analysis.py.

The purpose of the script was to automate two processes:

- Collecting information about an IP address using Shodan InternetDB.
- Retrieving vulnerability descriptions using CIRCL.

### Python Script Setup

I initially created my Python script using the Nano text editor within Kali Linux.

```bash
nano threat_analysis.py
```

I then verified that the file was successfully created.

```bash
ls -l threat_analysis.py
```

<img width="1432" height="900" alt="pic8" src="https://github.com/user-attachments/assets/b54a6161-247c-4ce7-a72d-c2f09bbfa8f3" />

### Automated IP Address Investigation

Once the script was created, I tested its functionality using the same public test host that I had previously investigated manually.

```bash
python3 threat_analysis.py 45.33.32.156
```

<img width="1432" height="900" alt="pic9" src="https://github.com/user-attachments/assets/e10bf672-1995-48b2-8633-694505e3c66f" />

The Python script successfully returned the IP address information, four reported open ports, associated software identifiers, hostnames, and 138 potential vulnerabilities.

The benefit of this was that instead of manually formatting the JSON response, I was able to retrieve the information in a more organized format directly from the terminal.

This demonstrated how Python can be leveraged to automate repetitive tasks that a cybersecurity analyst may perform throughout an investigation.

### Automated CVE Research Using CIRCL

The next part of the script was to automate the process of researching individual vulnerabilities.

I utilized CIRCL to retrieve vulnerability information based on a CVE identifier.

```bash
python3 threat_analysis.py --cve CVE-2015-3183
```

<img width="1432" height="900" alt="pic10" src="https://github.com/user-attachments/assets/265687ce-de45-465e-9ab4-cb23f3d482e5" />

The script successfully returned the description of the Apache HTTP request smuggling vulnerability directly within the terminal.

The benefit of this functionality is that an analyst can retrieve a vulnerability description without having to manually navigate to a vulnerability database for every individual CVE.

## 📊 Project Results

| Category | Results |
|----------|---------|
| Potential CVEs Identified | 138 |
| Reported Open Ports | 4 |
| CVEs Manually Investigated | 3 |
| Threat Intelligence APIs Used | 2 |
| Python Lookup Functions | 2 |

## 🔍 Analysis and Findings

One of the biggest takeaways from this project was understanding the difference between identifying a potential vulnerability and confirming that a system is actually vulnerable.

Although Shodan returned 138 potential vulnerabilities, that does not necessarily mean that all 138 vulnerabilities exist on the system.

Some vulnerabilities may only affect specific software versions, configurations, or modules that may not be installed.

I also learned that identifying an open port does not necessarily mean that the port itself is a vulnerability. The security risk depends on the service running on that port, how it is configured, and whether the software contains any applicable vulnerabilities.

Another takeaway was understanding how different threat intelligence sources can complement one another.

Shodan was used to identify potential vulnerabilities associated with an IP address, while NIST and CIRCL were used to gain a better understanding of those vulnerabilities.

Python was then leveraged to automate parts of this process.

## 🔐 Ethical Considerations

Throughout this project, the investigation was focused on publicly available information.

No vulnerabilities were exploited, and no unauthorized access was attempted.

The vulnerabilities returned by Shodan were treated as potential findings rather than confirmed vulnerabilities.

Any further vulnerability testing would require proper authorization.

## Future Improvements

Some improvements I would like to implement in the future include:

- Automatically retrieving CVSS scores for each CVE.
- Categorizing vulnerabilities based on severity.
- Identifying vulnerabilities that are known to be actively exploited using the CISA KEV catalog.
- Exporting investigation results into CSV or JSON files.
- Developing a dashboard to visualize potential vulnerabilities.
- Automating vulnerability reports for authorized systems.

## Conclusion

Throughout this project, I gained a better understanding of how publicly available information can be leveraged to identify potential security risks associated with internet-facing systems.

I was able to perform DNS reconnaissance, collect threat intelligence using Shodan, investigate vulnerabilities using NIST, and automate parts of the investigation using Python and CIRCL.

This project helped me understand that vulnerability analysis is not just about identifying vulnerabilities but also understanding how they affect a system, determining whether they are applicable, and communicating the potential security risks associated with them.

## References

- [Shodan InternetDB](https://internetdb.shodan.io/)
- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [CIRCL Vulnerability Lookup](https://vulnerability.circl.lu/)
- [CVE-2014-0231](https://nvd.nist.gov/vuln/detail/CVE-2014-0231)
- [CVE-2015-3183](https://nvd.nist.gov/vuln/detail/CVE-2015-3183)
- [CVE-2009-2299](https://nvd.nist.gov/vuln/detail/CVE-2009-2299)
