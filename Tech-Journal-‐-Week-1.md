<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Tech Journal — Week 1</title>
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#94a3b8;
      --accent:#22c55e;
      --text:#e6eef6;
      --tag:#334155;
      --border: rgba(255,255,255,0.06);
      font-family: "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }

    html,body{
      height:100%;
      margin:0;
      background: linear-gradient(180deg, #061226 0%, #071024 100%);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }

    .container{
      max-width:980px;
      margin:48px auto;
      padding:28px;
    }

    header{
      display:flex;
      align-items:center;
      gap:18px;
      margin-bottom:22px;
    }

    .logo{
      width:68px;
      height:68px;
      background: linear-gradient(135deg, rgba(34,197,94,0.12), rgba(14,165,233,0.06));
      border-radius:10px;
      display:flex;
      align-items:center;
      justify-content:center;
      border:1px solid var(--border);
      font-weight:700;
      color:var(--accent);
      font-size:20px;
    }

    h1{ margin:0; font-size:22px; letter-spacing: -0.2px; }
    p.lead{ color:var(--muted); margin-top:6px; margin-bottom:0; }

    nav {
      margin-top:18px;
      display:flex;
      gap:12px;
      flex-wrap:wrap;
    }

    a.navlink {
      display:inline-block;
      padding:8px 12px;
      border-radius:8px;
      background: rgba(255,255,255,0.02);
      color:var(--muted);
      text-decoration:none;
      font-size:13px;
      border:1px solid transparent;
    }

    a.navlink:hover{ color:var(--text); border-color:var(--border); }

    main{
      margin-top:28px;
      display:grid;
      gap:18px;
    }

    .card{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border:1px solid var(--border);
      padding:20px;
      border-radius:12px;
    }

    .tagline{
      color:var(--muted);
      font-size:13px;
      margin-bottom:12px;
    }

    /* Visual literal tags like <reflection> */
    .tagline .tag{
      background:var(--tag);
      color:var(--text);
      padding:2px 8px;
      border-radius:6px;
      font-family:monospace;
      font-size:12px;
      margin-right:8px;
      border:1px solid rgba(255,255,255,0.03);
    }

    h2 { margin:0 0 12px 0; font-size:18px; }
    h3 { margin:0 0 10px 0; font-size:15px; color:var(--text); }

    .muted { color:var(--muted); font-size:14px; }

    .section {
      white-space:pre-wrap;
      font-family: "Source Code Pro", ui-monospace, SFMono-Regular, Menlo, Monaco, "Roboto Mono", monospace;
      background: rgba(255,255,255,0.01);
      padding:14px;
      border-radius:8px;
      border:1px dashed rgba(255,255,255,0.02);
      color:var(--text);
    }

    .section p { margin:0 0 12px 0; color:var(--text); }

    .list {
      margin:12px 0 0 0;
      padding-left:20px;
      color:var(--text);
    }

    .rule {
      display:block;
      padding:10px 12px;
      border-radius:8px;
      margin-bottom:8px;
      background: rgba(255,255,255,0.01);
      border:1px solid rgba(255,255,255,0.02);
      color:var(--text);
      font-family:inherit;
    }

    footer{
      margin-top:18px;
      color:var(--muted);
      font-size:13px;
    }

    /* small responsive */
    @media (max-width:640px){
      .container{ padding:18px; margin:18px; }
      header{ gap:12px; }
      .logo{ width:56px; height:56px; font-size:18px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">TJ</div>
      <div>
        <h1>Technical Journal — Week 1</h1>
        <p class="lead">Course landing &amp; Week 1 journal: reflections, assignments, and rules for safe testing.</p>
        <nav>
          <a class="navlink" href="#week1">Week 1 — Reflection</a>
          <a class="navlink" href="#passiverecon">Passive Recon</a>
          <a class="navlink" href="#rules">Ethics &amp; Rules</a>
          <a class="navlink" href="#remoteaccess">Google Remote Access</a>
        </nav>
      </div>
    </header>

    <main>
      <!-- Week 1 Reflection card -->
      <section id="week1" class="card" aria-labelledby="week1-heading">
        <div class="tagline">
          <span class="tag">&lt;reflection&gt;</span>
          Week 1 journal entry (assignment-derived insights)
        </div>

        <h2 id="week1-heading">Week 1 — Reflection (assignment)</h2>

        <div class="section">
&lt;reflection&gt;

This week I set up my Technical Journal on GitHub and began documenting my first set of notes.

I completed an assignment on penetration testing methodology and included those takeaways here because they directly relate to the course goals.

Section 1.5.2 emphasizes that penetration tests must be:
- Well planned,
- Performed in a controlled environment,
- Fully documented,
- Conducted with clear communication, a defined scope, and strict rules of engagement.

These measures minimize risk during testing and protect the confidentiality of findings, aligning with security standards and business requirements.

The Pen-Test Plan (Appendix A) aligns with the course by reinforcing:
- Defined scope,
- Legal boundaries,
- Correct reporting procedures,
- Clear communication throughout the test.

Like the Attack Methodology, the plan keeps testing structured, ethical, and professional, and helps preserve confidentiality — one of the core values of cybersecurity.

Two operational rules that stood out:
1) NO EXPLOITING VULNERABILITIES WITHOUT SITE APPROVAL.
2) NO DENIAL-OF-SERVICE OR DESTRUCTIVE TESTING.

These rules limit how deeply testers may probe vulnerabilities, but they are essential to protect mission-critical systems and prevent unintended disruption.

War dialing was also described in the assignment as a legacy technique that scans phone ranges to locate remote-access endpoints. It demonstrates historical approaches to reconnaissance and helps explain why modern rules restrict techniques that may impact non-target systems.

&lt;/reflection&gt;
        </div>
      </section>

      <!-- Passive Recon card -->
      <section id="passiverecon" class="card" aria-labelledby="passiverecon-heading">
        <div class="tagline">
          <span class="tag">&lt;passive-recon&gt;</span>
          Short passive reconnaissance notes and tool usage
        </div>

        <h2 id="passiverecon-heading">Passive Reconnaissance — notes</h2>

        <div class="section">
&lt;passive-recon&gt;

Passive reconnaissance is the practice of gathering information about a target without interacting directly with the target systems. The goal is to avoid detection and to collect useful OSINT (open-source intelligence).

Common passive techniques and tools:
- &lt;whois&gt; — registrar, ownership, registration dates, contact data.
- &lt;nslookup / dig&gt; — DNS records (A, MX, TXT, CNAME) and name server information.
- &lt;theHarvester&gt; — harvesting emails, hostnames, and subdomains from public sources.
- &lt;Shodan&gt; — searching exposed devices and internet-facing services.
- &lt;public-source search&gt; — job postings, code repos, and social media for human/organizational intel.

Notes on usage:
- Record each query, source, and timestamp for reproducibility.
- Keep passive recon to public sources only; do not attempt direct probes or scanning unless you have explicit permission.
- Summarize findings in a short report and map results back to scope and objectives.

&lt;/passive-recon&gt;
        </div>
      </section>

      <!-- Google Remote Access -->
      <section id="remoteaccess" class="card" aria-labelledby="remoteaccess-heading">
        <div class="tagline">
          <span class="tag">&lt;remote-access&gt;</span>
          Assignment: Google Remote Access for Proxmox VMs
        </div>

        <h2 id="remoteaccess-heading">Google Remote Access — lab notes</h2>

        <div class="section">
&lt;remote-access&gt;

Objective:
Connect Proxmox VMs to Google Remote Access (Chrome Remote Desktop / Google Remote Desktop) so VMs can be accessed from outside the Champlain network.

Key steps &amp; reminders:
- Confirm the VM has a working network route and DNS resolution (NAT/port forwarding may be required).
- Install the supported Google remote access client on the VM (follow the official install instructions for the VM OS).
- Authenticate with the student Google account, and enable remote access for that machine.
- If the VM is behind a university firewall, ensure outbound connections to Google's remote services are allowed, or use an approved VPN/relay.
- Test access from an external machine (not on Champlain's internal network) to confirm the session works.

Security notes:
- Use unique credentials for remote access accounts.
- Enable two-factor authentication on accounts used to register remote hosts.
- Only register lab VMs that are approved for external access; do not expose production or sensitive systems.

&lt;/remote-access&gt;
        </div>
      </section>

      <!-- Rules card -->
      <section id="rules" class="card" aria-labelledby="rules-heading">
        <div class="tagline">
          <span class="tag">&lt;rules-of-conduct&gt;</span>
          Cybersecurity rules to preserve Confidentiality, Integrity, Availability (CIA)
        </div>

        <h2 id="rules-heading">Rules for cybersecurity professionals (CIA-focused)</h2>

        <div class="section">
&lt;rules-of-conduct&gt;

These rules were created as part of an assignment to ensure cybersecurity operations remain aligned with confidentiality, integrity, and availability.

1. Always follow the local laws of your jurisdiction and the jurisdiction of the client.
2. Hack only if you have explicit permission or you own all of the equipment.
3. Only test systems for which you have express permission. Unauthorized hacking should have legal consequences.
4. Never attack personal devices, unauthorized websites, or third-party networks.
5. Only perform testing on lab systems that are explicitly authorized for that purpose.
6. Keep a clear, written document of permission to test the system in question.
7. Stop testing immediately if you discover you have affected systems outside the lab scope, and report the incident to the instructor or responsible party.
8. Build and use your own lab systems for testing when possible, so you can safely experiment within your own environment.
9. Protect intellectual property: perform operations only on work you created or systems you are permitted to manipulate.
10. Know your target and your objective before you begin testing.
11. Never use software or hardware obtained in violation of the law.
12. Vet the legality of any tool you are unsure about before using it; verify relevant laws in the country you are operating from.

These rules are designed to preserve:
- Confidentiality (protect sensitive information),
- Integrity (avoid tampering and ensure accuracy),
- Availability (prevent outages and service disruption).

&lt;/rules-of-conduct&gt;
        </div>

        <div style="margin-top:12px">
          <strong class="muted">Tip:</strong>
          Paste this file into your GitHub Pages root or into a wiki page. Make the repository wiki public or add the instructor as a collaborator and provide one link to the landing page.
        </div>
      </section>

    </main>

    <footer>
      Last updated: Week 1 — Technical Journal
    </footer>
  </div>
</body>
</html>
