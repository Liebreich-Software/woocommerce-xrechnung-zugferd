# Privacy & Security Architecture — Liebreich XRechnung & ZUGFeRD 2.3 for WooCommerce

## 1. Local-First Privacy Guarantee (Zero Cloud SaaS Tax)
- **Zero outbound HTTP requests** in the Free WordPress.org edition (zero cloud XML conversion, zero third-party fonts/CDNs, zero telemetry SDK).
- **All customer PII, order totals, IBANs, and supplier XMLs stay inside your WordPress server RAM/database.**
- Incoming supplier XMLs pasted into the **Incoming XML Inspector** are parsed strictly in RAM and never written to disk or `wp_options`.

## 2. Optional Pro Upgrades (Instant Offline Ed25519 Key — Zero Phone-Home)
- Optional Pro tiers (`Site Pro 199 €/Jahr`, `Agency 10-Site 499 €/Jahr`, `Agency 50-Site 1.199 €/Jahr` — Endpreise gemäß § 19 UStG, keine Ausweisung der Umsatzsteuer) are purchased directly at `https://liebreichsoftware.com/de/woocommerce-xrechnung-plugin/` and activated **100% offline** using Ed25519-signed `LWER1` license keys verified locally in PHP `ext-sodium`.
- The free WordPress.org zip contains zero bundled telemetry or phone-home SDKs.

## 3. Threat Model & Implemented Defenses
| Threat Class | Implemented Defense |
|---|---|
| **XXE / DTD / Entity Expansion Bombs** | `LWER_Validator::validate()` rejects null bytes and `<!DOCTYPE`, `<!ENTITY`, `<!ELEMENT`, `<!ATTLIST`, `<!NOTATION`, and `<?xml-stylesheet` across the entire XML payload, parses strictly with `LIBXML_NONET \| LIBXML_NOERROR \| LIBXML_NOWARNING` (never `LIBXML_NOENT`/`LIBXML_DTDLOAD`), caps XML at `2 MiB`, max `50,000` elements, max depth `64`. |
| **CSV Formula Injection (CWE-1236)** | `LWER_DATEV_Export::sanitize_csv_cell()` neutralizes leading `=`, `+`, `-`, `@`, `\|`, `\t`, `\r`, `\n`, leading ASCII control/whitespace/Unicode NBSP/BOM/zero-width marks (`U+00A0`, `U+FEFF`, `U+200B..U+200F`, `U+2028/2029`), and embedded multiline `\n=` DDE payloads across every DATEV CSV cell. |
| **XML Injection / Empty Tags** | `LWER_XML_Generator` constructs every node via `DOMDocument::createElementNS()` + `createTextNode()` (zero string concatenation) and strips control characters; never emits empty leaf tags (`PEPPOL-EN16931-R008`). |
| **Floating-Point Rounding Drift** | `LWER_Money` performs exact integer-cent / `bcmath` arithmetic for `BR-CO-10/13/14/15/16/17`, `BR-S-08/09`, and DATEV posting lines. |
| **CSRF / Broken Access Control** | All GET download/preview and POST actions require `manage_woocommerce` or `manage_options` and verify nonces via `check_admin_referer()`. |
| **XSS / Content Sniffing / Clickjacking** | Strict `esc_html`, `esc_attr`, `esc_url`, `sanitize_*` in PHP; zero `innerHTML`/`eval` in JS; XML/CSV/ZIP endpoints send `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: no-referrer`, and `Content-Security-Policy: default-src 'none'; frame-ancestors 'self';`. |
| **GoBD Keypair Overwrite on Replay** | `LWER_DATEV_Export::generate_site_keypair()` refuses silent overwrite of an active keypair (`WP_Error('lwer_keypair_exists')`) unless explicit rotation confirmation + dedicated `lwer_rotate_gobd_key` nonce are provided. |
| **Sending Invalid Invoices to Customers** | `LWER_Email_Hook::attach_erechnung_to_email()` runs `LWER_Validator::validate()` first and fails closed — blocks attachment and appends an internal order note on any critical/serious error. |
| **License Bypass** | `LWER_License::verify_offline_key()` fails closed on missing public key, bad format, invalid Ed25519 signature, unknown plan, expiry, or mismatched host binding. |
| **Dirty Uninstall / Data Loss** | All options use `autoload = false`; `uninstall.php` removes only `lwer_*` options/transients and never deletes WooCommerce orders or tax-retention order metadata. |

## 4. Honest Legal & Compliance Disclaimer
This plugin provides deterministic engineering tools only. It does **not** constitute legal or tax advice (**§ 2 RDG** / StBerG) and does **not** replace official **KoSIT Validator** verification or qualified tax counsel (*Steuerberater*). GoBD archive compliance additionally requires appropriate organizational procedures (*Verfahrensdokumentation*) and 8/10-year immutable off-site backup retention.
