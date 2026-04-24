# DREAD Risk Scoring

| ID | Threat (short name) | Damage | Repro | Exploit | Affected | Discover | **Score** | **Rating** |
|----|---------------------|--------|-------|---------|----------|----------|-----------|------------|
| T-01 | GPS position spoofing | 9 | 6 | 6 | 2 | 7 | **6.0** | High |
| T-02 | GPS waypoint tampering | 8 | 3 | 4 | 2 | 3 | **4.0** | Medium |
| T-03 | GPS jamming | 7 | 8 | 8 | 2 | 9 | **6.8** | High |
| T-04 | ARINC 429 injection | 9 | 2 | 3 | 2 | 2 | **3.6** | Medium |
| T-05 | ADS-B ICAO cloning | 6 | 8 | 8 | 8 | 9 | **7.8** | High |
| T-06 | ADS-B tracking / disclosure | 4 | 10 | 10 | 1 | 10 | **7.0** | High |
| T-07 | Ghost aircraft injection | 7 | 8 | 8 | 5 | 9 | **7.4** | High |
| T-08 | ADS-B channel flooding | 5 | 6 | 7 | 5 | 6 | **5.8** | High |
| T-09 | Maintenance port EoP | 9 | 4 | 5 | 2 | 4 | **4.8** | Medium |
| T-10 | NavDB tampering | 10 | 3 | 4 | 2 | 3 | **4.4** | Medium |
| T-11 | Maintenance repudiation | 5 | 7 | 7 | 3 | 5 | **5.4** | High |
| T-12 | ATC voice spoofing | 8 | 7 | 7 | 6 | 8 | **7.2** | High |
| T-13 | COM frequency jamming | 6 | 7 | 8 | 4 | 8 | **6.6** | High |
| T-14 | Rogue EFB access point | 5 | 6 | 6 | 2 | 7 | **5.2** | High |
| T-15 | EFB data disclosure | 4 | 5 | 6 | 1 | 6 | **4.4** | Medium |

## Scoring notes

**T-01 GPS spoofing** — Damage is 9 because a position error fed to an autopilot
during an ILS approach in IMC could be catastrophic. Reproducibility is 6 because
effective spoofing requires careful power control and timing synchronisation, beyond
simple SDR jamming.

**T-05 ADS-B ICAO cloning** — Scores highest (7.8) because the attack is
fully documented in open academic literature (Costin & Francillon, Black Hat
2012), the tools (GNU Radio, open-source ADS-B encoder) are freely available,
and the affected user population includes ATC facilities and other aircraft in the
area — not just the target aircraft.

**T-10 NavDB tampering** — Damage is 10 (catastrophic potential — crew navigates
to wrong position during approach) but reproducibility is only 3 because physical
maintenance port access is required.