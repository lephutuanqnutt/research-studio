# V4.0 upgrade
Open the full Membership ZIP and read UPGRADE_V4_EN.md. Keep config.js; replace private member-app.html; optionally configure AI Edge Function and secrets. AI is separate from the browser.

# Research Studio V3.2 Membership Edition — administrator deployment
This document is for administrators. Website users should open **User guide** in the workspace for the 12 module-specific guides, or use the guest guide for the three demos.

## Upgrade from V3.1
1. Back up your existing config.js. Replace all public files with V3.2, preserving the existing Supabase URL and publishable/anon key. Do not expose secret/service-role keys.
2. In Supabase Storage, replace studio-members/member-app.html with the new private payload of the same name. Both public and private files must be V3.2. Existing accounts, membership records and cloud workspace tables remain unchanged. No SQL rerun is required if the previous setup works.
3. Under Authentication > URL Configuration, add the English page URL (e.g. https://USERNAME.github.io/research-studio/index-en.html) to allowed redirect URLs, in addition to the root URL.
4. Test both languages as guest and with active, expired and unassigned users. The language selector reloads the runtime; save uploaded files and outputs separately before switching.

## New deployment
1. Create a GitHub repository and upload only the contents of public-site/ to the root (including index.html, index-en.html, all JS/CSS, config, README files and optionally .nojekyll). Never upload the full ZIP or private-content to the public repository.
2. Settings > Pages > Deploy from a branch > main > /(root). Open the Pages URL. The three guest demos require no backend.
3. Create a Supabase project. In SQL Editor, run supabase/setup_membership.sql. Confirm that the studio-members Storage bucket is private and that the membership/workspace RLS policies are enabled.
4. Upload private-content/member-app.html to the root of studio-members, retaining the filename. Do not create a public or signed link.
5. Enable email/password authentication, disable public self-signup, configure the root Pages URL and English page URL under allowed redirects. Set up email delivery for password reset as needed.
6. Copy the project URL and **publishable or legacy anon key** into public-site/config.js; commit the updated file. Never commit service-role or secret keys.
7. Create your admin account in Authentication > Users. Edit supabase/bootstrap_admin.sql to use its actual email and execute in SQL Editor.
8. Create additional email/password users in Authentication > Users; sign in as the admin on the website and open Admin. Find a user, set role, active checkbox, optional expiry/cohort, and save. Share account details privately. Users may change/reset passwords.
9. Test a user without membership, an expired/revoked member, an active member, and an active administrator. Confirm that the first two cannot download private content and that user workspace rows are isolated.
10. Open the user guide in both languages and test file import, JS practice, R templates, R exports, cloud save/load and backup/restore. WebR requires a compatible browser, internet access and available WASM packages. Native RStudio is the fallback where WebR packages cannot run.

## Operating notes
- Membership prevents new unauthorized downloads; it is not DRM. A member who already received the HTML can retain a copy. Account revocation cannot erase downloaded files.
- Account language selection is independent of the stored study progress. R runtime, uploaded files and plot/console outputs are not synchronized. Export them separately.
- On shared computers clear site data after exporting a backup and signing out.
- Do not upload personal data, research secrets or passwords to GitHub. Only send deidentified notes/codebook/scripts to cloud storage where appropriate.
- See README.md for detailed Vietnamese deployment guidance, plus official documentation links.
