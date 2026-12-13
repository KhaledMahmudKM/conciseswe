# NetWarden Reference

This appendix gathers, in one place, every artifact of **NetWarden**, the running example used throughout the book: its actors, user stories, use cases, system requirements and domain concepts. Each entry points to the chapter where it is introduced, so when a later chapter mentions an identifier such as US-4 or NW-SR-1 you can look it up here.

The first half is a quick-reference index that matches the book exactly. The second half is a fuller **analysis view**: the kind of context diagram, use case breakdown, domain model and wireframes an analyst would draw for NetWarden. The analysis view is illustrative. It shows more detail than the book body uses, and where it groups the work into functional areas, that grouping is one way to organise the same requirements, not a second set of them.

The identifiers follow the scheme from Chapter 3. User stories are numbered US-1, US-2, and so on. System requirements carry the prefix **NW**, then **SR** for a safety requirement, **FR** for a functional requirement, or **NFR** for a non-functional requirement, and a number.

<style>
svg.uml{display:block;margin:0 auto;max-width:100%;height:auto;font-family:var(--sans),sans-serif}
svg.uml .u-t{fill:var(--text);font-size:12px}
svg.uml .u-line{stroke:var(--text-dim);stroke-width:1.4;fill:none}
svg.uml .u-box{fill:var(--panel);stroke:var(--accent);stroke-width:1.4}
svg.uml .u-boundary{fill:none;stroke:var(--accent);stroke-width:1.6}
svg.uml .u-boundary-label{fill:var(--accent);font-size:13px;font-weight:700}
svg.uml .u-actor{stroke:var(--text);stroke-width:1.6;fill:none}
svg.uml .u-actor-label{fill:var(--text);font-size:12px;font-weight:600}
svg.uml .u-stereo{fill:var(--text-dim);font-size:10.5px;font-style:italic}
svg.uml .u-ucase{fill:var(--bg-soft);stroke:var(--accent);stroke-width:1.4}
svg.uml .u-ucase-summary{fill:var(--accent);stroke:var(--accent)}
svg.uml .u-ucase-t{fill:var(--text);font-size:11.5px}
svg.uml .u-ucase-t-on{fill:var(--bg);font-size:11.5px;font-weight:600}
svg.uml .u-assoc{stroke:var(--text-dim);stroke-width:1.2;fill:none}
svg.uml .u-assoc-label{fill:var(--text-dim);font-size:11px;font-style:italic}
svg.uml .u-card{fill:var(--text-dim);font-size:10.5px}
svg.uml .u-concept{fill:var(--bg-soft);stroke:var(--accent);stroke-width:1.4;stroke-dasharray:5 4}
svg.uml .u-concept-name{fill:var(--text);font-size:13px;font-weight:700}
svg.uml .u-concept-div{stroke:var(--border);stroke-width:1}
svg.uml .u-attr{fill:var(--text-dim);font-size:11px}
svg.uml .u-system{fill:var(--accent);stroke:var(--accent)}
svg.uml .u-system-name{fill:var(--bg);font-size:15px;font-weight:700}
svg.uml .u-system-sub{fill:var(--bg);font-size:11px}
svg.uml .u-ext{fill:var(--panel);stroke:var(--text-dim);stroke-width:1.3}
svg.uml .u-ext-t{fill:var(--text);font-size:11.5px}
svg.uml .u-flow{stroke:var(--accent);stroke-width:1.4;fill:none}
svg.uml .u-flow-t{fill:var(--text-dim);font-size:10.5px}
svg.uml .u-note{fill:var(--text-dim);font-size:11px;font-style:italic}
svg.uml .u-wire{fill:var(--panel);stroke:var(--border);stroke-width:1.4}
svg.uml .u-wire-bar{fill:var(--bg-soft);stroke:none}
svg.uml .u-wire-title{fill:var(--accent);font-size:11.5px;font-weight:700}
svg.uml .u-wire-h{fill:var(--text);font-size:11px;font-weight:700}
svg.uml .u-wire-row{fill:var(--bg);stroke:var(--border);stroke-width:.8}
svg.uml .u-wire-rowh{fill:var(--bg-soft);stroke:none}
svg.uml .u-wire-mono{fill:var(--text);font-size:10.5px;font-family:var(--mono),monospace}
svg.uml .u-wire-input{fill:var(--bg);stroke:var(--text-dim);stroke-width:1}
svg.uml .u-wire-ph{fill:var(--text-dim);font-size:10.5px}
svg.uml .u-wire-btn{fill:var(--accent);stroke:none}
svg.uml .u-wire-btnt{fill:var(--bg);font-size:11px;font-weight:700}
svg.uml .u-wire-note{fill:var(--text-dim);font-size:10.5px;font-style:italic}
</style>

## Actors and stakeholders

| Party | Interest in NetWarden | Role |
|---|---|---|
| **Administrator** | Runs assessments, manages the authorised scope, reads reports | Primary actor |
| **CI pipeline** | Runs an assessment automatically and acts on its exit status | Primary actor (automated) |
| **Security manager** | Reads reports and compares scans over time | Stakeholder who uses the output |
| **Target host** | Responds to probes during discovery | Secondary actor |
| **Asset owners** | Own the machines being scanned; must never be scanned by mistake | Stakeholder, does not use the tool |
| **Developers, instructor** | Build and grade NetWarden (three students on a course) | Project stakeholders |

## User stories

The product backlog holds eleven user stories. Points are the team's story-point estimates; the MoSCoW column is the release 1.0 priority from Chapter 3; the sprint column is the release plan from Chapter 16.

