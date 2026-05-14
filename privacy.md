---
layout: default
title: Privacy Policy — Tant Wallet
---

# Privacy Policy — Tant Wallet

_Last updated: May 14, 2026_

## Overview

Tant Wallet is a personal-use application developed and used solely by Guillaume Tant and his household (max 2 individuals). It is not a public service and is not offered to third parties. This privacy policy describes how data is handled within this strictly personal context.

## Data Collected

The application accesses banking data through Enable Banking's Account Information Service (AIS), strictly limited to the account holder's own accounts (restricted production mode). Data accessed:

- Account identifiers (IBAN, account names, BIC)
- Account balances (current and available)
- Transaction history (booked transactions only — up to 24 months)

The user may also enter manual data: assets (real estate, investments, crypto), liabilities (loans), categories, budget allocations, investment plans, and free-form notes.

## Data Storage

All data is stored in a private libSQL/Turso database, hosted on infrastructure controlled by the developer. Access to the application is restricted to the account holders by email-based authentication. No data is shared with third parties beyond the technical providers listed below.

## Data Retention

Data is retained as long as the application is in use. The account holder may request full deletion at any time by contacting the developer at the email address below.

## Third-Party Services

- **Enable Banking** (Tilisy OÜ, Estonia) — Account Information Service provider. Banking credentials are entered exclusively at the user's bank during Strong Customer Authentication (SCA). The application never sees, stores, or transmits banking credentials. See: <https://enablebanking.com/legal/>
- **Anthropic** (Claude API) — used for automated transaction categorization, investment plan generation and analysis. Transactions are sent to Anthropic in pseudonymized form (payee + amount + category context). No banking credentials, IBANs, or identifying personal information are shared.
- **Vercel** (Vercel Inc., USA) — application hosting (when deployed).
- **Turso** (ChiselStrike Inc., USA) — managed libSQL database hosting (when deployed).

## Security

Data in transit uses HTTPS. Authentication uses cryptographically secure tokens (JWT). The application does not store passwords in plaintext (bcrypt hash) and supports re-authentication every 90 days as mandated by PSD2 regulation.

## Rights (GDPR)

As account holders under European data protection law (GDPR), the users (the developer and their household) have full rights of access, rectification, portability, and deletion over their own data. They may exercise these rights at any time directly within the application or by contacting the developer.

## Contact

Guillaume Tant — claude@releafcarbon.com
