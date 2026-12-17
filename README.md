# Gym Companion — MVP prototype

A mobile-first, installable web-app prototype for a beginner-focused fitness subscription product.

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run a local static server, for example:
   - `python -m http.server 8000`
4. Visit `http://localhost:8000`.

A local server is required for service-worker/PWA testing. The app also works as a normal webpage when opened directly, but install/offline features require HTTPS or localhost.

## Included in this prototype
- Beginner goal questionnaire and simple starter workout generation.
- Exercise library with original written instructions.
- Custom workout creation.
- Set-by-set weight and rep logging.
- Workout history, volume totals and body-weight check-ins.
- Manual macro targets and food diary.
- Draft Base/Pro pricing display.
- Responsive mobile layout and basic PWA support.
- Local browser storage for demo data.

## Not yet production-ready
- No real accounts, authentication, cloud sync or multi-device storage.
- No real payment processing; subscription buttons are intentionally disabled.
- Nutrition entries are manually entered; no verified food database, barcode service or micronutrient calculations are connected.
- No AI coaching or generated plans from a validated training rules engine.
- The exercise library is a small illustrative starter set. The visual symbols are abstract placeholders, not exercise animations.
- No backend admin, analytics, automated testing, accessibility audit or security review.

## Data and privacy
Demo information is stored in the browser's `localStorage`. It is not encrypted by this prototype and should not be used for sensitive or real customer information. Clear this site's browser data to remove the demo records.

## Legal and IP notes
- The project source, text, styling and simple icon are newly authored for this prototype.
- No third-party exercise photographs, videos, logos, datasets or app UI assets are bundled.
- The working title "Gym Companion" is provisional only. It has not been cleared as a trademark, company name, domain or app-store name. Do not launch under it until appropriate UKIPO, company-name, domain and relevant international trademark searches have been completed and reviewed.
- Google Fonts are loaded from Google Fonts at runtime. For a fully self-hosted production build, review the applicable font licence and self-host permitted font files, or replace them with a system font stack.
- Do not use third-party datasets, APIs, images, fonts, icons or exercise media unless their licence permits the intended commercial use and attribution/redistribution requirements are met.
- This prototype is not legal advice and cannot guarantee that a future product, brand or business is free from third-party rights claims.

## Before public launch
1. Select and clear a distinct brand name and logo.
2. Replace placeholder exercise visuals with original commissioned/created demonstrations or commercially licensed media with documented rights.
3. Have qualified fitness professionals review the training content and safety wording.
4. Implement UK GDPR-compliant privacy notices, lawful basis, data minimisation, retention, deletion/export, processor agreements and security controls.
5. Draft subscription terms, renewal/cancellation flows, transparent pricing and consumer-law disclosures; review VAT treatment.
6. Integrate secure authentication, database policies, server-side payment webhooks and subscription entitlement checks.
7. Add food-data sources with documented commercial-use rights and clear nutrition-estimate disclaimers.
8. Perform security, accessibility, device/browser and payment testing.

## Suggested next technical phase
Move the demo state into a secure database with authenticated user accounts, then implement server-verified subscriptions and a professionally reviewed exercise/programme data model.