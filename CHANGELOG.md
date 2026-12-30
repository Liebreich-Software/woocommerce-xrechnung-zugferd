# Changelog

## 1.0.0 — 2026-12-30
- Erste öffentliche Veröffentlichung für die deutsche B2B-E-Rechnungspflicht ab `01.01.2027`.
- Deterministischer XRechnung 3.0.2 (UBL 2.1 Rechnung & Gutschrift `381`) und ZUGFeRD 2.3 / EN 16931 (UN/CEFACT CII) XML-Generator auf Basis von nativem PHP `DOMDocument`.
- Exakte Integer-Cent-/bcmath-Arithmetik gegen Rundungsabweichungen (`BR-CO-10`–`17`, `BR-S-08`/`09`).
- Unterstützung für Regelbesteuerung (`19 %` / `7 %` / `0 %`), Reverse Charge (`Cat AE`), EU-Innergemeinschaftlich (`Cat K` inkl. `BG-15`) und **Kleinunternehmer (`§ 19 UStG`, `Cat E` / `VATEX-EU-O` / `Percent=0` / `BR-CO-26`)**.
- Lokaler PHP EN-16931-Pre-Flight-Validator (`LIBXML_NONET`, XXE/DTD-Sperre, IBAN Mod-97, `UNCL-REC20`).
- Volle WooCommerce HPOS- (`custom_order_tables`) und Block-Checkout-Kompatibilität inkl. `Leitweg-ID (BT-10)` & `USt-IdNr.`.
- Optionale Pro-Erweiterung: DATEV `EXTF v700/21` Buchungsstapel CSV/ZIP (CWE-1236-geschützt), fail-closed E-Mail-Auto-Anhang, `lwer_zugferd_pdf_bytes` PDF/A-3-Hook, RAM-only Eingangs-XML-Prüfer und Ed25519 GoBD-Siegel.
