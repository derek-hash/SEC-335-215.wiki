Week 1 — Reflection

This week I set up my Technical Journal on GitHub and began documenting my first set of notes.

I completed an assignment on penetration testing methodology and included those takeaways here because they directly relate to the course goals.

Section 1.5.2 emphasizes that penetration tests must be:

well planned

performed in a controlled environment

fully documented

conducted with clear communication, a defined scope, and strict rules of engagement

These measures minimize risk during testing and protect the confidentiality of findings, aligning with security standards and business requirements.

The Pen-Test Plan (Appendix A) reinforces:

defined scope

legal boundaries

correct reporting procedures

clear communication throughout the test

Like the Attack Methodology, the plan keeps testing structured, ethical, and professional, and helps preserve confidentiality — one of the core values of cybersecurity.

Two operational rules that stood out:

NO EXPLOITING VULNERABILITIES WITHOUT SITE APPROVAL

NO DENIAL-OF-SERVICE OR DESTRUCTIVE TESTING

These rules limit how deeply testers may probe vulnerabilities, but they are essential for protecting mission-critical systems and preventing unintended disruption.

War dialing was discussed as a legacy technique that scans phone ranges to locate remote-access endpoints. It demonstrates historical reconnaissance approaches and explains why strict modern rules exist to avoid impacting non-target systems.

Passive Reconnaissance — notes

Passive reconnaissance is the practice of gathering information about a target without interacting directly with target systems. The goal is to avoid detection and collect useful open-source intelligence (OSINT).

Common passive techniques and tools:

whois — registrar, ownership, registration dates, contact data

nslookup / dig — DNS records and name server information

theHarvester — harvesting emails, hostnames, and subdomains from public sources

Shodan — searching exposed devices and internet-facing services

public-source search — job postings, code repositories, social media, and other public data for human/organizational intel

Notes on usage:

record each query, source, and timestamp for reproducibility

keep passive recon to public sources only; do not perform direct probing or scanning without explicit permission

summarize findings in a short report and map results back to scope and objectives

Google Remote Access — lab notes

Objective:
Connect Proxmox VMs to Google Remote Access (Chrome Remote Desktop / Google Remote Desktop) so VMs can be accessed from outside the Champlain network.

Key steps:

ensure the VM has working network connectivity and DNS resolution

install the supported Google Remote Access client on the VM (follow official install instructions for the VM OS)

authenticate with the student Google account and enable remote access for that machine

if the VM is behind a university firewall, confirm outbound connections to Google’s remote services are allowed, or use an approved VPN/relay

test access from an external machine (not on Champlain’s internal network) to confirm the session works

Security notes:

use unique credentials for remote access accounts

enable two-factor authentication on accounts used to register remote hosts

only register lab VMs that are approved for external access; do not expose production or sensitive systems

Cybersecurity Rules (Confidentiality, Integrity, Availability)

Rules created to ensure cybersecurity professionals preserve confidentiality, integrity, and availability:

Always follow the local laws of your jurisdiction and the jurisdiction of the client.

Hack only if you have explicit permission or you own all of the equipment.

Only test systems for which you have express permission. Unauthorized hacking should have legal consequences.

Never attack personal devices, unauthorized websites, or other networks.

Only perform testing on lab systems that are explicitly authorized for that purpose.

Keep a clear, written document of permission to test the system in question.

Stop testing immediately if you discover you have affected something outside the lab scope, and report the incident to the instructor or responsible party.

Build and use your own lab systems for testing when possible, so you can safely experiment within your own environment.

Protect intellectual property: perform operations only on work you created or systems you are permitted to manipulate.

Know your target and what you're trying to accomplish before testing.

Never use software or hardware obtained in violation of the law.

Carefully vet the legal status of any tool before using it; verify relevant laws in the country you are operating from.

These rules are designed to preserve:

Confidentiality (protect sensitive information)

Integrity (avoid tampering and ensure accuracy)

Availability (prevent outages and service disruption)

Last updated: Week 1 — Technical Journal