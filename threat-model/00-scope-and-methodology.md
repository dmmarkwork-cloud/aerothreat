# Scope and Methodology

## Scope

**In scope:**
- All on-board avionics systems (PFD, GPS, ADS-B, ILS, COM, autopilot, EMS)
- All external RF interfaces (ADS-B, GPS, VHF, ILS)
- Maintenance port access (USB / RS-232)
- EFB connectivity (Wi-Fi / Bluetooth)

**Out of scope:**
- Ground infrastructure (ATC systems, GNSS constellation)
- Supply chain / firmware provenance
- Physical theft of the aircraft
- Social engineering of pilots or ATC

## Methodology: STRIDE

STRIDE was developed by Microsoft and is widely used for systematic threat
identification. Each component and data flow is evaluated against all six
threat categories. This produces a complete threat enumeration rather than
relying on analyst intuition alone.

## Risk scoring: DREAD

DREAD scores each threat 1–10 across Damage, Reproducibility,
Exploitability, Affected users, and Discoverability. The average produces
a comparable risk score across all threats, enabling prioritisation.

## Standards mapping

Countermeasures are mapped to RTCA DO-326A (Airworthiness Security Process),
which is the primary cybersecurity standard for new aircraft type certificates
under FAR Part 23 and Part 25. The EASA counterpart is ED-202A.