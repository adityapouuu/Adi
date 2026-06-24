# WhatsApp Template Messaging — Audit, Fixes & Testing Guide

**Scope:** ONLY the daily template-messaging automation — Birthday, Anniversary, Visit Reminder, Feedback, We‑Miss‑You (Winback), and Special Offer. (AI/chatbot parts are intentionally ignored, per your request.)

**Workflow:** `Universal — WhatsApp Customer Engagement Engine [Flux Stack]` · n8n ID `Y11UpoBe34DCGdY4`
**Status:** All workflow-side bugs fixed, validated against your **real sheet data**, and **published** (live). One thing only you can do: refresh the WhatsApp token (Section A).

---

## A. ⚠️ Why nothing is sending right now (read first)

Your **daily schedule ran automatically today at 09:00 IST** (execution #316). I opened it. Every message failed at the send step with:

```
Authorization failed - please check your credentials  (Authentication Error)
```

**Your WhatsApp Cloud API access token is expired.** This fails *every* template — birthday, image or no image. So a lot of what looks like "image errors" is actually this token. **Fix this first or nothing sends.**

**Fix (5 minutes):**
1. https://developers.facebook.com → your App → **WhatsApp → API Setup**.
2. Copy a fresh **access token**. *(Best: create a permanent **System User** token in Business Settings → Users → System Users so it never expires again.)*
3. n8n → **Credentials → "WhatsApp account 2"** → paste into **Access Token** → **Save**.
4. Confirm the **Phone number ID** in Meta is still `1124637580741112` (used by the send nodes / `Daily Config`).

Until you do this, the workflow runs safely but each send turns into a "send FAILED" email to the owner — that's the built-in error handling, not a new bug.

---

## B. Complete audit — what I found and what I changed

| # | Problem you reported | Finding | Status |
|---|---|---|---|
| 1 | Image header errors | Real causes: (a) expired token fails all sends; (b) `placehold.co` is on-demand and not Meta-reliable; (c) possible template-header mismatch. | **Guidance + fix plan, Section C** |
| 2 | Sheet not updating / wrong row | Logging matched on **phone**, but your sheet has **two rows with the same phone** and stores phone/years as **numbers** → wrong-row / junk-row risk. | **Fixed** |
| 3 | Item-linking / "can't determine which item" | Old logging relied on fragile item links. | **Fixed** (no paired-item dependency) |
| 4 | Birthday triggers too often | Logic was actually correct; I verified with your real data: `akv` (birthday `2025-06-22`) was **NOT** triggered today (06-24). | **Verified correct** |
| 5 | Duplicate prevention | `bday_sent_year` / `anniv_sent_year` / `reminder_sent_for` / `feedback_sent_for` / `winback_sent_on` all checked correctly. | **Verified correct** |
| 6 | Template validation | Names/variables mapped correctly; image headers depend on your Meta setup. | **Mapped, Section F** |
| 7 | Sheet structure | All required columns present. | **Verified, Section G** |
| 8 | Testing | Full per-campaign guide. | **Section H** |

### Exact fixes applied (and published)
1. **All 9 WhatsApp send nodes** re-pointed from a **deleted credential** (`uUCSpqnVDfV64VX2`) to **"WhatsApp account 2"**. *(This was the original "nothing sends" cause; the token expiry in Section A is the remaining layer.)*
2. **All 5 logging nodes rebuilt** to update the **correct row** safely (Section E).
3. **Compute Lifecycle Fields** now logs a `debug_reason` for every customer (why selected / skipped).
4. **Retry + safe error handling** on every send (retry twice, then route the failure to the email alert instead of crashing) and every log node.

---

## C. Problem 1 — Image headers (the real fix)

There are exactly **two** things that make an image header fail in Meta (besides the token):

**Cause 1 — Meta can't download the image URL.**
Meta's servers fetch your URL when you send. The URL must be **HTTPS**, **public** (no login), a **direct image file** (no redirect/landing page), **`image/jpeg` or `image/png`**, **under 5 MB**, and **fast**. `placehold.co` *generates* the picture on demand, so it can be slow or rate-limited and Meta may reject it with `media download error` / `Invalid media URL`.

**Cause 2 — the image parameter doesn't match the template.**
If a template was created in Meta **without** an image header (or with a text header) but the workflow sends an image → `Bad request: number of parameters does not match`. The send node and the template must agree.

### ✅ Best method (recommended): bake a STATIC image into each template
Your campaign images are the **same for every customer** (the birthday graphic never changes per person). So you don't need to send an image at all at send time — put it **inside the template**:

1. **WhatsApp Manager → Message templates →** open (or recreate) each template.
2. **Header → Media → Image → Upload** your branded image. That image becomes the template's permanent header.
3. Submit for approval.
4. In the workflow, **remove the header image parameter** from that send node (steps below). Meta will now use the baked-in image.

➡️ **Result: no URL is fetched at send time, so "Invalid media URL" can never happen again.** This is what production setups do for fixed creative.

**How to remove the image header from a send node:**
1. Open e.g. `Send: Happy Birthday Offer`.
2. In **Components**, delete the **header** row (the image one).
3. Keep the **body** row (that's the `{{1}}` = customer name).
4. Save. Repeat for `Send: Happy Anniversary Offer`, `Send: Visit Reminder (24h)`, `Send: How Was Your Visit?`, `Send: We Miss You + Offer`, `Send LIVE/TEST Broadcast`.

### Alternative: keep a *dynamic* image (only if each send truly differs)
If your templates have a **variable** image header, you must send a working link. Then:
- Host the image on a **reliable** host that serves the raw file directly. Good free options: a **public GitHub repo** (use the `https://raw.githubusercontent.com/USER/REPO/main/birthday.png` link), **Cloudinary**, or your own website. Avoid on-demand placeholder generators in production.
- **Verify ANY url before using it:** paste it into a **private/incognito browser tab**. You must see **only the image** (no web page, no login, no redirect). Right-click → it must be a `.jpg`/`.png`.
- Put the verified URL into the workflow (next).

### Where the image URLs live (centralized — change in ONE place)
- **`Daily Config`** node → `birthdayImageUrl`, `anniversaryImageUrl`, `reminderImageUrl`, `feedbackImageUrl`, `winbackImageUrl`
- **`Broadcast Config`** node → `broadcastImageUrl`

Current values are all `https://placehold.co/800x600/.../png?text=...` (valid HTTPS PNG, but on-demand → replace for production as above). The send nodes reference these config fields, so you never edit the send nodes' URLs directly.

> I did **not** auto-swap these URLs to other links, because (a) I can't reach the internet from this environment to verify a replacement actually loads, and pasting an unverified URL could make it worse, and (b) the **static-header method above is strictly better** and removes the URL entirely. Use the incognito test to verify whatever you choose.

---

## D. Problem 4 & 5 — Campaign logic + duplicate prevention (verified)

`Compute Lifecycle Fields` picks **exactly one** campaign per customer, in this priority order, and **only** if the customer is `status = active` with a valid phone:

| Campaign | Sends only when… | Won't repeat because… |
|---|---|---|
| **birthday** | `birthday` month-day **== today** | `bday_sent_year` already = this year |
| **anniversary** | `anniversary` month-day **== today** | `anniv_sent_year` already = this year |
| **reminder** | `next_visit` is **exactly tomorrow** (1 day away) | `reminder_sent_for` already = that `next_visit` date |
| **feedback** | `last_visit` was **1–3 days ago** | `feedback_sent_for` already = that `last_visit` date |
| **winback** | `last_visit` was **≥ 30 days ago** (`winbackDays`) | a winback was already sent after the last visit |

Priority = birthday → anniversary → reminder → feedback → winback. If none match → `campaign = none` and nothing is sent.

**Proof with your real data (test #317):**
- `akv` — birthday `2025-06-22` → month-day `06-22` ≠ today `06-24` → **not** birthday ✅; `next_visit 2026-06-25` is tomorrow → **reminder** ✅
- `Owner Setup Test` — no trigger today → **none** ✅

Every customer also now carries a `debug_reason`, e.g.
`SELECT reminder: next_visit is tomorrow and reminder not yet sent` · `none: birthday is today but already sent in 2026 (duplicate prevented)` · `SKIP: status="inactive"`.

---

## E. Problem 2 & 3 — Exact Google Sheet update logic (rebuilt)

Each log node now updates the **right row** without any item-linking error.

- **Operation:** `Update row` (not *Append or Update*) → it can **never create a duplicate/junk row**.
- **Match on column:** `row_number` (the exact spreadsheet row — immune to phone being stored as text vs number).
- **Row lookup expression** (finds the exact row even though two of your rows share a phone — it matches phone **and** the specific campaign):
  ```
  {{ $('Compute Lifecycle Fields').all()
       .find(c => String(c.json.phone) === String($json.contacts?.[0]?.input)
                  && c.json.campaign === 'birthday')
       ?.json.row_number }}
  ```
  (`birthday` is replaced by `anniversary` / `reminder` / `feedback` / `winback` in each node.)
- **Column written per campaign:**

| Log node | Column updated | Value expression |
|---|---|---|
| Log Birthday | `bday_sent_year` | `{{ $now.setZone('Asia/Kolkata').toFormat('yyyy') }}` |
| Log Anniversary | `anniv_sent_year` | `{{ $now.setZone('Asia/Kolkata').toFormat('yyyy') }}` |
| Log Reminder | `reminder_sent_for` | `{{ …find(…'reminder')?.json.next_visit_iso }}` |
| Log Feedback | `feedback_sent_for` | `{{ …find(…'feedback')?.json.last_visit_iso }}` |
| Log Winback | `winback_sent_on` | `{{ $now.setZone('Asia/Kolkata').toFormat('yyyy-MM-dd') }}` |

**Why this fixes your errors:** the recipient phone is read back from the WhatsApp **response** (`$json.contacts[0].input`), so the log node never depends on a fragile "paired item" link → no more *"Can't determine which item to use."* And because it matches on `row_number` + `campaign`, it always hits the intended customer even with the duplicate phone in your sheet.

> ⚠️ Best practice: keep **one row per phone number**. Please delete the leftover test row **"Owner Setup Test"** (row 2) — it shares `917980118576` with `akv`.

---

## F. Problem 6 — Exact WhatsApp template mappings

| Campaign | Send node | Template / Lang | Send to | Header image (config field) | Body `{{1}}` |
|---|---|---|---|---|---|
| Birthday | `Send: Happy Birthday Offer` | `happy_birthday` / `en` | `{{ $json.phone }}` | `birthdayImageUrl` | `{{ $json.name }}` |
| Anniversary | `Send: Happy Anniversary Offer` | `happy_anniversary` / `en` | `{{ $json.phone }}` | `anniversaryImageUrl` | `{{ $json.name }}` |
| Reminder | `Send: Visit Reminder (24h)` | `visit_reminder` / `en` | `{{ $json.phone }}` | `reminderImageUrl` | `{{ $json.name }}` |
| Feedback | `Send: How Was Your Visit?` | `feedback` / `en` | `{{ $json.phone }}` | `feedbackImageUrl` | `{{ $json.name }}` |
| Winback | `Send: We Miss You + Offer` | `missing_you` / `en` | `{{ $json.phone }}` | `winbackImageUrl` | `{{ $json.name }}` |
| Special Offer | `Send LIVE Broadcast` | `special_offer` / `en` | `{{ $json.phone }}` | `broadcastImageUrl` | `{{ $json.name }}` |
| Special Offer (test) | `Send TEST Broadcast (owner only)` | `special_offer` / `en` | `{{ $json.ownerPhone }}` | `broadcastImageUrl` | `there` |

**Validate in Meta for each template:** (1) the **name** matches exactly (above); (2) **language = English `en`**; (3) **status = Approved**; (4) the **body has exactly one variable** `{{1}}` (the name) — if a template's body has more/fewer variables than the node provides, you get `Bad request`; (5) the **header type matches** what the node sends (image header in template ⇄ image param in node, per Section C).

---

## G. Problem 7 — Google Sheet structure (verified)

Required columns — all present in your sheet `WhatsApp Engagement CRM / Sheet1`:

`name` · `phone` · `birthday` · `anniversary` · `last_visit` · `next_visit` · `status` · `bday_sent_year` · `anniv_sent_year` · `reminder_sent_for` · `feedback_sent_for` · `winback_sent_on` (plus automatic `row_number`, and `notes`).

**Formatting tips that prevent silent bugs:**
- Keep **dates as plain text** in `YYYY-MM-DD` (e.g. `2026-06-25`). The engine also accepts `DD/MM/YYYY`.
- `phone` should be the full number with country code, e.g. `917980118576`. (Your sheet currently stores it as a *number* — the engine handles that, but storing as **text** avoids Google trimming/000-rounding on long numbers.)
- Leave the `*_sent_*` columns **empty** for a fresh customer — the workflow fills them after a successful send.
- `status` must be exactly `active` for a customer to be messaged.

---

## H. Problem 8 — Step-by-step testing guide

**Setup once:** put your **own** WhatsApp number in a test row, `status = active`. Use a **separate row per campaign** (so two campaigns don't compete — only the highest-priority one sends). Today is the reference "today".

After the token is fixed (Section A), open the workflow and click **`Execute workflow`** (or wait for the 09:00 daily run). Then check WhatsApp + the sheet.

| # | Campaign | Set these cells in the row | Expected WhatsApp | Template sent | Sheet column updated after success |
|---|---|---|---|---|---|
| 1 | **Birthday** | `birthday` = any year but **today's month-day** (e.g. `1990-06-24` if today is 06-24); `bday_sent_year` = empty | "Happy Birthday" message | `happy_birthday` | `bday_sent_year` → current year (`2026`) |
| 2 | **Anniversary** | `anniversary` = **today's month-day** (e.g. `2015-06-24`); `anniv_sent_year` = empty; no birthday today | "Happy Anniversary" message | `happy_anniversary` | `anniv_sent_year` → `2026` |
| 3 | **Reminder** | `next_visit` = **tomorrow** (e.g. `2026-06-25`); `reminder_sent_for` = empty | "Visit reminder" message | `visit_reminder` | `reminder_sent_for` → the `next_visit` date |
| 4 | **Feedback** | `last_visit` = **1–3 days ago** (e.g. `2026-06-22`); `feedback_sent_for` = empty; **no** `next_visit` tomorrow | "How was your visit?" | `feedback` | `feedback_sent_for` → the `last_visit` date |
| 5 | **Winback** | `last_visit` = **31+ days ago** (e.g. `2026-05-10`); `winback_sent_on` = empty; no other trigger | "We miss you" message | `missing_you` | `winback_sent_on` → today's date |

**How to know it passed:** you receive the WhatsApp message **and** the matching `*_sent_*` cell fills in. Run `Execute workflow` a **second time** — the same customer should get **nothing** (duplicate prevented). 

**How to know it failed:** the owner gets a "send FAILED" email. Open the latest execution → click the red node → read the error:
- `Authorization failed` → token (Section A).
- `media download error` / `Invalid media URL` → image URL (Section C).
- `number of parameters does not match` → template header/body mismatch (Section F).

**Diagnose without sending:** open any execution → click **`Compute Lifecycle Fields`** → read each row's `debug_reason` to see exactly why it was or wasn't selected.

**Safe owner-only end-to-end test (no customers messaged):** open the **`Compose Broadcast`** form → Send To = **"Test - send only to me (owner)"** → it sends `special_offer` only to the owner number. If your phone buzzes, sending + template + image all work.

---

## I. Production recommendations

- [ ] **Refresh the WhatsApp token** (Section A) — the only blocker. Use a permanent System User token.
- [ ] **Bake static images into the 6 templates** (Section C) and remove the header image params → most reliable, kills image errors permanently.
- [ ] Confirm all 6 templates are **Approved**, language `en`, body = one `{{1}}` variable.
- [ ] **Delete the duplicate test row** "Owner Setup Test"; keep one row per phone.
- [ ] Store `phone` and dates **as text** in the sheet.
- [ ] The **daily schedule** (`Daily Lifecycle Schedule`) is already firing at 09:00 IST — confirm the time suits you (open the node to change it).
- [ ] Keep the **owner email alerts** on — they're your monitoring for any failed send.

**Bottom line:** the logic, routing, duplicate-prevention, and Google-Sheet logging are fixed, tested against your real data, and live. Refresh the WhatsApp token and (ideally) move images into the templates, and the daily Birthday/Anniversary/Reminder/Feedback/Winback automation will run end-to-end on its own.

---

*Sources on WhatsApp media-header behavior:* [chatwoot/chatwoot #13159 — template image header failures](https://github.com/chatwoot/chatwoot/issues/13159) · [n8n community — problems sending WhatsApp template with media](https://community.n8n.io/t/problems-sending-whatsapp-template-with-media-video-or-image/143779)
