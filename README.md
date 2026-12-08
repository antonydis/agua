# Agua — Daily Water Tracker

A lightweight, local-first hydration tracker for your bottle, with optional NFC shortcuts. No account or backend.

## V1.3 (development preview)

- Two-step optional personalization; editable suggested goal and inline scientific explanation.
- One-tap bottle logging, duplicate-tap protection, undo and non-blocking goal feedback.
- Weekly history with consistent calendar-period statistics, historical goals and day editing.
- Three customizable quick amounts and configurable reminder hours/inactivity interval.
- Versioned JSON backups with validation and entry timestamps, compatible with earlier exports within supported ranges.
- Install action in Settings with platform-specific fallback instructions, standalone icon and safe-area support.
- Non-blocking 7, 30 and 100 consecutive goal-day milestones, awarded once and included in backups.
- Offline app shell after a successful online visit and service-worker installation.

## Hydration estimate

The optional calculator uses the water turnover model of Yamada et al., Science (2022), DOI: 10.1126/science.abm8668. It assumes 20°C, 50% humidity, sea level, high-HDI setting and non-athlete status, then estimates beverages using 85% intake contribution and an assumed 30% food contribution. These are approximate assumptions, not a clinically validated plain-water prescription. The result is editable. Skipping personalization proposes 2 L as a practical starting value, not a medical recommendation. Other beverages, food, exercise, climate and health affect needs. Not intended for minors, pregnancy, lactation or fluid restrictions.

## Usage

Deploy the static files to GitHub Pages over HTTPS. Write the deployed URL to an NFC tag on your bottle. Open the URL and confirm your bottle with one tap; scanning alone never logs water.

## Data and privacy

Data stays in browser localStorage. Existing historical days are assigned the goal available at migration because older versions did not record historical goals. Export a backup before clearing browser data or switching devices. Import replaces existing data after confirmation. No cross-device synchronization. Browser notifications are best effort: the app checks every five minutes when active; background checks only notify if a live client can verify state. Fully closed reminders are not guaranteed.

## Files

- index.html: interface and local data logic
- manifest.json: PWA manifest
- service-worker.js: offline cache and best-effort reminders

## Validation checklist before release

Test fresh setup and existing data migration; duplicate taps and undo; offline reopening after first online load; weekly and longer date filters; editing an unlogged past day; personalized quick buttons and reminder schedule; valid and invalid backup imports; Android and iOS PWA/NFC behavior. Browser/device validation is required before production deployment.

MIT license.

## Cloudflare Pages deployment

Connect this GitHub repository in Cloudflare Pages, set the production branch to main, framework preset None, no build command and output directory ".". Enable preview deployments for development branches. Cloudflare also recommends Workers Builds for new Git-connected projects. Keep the existing GitHub Pages origin available for exports during migration. Browser storage and installed PWAs are origin-specific; users must export/import and reinstall on the new origin, and update NFC URLs. Do not merge until browser and mobile validation is complete.
