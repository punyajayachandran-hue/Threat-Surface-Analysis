# Threat Surface Analysis of an Educational Institution Website

## 1. Project Overview
This project focuses on conducting a Threat Surface Analysis of an educational institution's website to identify publicly exposed assets, potential security weaknesses and misconfigurations.

The assessment involved reconnaissance, information gathering, technology identification and security configuration analysis to understand the organisation's external attack surface.

## 2. Project Objectives
- Identify publicly exposed domains and subdomains.
- Gather domain registration and DNS information.
- Discover open ports and running services.
- Identify website technologies and hosting infrastructure.
- Examine SSL/TLS configuration and security headers.
- Analyse email security configurations.
- Identify potential security risks and recommend mitigation measures.

## 3. Project Scope
The assessment covered:
- Domain and DNS reconnaissance.
- Subdomain enumeration.
- Publicly exposed assets.
- Port and service discovery.
- Web technology identification.
- SSL/TLS configuration assessment.
- Email security configuration analysis.
- HTTP security header assessment.
- Identification of potential security misconfigurations.

## 4. Methodology
The project followed a structured security assessment approach:

1. **Information Gathering:** Collected publicly available domain and organisational information.
2. **DNS Reconnaissance:** Examined DNS records and identified associated subdomains.
3. **Asset Discovery:** Identified publicly exposed services and infrastructure.
4. **Port Scanning:** Analysed open ports and running services.
5. **Technology Fingerprinting:** Identified website technologies, CMS and server information.
6. **Security Configuration Assessment:** Reviewed SSL/TLS, email authentication and HTTP security headers.
7. **Risk Analysis:** Evaluated identified weaknesses and prepared recommendations.

## 5. Tools Used
- Nmap
- WHOIS
- DNSDumpster
- Domain Dossier
- Netcraft
- Wappalyzer
- Shodan
- Censys
- DNS Twist
- Have I Been Pwned

## 6. Key Findings
The assessment identified several potential security weaknesses:

- Outdated WordPress and Apache software versions.
- Multiple publicly discoverable subdomains.
- Exposed services, including FTP, SSH, HTTP and HTTPS.
- Missing or insufficient HTTP security headers.
- Email security weaknesses, including missing DKIM and DMARC configurations and a permissive SPF policy.
- Look-alike domains identified through domain reconnaissance.
- Potential risks associated with exposed infrastructure and outdated services.

## 7. Recommendations
- Update outdated software and server components.
- Disable unnecessary services, including FTP where not required.
- Restrict SSH access to authorised users and networks.
- Implement appropriate HTTP security headers.
- Configure SPF, DKIM and DMARC correctly.
- Monitor look-alike domains and suspicious DNS activity.
- Conduct periodic vulnerability assessments.
- Implement centralised logging and continuous security monitoring.

## 8. Skills Gained
- Open Source Intelligence (OSINT)
- External Attack Surface Analysis
- DNS and Domain Reconnaissance
- Subdomain Enumeration
- Network Scanning
- Service and Technology Identification
- Basic Vulnerability Assessment
- Security Misconfiguration Analysis
- Risk Identification and Reporting

## 9. Project Outcome
This project provided practical exposure to external attack surface assessment and helped develop an understanding of how publicly exposed assets and security misconfigurations can increase an organisation's potential attack surface.

## 10. Disclaimer
This project was conducted for educational purposes. Findings represent observations made during the assessment and should be independently validated by authorised security professionals.
