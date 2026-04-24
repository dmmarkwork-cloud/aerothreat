# Aviation Threat Model — Light Two-Seat Piston Aircraft

A structured cybersecurity threat model applying STRIDE and DREAD to all
avionics systems and external interfaces of a FAR Part 23 light aircraft.
Built by an aeronautical engineer learning cybersecurity — combining aircraft
systems domain knowledge with security methodology from DO-326A.

---

## Why this matters

General aviation aircraft operate systems that are fundamentally unauthenticated:

- **GPS** — civil L1 has no signal authentication; spoofing demonstrated with $300 SDR
- **ADS-B** — no message integrity; ghost aircraft injection documented at Black Hat 2012
- **VHF** — analog voice with no authentication; ATC impersonation is documented threat
- **Maintenance ports** — typically no software access control once physical access gained

New aircraft certified under FAR Part 23/25 must now comply with RTCA DO-326A.
This project applies that framework to a light aircraft to demonstrate systematic
security analysis at the intersection of aeronautical and cybersecurity engineering.

---

## Aircraft under analysis

| Parameter | Value |
|-----------|-------|
| Type | Low-wing monoplane, fixed tricycle gear |
| Engine | 180 hp piston (IO-360 class) |
| Crew | 1–2 |
| Certification | FAR Part 23 Normal |
| Avionics | Glass PFD, GPS/WAAS, ADS-B Out/In, ILS, autopilot |

---

## Threat model summary

| | |
|-|-|
| Total threats | 15 |
| High / Critical | 9 |
| Medium | 6 |
| Systems analysed | 5 |
| Countermeasures | 4 |
| Standards referenced | DO-326A, DO-356A, ICAO Annex 17, EASA CS-CYB |

### Top threats by DREAD score

| Rank | Threat | Score |
|------|--------|-------|
| 1 | ADS-B ICAO cloning | 7.8 |
| 2 | Ghost aircraft injection | 7.4 |
| 3 | ATC voice impersonation | 7.2 |
| 4 | ADS-B tracking / disclosure | 7.0 |
| 5 | GPS jamming | 6.8 |

---

## Security+ concepts demonstrated

| Domain | Concepts |
|--------|---------|
| Threats & vulnerabilities | Spoofing, tampering, DoS, info disclosure |
| Security architecture | Trust boundaries, attack surfaces, DFD |
| Risk management | DREAD scoring, residual risk, countermeasure selection |
| Security frameworks | DO-326A, NIST CSF mapping |
| Threat actor profiling | Motivation, capability, target selection |

---

## Key findings

The most critical structural finding is the **complete absence of authentication
on every external RF interface** used by general aviation aircraft. GPS, ADS-B,
VHF, and ILS were all designed before adversarial radio capabilities were
accessible to non-state actors. The threat model quantifies the resulting exposure
and maps available countermeasures to each threat.

The maintenance port represents a separate risk: physical access is required,
but once achieved there is no software-layer barrier to full avionics access
on most certified general aviation equipment.

---

## References

- RTCA DO-326A — Airworthiness Security Process (2018)
- RTCA DO-356A — Airworthiness Security Methods (2018)
- FAA AC 119-1 — Aircraft Network Security (free, faa.gov)
- EASA CS-CYB — Cybersecurity Certification Specifications (2023, free, easa.europa.eu)
- Costin & Francillon — Ghost in the Air(Traffic), Black Hat USA 2012
- Schäfer, Lenders & Martinovic — Experimental Analysis of Attacks on Next
  Generation Air Traffic Communication, ACNS 2013
- Humphreys et al. — Assessing the Spoofing Threat, ION GNSS 2012

---

## Author

Mark Lorenz Yamanaka — Aeronautical Engineer | Cybersecurity (Security+ candidate)
GitHub: [handle] | LinkedIn: [[profile](https://www.linkedin.com/in/mark-lorenz-yamanaka-6161a3210/)]