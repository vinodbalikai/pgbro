# PgBro — updated GitHub Pages demo

This package updates the existing `pgbro` static website with:
- Bengaluru and Chennai city filters and locality search
- Sample PG cards with representative photos, monthly rent, deposit, room type, meals and amenities
- Separate filters for single, double, triple and 4+ sharing
- Student visit request form
- Owner dashboard with incoming requests, approve/reject and confirmed visit date/time
- Student dashboard showing full address, Google Maps link and owner contact only after approval
- Owner-side WhatsApp button that opens a pre-filled message to the student's number

## Publish to your existing GitHub repository
1. Download and extract this ZIP.
2. Open https://github.com/vinodbalikai/pgbro
3. Replace the repository-root `index.html`, `app.js`, and `styles.css` with the files in this package, and upload the new `extras.css`.
4. Commit the changes to the `main` branch.
5. GitHub Pages should redeploy at https://vinodbalikai.github.io/pgbro/

Keep all four files (`index.html`, `app.js`, `styles.css`, `extras.css`) in the repository root.

## Important limitations
This is still a **static browser demo**, not a production full-stack application:
- Login is demo-only; it does not securely authenticate users.
- Properties, accounts and requests are stored in the current browser's localStorage. They are not shared between a student's phone and an owner's device.
- Demo listings and addresses are illustrative placeholders. Their photos are representative stock images, not verified photos of those properties. Do not treat sample listings as real PG offers.
- The WhatsApp button opens WhatsApp with a pre-filled message; the owner must review and tap Send.
- A production version needs a hosted Java backend, shared database, secure authentication, owner/student authorization and real owner-submitted listing details.

For sample owner dashboard testing, create/sign in as an Owner using:
- `owner.bengaluru@pgbro.demo`
- `owner.chennai@pgbro.demo`
Any password is accepted in this demo. Student and owner testing must be done in the same browser because storage is local.
