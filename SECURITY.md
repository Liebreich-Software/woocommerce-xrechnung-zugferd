# Security Policy — `Liebreich XRechnung & ZUGFeRD 2.3 for WooCommerce`

## Local-First Security Architecture
- **100% local PHP execution (`DOMDocument`):** Zero outbound HTTP calls, zero external CDNs, and zero telemetry in the Free Core plugin.
- **XML & Spreadsheet Hardening:** Strict `LIBXML_NONET`, DTD/XXE rejection (`<!DOCTYPE` / `<!ENTITY` blocked), `2 MiB` XML input cap, exact integer-cent arithmetic (`LWER_Money`), and CWE-1236 formula-injection neutralization on DATEV CSV exports.
- **WordPress Hardening:** Strict `ABSPATH` guards, capability checks (`manage_woocommerce` / `manage_options`), CSRF nonces, output escaping, and HPOS-safe order metadata APIs.

## Reporting a Vulnerability
Email `support@liebreichsoftware.com` with subject `[SECURITY] woocommerce-xrechnung-zugferd`.
Please do not disclose unpatched vulnerabilities publicly in GitHub Issues.
Target initial acknowledgement: within 2 business days (Mon–Fri, CET/CEST).
