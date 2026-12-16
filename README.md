# GAN Temple Operations

A duty roster web app for the Temple. This is Phase 1: rosters and schedules.

Live: https://gantempleoperations.vercel.app

## Status

This is a working prototype with invented sample people. It is not ready for real use yet:

* Data stays in the browser it was entered in. Nothing is shared between people or devices.
* Sign in runs in the browser, so it does not protect real data.
* Codes are shown on screen. No email or message is sent.

## What it does

* **Sign in:** phone number or email with a password, forgot password with a 6 digit code, and invite codes
* **Rosters:** automatic drafts, four rotation rules, clash and gap checks, Fix all, standby, and publishing
* **Sharing:** PDF, text for WhatsApp, and calendar files
* **People:** teams, adding people to a team or from a roster, Excel and CSV upload, duplicate checks, and merging
* **Calendar:** Hours of Worship, commemorative hours, festivals, and funerals
* **Openings:** volunteers show interest, then are scheduled in turn
* **SOPs:** drafts, approval, versions, and read confirmation
* **Finding things:** search, filters and sorting on every list
* **Errors:** clear messages beside the field or problem, with how to fix it
* **Layouts:** every view as a list or as boxes
* **Setup:** sections, duty areas, posts, backup, and restore

## Try it

Choose a sample account on the sign in page. The password for each is `Temple2027`.

| Role | Sees |
|---|---|
| Temple Leadership | Everything |
| Section head | Their own section |
| Coordinator | Their own duty areas |
| Volunteer | Their own duties, openings, and SOPs |

## Run it

Open `index.html` in a browser. There is nothing to install or build.

The whole app is in `index.html`: styles, screens, and logic. It loads the Inter font from Google Fonts, and jsPDF from cdnjs when a PDF is made. Icons are from Lucide (ISC licence).

## Deploy

Vercel serves the folder as a static site. `vercel.json` asks search engines not to list it.

## Next steps

1. Connect Supabase for shared data, secure sign in, and access rules
2. Send codes by email
3. Add an authenticator app code for Leadership and section heads
4. Phase 2: clock in and repairs

## Privacy

Do not commit real names, phone numbers, speaking plans, or backup files to this repository.
