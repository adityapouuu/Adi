# WhatsApp Image Headers — Explained for Complete Beginners

This explains **image headers and image links** for your WhatsApp template workflow, in plain language, click by click. It answers: why "Invalid media URL" happens, what URLs Meta accepts, how to test a URL, and exactly what to put in each field.

> **Reminder:** right now *every* send also fails because your **WhatsApp access token is expired** (refresh it in n8n → Credentials → "WhatsApp account 2"). Fix that first, or you'll blame images for token errors.

---

## 1) How an image-header template actually works (the mental model)

A WhatsApp **template** has up to 3 parts:
- **Header** — optional. Can be Text, **Image**, Video, or Document.
- **Body** — the text, with variables like `{{1}}`, `{{2}}`.
- **Buttons** — optional.

When the header is an **Image**, there are **two completely different ways** the image can be supplied, and this is the #1 thing beginners miss:

**Way A — Static image (baked into the template).**
When you create the template in Meta, you upload ONE image. That image is now *part of the template forever*. Every send uses it. **You send NO image at all.**

**Way B — Variable image (different per send).**
The template is created with a *placeholder* image header. Every time you send, you must hand Meta a **link to an image** (or an uploaded image ID). Meta then **downloads that image from your link at send time** and attaches it.

👉 Your workflow currently uses **Way B** (it sends an `imageLink`). Way B is where "Invalid media URL" comes from, because Meta has to reach out over the internet and download your link — and if it can't, the send fails.

**For fixed pictures (birthday graphic is the same for everyone), Way A is far more reliable** — there's no link to break. More on choosing in section 10.

---

## 2) Why "Invalid media URL" / "Bad request" happens

When you use Way B, n8n sends Meta something like: *"send template happy_birthday, and the header image is at https://...."* Meta's servers then try to **download that URL**. It fails when:

1. **The link isn't a real image file** — it's a web *page* that shows an image (very common with Google Drive / Dropbox "share" links). Meta downloads HTML, not a picture → **Invalid media URL**.
2. **The link needs a login or permission** — Meta is an anonymous stranger; if it's asked to log in, it's blocked → **Invalid media URL**.
3. **The link redirects** — Meta often won't follow redirects → fails.
4. **The image type isn't supported** — must be JPG or PNG. (SVG, WEBP, etc. fail.)
5. **The image is too big** — over 5 MB → fails.
6. **The link is slow** — on-demand image generators (like `placehold.co`) can be too slow and Meta times out.
7. **"Bad request" specifically** usually means the parameters you sent **don't match the template** — e.g. you sent an image header but the template has no image header, or the body expects 1 variable and you sent 0 or 2.

---

## 3) What kinds of URL Meta accepts

Meta accepts a link **only if** ALL of these are true:
- ✅ Starts with **`https://`** (not http).
- ✅ **Public** — opens for anyone, no login, no "request access".
- ✅ Points **directly at the image file** — the response IS the image bytes, with type `image/jpeg` or `image/png`.
- ✅ **No redirect** to another address.
- ✅ **Under 5 MB**, JPG or PNG.
- ✅ Loads **fast**.

A simple rule: **if the address, opened in a fresh private browser window, shows ONLY the picture (no website around it, no login) — Meta will probably accept it.**

---

## 4) The 4 URL types (this is your core confusion)

| Type | Example | Does Meta accept it? | Why |
|---|---|---|---|
| **Public image URL** | `https://mysite.com/bday.png` | ✅ Usually | Anyone can fetch it, no login |
| **Private image URL** | a link that asks you to log in | ❌ No | Meta can't log in |
| **Google Drive "share" URL** | `https://drive.google.com/file/d/ABC123/view?usp=sharing` | ❌ No | This is a **web page** (a viewer), not the image file. It often also needs permission and redirects. Meta downloads HTML, not a picture. |
| **Direct image URL** | `https://.../bday.png` (ends at the actual file) | ✅ Yes | The response *is* the image bytes |

