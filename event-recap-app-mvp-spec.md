# MVP Feature Specification — Event Recap Video App

**Working name:** TBD
**Document owner:** Randy (randy@freakyrandy.com)
**Date:** June 2026
**Version:** 1.0 — for design and development quotes

---

## 1. The product in one paragraph

After a wedding, trip, party, or weekend together, everyone has photos and videos on their own phones — and nobody ever collects them all. This product fixes that. One person (the **Organizer**) creates an event and gets a share link. Everyone else (the **Contributors**) opens that link on their phone and uploads their photos and videos — **no app install, no account required**. The system automatically selects the best moments, assembles them into a single polished highlight video with licensed music, and sends every contributor a link to watch, share, and download the finished video.

## 2. What we are asking you to quote

- **Designers:** a complete clickable prototype (mobile-first web) covering every screen in Section 5, plus a simple logo/visual identity.
- **Developers:** a working, deployed MVP implementing everything in Sections 5–7, ready for a private beta of ~20 real events.

Please quote a fixed price or an hourly estimate with a total-hours range, a timeline, and what is explicitly excluded. Please also answer the vendor questions in Section 11.

## 3. Guiding principles

1. **Zero friction for contributors.** If a guest has to install an app or create an account to upload, the product fails. The upload experience must work from a link in a text message, on any phone browser.
2. **The output is the product.** A mediocre final video kills the idea. Editing quality (clip selection, pacing, music sync) is the top engineering priority — ahead of feature count.
3. **Web-first MVP.** No native iOS/Android apps in v1. A mobile-responsive web app does everything. Native apps are a later phase.

## 4. User roles

| Role | Description | Needs an account? |
|---|---|---|
| Organizer | Creates the event, shares the link, triggers/approves the final video, pays (post-beta) | Yes (email magic link — no passwords) |
| Contributor | Opens the link, uploads media, receives the finished video | No — identified by name + email/phone they enter once |
| Admin (us) | Internal dashboard to monitor events, rendering jobs, and abuse reports | Yes |

## 5. Core user flows and screens

### Flow A — Organizer creates an event
1. Landing page → "Create an event" → enter email → magic-link sign-in.
2. Create event: event name, date(s), optional cover photo, upload deadline (date/time), optional welcome message to contributors.
3. Event created → share screen: short link (e.g. `app.com/e/ab3xk9`) + QR code + native share sheet (text/WhatsApp/email).
4. Organizer dashboard for the event: contributor count, media count, time remaining until deadline, "close uploads & make the video now" button.

### Flow B — Contributor uploads
1. Opens share link → event page with name, cover photo, welcome message, deadline countdown.
2. Enters first name + email (or phone number) — once, stored in browser for return visits.
3. Upload screen: multi-select from camera roll; photos and videos together; shows per-file upload progress; works on iOS Safari and Android Chrome.
4. Uploads must be **resumable** (a 2 GB batch on hotel Wi-Fi will disconnect — partial uploads must continue, not restart).
5. After uploading: confirmation screen ("You added 34 photos and 6 videos — we'll email you the finished video"), with the option to add more later via the same link.
6. Contributor can view and delete **their own** uploads (privacy requirement), but cannot see other people's media in v1.

### Flow C — Automatic video creation
1. Triggered when the deadline passes or the Organizer clicks "make the video now."
2. Pipeline (server-side):
   - Deduplicate near-identical shots (burst photos, multiple people filming the same moment).
   - Score and select: filter blurry/dark/accidental shots; prefer faces, motion, variety of contributors; trim videos to their best 2–6 seconds.
   - Order clips chronologically using file timestamps (with a sensible fallback when timestamps are missing or wrong).
   - Assemble to a target length of **60–120 seconds** regardless of input volume, with one built-in template: title card (event name + date) → clips with simple cross-fades cut roughly to the music beat → closing card listing contributor first names.
   - Music: Organizer picks one track from a **licensed library** (see Section 8) from 3 mood categories (upbeat / sentimental / chill) at event creation; a default is preselected.
   - Output: 1080p MP4, mixed portrait/landscape handled gracefully (blurred-background pillarboxing is acceptable for v1).
3. Rendering completes → Organizer gets an email to **preview and approve**. Organizer may remove specific clips and re-render (max 3 re-renders in v1).
4. On approval → every contributor receives an email (or SMS) with the watch link.

### Flow D — Watching and sharing
1. Watch page: streams the video (no download needed to watch), event name, "Download video" button, "Share" button.
2. Watch links are unlisted-but-public (anyone with the link can view) in v1; no per-viewer authentication.
3. Below the video: simple reactions (❤️ 😂 🎉) — nice-to-have, cut first if budget demands.

