# NorthBank

Development banking prototype using React and an Express API. It stores data locally in `data/db.json` (created on first API start).

## Run locally

1. Copy `.env.example` to `.env` and set a unique `JWT_SECRET`.
2. In one terminal, run `npm.cmd run server`.
3. In a second terminal, run `npm.cmd run dev`.

For a production-style local run, use `npm.cmd run build` followed by `npm.cmd start`, then open `http://localhost:4000`. The API and website are served together, so sign-in will work without a hard-coded `localhost` API address.

## Open on a phone on the same Wi-Fi

Run `npm.cmd run build` and `npm.cmd start`, then find this computer's Wi-Fi IPv4 address with `ipconfig`. On the phone, open `http://YOUR_COMPUTER_IP:4000` (for example, `http://192.168.1.25:4000`). Do not use `localhost` on the phone. Allow Node.js through Windows Firewall if Windows asks.

For development mode, start both `npm.cmd run server` and `npm.cmd run dev`, then use the network URL printed by Vite (usually port `5173`).

If the website and API are deployed separately, set `VITE_API_URL` during the frontend build to the API's public URL with `/api` (for example, `https://api.example.com/api`).

## Deploy to Netlify

This project includes a Netlify Function for the API and uses Netlify Blobs for persistent demo accounts and transactions. In Netlify, import the repository through Git so Netlify can build and deploy both the site and Function. The settings are already in `netlify.toml`: build command `npm run build` and publish directory `dist`.

Before publishing, add a `JWT_SECRET` environment variable in **Project configuration → Environment variables**. Use a long, unique random value and scope it to Functions. Do not put this secret in `netlify.toml` or in the frontend environment.

After the deploy finishes, share the generated `https://your-site.netlify.app` link. The frontend sends requests to `/api`, which Netlify routes to the deployed Function, so it works from any device. Netlify Blobs preserves the prototype data across function restarts and deploys.

The seeded administrator login is `admin@northbank.test` with password `Admin123!`. Change or remove this account before any non-development use.

New development accounts receive a $1,000 opening balance so transfers and withdrawals can be tested.

This project is a development demonstration, not production banking software. Production use requires a real database, secret management, HTTPS, rate limiting, audit logging, validation hardening, monitoring, and financial/compliance controls.
# Project-3
# Project-3-1
