<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Tech Journal — Week 1</title>
</head>
<body>
  <h1>Technical Journal — Week 1</h1>
  <p>Course landing &amp; Week 1 journal: reflections, assignments, and rules for safe testing.</p>

  <hr>

  <h2 id="week1">Week 1 — Reflection</h2>
  <pre>
&lt;reflection&gt;

This week I set up my Technical Journal on GitHub and began documenting my first set of notes.

I completed an assignment on penetration testing methodology and included those takeaways here because they directly relate to the course goals.

Section 1.5.2 emphasizes that penetration tests must be:
- Well planned
- Performed in a controlled environment
- Fully documented
- Conducted with clear communication, a defined scope, and strict rules of engagement

The Pen-Test Plan (Appendix A) aligns with the course by reinforcing:
- Defined scope
- Legal boundaries
- Correct reporting procedures
- Clear communication throughout the test

Like the Attack Methodology, the plan keeps testing structured, ethical, and professional, and helps preserve confidentiality — one of the core values of cybersecurity.

Two operational rules that stood out:
1) NO EXPLOITING VULNERABILITIES WITHOUT SITE APPROVAL
2) NO DENIAL-OF-SERVICE OR DESTRUCTIVE TESTING

These rules limit how deeply testers may probe vulnerabilities, but they are essential to protect mission-critical systems and prevent unintended disruption.

War dialing was also described in the assignment as a legacy technique that scans phone ranges to locate remote-access endpoints. It demonstrates historical approaches to reconnaissance and helps explain why modern rules restrict techniques that may impact non-target systems.

&lt;/reflection&gt;
  </pre>

  <hr>

  <h2 id="passiverecon">Passive Reconnaissance</h2>
  <pre>
&lt;passive-recon&gt;

Passive reconnaissance is the practice of gathering information about a target without interacting directly with the target systems. The goal is to avoid detection and to collect useful OSINT (open-source intelligence).

Common passive techniques and tools:
- &lt;whois&gt; — registrar, ownership, registration dates, contact data
- &lt;nslookup / dig&gt; — DNS records and name server information
- &lt;theHarvester&gt; — harvesting emails, hostnames, and subdomains from public sources
- &lt;Shodan&gt; — searching exposed devices and internet-facing services
- &lt;public-source search&gt; — job postings, code repos, and social media for human/organizational intel

Notes:
- Record each query, source, and timestamp for reproducibility
- Keep passive recon to public sources only
- Summarize findings in a short report and map results back to scope and objectives

&lt;/passive-recon&gt;
  </pre>

  <hr>

  <h2 id="remoteaccess">Google Remote Access</h2>
  <pre>
&lt;remote-access&gt;

Objective:
Connect Proxmox VMs to Google Remote Access so they can be used from outside the Champlain network.

Key steps:
- Ensure VM has network connectivity
- Install Google Remote Access client
- Authenticate with student Google account
- Enable remote access
- Test from an external machine

Security notes:
- Use unique credentials
- Enable 2FA
- Only register approved lab VMs

&lt;/remote-access&gt;
  </pre>

  <hr>

  <h2 id="rules">Cybersecurity Rules (CIA)</h2>
  <pre>
&lt;rules-of-conduct&gt;

Rules created to ensure cybersecurity professionals preserve Confidentiality, Integrity, and Availability:

1. Always follow local and client jurisdiction laws
2. Hack only with explicit permission or on equipment you own
3. Only test systems you are authorized for
4. Never attack personal devices or unauthorized websites
5. Only perform testing on approved lab systems
6. Maintain written permission before testing
7. Stop immediately if you affect systems outside of scope
8. Build your own safe lab environment for practice
9. Protect intellectual property — use your own work
10. Know your target and objectives before starting
11. Never use illegally obtained software or hardware
12. Verify legal status of tools before use

&lt;/rules-of-conduct&gt;
  </pre>

  <hr>
  <footer>
    <p><small>Last updated: Week 1 — Technical Journal</small></p>
  </footer>
</body>
</html>
