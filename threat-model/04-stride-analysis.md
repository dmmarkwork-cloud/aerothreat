# STRIDE Analysis

## GPS / GNSS navigation

| ID | STRIDE | Threat description | Existing controls | Residual risk |
|----|--------|--------------------|------------------|---------------|
| T-01 | **Spoofing** | Attacker transmits counterfeit GPS signals at higher power than genuine satellite signals. Receiver locks to false position. Aircraft navigates to wrong location while PFD displays plausible data. Research demonstrates this attack with ~$300 of SDR hardware. | Civil GPS L1 carries no authentication. RAIM detects some inconsistencies but not sophisticated meaconing. Galileo OSNMA (in development) would provide cryptographic authentication. | HIGH |
| T-02 | **Tampering** | Attacker with maintenance port access uploads modified almanac or waypoint data to GPS receiver. Navigation to a named waypoint routes to wrong position. | No cryptographic integrity check on stored GPS data in most GA receivers. Requires maintenance port access. | MEDIUM |
| T-03 | **Denial of service** | GPS jammer (commercially available as "privacy devices", ~$30–$300) transmits wideband noise on 1575.42 MHz, causing receiver loss of lock. PFD displays GPS FAIL. | No inherent jam resistance in civil GPS. Pilot trained to revert to raw VOR/ILS and dead reckoning. AIM procedures for GNSS unreliability. | HIGH |
| T-04 | **Tampering (bus)** | Attacker with ARINC 429 bus access (via maintenance port) injects false position data between GPS output and autopilot input. Autopilot follows injected track while GPS still displays correct data on PFD (if PFD reads from separate bus tap). | ARINC 429 is unidirectional — physical access to bus required. No message authentication on bus. | MEDIUM |

---

## ADS-B system

| ID | STRIDE | Threat description | Existing controls | Residual risk |
|----|--------|--------------------|------------------|---------------|
| T-05 | **Spoofing** | Attacker clones this aircraft's 24-bit ICAO address and transmits from a different location. Creates duplicate aircraft on ATC secondary radar display and TCAS. ATC may issue conflicting clearances. Published by Costin & Francillon (Black Hat 2012). | No authentication on ADS-B. ICAO addresses unique but not cryptographically bound to transmitter. MLAT at major airports can triangulate and detect position inconsistency. | HIGH |
| T-06 | **Information disclosure** | Every flight, aircraft broadcasts ICAO hex, position, altitude, speed, and heading on 1090 MHz. Anyone with an RTL-SDR (~$25) and free software can track this aircraft globally in real time via aggregators (FlightAware, Flightradar24, ADS-B Exchange). Owner's home base, schedule, and routes are exposed. | FAA allows ICAO address randomisation for GA (14 CFR 91.227) in limited cases. No technical barrier to global tracking. Privacy mode on some transponders suppresses callsign. | MEDIUM |
| T-07 | **Spoofing** | Attacker uses GNU Radio and an SDR transmitter to inject phantom aircraft into the ADS-B In traffic picture. TCAS/TAS issues traffic alert for non-existent aircraft. Pilot may manoeuvre dangerously in response, especially in IMC. | No authentication on ADS-B In. TCAS RA uses independent transponder interrogation — a ghost aircraft without a real transponder will not trigger TCAS RA (only advisory). | HIGH |
| T-08 | **Denial of service** | Attacker floods 1090 MHz channel with high-rate ADS-B messages, saturating the ADS-B In receiver decoder. Real traffic disappears from display. | Receiver has hardware decode throughput limit. No channel authentication or rate limiting defined in DO-260B. | MEDIUM |

---

## Maintenance port

| ID | STRIDE | Threat description | Existing controls | Residual risk |
|----|--------|--------------------|------------------|---------------|
| T-09 | **Elevation of privilege** | Attacker with physical access to aircraft connects laptop to USB/RS-232 maintenance port. No authentication challenge presented. Gains read/write access to avionics configuration, navigation databases, and potentially firmware. | Physical access to aircraft required (hangar security). No software-layer access control on most GA avionics maintenance ports. | HIGH |
| T-10 | **Tampering** | Authorised technician (or impersonator) uploads modified navigation database containing incorrect approach procedures, wrong waypoint coordinates, or altered obstacle data. Crew unaware — database version number shows as current. | Most GA avionics accept NavDB uploads without cryptographic signature verification. AIRAC cycle databases not signed in most GA products. Aviation databases from Jeppesen/Garmin are not publicly distributed in signed form. | HIGH |
| T-11 | **Repudiation** | Maintenance actions via port are not logged with technician identity. Sabotage or accidental misconfiguration cannot be attributed to a specific person or session. Paper logbook entry required by regulation, but not cryptographically linked to digital actions performed. | Paper maintenance record required (14 CFR 43.9). Not cryptographically linked. No digital audit log in most GA avionics. | MEDIUM |

---

## VHF communications

| ID | STRIDE | Threat description | Existing controls | Residual risk |
|----|--------|--------------------|------------------|---------------|
| T-12 | **Spoofing** | Attacker transmits on ATC VHF frequency impersonating a controller, issuing false clearances, vectors, or altitude assignments. No voice authentication exists. Documented in ICAO safety reports as a recurring real-world threat. | No technical authentication. Pilot training to query unusual instructions ("verify with ATIS," "say again"). Multiple ATC facilities cross-check clearances for IFR traffic. | HIGH |
| T-13 | **Denial of service** | Attacker transmits on ATC frequency with stuck microphone or deliberate carrier (kerchunk), preventing all communication on that frequency. Affects all aircraft monitoring that frequency. | Pilot procedure: squawk 7600 (NORDO), follow lost comms procedures (14 CFR 91.185). Switch to guard frequency 121.5 MHz. | MEDIUM |

---

## EFB and pilot devices

| ID | STRIDE | Threat description | Existing controls | Residual risk |
|----|--------|--------------------|------------------|---------------|
| T-14 | **Spoofing** | Attacker sets up rogue Wi-Fi AP or Bluetooth device using the same SSID/name as the aircraft's avionics data bridge. Pilot's EFB connects to attacker device, receiving falsified weather, NOTAM, or traffic data. | EFB apps vary widely in security posture. Most do not implement certificate pinning on avionics Bluetooth connections. | MEDIUM |
| T-15 | **Information disclosure** | Unencrypted EFB stores pilot's flight plans, home aerodrome, frequent routes, and trip history. If device is lost or stolen (or iCloud/Google backup is compromised), attacker determines pilot's location patterns, schedule, and habits. | iOS/Android full-device encryption default. iCloud/Google backup encryption. No app-level encryption of flight data in many EFB apps. | MEDIUM |