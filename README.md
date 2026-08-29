# NorthBank

Development banking prototype using React and an Express API. It stores data locally in `data/db.json` (created on first API start).

## Run locally

1. Copy `.env.example` to `.env` and set a unique `JWT_SECRET`.
2. In one terminal, run `npm.cmd run server`.
3. In a second terminal, run `npm.cmd run dev`.

The seeded administrator login is `admin@northbank.test` with password `Admin123!`. Change or remove this account before any non-development use.

New development accounts receive a $1,000 opening balance so transfers and withdrawals can be tested.

This project is a development demonstration, not production banking software. Production use requires a real database, secret management, HTTPS, rate limiting, audit logging, validation hardening, monitoring, and financial/compliance controls.
# Project-3
