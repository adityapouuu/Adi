# AI WhatsApp Bot — Audit, Fixes & Test Report

**Scope:** the AI assistant flow (Webhook → Parse Inbound → AI Brain → OpenAI → Memory → CRM tool → Calendar tool → WhatsApp Reply → Gmail Alert). Workflow 2 (the 6-campaign template automation) is already fixed/tested — see `TEMPLATE_MESSAGING_GUIDE.md`, `WORKFLOW_FIXES.md`, `IMAGE_HEADERS_EXPLAINED.md`.

**Headline:** I ran the AI flow **end-to-end live** (execution #318). It works: it parsed the message, **OpenAI replied for real**, memory loaded/saved, and the agent **called the CRM tool**. The only thing not yet working is the *final WhatsApp send*, because the **WhatsApp access token is expired** (refresh it — n8n → Credentials → "WhatsApp account 2"). Everything I changed is **published/live**.

---

## ✅ Live test proof (execution #318)

I fed a real Meta WhatsApp payload ("Hi, do you have any weekend offers?" from "Riya Sharma"):

| Node | Result |
|---|---|
| **Parse Inbound** | `{ "phone": "919812345678", "name": "Riya Sharma", "text": "Hi, do you have any weekend offers?", "msgType": "text" }` ✅ |
| **OpenAI / AI Brain** | Real reply generated: *"Hi Riya! Which service or product are you asking about for the weekend…"* ✅ (credential valid, `gpt-5-mini` works) |
| **Memory** | `memory.loads: 1, memory.saves: 1` ✅ |
| **CRM tool** | Agent **called** `Save Lead -> CRM` with `name: "Riya Sharma"` ✅ |
| **Send AI Reply** | Received `$json.output` + correct recipient ✅ (real send blocked only by token) |

---

## Node-by-node audit (what it does · input · output · failures · fix)

### 1. WhatsApp Inbound (Webhook)
- **Does:** receives Meta's POST when a customer messages your number.
- **Expects (input):** Meta's JSON, shaped like:
  ```json
  { "entry": [ { "changes": [ { "value": {
    "contacts": [ { "profile": { "name": "Riya" }, "wa_id": "9198..." } ],
    "messages": [ { "from": "9198...", "type": "text", "text": { "body": "hi" } } ]
  } } ] } ] }
  ```
- **Outputs:** that JSON under `body`.
- **Common failures:** (a) Meta not subscribed → nothing arrives; (b) verification: Meta first sends a **GET** with `hub.challenge` — this node only handles POST, so do the one-time verification in Meta's UI, then live messages (POST) flow fine.
- **Verify it works:** Meta → WhatsApp → Configuration → Callback URL = `https://princeiiiii.app.n8n.cloud/webhook/1c3b29d2-9748-4b61-88bc-ee819193f6dc`, subscribed to **messages**. Send yourself a WhatsApp; an execution should appear in n8n → **Executions**.

### 2. Parse Inbound  *(Code node — fixed: added debug logging)*
- **Does:** digs the phone, name, and text out of Meta's nested JSON.
- **Output (verified):** `{ phone, name, text, msgType }`.
- **Why it's robust:** if the webhook is a *status* update (delivered/read) or has no text, it returns nothing and the flow stops cleanly (no junk replies).
- **Debug added:** it now logs `[Parse Inbound] phone=… name=… text=… type=…` — see it in the execution's node logs.
- **How to test:** in n8n open the execution → click **Parse Inbound** → the output panel must show your phone/name/text. If `name` is blank, the sender has no WhatsApp profile name (fine). If the node is grey/empty, the payload had no text message.

### 3. AI Brain (Agent)  *(fixed: added `maxIterations: 10` + retry + failure alert)*
- **Does:** reads the user message, talks back, and decides when to call the CRM/Calendar tools.
- **Input (user prompt):** `Phone: {{phone}}` / `Name: {{name}}` / `Message: {{text}}`.
- **System prompt:** solid — short human replies, capture name, offer to book, never invent facts, output plain text only.
- **Output:** `{{ $json.output }}` = the text to send back.
- **Common failures & fixes:**
  - *Endless tool loop* → fixed with **maxIterations: 10** (agent can't loop forever).
  - *OpenAI hiccup* → the agent now **retries twice**, then routes the failure to the **Gmail alert** (new error wire).
  - *Replies with JSON/tool text* → prevented by the system prompt's "output ONLY plain text" rule.

### 4. OpenAI Chat Model (Brain)  *(fixed: removed invalid `builtInTools`; added timeout + retries)*
- **Model:** `gpt-5-mini`. **Output field used by the reply:** `output` (the agent wraps the model output).
- **Fixed:** invalid empty `builtInTools` removed (it could break the node); added **`timeout: 60000` (60s)** and **`maxRetries: 2`** so a slow/transient OpenAI call doesn't hang or fail the run.
- **What "working" looks like:** in #318 it produced a real sentence reply. If you ever see an auth/401 error here, refresh the OpenAI key. If `gpt-5-mini` is ever rejected, change the model to `gpt-4o-mini`.

### 5. Conversation Memory
- **Does:** remembers the last 12 messages **per phone number**.
- **Session key:** `{{ $('Parse Inbound').item.json.phone }}` → **same phone = same memory; different phones never mix.** ✅ (verified: loads/saves in #318).
- **Failure:** if you ever key memory by something non-unique, users would share context — not the case here.

### 6. Google Sheets CRM (Save Lead -> CRM)  *(fixed: now stores last_message + timestamp; graceful on error)*
- **Does:** the agent saves/updates the lead.
- **Stores:** `phone` (from Parse Inbound), `name` (from AI), **`last_message`** (the inbound text), **`updated_at`** (date-time) — match key is **`phone`**, so the same phone **updates** instead of duplicating. ✅ no duplicate leads.
- **⚠️ One-time setup:** add two column headers to your sheet `Sheet1`: **`last_message`** and **`updated_at`** (so the new values have a home). If a write ever errors with "unknown column", that's the cause.
- **Failure handling:** if Sheets is down, the tool now **continues gracefully** (retries twice, then lets the agent still reply) instead of crashing.

### 7. Google Calendar (Book Meeting -> Calendar)  *(fixed earlier: resource/operation; now graceful on error)*
- **Does:** books a 30-min meeting **only when the customer agrees to a specific day+time**.
- **Required AI output:** ISO-8601, e.g. start `2026-06-26T15:00:00+05:30`, end `2026-06-26T15:30:00+05:30`, plus a short `title` and a `description` (name + phone). The system prompt already instructs this.
- **Prevents bad bookings:** the agent only calls it on explicit agreement; if dates are missing/invalid the tool errors and now **continues gracefully** so the AI can say "let me confirm a time".
- **Double-booking:** not auto-checked. *Recommendation:* add a "check availability" step before booking if overlaps become a problem (optional, more advanced).

### 8. WhatsApp Reply (Send AI Reply)  *(fixed earlier: credential; retry + alert)*
- **Does:** sends the AI's text back to the **same** customer.
- **Recipient:** `{{ $('Parse Inbound').item.json.phone }}` — always the original sender. **Text:** `{{ $json.output }}`.
- **Failure handling:** retries twice, then routes to the **Gmail alert**.
- **⚠️ Blocked now:** expired WhatsApp token → this is the only failing step. Refresh the token.

### 9. Gmail Alerts  *(fixed: resource/operation; new AI-failure wire)*
- **Does:** emails the owner (`ecommercea2p@gmail.com`) when the AI fails **or** the WhatsApp reply fails.
- **Verified working** (Gmail sent real emails in earlier tests).

### 10. Debugging (added)
Console logs now exist for **incoming phone / name / message** (Parse Inbound) and the lifecycle (Compute). To see them: open an execution → click the node → **Logs**. The agent's tool calls and memory loads are visible in the AI Brain execution metadata.

---

## Error handling / retry / timeout — summary of what was added

| Node | Retry | On failure | Timeout |
|---|---|---|---|
| OpenAI Chat Model | `maxRetries: 2` (API level) | propagates to agent | `60s` |
| AI Brain (agent) | 2× | → **Gmail alert** | inherits model timeout, `maxIterations: 10` |
| Save Lead → CRM | 2× | **continue** (agent still replies) | — |
| Book Meeting → Calendar | 2× | **continue** (agent still replies) | — |
| Send AI Reply | 2× | → **Gmail alert** | — |

---

## Test procedure (beginner, click-by-click)

**A. Parse-only test (works even with the token down):** already validated for you in execution #318. To repeat: in n8n open the workflow → **Executions** → open #318 → click **Parse Inbound** → confirm phone/name/text.

**B. Full live test (after refreshing the WhatsApp token):**
1. In Meta, make sure your number's webhook is subscribed to **messages** (node 1).
2. From your **own phone**, send a WhatsApp to the business number: *"Hi, I'd like to book a call tomorrow at 3pm."*
3. In n8n → **Executions**, a new run appears.
   - **Success:** your phone receives the AI's reply; the run is green; your row appears/updates in the sheet (`name`, `phone`, `last_message`, `updated_at`); if you confirmed a time, a Google Calendar event is created.
   - **Failure:** the owner gets a "FAILED" email; open the red node and read the error (`Authorization failed` = token; `media`/`param` errors don't apply to text replies).
4. Send a **second** message from the same number ("what's my name?") → the bot should remember (memory test).

---

## Production checklist (AI bot)
- [ ] **Refresh the WhatsApp token** (only blocker for replies).
- [ ] Add **`last_message`** and **`updated_at`** column headers to `Sheet1`.
- [ ] Confirm Meta webhook callback URL + **messages** subscription.
- [ ] Confirm the OpenAI credential/key is valid (verified live in #318; keep an eye on quota).
- [ ] Optional: add a calendar **availability check** to prevent double-booking.
- [ ] Keep the owner **Gmail alerts** on for monitoring.

**Bottom line:** the AI bot is functionally complete and proven live (parsing, OpenAI reply, memory, tool-calling). Refresh the WhatsApp token and add the two CRM columns, and it runs hands-free: customer messages → AI understands & remembers → saves lead → can book → replies on WhatsApp.
