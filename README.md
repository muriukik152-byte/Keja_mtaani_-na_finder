# KEJA MTAANI FINDER

A mobile-friendly Kenyan property marketplace starter for rental homes and properties for sale.

## What is included

- Public property search by town/county/neighbourhood, purpose, property type and maximum price.
- Landlord/advertiser registration and sign-in.
- Property submission with optional JPG, PNG or WebP photo (up to 5 MB).
- Advertiser dashboard showing submitted listings and review status.
- Administrator approval/rejection controls.
- SQLite database for users, listings and sessions.

## Requirements

- Node.js 20 or newer (Node 22 recommended).
- npm.

## Run locally

1. Extract this project folder.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env` and set a strong secret and admin password. For example:

   ```env
   PORT=3000
   NODE_ENV=development
   SESSION_SECRET=use-a-long-random-secret-here
   ADMIN_EMAIL=your-admin-email@example.com
   ADMIN_PASSWORD=use-a-strong-password-at-least-12-characters
   ```

5. Start the website:

   ```bash
   npm start
   ```

6. Open `http://localhost:3000` in your browser.

The first start creates the SQLite database in `data/` and the upload folder in `uploads/`. The administrator account is created from `ADMIN_EMAIL` and `ADMIN_PASSWORD` on first startup. Keep `.env`, `data/`, and `uploads/` private and backed up.

## Deploying

Use a Node.js host that supports persistent disk storage. This project stores SQLite data, sessions and uploaded photos on disk, so ephemeral/serverless hosting without a persistent volume is unsuitable unless the database and file storage are migrated to managed services. Set `NODE_ENV=production`, `SESSION_SECRET`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` in the host's environment settings. Use HTTPS.

## Important launch checklist

- Change all example secrets and admin credentials.
- Add a privacy policy, terms of use, moderation/reporting process and contact details.
- Verify advertisers and property ownership before publishing listings.
- Add CSRF protection and stronger production security controls before accepting real users.
- Configure automated database and upload backups.
- Confirm local legal, tax and data-protection requirements.

This is a working starter, not yet a fully audited production marketplace. Payments, identity/property verification, messaging, maps, notifications and advanced admin tools are not included.