| ID | Capability | Points | MoSCoW | Release 1.0 |
|---|---|---|---|---|
| **US-1** | Define the networks the administrator is allowed to scan (scope), so no one else's systems are scanned by mistake | 3 | Must | Sprint 1 |
| **US-2** | Discover the open ports and services on each in-scope host | 5 | Must | Sprint 1 |
| **US-3** | Fingerprint each service, identifying its product and version | 5 | Must | Sprint 1 |
| **US-4** | Flag known vulnerabilities, with severity | 8 | Must | Sprint 2 |
| **US-5** | Suggest a remediation (fix) for each finding | 3 | Must | Sprint 2 |
| **US-6** | Produce an HTML report | 3 | Must | Sprint 2 |
| **US-7** | Keep scan history and compare two scans (diff) | 5 | Should | Sprint 3 |
| **US-8** | Set process exit codes from the outcome | 2 | Should | Sprint 3 |
| **US-9** | Ship demo (practice) targets | 3 | Could | Sprint 3 |
| **US-10** | Load an up-to-date vulnerability feed | 13 | Won't (this release) | Backlog |
| **US-11** | Detect backported fixes, using distribution security data | 8 | Won't (this release) | Backlog |

## Use cases

NetWarden's use cases, from the use case diagram in Chapter 3. One use case can **include** another (the included step always runs) or be **extended** by another (the extending step runs only in certain cases).

| Use case | Actors | Relationships |
|---|---|---|
| **Run assessment** | Administrator, CI pipeline | Includes *Check scope* and *Discover services*; extended by *Fail pipeline on findings* |
| **Check scope** | (included by Run assessment) | Enforces NW-SR-1 |
| **Discover services** | Administrator; Target host (secondary) | Included by Run assessment |
| **Fail pipeline on findings** | CI pipeline | Extends Run assessment; sets the exit status (NW-FR-10) |
| **Manage scope** | Administrator | Realises US-1 |
| **Start practice targets** | Administrator | Realises US-9 |
| **View report** | Administrator, Security manager | |
| **Compare scans** | Security manager | Realises US-7 and NW-FR-9 |

## System requirements

User-level behaviour is captured as the user stories above. At system level, requirements carry explicit identifiers so that tests, design elements and later chapters can refer to them.

### Safety requirements

| ID | Requirement | Introduced in |
|---|---|---|
| **NW-SR-1** | The system shall refuse any target outside the authorised scope, before sending any packet | Chapter 3 |
| **NW-SR-2** | Refuse more than 1024 hosts, to guard against accidentally scanning huge ranges | Chapter 12 |
| **NW-SR-3** | No exploitation, login attempts or changes to targets | Chapter 12 |
| **NW-SR-4** | Escape all network data in HTML reports | Chapter 12 |

### Functional requirements

| ID | Requirement | Introduced in |
|---|---|---|
| **NW-FR-1** | Discover open TCP ports on in-scope targets | Chapter 3 |
| **NW-FR-2** | Read each open service's banner | Chapter 3 |
| **NW-FR-3** | Parse product and version from a banner (for example, OpenSSH 8.9p1) | Chapter 3 |
| **NW-FR-4** | Run checks for known CVEs, cleartext protocols, exposed databases and missing security headers | Chapter 3 |
| **NW-FR-5** | Assign each finding a severity derived from its CVSS score | Chapter 11 |
| **NW-FR-6** | Attach a remediation step to every finding | Chapter 3 |
| **NW-FR-7** | Write a report in Markdown, JSON or HTML | Chapter 3 |
| **NW-FR-8** | Store each scan in a history | Chapter 8 |
| **NW-FR-9** | Compare two scans and classify each finding as new, resolved or unchanged | Chapter 8 |
| **NW-FR-10** | Set the process exit status from the scan outcome | Chapter 14 |

Chapters refer to NW-FR-3, NW-FR-4, NW-FR-9 and NW-FR-10 by number; the others name behaviour the user stories already cover, listed here for completeness.

### Non-functional requirements

| ID | Requirement | Introduced in |
|---|---|---|
| **NW-NFR-1** | A /24 network on the 17 default ports shall complete in under 60 s on a LAN | Chapter 3 |
| **NW-NFR-2** | Probes run concurrently rather than one at a time | Chapter 13 |
| **NW-NFR-3** | Cap concurrency (at most 100 probes at a time), and begin fingerprinting only after every probe has finished | Chapter 4 |
| **NW-NFR-4** | Adding a check requires one new class and no engine changes; test coverage at least 90% | Chapter 3 |
| **NW-NFR-5** | A first-time user can run the demo scan from the README in under 5 minutes | Chapter 3 |

## Business requirements and rules

Why NetWarden exists, and the rules its behaviour must honour. Each rule traces to a system requirement.

| ID | Business requirement | Source |
|---|---|---|
| **BR-1** | Prevent unauthorised scanning that could disrupt a network or create legal exposure | Scope workshop; intern incident |
| **BR-2** | Give administrators a faster, repeatable alternative to ad-hoc nmap scans copied into spreadsheets | Admin interviews |
| **BR-3** | Produce evidence (reports) that security managers and auditors can act on | Security manager |
| **BR-4** | Keep pace with new threats by making new checks cheap to add | Maintainability goal |
| **BR-5** | Run unattended inside a CI pipeline for continuous assessment | DevOps stakeholder |

| ID | Business rule | Type | Realised by |
|---|---|---|---|
| **BRULE-1** | A target may be assessed only if it falls within an authorised range | Constraint | NW-SR-1 |
| **BRULE-2** | No traffic may be sent to a target before its scope check passes | Constraint | NW-SR-1 |
| **BRULE-3** | A finding's severity is derived from its CVSS base score (INFO/LOW/MEDIUM/HIGH/CRITICAL) | Computation | NW-FR-5 |
| **BRULE-4** | Every finding must carry exactly one remediation step | Constraint | NW-FR-6 |
| **BRULE-5** | A scan result belongs to exactly one scope and one point in time | Fact | NW-FR-8 |
| **BRULE-6** | Exit status encodes outcome: 0 clean, 1 findings at or above threshold, 2 scope error | Computation | NW-FR-10 |
| **BRULE-7** | A diff classifies each finding, against a prior scan, as new, resolved or unchanged | Computation | NW-FR-9 |

## Domain concepts

NetWarden's domain model, from Chapter 4. It matches `models.py`.

