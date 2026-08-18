# CERT Incident Response Research

Course project for **Fundamentals of Secure Computing** (CE30400), Isfahan University of Technology, Spring 2024, Dr. Manshaei.

The project is a survey of Computer Emergency Response Teams (CERT / CSIRT): what they are, how they are organized, what they do during an incident, and where the usual models break down. It is a literature report (NIST SP 800-61, SEI/CMU CSIRT studies, a textbook case), not a live IR engagement.

## What the report covers

**History.** Ideas for standing incident teams existed before 1988, but the Morris worm is what forced the issue: about 10% of the ARPANET was hit, and there was no shared channel for analysis or patches. DARPA funded CERT/CC at Carnegie Mellon’s SEI that December. FIRST started in 1989 as a coordination forum; US-CERT followed in 2003. The report also notes early European CSIRTs (CERT-NL, DFN-CERT) and APCERT in the Asia-Pacific region.

**How a CERT is built.** Three team shapes: a single central team, several distributed teams, or a coordinating “CERT for CERTs.” Staffing can be in-house, partly outsourced (for example 24/7 monitoring to an MSSP), or fully outsourced with an internal owner. The chapter then lists the other groups a CERT has to talk to inside the organization (management, IT, legal, HR, public affairs, physical security) and outside it (media, law enforcement, US-CERT, ISPs, vendors). Types of CERTs are split into national, government, academic, private-sector, and sectoral (finance, energy, and so on).

**Roles.** Day-to-day work is grouped into four buckets: find and handle incidents, track and reduce vulnerabilities, write and enforce security policy, and run awareness training.

**Incident handling.** This is the core chapter, following the NIST lifecycle:

1. **Preparation** — jump kits, contacts, logging, baselines, clean images, and actually preventing some incidents so the queue stays manageable.
2. **Detection and analysis** — precursors vs indicators, correlating IDPS/SIEM/logs, documenting from the first suspicion, prioritizing by impact and recoverability, then notifying the right people.
3. **Containment, eradication, recovery** — pick a containment strategy, keep a chain of custody, remove the cause, rebuild or restore, and raise monitoring afterward.
4. **Post-incident** — lessons-learned meeting, metrics, and evidence retention.

A short checklist and a list of practical recommendations close that chapter.

**Case study.** Chapter 6 retells a published financial-sector intrusion (Luttgens and Pepe): a SQL injection on a poorly isolated acquired unit, months of unnoticed access, theft of cardholder data, and a two-month containment/eradication once odd outbound traffic was spotted. The point in the report is how late detection and weak segmentation made the response hard.

**Limits of current models.** Funding, management support, trained staff, unclear mandate, and weak coordination between teams.

## Files

- `Report.pdf` — full report
- `Presentation.pdf` — slides
- `Presentation-Video.txt` — link to the recorded talk
