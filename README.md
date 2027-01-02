# Liebreich XRechnung 3.0.2 & ZUGFeRD 2.3 für WooCommerce

<p align="center">
  <img src="docs/screenshots/icon-256x256.png" alt="Liebreich XRechnung & ZUGFeRD 2.3 für WooCommerce" width="96" />
</p>

**100 % lokales WordPress- & WooCommerce-Plugin für die deutsche B2B-E-Rechnungspflicht ab `01.01.2027` — XRechnung 3.0.2 (UBL 2.1), ZUGFeRD 2.3 / EN 16931 (CII), `§ 19 UStG`, HPOS, Block Checkout & optionaler DATEV `EXTF` Export. Kein Cloud-Zwang, keine SaaS-Steuer.**

- **Deutsche Produktseite & Funktionsübersicht:** https://liebreichsoftware.com/de/woocommerce-xrechnung-plugin/
- **Kostenloser Live KoSIT v1.6.3 Prüfservice (RAM-only, 0 Speicherung):** https://liebreichsoftware.com/tools/de/xrechnung-zugferd-pruefen/
- **CI/CD Companion GitHub Action (`@v1`):** [Liebreich-Software/xrechnung-en16931-action](https://github.com/Liebreich-Software/xrechnung-en16931-action)

![Liebreich WooCommerce XRechnung 3.0.2 & ZUGFeRD 2.3 Admin UI](docs/screenshots/screenshot-1.png)

---

## Sofort installieren (`v1.0.4` Free Core · `0 €` · GPLv2+)

Laden Sie das signierte/geprüfte WordPress-Plugin-Archiv direkt aus [GitHub Releases](https://github.com/Liebreich-Software/woocommerce-xrechnung-zugferd/releases/tag/v1.0.4):

1. **ZIP laden:** [`liebreich-woo-erechnung-1.0.4.zip`](https://github.com/Liebreich-Software/woocommerce-xrechnung-zugferd/releases/download/v1.0.4/liebreich-woo-erechnung-1.0.4.zip) (+ [`SHA256SUMS.txt`](https://github.com/Liebreich-Software/woocommerce-xrechnung-zugferd/releases/download/v1.0.4/SHA256SUMS.txt))
2. **In WordPress hochladen:** **Plugins → Neues Plugin hinzufügen → Plugin hochladen** → ZIP auswählen → **Jetzt installieren** → **Aktivieren**
3. **In 60 Sekunden einrichten:** **WooCommerce → E-Rechnung** → Verkäuferprofil ausfüllen (Regelbesteuerung oder Kleinunternehmer `§ 19 UStG`) → **XML Test & Orders** testen. Optionaler Pro-`LWER1`-Lizenzschlüssel aktiviert sofort offline ohne `wp-config.php`-Änderung.

```bash
curl -fsSLO https://github.com/Liebreich-Software/woocommerce-xrechnung-zugferd/releases/download/v1.0.4/liebreich-woo-erechnung-1.0.4.zip
curl -fsSLO https://github.com/Liebreich-Software/woocommerce-xrechnung-zugferd/releases/download/v1.0.4/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

*Anforderungen: PHP >= 8.1 (`ext-dom`), WordPress >= 6.2 (getestet bis `7.2`), WooCommerce >= 8.0 (getestet bis `11.4`, HPOS & Block Checkout deklariert).*

---

## Verifizierte KoSIT `v1.6.3` Prüfmatrix (`10/10` Gültig · `5/5` RED-Tests)

| Geprüftes Szenario | Format | KoSIT `v1.6.3` Ergebnis | Details |
|---|---|---|---|
| Standard `19 %` & Gemischt `19 % / 7 %` + Versand / Rabatt | UBL 2.1 & CII | **`valid=True · msgs=0`** | Exakte Integer-Cent-/bcmath-Mathematik, `BG-20/21`, `BT-72` |
| **Kleinunternehmer (`§ 19 UStG`)** | UBL 2.1 & CII | **`valid=True · msgs=0`** | `Cat E`, `VATEX-EU-O`, `Percent=0` (`BR-E-05`), `BT-30` (`BR-CO-26`) |
| **EU-Innergemeinschaftlich (`Cat K`) & Reverse Charge (`Cat AE`)** | UBL 2.1 & CII | **`valid=True · msgs=0`** | Inkl. `BG-15` Lieferadresse |
| **Gutschrift (CreditNote Typ `381`)** | UBL 2.1 | **`valid=True · msgs=0`** | Deterministische Storno-/Korrektur-Struktur |
| **5 absichtliche Fehler-Mutationen (RED-Tests)** | Lokal + KoSIT | **`5/5` abgefangen** | `BR-CO-15`, `BR-DE-15`, `BR-CO-26`, `PEPPOL-R008`, `UNCL-REC20`, XXE/DTD-Sperre |

---

## Screenshots

| 1-Klick XML-Selbsttest & HPOS-Bestellliste | RAM-Only Eingangsrechnungs-Prüfer |
|---|---|
| ![XML Test und Bestellungen](docs/screenshots/screenshot-2.png) | ![Eingangsrechnungs-Prüfer](docs/screenshots/screenshot-3.png) |

![DATEV EXTF Buchungsstapel & Ed25519 GoBD-Siegel](docs/screenshots/screenshot-4.png)

---

## Lizenz & optionale Pro-Erweiterung (Endpreise gemäß `§ 19 UStG`)

Alle Direktpreise von Liebreich Software sind **Endpreise in Euro gemäß § 19 UStG** (Steuerbefreiung für Kleinunternehmer — keine Umsatzsteuer ausgewiesen):

| Edition | Preis (`§ 19 UStG`) | Enthaltene Funktionen |
|---|---:|---|
| **Free Core (GPLv2+)** | **`0 €` dauerhaft** | Lokale XRechnung 3.0.2 (UBL 2.1) & ZUGFeRD 2.3 (CII) XML-Generierung, `§ 19 UStG`, `Cat K`/`AE`, Gutschrift `381`, Classic + Block Checkout B2B-Felder (`Leitweg-ID`, `USt-IdNr.`), lokaler EN-16931-Pre-Flight-Validator |
| **Site Pro** | **`199 € / Jahr`** | Alles aus Free Core + **DATEV `EXTF v700/21` Buchungsstapel CSV/ZIP** (CWE-1236-geschützt), automatischer E-Mail-Anhang (fail-closed bei Validierungsfehler), `lwer_zugferd_pdf_bytes` PDF/A-3-Hook, RAM-only Eingangs-XML-Prüfer, **Ed25519 GoBD-Siegel** |
| **Agency 10-Site** | **`499 € / Jahr`** | Alle Pro-Funktionen für bis zu 10 Kunden-Shops + Offline-Ed25519-Lizenzprüfung (`LWER1`) |
| **Agency 50-Site** | **`1.199 € / Jahr`** | Alle Pro-Funktionen für bis zu 50 Shops + direkter technischer Support |

---

## Sicherheit, Datenschutz & Rechtshinweis

- **100 % lokal (`0` Cloud-Upload):** Keine Übertragung von Bestell- oder Rechnungsdaten an externe Server, keine Tracking-Scripts, keine externen CDNs. Details in [PRIVACY_AND_SECURITY.md](PRIVACY_AND_SECURITY.md) & [SECURITY.md](SECURITY.md).
- **Bug-Reports & Funktionswünsche:** [GitHub Issues](https://github.com/Liebreich-Software/woocommerce-xrechnung-zugferd/issues) oder `support@liebreichsoftware.com`.
- **Rechtshinweis (`§ 2 RDG`):** Deterministisches technisches Software-Werkzeug. Keine Rechts- oder Steuerberatung (`§ 2 RDG` / StBerG); ersetzt weder den amtlichen KoSIT-Validator noch Ihren Steuerberater.
---

## Enterprise-Sicherheitsnachweise, Zero-Egress-Trust-Pack & Agentur-Partner-Kit

Für IT-Security-, Einkaufs- oder Agentur-Freigaben stehen alle Nachweise direkt als 1-Klick-Download bereit:

- **1-Seiten Zero-Egress-Sicherheits- & DSGVO-AVV-Nachweis (PDF):** [liebreich-zero-egress-security-avv-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-zero-egress-security-avv-2027.pdf)
- **2-Seiten Enterprise CAIQ-Lite v4.0.3 (PDF):** [liebreich-enterprise-caiq-lite-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-enterprise-caiq-lite-2027.pdf)
- **CycloneDX 1.5 SBOM-Index — 40 Artefakte (JSON):** [liebreich-sbom-index-2027.json](https://liebreichsoftware.com/assets/docs/liebreich-sbom-index-2027.json)
- **1-Seiten B2B2B Agentur-, ERP- & White-Label-Partner-Kit (PDF):** [liebreich-b2b2b-agency-api-partner-kit-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-b2b2b-agency-api-partner-kit-2027.pdf)
- **Security-Policy & direkter Support:** [SECURITY.md](SECURITY.md) · `support@liebreichsoftware.com` · [liebreichsoftware.com/security.html](https://liebreichsoftware.com/security.html)

© 2027 Liebreich Software · Engineered in Germany (Endpreise gemäß § 19 UStG; keine Rechts- oder Steuerberatung gemäß § 2 RDG / StBerG).

- **Empirische KoSIT v1.6.3 Validator-Benchmark-Studie (`XPTY0004` & Blindspots):** [liebreichsoftware.com/studien/kosit-xrechnung-2027-validator-benchmark/](https://liebreichsoftware.com/studien/kosit-xrechnung-2027-validator-benchmark/)