**"Public" and "Direct" are not the same thing.** A Google Drive link can be "public" (anyone with the link) yet still **not direct** (it's a page, not the file). Meta needs **public AND direct**.

> Google Drive can *sometimes* be coerced into a direct link (`https://drive.google.com/uc?export=download&id=FILE_ID`), but for big files Google inserts a "can't scan for viruses" interstitial page, which breaks Meta. **Don't use Google Drive for WhatsApp images.** Use a proper image host (below).

**Reliable hosts that give you a direct public URL:**
- A **public GitHub repo** → open the image → click **"Download"/"Raw"** → the `https://raw.githubusercontent.com/USER/REPO/main/bday.png` address. Free and very reliable.
- **Cloudinary**, **imgbb**, **imgur (direct `i.imgur.com/xxx.jpg`)**, or your own website.

---

## 5) How to test an image URL **before** using it (30 seconds)

1. Copy the URL.
2. Open a **private/incognito browser window** (this proves you're "logged out", like Meta is).
3. Paste the URL, press Enter.
4. **PASS:** you see **only the image**, filling the tab. Right-click → "Save image as" shows a `.jpg`/`.png` name.
5. **FAIL:** you see a *web page*, a login screen, a "request access", a download prompt, or an error. → Meta will reject it. Pick a different host.

---

## 6) How to verify Meta itself can access it

Two beginner-proof methods:
- **The incognito test above** is 95% of it.
- **The real proof — send yourself a test** (section 11). If your phone shows the image, Meta reached it. If you get "Invalid media URL" in the n8n execution, Meta could not.

(Advanced: you can also paste the URL into Facebook's Sharing Debugger at developers.facebook.com/tools/debug — if it can scrape a preview image, Meta's crawler can reach it.)

---

## 7) What goes in each field (exact)

- **Header Image URL field** (in n8n this is the header component's **Image Link**): **one** direct, public, HTTPS image URL — OR, in your workflow, the expression that reads it from your config node, e.g.
  `{{ $('Daily Config').first().json.birthdayImageUrl }}`
  Put **nothing else** here — just the image link. One image per header.
- **Body Variables:** the real values for the body placeholders `{{1}}`, `{{2}}`… In your templates the body has **one** variable = the customer's name:
  `{{ $json.name }}`  → fills `{{1}}`.
- **"Template Parameters":** the umbrella term for *everything you pass at send time* = the **header image** + the **body variables** (+ button variables if any). They must **exactly match** what the template was approved with. If the template body has one `{{1}}`, you pass exactly one body value. If it has an image header, you pass exactly one header image. Mismatch = **Bad request**.

---

## 8) Your 6 templates — image requirement, URL, variables

> "Image required?" depends on **how you created the template in Meta**. The table shows what your **workflow** currently sends. Make Meta match this (or change the workflow to match Meta — section 10).

| Template | Workflow send node | Image header workflow sends | Image link (config field) | Body variable(s) |
|---|---|---|---|---|
| **happy_birthday** | `Send: Happy Birthday Offer` | Yes (image) | `Daily Config → birthdayImageUrl` | `{{1}}` = `{{ $json.name }}` |
| **happy_anniversary** | `Send: Happy Anniversary Offer` | Yes (image) | `Daily Config → anniversaryImageUrl` | `{{1}}` = `{{ $json.name }}` |
| **visit_reminder** | `Send: Visit Reminder (24h)` | Yes (image) | `Daily Config → reminderImageUrl` | `{{1}}` = `{{ $json.name }}` |
| **feedback** | `Send: How Was Your Visit?` | Yes (image) | `Daily Config → feedbackImageUrl` | `{{1}}` = `{{ $json.name }}` |
| **missing_you** (We Miss You) | `Send: We Miss You + Offer` | Yes (image) | `Daily Config → winbackImageUrl` | `{{1}}` = `{{ $json.name }}` |
| **special_offer** | `Send LIVE / TEST Broadcast` | Yes (image) | `Broadcast Config → broadcastImageUrl` | `{{1}}` = `{{ $json.name }}` (test sends `there`) |

**Rule for all six:** body has exactly **one** variable (the name). If any template in Meta has 0 or 2+ body variables, that template throws "Bad request" until the node and template agree.

---

## 9) Replacing broken image URLs — exact steps

You only edit URLs in **two** nodes (everything else reads from them):

**A. `Daily Config` node** (holds 5 URLs):
1. Open the workflow → double-click **`Daily Config`**.
2. You'll see fields `birthdayImageUrl`, `anniversaryImageUrl`, `reminderImageUrl`, `feedbackImageUrl`, `winbackImageUrl`.
3. Replace each value with your **verified** direct URL (section 5). Example value:
   `https://raw.githubusercontent.com/yourname/whatsapp-images/main/birthday.png`
4. Click **out** of the field; the node saves.

**B. `Broadcast Config` node** (1 URL): same steps for `broadcastImageUrl`.

The **send nodes don't need editing** — their image link is already the expression `{{ $('Daily Config').first().json.birthdayImageUrl }}` etc., which pulls from the config node above. Change the config once, all sends update.

---

## 10) The best fix (recommended): switch to static images (Way A)

Because your campaign images never change per customer, the bulletproof method is to **bake the image into each template** so no link is ever fetched at send time:

1. In **WhatsApp Manager → Message templates**, open the template (e.g. `happy_birthday`).
2. **Header → Media → Image → Upload** your branded image. Submit for approval.
3. In n8n, open the matching send node (e.g. `Send: Happy Birthday Offer`) → in **Components**, **delete the header (image) row**, keep the **body** row.
4. Save. Repeat for the other five.

Now "Invalid media URL" is **impossible** — there's no URL to fetch. Keep Way B (links) only if you genuinely need a different image per send.

---

## 11) Send a test template to your OWN WhatsApp number

Easiest path — the built-in **owner-only** test (no customers messaged):

- **Step 1 — Where to click:** open the workflow → click the **`Compose Broadcast`** trigger node → **"Open form"** (or use its form URL). 
- **Step 2 — What to enter:** Campaign Type = anything; Title/Detail = anything; Audience = "All active customers"; **Send To = "Test - send only to me (owner)"** → submit. (This sends `special_offer` to the owner number `917980118576` only.)
- **Step 3 — What output appears:** in n8n → **Executions** (left menu) → newest run. The `Send TEST Broadcast (owner only)` node should be **green**, and its output JSON shows `messages[0].id` = `wamid....`.
- **Step 4 — How you know it worked:** your **WhatsApp receives the message with the image**, and the node returned a `wamid...` id.
- **Step 5 — How you know it failed:** the node is **red**, or owner gets a "Broadcast FAILED" email. Click the red node and read the error:
  - `Authorization failed` → token expired (refresh credential).
  - `Invalid media URL` / `media download error` → image link (sections 4–5; switch to static, section 10).
  - `number of parameters do not match` → template vs node variable mismatch (section 7).

**To test a specific campaign to your own number** (e.g. birthday): in your Google Sheet, set one row to `status=active`, `phone=` *your own number with country code*, `birthday=` today's month-day, `bday_sent_year=` empty. Then run the workflow with the **manual trigger** (next section). Your phone should get the birthday template, and the sheet's `bday_sent_year` becomes the current year.

---

## 12) Running it by hand (manual trigger) — already set up

Your workflow already has a manual trigger named **`When clicking 'Execute workflow'`**, wired to the same daily path as the schedule. To run on demand:
1. Open the workflow.
2. Click the **"Execute workflow"** (Test workflow) button at the bottom of the canvas.
3. It reads the sheet, computes campaigns, and sends — exactly like the 9:00 scheduled run, but right now.

The scheduled run is separate (`Daily Lifecycle Schedule`) and currently set to **9:00 AM**.

---

### Quick checklist to kill image errors for good
- [ ] Refresh the WhatsApp **token**.
- [ ] Choose **static images in templates** (best) — or verified **direct public HTTPS** links.
- [ ] **Incognito-test** every URL before using it.
- [ ] Make each template's **variables** match the node (one body var = name; image header only if the node sends one).
- [ ] Send the **owner-only test**; confirm the image arrives on your phone.
