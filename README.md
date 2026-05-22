# Dodeez Privacy Policy

**Last updated: 23 May 2026**

Dodeez ("Dodeez", "we", "us") is an iOS app that helps you save food places you find online or in person, pin them on a map, and revisit them later. This policy explains what data we collect, why, where it goes, and the choices you have.

We've tried to keep this short and in plain English. If anything is unclear, email us: **nessine69@gmail.com**.

---

## 1. Who we are

Dodeez is operated by **Lim Zi Quan**, an individual developer based in **Malaysia**. You can reach us at **nessine69@gmail.com**.

## 2. The short version

| What we do | What we collect |
|---|---|
| Let you sign in | Email address (via magic link) |
| Show you on a map | Your device's location (only while the app is open; never stored or sent to our servers) |
| Save places you bookmark | The URLs, captions, place names, addresses, and notes you save |
| Sync your saves across devices | A user ID and the data above, stored in our database |
| Identify the place from a shared link | Public content from that link (caption text), processed by an AI service |
| Suggest a likely location | The place name and address, sent to Google Places |
| Group features (Journeys) | Data you share with members of a Journey |

We do **not** collect advertising IDs, track you across other apps or websites, sell your data, or use it to train AI models.

## 3. Data we collect

### a) On your device
- Saved places, journeys, and notification preferences are stored locally in your device's app storage.
- This data stays on your device unless you sign in, in which case it's also synced to our servers.

### b) When you sign in
- **Email address** — used only to send you a magic link (one-time sign-in code). We do not send marketing emails.
- **Anonymous identifier** — when you first open the app, we create an anonymous session ID so you can save places before signing in. If you later sign in, your saves are linked to your account.

### c) When you use the app
- **Approximate or precise device location** — only when you have the app open and you've granted location permission. We use this to show your position on the map next to your saves. Your location is processed on your device only — it is not transmitted to us or any third party and is not stored.
- **Profile info** — an optional display name, avatar color, "vibes" you choose, and optionally your home country (selected from a list). None of this is required.
- **Places you save** — the URL you shared, captions, place name, address, coordinates of the place (not your location), photos from the original link, your personal notes, tags, whether you've visited, status (active/archived).
- **Journeys & group activity** — when you join or create a Journey, members of that Journey can see profiles, places, votes, and reactions you contribute to it. This is enforced by access rules on our database.

### d) Push notifications
- If you grant permission, we send local reminders (e.g. "Did you enjoy that place?" 15 minutes after a check-in) and notifications when a vote opens in a Journey you're part of. Notification bodies may contain a place or journey name. They do not contain your email.

### e) What we do **not** collect
- No camera, photos, microphone, or contacts access.
- No advertising identifiers (IDFA).
- No analytics or behavior tracking.
- No crash reporting that sends your data to third parties.

## 4. Third-party services we share data with

To make Dodeez work, we send limited data to the following services. None of them sell your data or use it for advertising.

| Service | Purpose | What we send |
|---|---|---|
| **Supabase** (Singapore region) | Authentication, database, file storage | Email, user ID, all data you save |
| **Google Places API** | Look up real-world place names and addresses | A text query (e.g. "Le Pho Hanoi, Bukit Bintang") and optionally coordinates of a place |
| **Groq** (AI inference) | Read a shared post's caption and extract the most likely place name | Just the caption text from the public link you shared. No user identity is sent. Model: `llama-3.1-8b-instant`. Groq does not store this content beyond the duration of the request and does not use it to train models. |
| **Instagram / Threads / TikTok / YouTube** | Fetch publicly available metadata (title, thumbnail) from links you share | A request to their public oEmbed / metadata endpoints. No personal data. |
| **OpenFreeMap** (`tiles.openfreemap.org`) | Render map tiles | Standard tile requests containing the coordinates of the map area you're viewing. OpenFreeMap is an open-source, no-account-required tile service and does not transmit user identity or account data. |
| **Apple Push Notification service** | Deliver notifications | Notification payload as described above |

## 5. Where your data is stored

- **On your device:** in iOS app storage and Keychain.
- **In our database:** Supabase project hosted in Singapore (region `ap-southeast-1`).

## 6. How long we keep your data

- Saved places and journeys: until you delete them or delete your account.
- Voting sessions: closed automatically after expiry.
- Authentication sessions: until you sign out.

## 7. Your rights and choices

- **See your data:** It's all visible in the app.
- **Delete a saved place or journey:** Use the in-app controls.
- **Delete your account:** Go to **Me → Delete Account** in the app. This permanently removes your profile, saves, journeys, votes, reactions, and all related data from our servers. You'll be returned to a fresh guest state with no connection to your previous identity.
- **Revoke location or notifications:** Use iOS Settings → Dodeez.
- **Email us** at nessine69@gmail.com with any other request, including export of your data.

Under Malaysia's **Personal Data Protection Act 2010 (PDPA)**, you have the right to access, correct, and limit the processing of your personal data. If you are in the EU, UK, California, or other regions with privacy laws, you have additional rights (access, rectification, erasure, portability, objection, and lodging complaints with a regulator). Contact us to exercise any of them.

## 8. Children

Dodeez is not intended for children under 13. We do not knowingly collect data from anyone under 13. If you believe a child has provided us data, email us and we will delete it.

## 9. Security

Data in transit is encrypted using HTTPS/TLS. Passwords are not stored — we use one-time magic-link authentication. Database access is restricted by row-level security so users can only read their own data (and data explicitly shared via Journeys).

## 10. Changes to this policy

If we make material changes, we will update the "Last updated" date and, where appropriate, notify you in the app.

## 11. Contact

Email: **nessine69@gmail.com**
Operator: Lim Zi Quan (individual), Malaysia