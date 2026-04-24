\# Aircraft System Overview

## Specifications

| Parameter | Value |
|-----------|-------|
| Type | Light two-seat piston, low-wing monoplane |
| Powerplant | Lycoming IO-360, 180 hp |
| Max cruise | 135 KTAS |
| Range | 650 nm |
| Certification | FAR Part 23 (Normal category) |
| Operations | Private VFR/IFR, flight training |

---

## On-board avionics

| System | Function | Bus / Interface |
|--------|----------|----------------|
| Primary Flight Display (PFD) | Attitude, altitude, airseed | ARINC 429 |
| VHF COM Radio (2x) | Voice comms with ATC | Analog RF | 
| VHF NAV / ILS | ILS approach guidance | Analog RF |
| GPS / WAAS Navigation | Location, approach guidance | ARINC 429 / RS-232 |
| ADS-B Transponder | Position broadcast to ATC | 1090 MHz RF |
| ADS-B Receiver | Traffic awareness | 1090 MHz RF | 
| Audio Panel | Intercom, radio routing | Analog audio bus |
| Engine Monitoring System | EGT, EPR, TIT, FF, oil and fuel presssure | RS-232 / proprietary |
| Emergency Locator Transimitter | Distress beacon | 406 MHz RF | 
| Autopilot | Servo inputs from GPS/ILS | ARINC 429 | 



---

## Data buses

| Bus | Use | Security characteristics |
|-----|-----|--------------------------|
| ARINC 429 | Avionics interconnect | Unidirectional, no authentication |
| RS-232 | Legacy avionics serial | No authentication, plaintext |
| USB (maintenance port) | Ground servicing | Physical access required |
| Wi-Fi / Bluetooth | EFB connectivity | 802.11 / Bluetooth, varies |

---

## External interfaces — the attack surface

Every point where data enters or leaves the aircraft:

1. **ADS-B Out** — continuous 1090 MHz broadcast, no authentication
2. **ADS-B In** — receives traffic data, no message authentication
3. **GPS / GNSS** — civil GPS L1 (1575.42 MHz), no authentication
4. **VHF COM** — analog voice, no data link authentication
5. **ILS** — received passively from ground station
6. **Maintenance port (USB/RS-232)** — physical ground access
7. **EFB (Electronic Flight Bag)** — tablet via Wi-Fi or Bluetooth
8. **ELT** — 406 MHz uplink to COSPAS-SARSAT (authenticated)

---

## Threat actor profiles

| Actor | Motivation | Capability | Likely targets |
|-------|-----------|-----------|----------------|
| Hobbyist / researcher | Curiosity, publication | Low–Medium | ADS-B, GPS |
| Criminal | Tracking high-value individuals | Medium | ADS-B, EFB |
| Malicious insider | Sabotage | Medium–High | Maintenance port |
| State actor | Surveillance, disruption | High | GPS, ADS-B |