### Flow E — Admin (internal, minimal)
1. List of events with status (collecting / rendering / delivered / failed).
2. Per-event: media counts, rendering logs, manual re-trigger of failed renders.
3. Takedown: delete an event and all its media (legal/abuse requirement).

## 6. Explicitly OUT of scope for the MVP

To keep quotes honest, the following are **not** in v1: native iOS/Android apps; payments and pricing plans (beta is free); multiple video templates or lengths; manual timeline editing by the Organizer (only clip removal); AI face recognition or person tagging; contributor browsing of the full shared gallery; comments; multi-language support; team/business accounts; user-uploaded music.

## 7. Non-functional requirements

- **Capacity per event (design target):** up to 50 contributors, 2,000 photos, 200 video clips, 30 GB total.
- **Rendering time:** finished video within 60 minutes of trigger for a design-target event.
- **Media handling:** accept HEIC/JPG/PNG and MOV/MP4/HEVC including 4K input; transcode server-side.
- **Privacy & retention:** original uploads auto-delete 30 days after delivery (finished video is kept); clear privacy policy shown at upload; contributors can delete their own media before the deadline; full event deletion available to Organizer and Admin.
- **Legal baselines:** GDPR/CCPA-reasonable data handling; DMCA takedown path; terms of service acceptance at upload.
- **Security:** all media private by default; signed, expiring URLs for media access; event links use unguessable IDs.
- **Browser support:** iOS Safari (last 2 major versions) and Android Chrome are the priority; desktop Chrome/Safari/Edge for the watch and dashboard pages.
- **Email/SMS delivery:** transactional email required (e.g. Postmark/SendGrid/Resend); SMS optional via Twilio if budget allows.

## 8. Music licensing (decision needed, vendor input welcome)

The app must only use **properly licensed** music. The plan is a subscription licensed-music provider with API or bulk-license access (e.g. Epidemic Sound, Soundstripe, Artlist, or a royalty-free catalog with a commercial-use license covering end-user videos). The MVP needs only ~15–30 cleared tracks across 3 mood categories. **Vendors: please flag your recommended approach and any cost implications in your quote.** Hard requirement: no copyrighted commercial music, no YouTube-style "content ID roulette."

## 9. Suggested technical shape (advisory — vendors may propose alternatives)

- Mobile-first web app (e.g. React/Next.js or similar), responsive down to small phones.
- Cloud storage with **direct-to-storage resumable uploads** (e.g. S3/GCS multipart, or Uppy + tus) so large files never pass through the app server.
- Background job queue for the rendering pipeline; FFmpeg for assembly; cloud video-intelligence APIs (or open-source scene/quality detection) for clip scoring — we do not expect custom ML models in v1.
- Managed database (Postgres or similar), magic-link auth, transactional email provider.
- Deployed on a mainstream cloud (AWS/GCP) with basic monitoring and error alerting (e.g. Sentry).

If you would build it differently, say so and explain why — we are buying judgment, not just hours.

## 10. Deliverables and acceptance

**Design phase:** clickable prototype covering Flows A–D, mobile and desktop watch page, basic visual identity, exported assets/design file handoff.

**Development phase:** deployed staging + production environments; the full Flows A–E working end-to-end; a successful demo event with 5+ real phones uploading 5+ GB of mixed media and a delivered video; admin dashboard; documentation (env setup, deploy process, architecture overview); source code in our GitHub with full ownership/IP assignment; 30 days of post-launch bug-fix support included.

**Acceptance test:** we run one real event (e.g. a birthday weekend) with ~10 contributors. The system collects the media, renders within an hour, and delivers a watchable, embarrassment-free video to every contributor without manual intervention. That is the bar.

## 11. Questions for vendors to answer in their quote

1. Fixed price or hours estimate, with a breakdown by Flow (A–E) and the rendering pipeline separated out.
2. Timeline with milestones, and team composition (who exactly works on this, and how senior).
3. What you would cut from this spec first if we needed to reduce cost by 30%.
4. Your recommended music-licensing approach (Section 8).
5. Estimated monthly cloud/infrastructure cost at beta scale (~20 events/month) and at 500 events/month.
6. Relevant prior work — anything involving media upload at scale or server-side video processing is especially relevant.
7. What ongoing maintenance you'd recommend and its monthly cost after the included support period.

---

*This spec describes the minimum product that proves the idea. Anything not written here is out of scope; if it's ambiguous, ask before quoting rather than assuming.*
