## Reflection

This week I set up my Technical Journal on GitHub and began documenting my first set of notes.

I completed an assignment on penetration testing methodology and included those takeaways here because they directly relate to the course goals. I learned one important lesson that I never knew before, which was when you download an application or a package, and you accidentally cancel said installation; then you **MAY** or may not have to restart all the way from the beginning, and you may have to find and remove the broken download. 

---

## Penetration Testing Methodology

Section 1.5.2 emphasizes that penetration tests must be:

* **Well planned**
* **Performed in a controlled environment**
* **Fully documented**
* **Conducted with clear communication, a defined scope, and strict rules of engagement**

These measures minimize risk during testing and protect the confidentiality of findings, aligning with security standards and business requirements.

### Pen-Test Plan (Appendix A)

The plan reinforces:

* Defined scope
* Legal boundaries
* Correct reporting procedures
* Clear communication throughout the test

Like the Attack Methodology, the plan keeps testing structured, ethical, and professional, and helps preserve confidentiality — one of the core values of cybersecurity.

### Critical Operational Rules

Two operational rules that stood out:

1. **NO EXPLOITING VULNERABILITIES WITHOUT SITE APPROVAL**
2. **NO DENIAL-OF-SERVICE OR DESTRUCTIVE TESTING**

These rules limit how deeply testers may probe vulnerabilities, but they are essential for protecting mission-critical systems and preventing unintended disruption.

### War Dialing

War dialing was discussed as a legacy technique that scans phone ranges to locate remote-access endpoints. It demonstrates historical reconnaissance approaches and explains why strict modern rules exist to avoid impacting non-target systems.

---

## Passive Reconnaissance

Passive reconnaissance is the practice of gathering information about a target without interacting directly with target systems. The goal is to avoid detection and collect useful open-source intelligence (OSINT).

### Common Passive Techniques and Tools

* **whois** — registrar, ownership, registration dates, contact data
* **nslookup / dig** — DNS records and name server information
* **theHarvester** — harvesting emails, hostnames, and subdomains from public sources
* **Shodan** — searching exposed devices and internet-facing services
* **Public-source search** — job postings, code repositories, social media, and other public data for human/organizational intel

### Usage Notes

* Record each query, source, and timestamp for reproducibility
* Keep passive recon to public sources only; do not perform direct probing or scanning without explicit permission
* Summarize findings in a short report and map results back to scope and objectives

---

## Google Remote Access Lab

### Objective

Connect Proxmox VMs to Google Remote Access (Chrome Remote Desktop / Google Remote Desktop) so VMs can be accessed from outside the Champlain network.

### Key Steps

1. Ensure the VM has working network connectivity and DNS resolution
2. Install the supported Google Remote Access client on the VM (follow official install instructions for the VM OS)
3. Authenticate with the student Google account and enable remote access for that machine
4. If the VM is behind a university firewall, confirm outbound connections to Google's remote services are allowed, or use an approved VPN/relay
5. Test access from an external machine (not on Champlain's internal network) to confirm the session works

### Security Notes

* Use unique credentials for remote access accounts
* Enable two-factor authentication on accounts used to register remote hosts
* Only register lab VMs that are approved for external access; do not expose production or sensitive systems

---

## Cybersecurity Rules (Confidentiality, Integrity, Availability)

Rules created to ensure cybersecurity professionals preserve confidentiality, integrity, and availability:

1. Always follow the local laws of your jurisdiction and the jurisdiction of the client
2. Hack only if you have explicit permission or you own all of the equipment
3. Only test systems for which you have express permission. Unauthorized hacking should have legal consequences
4. Never attack personal devices, unauthorized websites, or other networks
5. Only perform testing on lab systems that are explicitly authorized for that purpose
6. Keep a clear, written document of permission to test the system in question
7. Stop testing immediately if you discover you have affected something outside the lab scope, and report the incident to the instructor or responsible party
8. Build and use your own lab systems for testing when possible, so you can safely experiment within your own environment
9. Protect intellectual property: perform operations only on work you created or systems you are permitted to manipulate
10. Know your target and what you're trying to accomplish before testing
11. Never use software or hardware obtained in violation of the law
12. Carefully vet the legal status of any tool before using it; verify relevant laws in the country you are operating from

### Core Values Protected

These rules are designed to preserve:

* **Confidentiality** (protect sensitive information)
* **Integrity** (avoid tampering and ensure accuracy)
* **Availability** (prevent outages and service disruption)

---

*Last updated: Week 1 — Technical Journal*