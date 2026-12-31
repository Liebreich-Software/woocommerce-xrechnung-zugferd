# Changelog

## 1.0.4 — 2026-12-31
- **Fix (P0):** Cleared `BU-Schlüssel` (`""`) on standard DATEV Automatik-Konten (`8400`/`8300` SKR03, `4400`/`4300` SKR04) instead of Vorsteuer keys `9`/`8` (`#REW00305`) in `includes/class-lwer-datev-export.php`.
- **Fix (P0):** Replaced timezone-sensitive `strtotime()`/`gmdate()` calls in `includes/class-lwer-datev-export.php`, `admin/class-lwer-admin.php`, and `includes/class-lwer-xml-generator.php` with `DateTimeImmutable::createFromFormat('!Y-m-d', ..., new DateTimeZone('UTC'))` (`2026-12` -> `20261231`, `2026-12-31 + 14d` -> `2027-01-14`).
- **Fix (P0):** Removed silent `sample_invoice_data()` fallback from `LWER_Admin::load_period_invoices()` so empty periods never pollute real Steuerberater CSV/ZIP exports with fake `Muster Handel GmbH` invoices.
- **Fix (P1):** Mapped `K` (EU IC) to `8125`/`4125` and `AE` (Reverse Charge) to `8336`/`4336` (SKR03/SKR04, not `8195`), aligned SKR04 § 19 default to `4195`, and left numeric EXTF v700 header/amount/account/date fields unquoted.

## 1.0.3 — 2026-12-30
- Fixed PHP 8.3 DATEV EXTF `Belegdatum` formatting bug (`$dm[3].$dm[2]` -> `$dm[2].$dm[1]`, exact `DDMM`, zero `Undefined array key 3` warning) in `includes/class-lwer-datev-export.php`.
- Added `serialize_clean_xml()` using `LIBXML_NONET | LIBXML_NSCLEAN` in `includes/class-lwer-xml-generator.php` to strip redundant inline `xmlns:cbc` declarations on generated UBL 2.1 XML (`6/6` real PHP XMLs verified against live KoSIT `v1.6.3`: `valid=true`, `accepted=true`, `errors=0`).
- Fixed stale test expectation (`147.02` -> `147.42`) in `tests/run_tests.php`.

## 1.0.2 — 2026-12-30
- Pinned the official Liebreich Software production Ed25519 public verification key (`LWER_License::DEFAULT_PUBLIC_KEY_HEX`, matching `https://liebreichsoftware.com/api/v1/pro-license/pubkey`) in `includes/class-lwer-license.php` so paid `LWER1` Pro keys activate out of the box with zero `wp-config.php` edits (preserving `LWER_LICENSE_PUBLIC_KEY_HEX` and filter overrides).

## 1.0.1 — 2026-12-30
- Harmonized in-plugin admin dashboard (`admin/views/dashboard.php`), plan definitions (`includes/class-lwer-license.php`), `readme.txt`, and `PRIVACY_AND_SECURITY.md` to transparent EUR final prices (`199 € / 499 € / 1.199 €/Jahr`, Endpreis gemäß § 19 UStG) pointing directly to `https://liebreichsoftware.com/de/woocommerce-xrechnung-plugin/` for instant offline Ed25519 `LWER1` Pro key activation.

## 1.0.0 — 2026-12-30
- Initial staged release ahead of the January 1, 2027 German B2B E-Rechnung legal mandate.
- Added deterministic XRechnung 3.0.2 (UBL 2.1 Invoice & CreditNote 381) and ZUGFeRD 2.3 / EN 16931 (UN/CEFACT CII) generator (`includes/class-lwer-xml-generator.php`).
- Added exact integer-cent / `bcmath` arithmetic helper (`includes/class-lwer-money.php`).
- Added regular VAT (19%/7%/0%), Reverse Charge (`AE` / `VATEX-EU-AE`), EU Intra-Community (`K` / `VATEX-EU-IC`), and German Kleinunternehmer (`§ 19 UStG` Cat `E` / `VATEX-EU-O` with `Percent=0` & `BT-30`) support.
- Added local PHP EN 16931 pre-flight validator (`includes/class-lwer-validator.php`) with XXE/DTD/`LIBXML_NONET` hardening.
- Added WooCommerce Classic & Block Checkout B2B fields (`includes/class-lwer-checkout.php`) with HPOS compatibility (`custom_order_tables` & `cart_checkout_blocks`).
- Added Pro `"Completed"` email auto-attach with fail-closed validation and `lwer_zugferd_pdf_bytes` PDF/A-3 hook (`includes/class-lwer-email-hook.php`).
- Added Pro DATEV `EXTF` Buchungsstapel CSV + ZIP batch export, CWE-1236 neutralization, SHA-256 + Ed25519 GoBD seal, and keypair overwrite protection (`includes/class-lwer-datev-export.php`).
- Added Freemius MoR adapter + offline Ed25519 `LWER1` license verification (`includes/class-lwer-license.php`).
- Added 4-Persona WP Admin dashboard under **WooCommerce → E-Rechnung** and optional Gutenberg block `liebreich-woo-erechnung/b2b-notice`.
- Added WP.org asset generator (`scripts/generate_wporg_assets.py`), 8 WP.org PNGs, `tests/run_tests.php`, `tests/validate_php_static.py`, `tests/test_js_utils.mjs`, and `tests/test_generated_xml_vs_kosit.py`.
