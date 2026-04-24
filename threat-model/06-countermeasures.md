# Countermeasures

## CM-01: Galileo OSNMA / GPS authentication

**Mitigates:** T-01 (GPS spoofing)
**DO-326A ref:** Section 5.4 — Security Controls Commensurate with Safety Effects

Galileo Open Service Navigation Message Authentication (OSNMA) provides
cryptographic authentication of GNSS navigation messages using a public-key
scheme. Receivers that implement OSNMA can verify that navigation messages
originate from genuine Galileo satellites and detect spoofed signals.

GPS L1C (next-generation civil signal on GPS Block III satellites) provides
similar functionality. FAA and EASA consider GNSS authentication a Tier 1
mitigation for navigation spoofing.

**Implementation:** Requires receiver firmware or hardware update. Available
now in Galileo. GPS L1C limited deployment ongoing.

**Residual risk after CM-01:** T-01 reduced from HIGH to MEDIUM.

---

## CM-02: MLAT cross-validation for ADS-B

**Mitigates:** T-05 (ICAO cloning), T-07 (ghost aircraft injection)

Multilateration (MLAT) independently determines aircraft position by
time-difference-of-arrival measurement across multiple ground receivers.
MLAT-derived position can be compared with ADS-B-reported position.
Discrepancy of >0.5 nm flags the ADS-B data as potentially spoofed.

MLAT is already deployed at major airports by EUROCONTROL and the FAA.
ATC systems that integrate MLAT/ADS-B cross-validation can alert controllers
to possible spoofing before it causes a conflict.

**Residual risk after CM-02:** T-05 and T-07 reduced from HIGH to MEDIUM
at airports with MLAT coverage.

---

## CM-03: Maintenance port access control

**Mitigates:** T-09 (EoP), T-10 (NavDB tampering), T-11 (repudiation)
**DO-326A ref:** Section 6.3 — Maintenance Security

Four layered controls:
1. Physical port lock — hardware dongle required before USB is electrically active
2. PIN or certificate challenge — avionics challenge maintenance laptop on connection
3. Audit log — all sessions logged with timestamp, technician ID, actions summary
4. Database signature verification — NavDB uploads rejected unless signed by
   manufacturer's private key (verified against embedded public key)

**Implementation status:** Some Garmin G1000 NXi products include NavDB integrity
checks. PIN-based maintenance access in some Honeywell products. DO-326A mandates
these controls for new type certificates.

**Residual risk after CM-03:** T-09, T-10 reduced to LOW. T-11 to LOW.

---

## CM-04: EFB security hardening

**Mitigates:** T-14 (rogue AP), T-15 (EFB data disclosure)
**DO-326A ref:** Section 7.1 — Operational Security

1. EFB connects only to known avionics bridge (Bluetooth MAC address whitelist)
2. Aviation apps implement certificate pinning on avionics data connections
3. Full device encryption enabled (iOS default, enforce on Android)
4. Flight data retention policy: auto-delete after 30 days
5. Avionics treated as output-only to EFB — EFB cannot send commands to avionics

**Residual risk after CM-04:** T-14 and T-15 reduced from MEDIUM to LOW.

---

## Countermeasure vs threat matrix

| Threat | CM-01 | CM-02 | CM-03 | CM-04 | After controls |
|--------|-------|-------|-------|-------|----------------|
| T-01 GPS spoofing | ✓ | | | | Medium |
| T-03 GPS jamming | partial | | | | High (no solution) |
| T-05 ICAO cloning | | ✓ | | | Medium |
| T-07 Ghost aircraft | | ✓ | | | Medium |
| T-09 Maintenance EoP | | | ✓ | | Low |
| T-10 NavDB tamper | | | ✓ | | Low |
| T-11 Repudiation | | | ✓ | | Low |
| T-14 Rogue EFB AP | | | | ✓ | Low |
| T-15 EFB disclosure | | | | ✓ | Low |