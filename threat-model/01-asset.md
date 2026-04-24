# Asset Inventory

## Classification

| Class | Definition |
|-------|-----------|
| Safety-critical | Compromise could cause loss of aircraft or life |
| Operationally sensitive | Compromise degrades mission capability |
| Personally sensitive | Contains PII (pilot identity, location history) |
| Integrity-critical | Must not be altered undetected |

## Asset register

| ID | Asset | Location | Class | C | I | A |
|----|-------|----------|-------|---|---|---|
| A-01 | GPS position fix | GPS receiver | Safety-critical | Low | Critical | Critical |
| A-02 | ADS-B traffic picture | ADS-B In | Operational | Low | High | High |
| A-03 | ADS-B Out broadcast | Transponder | Personal | Low | High | High |
| A-04 | ILS deviation signal | NAV receiver | Safety-critical | Low | Critical | Critical |
| A-05 | Autopilot servo commands | Autopilot | Safety-critical | Low | Critical | Critical |
| A-06 | Maintenance port access | Bus bridge | Integrity-critical | High | Critical | Low |
| A-07 | Engine sensor data | EMS | Safety-critical | Low | High | High |
| A-08 | Pilot identity / flight plan | EFB | Personal | High | Medium | Medium |
| A-09 | Aircraft config data | Avionics NVM | Integrity-critical | Medium | Critical | Medium |
| A-10 | VHF COM voice | COM radio | Operational | Medium | Low | High |

C = Confidentiality, I = Integrity, A = Availability