| Concept | What it is | Key attributes and relationships |
|---|---|---|
| **ScanResult** | The results of one assessment run | Owns zero or more Hosts and zero or more Findings |
| **Host** | A machine that was scanned | Owns zero or more Services; address, whether it responded |
| **Service** | Software found listening on an open port | port, product, version |
| **Finding** | A weakness detected on a service | Has one Severity; title |
| **Severity** | How serious a finding is | Ordered enumeration INFO, LOW, MEDIUM, HIGH, CRITICAL; derived from a CVSS score by `from_cvss` |

## Analysis view (illustrative)

The diagrams below are a fuller analysis of NetWarden, of the kind drawn during requirements and design. They are illustrative examples, consistent with the tables above but more detailed than the book body uses.

### System context

NetWarden sits between the people who run it and the systems it relies on.

<figure class="diagram">
<svg viewBox="0 0 880 440" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>NetWarden system context</title><defs><marker id="arrctx" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhctx" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="350" y="180" width="180" height="80" rx="10" class="u-system"/><text x="440" y="212" text-anchor="middle" class="u-system-name">NetWarden</text><text x="440" y="232" text-anchor="middle" class="u-system-sub">assessment tool</text><g class="u-actor"><circle cx="90" cy="70" r="9"/><line x1="90" y1="79" x2="90" y2="104"/><line x1="76" y1="88" x2="104" y2="88"/><line x1="90" y1="104" x2="78" y2="122"/><line x1="90" y1="104" x2="102" y2="122"/></g><text x="90" y="138" text-anchor="middle" class="u-stereo">«actor»</text><text x="90" y="154" text-anchor="middle" class="u-actor-label">Administrator</text><g class="u-actor"><circle cx="90" cy="300" r="9"/><line x1="90" y1="309" x2="90" y2="334"/><line x1="76" y1="318" x2="104" y2="318"/><line x1="90" y1="334" x2="78" y2="352"/><line x1="90" y1="334" x2="102" y2="352"/></g><text x="90" y="368" text-anchor="middle" class="u-stereo">«actor»</text><text x="90" y="384" text-anchor="middle" class="u-actor-label">CI Pipeline</text><rect x="720" y="60" width="150" height="62" rx="8" class="u-ext"/><text x="795" y="86" text-anchor="middle" class="u-ext-t">Vulnerability</text><text x="795" y="104" text-anchor="middle" class="u-ext-t">Knowledge Base</text><rect x="720" y="190" width="150" height="62" rx="8" class="u-ext"/><text x="795" y="216" text-anchor="middle" class="u-ext-t">Target hosts</text><text x="795" y="234" text-anchor="middle" class="u-ext-t">&amp; services</text><rect x="720" y="320" width="150" height="62" rx="8" class="u-ext"/><text x="795" y="346" text-anchor="middle" class="u-ext-t">Report store</text><text x="795" y="364" text-anchor="middle" class="u-ext-t">(files)</text><rect x="330" y="360" width="220" height="52" rx="8" class="u-ext"/><text x="440" y="383" text-anchor="middle" class="u-ext-t">Security manager /</text><text x="440" y="401" text-anchor="middle" class="u-ext-t">asset owner</text><path d="M150 110 L348 195" fill="none" class="u-flow" marker-end="url(#arrctx)"/><text x="250" y="140" text-anchor="middle" class="u-flow-t">scope, targets, options</text><path d="M150 330 L348 245" fill="none" class="u-flow" marker-end="url(#arrctx)"/><text x="245" y="310" text-anchor="middle" class="u-flow-t">scheduled scans</text><path d="M532 205 L718 95" fill="none" class="u-flow" marker-end="url(#arrctx)"/><text x="650" y="135" text-anchor="middle" class="u-flow-t">looks up CVEs</text><path d="M532 220 L718 220" fill="none" class="u-flow" marker-end="url(#arrctx)"/><text x="625" y="210" text-anchor="middle" class="u-flow-t">probes (in scope only)</text><path d="M532 240 L718 345" fill="none" class="u-flow" marker-end="url(#arrctx)"/><text x="650" y="305" text-anchor="middle" class="u-flow-t">writes reports</text><path d="M440 360 L440 262" fill="none" class="u-flow" marker-end="url(#arrctx)"/><text x="440" y="320" text-anchor="middle" class="u-flow-t">reports / evidence</text></svg>
<figcaption>The tool in its environment: who drives it, what it depends on, and what it affects.</figcaption>
</figure>

### System overview

A boundary view. Primary actors are marked «actor», systems that serve a request «supporting», and stakeholders who never touch the tool «offstage». The top use case is the whole assessment; below it the work is grouped into four functional areas. These areas are a way to organise the requirements above, not new requirements.

<figure class="diagram">
<svg viewBox="0 0 880 620" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>NetWarden system overview</title><defs><marker id="arrovw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhovw" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="250" y="30" width="380" height="560" rx="10" class="u-boundary"/><text x="440.0" y="52" text-anchor="middle" class="u-boundary-label">NetWarden (system boundary)</text><ellipse cx="440" cy="90" rx="120" ry="30" class="u-ucase-summary"/><text x="440" y="94" text-anchor="middle" class="u-ucase-t-on">Assess authorised targets</text><ellipse cx="360" cy="200" rx="95" ry="30" class="u-ucase"/><text x="360" y="204" text-anchor="middle" class="u-ucase-t">Manage &amp; enforce scope</text><ellipse cx="560" cy="200" rx="85" ry="30" class="u-ucase"/><text x="560" y="204" text-anchor="middle" class="u-ucase-t">Discover services</text><ellipse cx="360" cy="330" rx="90" ry="30" class="u-ucase"/><text x="360" y="334" text-anchor="middle" class="u-ucase-t">Detect weaknesses</text><ellipse cx="560" cy="330" rx="90" ry="30" class="u-ucase"/><text x="560" y="334" text-anchor="middle" class="u-ucase-t">Report &amp; track findings</text><text x="440" y="460" text-anchor="middle" class="u-note">Functional areas: Scope · Scanning · Checking · Reporting</text><path d="M440 120 L360 172" fill="none" class="u-line"/><path d="M440 120 L560 172" fill="none" class="u-line"/><path d="M440 120 L360 302" fill="none" class="u-line"/><path d="M440 120 L560 302" fill="none" class="u-line"/><g class="u-actor"><circle cx="90" cy="150" r="9"/><line x1="90" y1="159" x2="90" y2="184"/><line x1="76" y1="168" x2="104" y2="168"/><line x1="90" y1="184" x2="78" y2="202"/><line x1="90" y1="184" x2="102" y2="202"/></g><text x="90" y="218" text-anchor="middle" class="u-stereo">«actor»</text><text x="90" y="234" text-anchor="middle" class="u-actor-label">Administrator</text><g class="u-actor"><circle cx="90" cy="330" r="9"/><line x1="90" y1="339" x2="90" y2="364"/><line x1="76" y1="348" x2="104" y2="348"/><line x1="90" y1="364" x2="78" y2="382"/><line x1="90" y1="364" x2="102" y2="382"/></g><text x="90" y="398" text-anchor="middle" class="u-stereo">«actor»</text><text x="90" y="414" text-anchor="middle" class="u-actor-label">CI Pipeline</text><g class="u-actor"><circle cx="790" cy="110" r="9"/><line x1="790" y1="119" x2="790" y2="144"/><line x1="776" y1="128" x2="804" y2="128"/><line x1="790" y1="144" x2="778" y2="162"/><line x1="790" y1="144" x2="802" y2="162"/></g><text x="790" y="178" text-anchor="middle" class="u-stereo">«supporting»</text><text x="790" y="194" text-anchor="middle" class="u-actor-label">Vulnerability KB</text><g class="u-actor"><circle cx="790" cy="290" r="9"/><line x1="790" y1="299" x2="790" y2="324"/><line x1="776" y1="308" x2="804" y2="308"/><line x1="790" y1="324" x2="778" y2="342"/><line x1="790" y1="324" x2="802" y2="342"/></g><text x="790" y="358" text-anchor="middle" class="u-stereo">«supporting»</text><text x="790" y="374" text-anchor="middle" class="u-actor-label">Target host</text><g class="u-actor"><circle cx="360" cy="530" r="9"/><line x1="360" y1="539" x2="360" y2="564"/><line x1="346" y1="548" x2="374" y2="548"/><line x1="360" y1="564" x2="348" y2="582"/><line x1="360" y1="564" x2="372" y2="582"/></g><text x="360" y="598" text-anchor="middle" class="u-stereo">«offstage»</text><text x="360" y="614" text-anchor="middle" class="u-actor-label">Security manager</text><g class="u-actor"><circle cx="560" cy="530" r="9"/><line x1="560" y1="539" x2="560" y2="564"/><line x1="546" y1="548" x2="574" y2="548"/><line x1="560" y1="564" x2="548" y2="582"/><line x1="560" y1="564" x2="572" y2="582"/></g><text x="560" y="598" text-anchor="middle" class="u-stereo">«offstage»</text><text x="560" y="614" text-anchor="middle" class="u-actor-label">Asset owner</text><line x1="124" y1="165" x2="265" y2="200" class="u-assoc"/><line x1="124" y1="345" x2="265" y2="330" class="u-assoc"/><line x1="756" y1="125" x2="615" y2="200" class="u-assoc"/><line x1="756" y1="305" x2="645" y2="330" class="u-assoc"/><line x1="360" y1="505" x2="360" y2="360" class="u-assoc"/><line x1="560" y1="505" x2="560" y2="360" class="u-assoc"/></svg>
<figcaption>System boundary, actor stereotypes, the top-level use case, and four functional areas.</figcaption>
</figure>

### Functional areas

One overview per functional area, each showing its summary use case over the finer-grained use cases it breaks into, with the actors involved. These finer use cases are an analyst's decomposition; the book body works from the single use case diagram in the Use cases table above.

<figure class="diagram">
<svg viewBox="0 0 760 396" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>Scope &amp; Authorization</title><defs><marker id="arrdsa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhdsa" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="210" y="20" width="340" height="356" rx="10" class="u-boundary"/><text x="380.0" y="42" text-anchor="middle" class="u-boundary-label">Scope &amp; Authorization</text><ellipse cx="380.0" cy="90" rx="130" ry="30" class="u-ucase-summary"/><text x="380.0" y="94" text-anchor="middle" class="u-ucase-t-on">Manage and enforce assessment scope</text><ellipse cx="380.0" cy="182" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="186" text-anchor="middle" class="u-ucase-t">Define authorised scope</text><ellipse cx="380.0" cy="274" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="278" text-anchor="middle" class="u-ucase-t">Enforce scope on a target</text><ellipse cx="380.0" cy="366" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="370" text-anchor="middle" class="u-ucase-t">Audit scope decisions</text><g class="u-actor"><circle cx="80" cy="70" r="9"/><line x1="80" y1="79" x2="80" y2="104"/><line x1="66" y1="88" x2="94" y2="88"/><line x1="80" y1="104" x2="68" y2="122"/><line x1="80" y1="104" x2="92" y2="122"/></g><text x="80" y="138" text-anchor="middle" class="u-stereo">«actor»</text><text x="80" y="154" text-anchor="middle" class="u-actor-label">Administrator</text><line x1="114" y1="85" x2="260.0" y2="182" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="274" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="366" class="u-assoc"/><g class="u-actor"><circle cx="680" cy="70" r="9"/><line x1="680" y1="79" x2="680" y2="104"/><line x1="666" y1="88" x2="694" y2="88"/><line x1="680" y1="104" x2="668" y2="122"/><line x1="680" y1="104" x2="692" y2="122"/></g><text x="680" y="138" text-anchor="middle" class="u-stereo">«offstage»</text><text x="680" y="154" text-anchor="middle" class="u-actor-label">Asset owner</text><line x1="646" y1="85" x2="500.0" y2="182" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="274" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="366" class="u-assoc"/></svg>
<figcaption>Scope and Authorization.</figcaption>
</figure>

<figure class="diagram">
<svg viewBox="0 0 760 396" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>Scanning &amp; Discovery</title><defs><marker id="arrdsd" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhdsd" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="210" y="20" width="340" height="356" rx="10" class="u-boundary"/><text x="380.0" y="42" text-anchor="middle" class="u-boundary-label">Scanning &amp; Discovery</text><ellipse cx="380.0" cy="90" rx="130" ry="30" class="u-ucase-summary"/><text x="380.0" y="87" text-anchor="middle" class="u-ucase-t-on">Discover services on authorised</text><text x="380.0" y="101" text-anchor="middle" class="u-ucase-t-on">targets</text><ellipse cx="380.0" cy="182" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="186" text-anchor="middle" class="u-ucase-t">Discover open ports</text><ellipse cx="380.0" cy="274" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="278" text-anchor="middle" class="u-ucase-t">Identify product and version</text><ellipse cx="380.0" cy="366" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="370" text-anchor="middle" class="u-ucase-t">Configure scan options</text><g class="u-actor"><circle cx="80" cy="70" r="9"/><line x1="80" y1="79" x2="80" y2="104"/><line x1="66" y1="88" x2="94" y2="88"/><line x1="80" y1="104" x2="68" y2="122"/><line x1="80" y1="104" x2="92" y2="122"/></g><text x="80" y="138" text-anchor="middle" class="u-stereo">«actor»</text><text x="80" y="154" text-anchor="middle" class="u-actor-label">Administrator</text><line x1="114" y1="85" x2="260.0" y2="182" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="274" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="366" class="u-assoc"/><g class="u-actor"><circle cx="680" cy="70" r="9"/><line x1="680" y1="79" x2="680" y2="104"/><line x1="666" y1="88" x2="694" y2="88"/><line x1="680" y1="104" x2="668" y2="122"/><line x1="680" y1="104" x2="692" y2="122"/></g><text x="680" y="138" text-anchor="middle" class="u-stereo">«supporting»</text><text x="680" y="154" text-anchor="middle" class="u-actor-label">Target host</text><line x1="646" y1="85" x2="500.0" y2="182" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="274" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="366" class="u-assoc"/></svg>
<figcaption>Scanning and Discovery.</figcaption>
</figure>

<figure class="diagram">
<svg viewBox="0 0 760 396" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>Vulnerability Checking</title><defs><marker id="arrdvc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhdvc" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="210" y="20" width="340" height="356" rx="10" class="u-boundary"/><text x="380.0" y="42" text-anchor="middle" class="u-boundary-label">Vulnerability Checking</text><ellipse cx="380.0" cy="90" rx="130" ry="30" class="u-ucase-summary"/><text x="380.0" y="94" text-anchor="middle" class="u-ucase-t-on">Detect weaknesses and produce findings</text><ellipse cx="380.0" cy="182" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="186" text-anchor="middle" class="u-ucase-t">Run checks on a service</text><ellipse cx="380.0" cy="274" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="278" text-anchor="middle" class="u-ucase-t">Rate finding severity</text><ellipse cx="380.0" cy="366" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="370" text-anchor="middle" class="u-ucase-t">Add a new check</text><g class="u-actor"><circle cx="80" cy="70" r="9"/><line x1="80" y1="79" x2="80" y2="104"/><line x1="66" y1="88" x2="94" y2="88"/><line x1="80" y1="104" x2="68" y2="122"/><line x1="80" y1="104" x2="92" y2="122"/></g><text x="80" y="138" text-anchor="middle" class="u-stereo">«actor»</text><text x="80" y="154" text-anchor="middle" class="u-actor-label">Administrator</text><line x1="114" y1="85" x2="260.0" y2="182" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="274" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="366" class="u-assoc"/><g class="u-actor"><circle cx="80" cy="220" r="9"/><line x1="80" y1="229" x2="80" y2="254"/><line x1="66" y1="238" x2="94" y2="238"/><line x1="80" y1="254" x2="68" y2="272"/><line x1="80" y1="254" x2="92" y2="272"/></g><text x="80" y="288" text-anchor="middle" class="u-stereo">«actor»</text><text x="80" y="304" text-anchor="middle" class="u-actor-label">Maintainer</text><line x1="114" y1="235" x2="260.0" y2="182" class="u-assoc"/><line x1="114" y1="235" x2="260.0" y2="274" class="u-assoc"/><line x1="114" y1="235" x2="260.0" y2="366" class="u-assoc"/><g class="u-actor"><circle cx="680" cy="70" r="9"/><line x1="680" y1="79" x2="680" y2="104"/><line x1="666" y1="88" x2="694" y2="88"/><line x1="680" y1="104" x2="668" y2="122"/><line x1="680" y1="104" x2="692" y2="122"/></g><text x="680" y="138" text-anchor="middle" class="u-stereo">«supporting»</text><text x="680" y="154" text-anchor="middle" class="u-actor-label">Vulnerability KB</text><line x1="646" y1="85" x2="500.0" y2="182" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="274" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="366" class="u-assoc"/></svg>
<figcaption>Vulnerability Checking.</figcaption>
</figure>

<figure class="diagram">
<svg viewBox="0 0 760 396" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>Reporting &amp; Remediation</title><defs><marker id="arrdrr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhdrr" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="210" y="20" width="340" height="356" rx="10" class="u-boundary"/><text x="380.0" y="42" text-anchor="middle" class="u-boundary-label">Reporting &amp; Remediation</text><ellipse cx="380.0" cy="90" rx="130" ry="30" class="u-ucase-summary"/><text x="380.0" y="94" text-anchor="middle" class="u-ucase-t-on">Report and track findings</text><ellipse cx="380.0" cy="182" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="186" text-anchor="middle" class="u-ucase-t">Generate a report with remediation</text><ellipse cx="380.0" cy="274" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="278" text-anchor="middle" class="u-ucase-t">Compare two scans</text><ellipse cx="380.0" cy="366" rx="120" ry="30" class="u-ucase"/><text x="380.0" y="370" text-anchor="middle" class="u-ucase-t">Review scan history</text><g class="u-actor"><circle cx="80" cy="70" r="9"/><line x1="80" y1="79" x2="80" y2="104"/><line x1="66" y1="88" x2="94" y2="88"/><line x1="80" y1="104" x2="68" y2="122"/><line x1="80" y1="104" x2="92" y2="122"/></g><text x="80" y="138" text-anchor="middle" class="u-stereo">«actor»</text><text x="80" y="154" text-anchor="middle" class="u-actor-label">Administrator</text><line x1="114" y1="85" x2="260.0" y2="182" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="274" class="u-assoc"/><line x1="114" y1="85" x2="260.0" y2="366" class="u-assoc"/><g class="u-actor"><circle cx="680" cy="70" r="9"/><line x1="680" y1="79" x2="680" y2="104"/><line x1="666" y1="88" x2="694" y2="88"/><line x1="680" y1="104" x2="668" y2="122"/><line x1="680" y1="104" x2="692" y2="122"/></g><text x="680" y="138" text-anchor="middle" class="u-stereo">«offstage»</text><text x="680" y="154" text-anchor="middle" class="u-actor-label">Security manager</text><line x1="646" y1="85" x2="500.0" y2="182" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="274" class="u-assoc"/><line x1="646" y1="85" x2="500.0" y2="366" class="u-assoc"/></svg>
<figcaption>Reporting and Remediation.</figcaption>
</figure>

### Domain model

The same concepts as the Domain concepts table, drawn as an analysis class model. Each box is a «concept» with a dotted boundary; associations carry a name, a reading direction and a cardinality. There are no design relationships. `ScanResult` and `Host` are the analysis names for the code classes of the same role in Chapter 4.

<figure class="diagram">
<svg viewBox="0 0 880 640" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>NetWarden domain model</title><defs><marker id="arrdom" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhdom" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="40" y="40" width="150" height="80" rx="2" class="u-concept"/><text x="115.0" y="57" text-anchor="middle" class="u-stereo">«concept»</text><text x="115.0" y="74" text-anchor="middle" class="u-concept-name">Scope</text><line x1="40" y1="82" x2="190" y2="82" class="u-concept-div"/><text x="48" y="98" text-anchor="start" class="u-attr">name</text><text x="48" y="114" text-anchor="start" class="u-attr">authorised ranges</text><rect x="40" y="230" width="150" height="80" rx="2" class="u-concept"/><text x="115.0" y="247" text-anchor="middle" class="u-stereo">«concept»</text><text x="115.0" y="264" text-anchor="middle" class="u-concept-name">Authorised Range</text><line x1="40" y1="272" x2="190" y2="272" class="u-concept-div"/><text x="48" y="288" text-anchor="start" class="u-attr">cidr</text><text x="48" y="304" text-anchor="start" class="u-attr">added on</text><rect x="360" y="30" width="160" height="96" rx="2" class="u-concept"/><text x="440.0" y="47" text-anchor="middle" class="u-stereo">«concept»</text><text x="440.0" y="64" text-anchor="middle" class="u-concept-name">ScanResult</text><line x1="360" y1="72" x2="520" y2="72" class="u-concept-div"/><text x="368" y="88" text-anchor="start" class="u-attr">started at</text><text x="368" y="104" text-anchor="start" class="u-attr">ports</text><text x="368" y="120" text-anchor="start" class="u-attr">threshold</text><rect x="360" y="230" width="160" height="80" rx="2" class="u-concept"/><text x="440.0" y="247" text-anchor="middle" class="u-stereo">«concept»</text><text x="440.0" y="264" text-anchor="middle" class="u-concept-name">Host</text><line x1="360" y1="272" x2="520" y2="272" class="u-concept-div"/><text x="368" y="288" text-anchor="start" class="u-attr">address</text><text x="368" y="304" text-anchor="start" class="u-attr">responded?</text><rect x="360" y="430" width="160" height="96" rx="2" class="u-concept"/><text x="440.0" y="447" text-anchor="middle" class="u-stereo">«concept»</text><text x="440.0" y="464" text-anchor="middle" class="u-concept-name">Service</text><line x1="360" y1="472" x2="520" y2="472" class="u-concept-div"/><text x="368" y="488" text-anchor="start" class="u-attr">port</text><text x="368" y="504" text-anchor="start" class="u-attr">product</text><text x="368" y="520" text-anchor="start" class="u-attr">version</text><rect x="680" y="40" width="160" height="80" rx="2" class="u-concept"/><text x="760.0" y="57" text-anchor="middle" class="u-stereo">«concept»</text><text x="760.0" y="74" text-anchor="middle" class="u-concept-name">Finding</text><line x1="680" y1="82" x2="840" y2="82" class="u-concept-div"/><text x="688" y="98" text-anchor="start" class="u-attr">title</text><text x="688" y="114" text-anchor="start" class="u-attr">severity</text><rect x="680" y="250" width="160" height="80" rx="2" class="u-concept"/><text x="760.0" y="267" text-anchor="middle" class="u-stereo">«concept»</text><text x="760.0" y="284" text-anchor="middle" class="u-concept-name">Vulnerability</text><line x1="680" y1="292" x2="840" y2="292" class="u-concept-div"/><text x="688" y="308" text-anchor="start" class="u-attr">cve id</text><text x="688" y="324" text-anchor="start" class="u-attr">cvss score</text><rect x="680" y="450" width="160" height="64" rx="2" class="u-concept"/><text x="760.0" y="467" text-anchor="middle" class="u-stereo">«concept»</text><text x="760.0" y="484" text-anchor="middle" class="u-concept-name">Remediation</text><line x1="680" y1="492" x2="840" y2="492" class="u-concept-div"/><text x="688" y="508" text-anchor="start" class="u-attr">instruction</text><rect x="40" y="430" width="150" height="80" rx="2" class="u-concept"/><text x="115.0" y="447" text-anchor="middle" class="u-stereo">«concept»</text><text x="115.0" y="464" text-anchor="middle" class="u-concept-name">Report</text><line x1="40" y1="472" x2="190" y2="472" class="u-concept-div"/><text x="48" y="488" text-anchor="start" class="u-attr">format</text><text x="48" y="504" text-anchor="start" class="u-attr">created at</text><line x1="190" y1="90" x2="360" y2="80" class="u-assoc"/><text x="275.0" y="80.0" text-anchor="middle" class="u-assoc-label">authorises</text><text x="198" y="85" text-anchor="start" class="u-card">1</text><text x="352" y="75" text-anchor="end" class="u-card">0..*</text><line x1="115" y1="150" x2="115" y2="230" class="u-assoc"/><text x="115.0" y="185.0" text-anchor="middle" class="u-assoc-label">is-made-of</text><text x="123" y="145" text-anchor="start" class="u-card">1</text><text x="107" y="225" text-anchor="end" class="u-card">1..*</text><line x1="440" y1="112" x2="440" y2="230" class="u-assoc"/><text x="440.0" y="166.0" text-anchor="middle" class="u-assoc-label">examines</text><text x="448" y="107" text-anchor="start" class="u-card">1</text><text x="432" y="225" text-anchor="end" class="u-card">0..*</text><line x1="440" y1="312" x2="440" y2="430" class="u-assoc"/><text x="440.0" y="366.0" text-anchor="middle" class="u-assoc-label">exposes</text><text x="448" y="307" text-anchor="start" class="u-card">1</text><text x="432" y="425" text-anchor="end" class="u-card">0..*</text><line x1="520" y1="470" x2="680" y2="110" class="u-assoc"/><text x="600.0" y="285.0" text-anchor="middle" class="u-assoc-label">is-weak-in</text><text x="528" y="465" text-anchor="start" class="u-card">1</text><text x="672" y="105" text-anchor="end" class="u-card">0..*</text><line x1="760" y1="150" x2="760" y2="250" class="u-assoc"/><text x="760.0" y="195.0" text-anchor="middle" class="u-assoc-label">reports-a-kind-of</text><text x="768" y="145" text-anchor="start" class="u-card">0..*</text><text x="752" y="245" text-anchor="end" class="u-card">1</text><line x1="760" y1="330" x2="760" y2="450" class="u-assoc"/><text x="760.0" y="385.0" text-anchor="middle" class="u-assoc-label">is-fixed-by</text><text x="768" y="325" text-anchor="start" class="u-card">1</text><text x="752" y="445" text-anchor="end" class="u-card">1</text><line x1="360" y1="470" x2="190" y2="470" class="u-assoc"/><text x="275.0" y="465.0" text-anchor="middle" class="u-assoc-label">is-summarised-in</text><text x="352" y="465" text-anchor="end" class="u-card">0..*</text><text x="198" y="465" text-anchor="start" class="u-card">1</text><text x="440" y="620" text-anchor="middle" class="u-note">«concept» classes, dotted boundary · domain associations only (name, direction, cardinality)</text></svg>
<figcaption>NetWarden domain model: concepts and the named associations between them.</figcaption>
</figure>

### Wireframes and wireflow

Low-fidelity sketches of a web console over the same engine the command line uses.

<figure class="diagram">
<svg viewBox="0 0 880 520" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>NetWarden console wireframes</title><defs><marker id="arrwf" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhwf" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="20" y="20" width="400" height="220" rx="8" class="u-wire"/><rect x="20" y="20" width="400" height="26" rx="8" class="u-wire-bar"/><text x="32" y="38" text-anchor="start" class="u-wire-title">NetWarden › Scope</text><text x="36" y="60" text-anchor="start" class="u-wire-h">Authorised ranges</text><rect x="36" y="72" width="368" height="22" rx="4" class="u-wire-row"/><text x="44" y="88" text-anchor="start" class="u-wire-mono">10.1.0.0/24        [remove]</text><rect x="36" y="102" width="368" height="22" rx="4" class="u-wire-row"/><text x="44" y="118" text-anchor="start" class="u-wire-mono">192.0.2.0/24       [remove]</text><rect x="36" y="132" width="368" height="22" rx="4" class="u-wire-row"/><text x="44" y="148" text-anchor="start" class="u-wire-mono">198.51.100.0/24    [remove]</text><rect x="36" y="170" width="250" height="24" rx="4" class="u-wire-input"/><text x="44" y="186" text-anchor="start" class="u-wire-ph">add range (CIDR)…</text><rect x="300" y="170" width="80" height="24" rx="4" class="u-wire-btn"/><text x="340" y="186" text-anchor="middle" class="u-wire-btnt">Add</text><rect x="460" y="20" width="400" height="220" rx="8" class="u-wire"/><rect x="460" y="20" width="400" height="26" rx="8" class="u-wire-bar"/><text x="472" y="38" text-anchor="start" class="u-wire-title">NetWarden › New scan</text><text x="476" y="60" text-anchor="start" class="u-wire-h">Scope</text><rect x="560" y="46" width="280" height="22" rx="4" class="u-wire-input"/><text x="568" y="62" text-anchor="start" class="u-wire-mono">corp-dc  ▾</text><text x="476" y="96" text-anchor="start" class="u-wire-h">Targets</text><rect x="560" y="82" width="280" height="22" rx="4" class="u-wire-input"/><text x="568" y="98" text-anchor="start" class="u-wire-mono">10.1.0.0/24</text><text x="476" y="132" text-anchor="start" class="u-wire-h">Ports</text><rect x="560" y="118" width="280" height="22" rx="4" class="u-wire-input"/><text x="568" y="134" text-anchor="start" class="u-wire-mono">default (17)</text><rect x="560" y="160" width="120" height="30" rx="4" class="u-wire-btn"/><text x="620" y="180" text-anchor="middle" class="u-wire-btnt">Run scan</text><text x="476" y="214" text-anchor="start" class="u-wire-note">Out-of-scope targets are refused before any packet (NW-SR-1).</text><rect x="20" y="270" width="400" height="230" rx="8" class="u-wire"/><rect x="20" y="270" width="400" height="26" rx="8" class="u-wire-bar"/><text x="32" y="288" text-anchor="start" class="u-wire-title">NetWarden › Scan #42 findings</text><text x="36" y="308" text-anchor="start" class="u-wire-h">4 findings   High 1  Med 2  Low 1</text><rect x="36" y="320" width="368" height="24" rx="4" class="u-wire-rowh"/><text x="44" y="337" text-anchor="start" class="u-wire-mono">host        service         severity</text><rect x="36" y="350" width="368" height="24" rx="4" class="u-wire-row"/><text x="44" y="367" text-anchor="start" class="u-wire-mono">10.1.0.5    OpenSSH 8.9     HIGH</text><rect x="36" y="380" width="368" height="24" rx="4" class="u-wire-row"/><text x="44" y="397" text-anchor="start" class="u-wire-mono">10.1.0.7    Telnet          MEDIUM</text><rect x="36" y="410" width="368" height="24" rx="4" class="u-wire-row"/><text x="44" y="427" text-anchor="start" class="u-wire-mono">10.1.0.9    MySQL exposed   MEDIUM</text><text x="36" y="470" text-anchor="start" class="u-wire-note">▸ select a finding to see its remediation step</text><rect x="460" y="270" width="400" height="230" rx="8" class="u-wire"/><rect x="460" y="270" width="400" height="26" rx="8" class="u-wire-bar"/><text x="472" y="288" text-anchor="start" class="u-wire-title">NetWarden › History</text><rect x="476" y="300" width="368" height="24" rx="4" class="u-wire-rowh"/><text x="484" y="317" text-anchor="start" class="u-wire-mono">scan    date         findings   report</text><rect x="476" y="330" width="368" height="24" rx="4" class="u-wire-row"/><text x="484" y="347" text-anchor="start" class="u-wire-mono">#42     2026-12-06   4          [open]</text><rect x="476" y="360" width="368" height="24" rx="4" class="u-wire-row"/><text x="484" y="377" text-anchor="start" class="u-wire-mono">#41     2026-12-01   6          [open]</text><rect x="476" y="390" width="368" height="24" rx="4" class="u-wire-row"/><text x="484" y="407" text-anchor="start" class="u-wire-mono">#40     2026-11-20   6          [open]</text><rect x="476" y="430" width="150" height="28" rx="4" class="u-wire-btn"/><text x="551" y="448" text-anchor="middle" class="u-wire-btnt">Diff #42 ↔ #41</text><text x="476" y="486" text-anchor="start" class="u-wire-note">Diff marks each finding new / resolved / unchanged.</text></svg>
<figcaption>Wireframes: Scope, New scan, Findings and History screens.</figcaption>
</figure>

<figure class="diagram">
<svg viewBox="0 0 880 300" role="img" class="uml" xmlns="http://www.w3.org/2000/svg"><title>NetWarden console wireflow</title><defs><marker id="arrwl" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M1 1L9 5L1 9" fill="none" stroke="var(--accent)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></marker><marker id="arrhwl" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="12" markerHeight="12" orient="auto-start-reverse"><path d="M1 1L11 6L1 11Z" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.2"/></marker></defs><rect x="60" y="110" width="130" height="70" rx="8" class="u-wire"/><rect x="60" y="110" width="130" height="20" rx="8" class="u-wire-bar"/><text x="125" y="124" text-anchor="middle" class="u-wire-title">Scope</text><text x="125" y="155" text-anchor="middle" class="u-wire-ph">screen</text><rect x="270" y="110" width="130" height="70" rx="8" class="u-wire"/><rect x="270" y="110" width="130" height="20" rx="8" class="u-wire-bar"/><text x="335" y="124" text-anchor="middle" class="u-wire-title">New scan</text><text x="335" y="155" text-anchor="middle" class="u-wire-ph">screen</text><rect x="480" y="110" width="130" height="70" rx="8" class="u-wire"/><rect x="480" y="110" width="130" height="20" rx="8" class="u-wire-bar"/><text x="545" y="124" text-anchor="middle" class="u-wire-title">Findings</text><text x="545" y="155" text-anchor="middle" class="u-wire-ph">screen</text><rect x="690" y="110" width="130" height="70" rx="8" class="u-wire"/><rect x="690" y="110" width="130" height="20" rx="8" class="u-wire-bar"/><text x="755" y="124" text-anchor="middle" class="u-wire-title">History</text><text x="755" y="155" text-anchor="middle" class="u-wire-ph">screen</text><path d="M190 145 L268 145" fill="none" class="u-flow" marker-end="url(#arrwl)"/><text x="229" y="135" text-anchor="middle" class="u-flow-t">scope set</text><path d="M400 145 L478 145" fill="none" class="u-flow" marker-end="url(#arrwl)"/><text x="439" y="135" text-anchor="middle" class="u-flow-t">Run scan</text><path d="M610 145 L688 145" fill="none" class="u-flow" marker-end="url(#arrwl)"/><text x="649" y="135" text-anchor="middle" class="u-flow-t">Save</text><path d="M690 170 C560 250, 360 250, 190 172" fill="none" class="u-flow" marker-end="url(#arrwl)"/><text x="440" y="250" text-anchor="middle" class="u-flow-t">New scan / re-run</text><path d="M545 180 C560 240, 690 220, 755 182" fill="none" class="u-flow" marker-end="url(#arrwl)"/><text x="660" y="232" text-anchor="middle" class="u-flow-t">Diff with past scan</text></svg>
<figcaption>Wireflow: from setting scope to running a scan, reading findings and comparing against history.</figcaption>
</figure>

## Traceability

Each requirement can be traced end to end. For example, the scope rule runs: business goal, then user story US-1, then system requirement NW-SR-1, then the design element `Scope.expand`, then the test `test_scope_refuses_targets_outside_it`, then the commit that implemented it. A change at any point shows what else is affected. Chapter 3 shows this chain as a diagram.
