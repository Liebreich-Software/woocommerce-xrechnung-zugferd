# Datenschutz & Sicherheit — `Liebreich XRechnung & ZUGFeRD 2.3 für WooCommerce`

## 1. 100 % lokale Verarbeitung (Zero-Egress Free Core)
- Die freie Version (GPLv2+) verarbeitet alle Bestell-, Kunden- und Rechnungsdaten ausschließlich lokal in der PHP-Laufzeit Ihres eigenen WordPress-Servers (`DOMDocument`).
- Es erfolgen **keine** externen HTTP-Aufrufe, **keine** Einbindung von Drittanbieter-CDNs oder Google Fonts und **keine** Telemetrie.

## 2. Sicherheitsarchitektur
- **XXE- & DTD-Schutz:** Der integrierte Pre-Flight-Validator erzwingt `LIBXML_NONET`, blockiert `<!DOCTYPE` / `<!ENTITY` vor dem Parsen und begrenzt Eingaben strikt auf `<= 2 MiB`.
- **CWE-1236 Formelschutz:** Sämtliche CSV-/DATEV-`EXTF`-Zellen neutralisieren Excel-/Calc-Formelpräfixe (`=`, `+`, `-`, `@`, `|`, Steuerzeichen, BOM/NBSP).
- **WordPress-Härtung:** Durchgängige `ABSPATH`-Prüfungen, Capability-Prüfungen (`manage_woocommerce` / `manage_options`), CSRF-Nonces, striktes Escaping und HPOS-konforme Order-Meta-APIs.
- **Offline Ed25519-Lizenzprüfung:** Optionale Pro-Lizenzen (`Site Pro 199 €/Jahr`, `Agency 10-Site 499 €/Jahr`, `Agency 50-Site 1.199 €/Jahr` — Endpreise gemäß `§ 19 UStG`) unterstützen eine rein lokale Offline-Aktivierung über Ed25519 (`ext-sodium`) ohne Cloud-Account.

## 3. Kontakt & Rechtshinweis
Support & Sicherheitsmeldungen: `support@liebreichsoftware.com` · Datenschutzerklärung: https://liebreichsoftware.com/de/datenschutz/  
Rein technisches Software-Werkzeug — keine Rechts- oder Steuerberatung (`§ 2 RDG`).
