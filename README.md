# Fashion Voice Assistant

An AI shopping assistant for an Indian clothing shop. Customers can **type, speak, call or message on WhatsApp** in **English, Hindi or Hinglish**. The assistant finds products, answers questions about sizes, offers and policies, fills the cart, and helps customers check out and track orders. Shop staff run everything from an admin dashboard with sales and conversation insights.

Built with **FastAPI**, **Google Gemini** (tool calling), **RAG over ChromaDB**, **Whisper** speech-to-text, **Twilio** (voice, WhatsApp, SMS, Verify) and **Razorpay** payments, on **SQLite or PostgreSQL**.

---

## Contents

1. [Features](#features)
2. [How it works](#how-it-works)
3. [Tech stack](#tech-stack)
4. [Project structure](#project-structure)
5. [Quick start (local)](#quick-start-local)
6. [Configuration (.env)](#configuration-env)
7. [Using the app](#using-the-app)
8. [Optional integrations](#optional-integrations)
   - [Razorpay online payments](#razorpay-online-payments)
   - [Twilio phone calls](#twilio-phone-calls)
   - [WhatsApp assistant and order updates](#whatsapp-assistant-and-order-updates)
   - [Customer sign-in codes (Twilio Verify)](#customer-sign-in-codes-twilio-verify)
9. [API reference](#api-reference)
10. [Testing](#testing)
11. [Running with Docker and PostgreSQL](#running-with-docker-and-postgresql)
12. [Deployment](#deployment)
13. [Security and privacy](#security-and-privacy)
14. [Troubleshooting](#troubleshooting)
15. [Before going live](#before-going-live)

---

## Features

### For customers
- **Chat assistant in three languages.** It detects English, Hindi (Devanagari) and Hinglish and replies in the same style.
- **Voice input in the browser.** Speech is transcribed by Whisper on the server and replies are read aloud with the browser's own text-to-speech.
- **Phone calls** through Twilio. The same assistant answers by voice.
- **WhatsApp shopping.** Customers can ask questions, send voice notes, see product photos, fill the cart and place orders (cash on delivery or a payment link).
- **Storefront** in a bold streetwear style:
  - intro animation, smooth scrolling and a "Looks" carousel
  - "Add look" puts a whole outfit in the cart with the chosen sizes
  - a pinned "New in" product track
  - catalogue filters for category, colour, size, price and text
- **Cart and checkout** with size selection, stock checks, and **Razorpay** (UPI, cards, netbanking) and/or **cash on delivery**.
- **Order tracking** by order number and phone number.
- **Saved items (wishlist)** and **"Notify me"** for sold-out products.
- **Customer accounts.** Customers sign in with their mobile number and a 6-digit code to see their order history (earlier guest orders included) and saved addresses.

### For shop staff
- **Admin dashboard** with separate staff accounts and roles (owner or staff).
- **Products:** add, edit and delete them, with images, sizes, colours, stock and price.
- **Orders:** move them through Received → Confirmed → Packed → Shipped → Delivered (or Cancelled). Stock comes back on cancellation, and refunds that are owed are flagged.
- **Offers:** with coupons, categories and start/end dates. The assistant only quotes offers that are currently valid.
- **Shop insights** for the last 7, 30 or 90 days:
  - conversations, and the chat → cart and chat → order rates
  - sales per day, top products and the language mix
  - the most-asked questions, and **searches with no matching product**
- **Conversation review:** read transcripts with the tools the AI used on each turn, and flag wrong answers.
- **Stock alerts:** a list of low-stock products, an optional WhatsApp/SMS alert to the owner, and back-in-stock messages to waiting customers.
- **Customer messages log:** every order update that was sent, and the reason for any that were skipped.

### Under the hood
- **Gemini tool calling.** The AI decides when to search products, read details, change the cart, check an order, look up offers or read the FAQ. **Facts always come from the database**, never from the model's memory.
- **Fallback mode.** Without a Gemini key or internet, rule-based replies still show matching products and FAQ answers.
- **RAG search** over FAQ chunks, product descriptions and offers:
  - a multilingual embedding model and a persistent ChromaDB index
  - re-indexes only what changed
  - falls back to keyword search while the index builds
- **Production-ready basics:**
  - Alembic migrations, PostgreSQL support, CSRF protection, rate limits and security headers
  - JSON logs with secrets removed, optional Sentry
  - chat retention clean-up, Docker, a Render blueprint and GitHub Actions CI

---

## How it works

```text
 Browser (text / voice)      Phone call (Twilio)      WhatsApp (Twilio)
          │                          │                        │
     /chat  /voice            /twilio/voice           /whatsapp/webhook
          │                   /twilio/gather                  │
          └──────────────┬───────────┴────────────────────────┘
                         ▼
               backend/ai/assistant.py
          language detection → Gemini agent ──(no key / error)──► rule-based fallback
                         │
            tool calls   ▼
   ┌───────────────┬───────────────┬──────────────┬─────────────┬──────────────┐
   search_products  get_product_    add_to_cart /   check_order_   get_offers /
   (catalogue +     details         remove_from_    status         search_faq
   vector search)                   cart / view_cart               (RAG)
   └───────────────┴───────────────┴──────────────┴─────────────┴──────────────┘
                         │
                         ▼
         Database (SQLite or PostgreSQL)  +  ChromaDB vector index
```

1. Each message arrives with a **session id**. On the web this id is stored in the browser; on calls it comes from Twilio's CallSid, and on WhatsApp from the phone number. The last 40 messages of a session are kept as conversation memory.
2. The **language** is detected, and the message and recent history go to **Gemini** together with the list of shop tools.
3. Gemini calls tools. Every tool reads or writes the **real database**: prices, stock, sizes, cart and orders. The vector index adds meaning-based search, but stock, prices and offer dates are always checked live.
4. The reply comes back with any **product cards** and a `cart_updated` flag, so the page refreshes the cart.
5. Every turn is **logged for analytics**: channel, language, topic, tools used, products shown and reply time.

On the web the assistant can't place orders itself; customers check out in the cart. On WhatsApp it can (`place_order`), after repeating the order back and getting a "yes".

---

## Tech stack

| Area | Technology |
|---|---|
| Backend | Python 3.11–3.13, FastAPI, Uvicorn, Pydantic v2 |
| AI | Google Gemini (`google-genai`) with function calling |
| Retrieval (RAG) | FastEmbed `paraphrase-multilingual-MiniLM-L12-v2` (about 50 languages, CPU) + ChromaDB |
| Speech | `faster-whisper` (`base`, CPU int8) on the web; Twilio speech on calls |
| Database | SQLite (default) or PostgreSQL through SQLAlchemy 2 + psycopg 3; Alembic migrations |
| Payments | Razorpay Orders + Checkout, HMAC signature checks, webhooks |
| Messaging | Twilio Voice, WhatsApp, SMS, Verify |
| Frontend | Plain HTML, CSS and JavaScript (no build step); self-hosted fonts |
| Ops | Docker, docker compose, Render blueprint, GitHub Actions, optional Sentry |

---

## Project structure

```text
.
├── backend/
│   ├── main.py                 # FastAPI app: routes, middleware, background jobs, serves frontend/
│   ├── schemas.py              # request bodies (Pydantic)
│   ├── core/
│   │   ├── config.py           # paths and .env settings
│   │   ├── database.py         # start-up (create or upgrade the database) and all queries
│   │   ├── db.py               # SQLAlchemy engine; the same SQL runs on SQLite and PostgreSQL
│   │   ├── schema.py           # table definitions (source for Alembic)
│   │   ├── migrate.py          # runs Alembic from the app and the scripts
│   │   └── observability.py    # logs, request ids, security headers, rate limits, Sentry
│   ├── ai/
│   │   ├── assistant.py        # answer_message(): Gemini agent or fallback
│   │   ├── agent.py            # tool-calling loop and the shop tools
│   │   ├── llm.py              # Gemini client
│   │   ├── fallback.py         # rule-based replies
│   │   ├── language.py         # English / Hindi / Hinglish detection
│   │   ├── knowledge.py        # FAQ, product and offer retrieval
│   │   ├── embeddings.py       # multilingual embedding model
│   │   └── speech.py           # Whisper speech-to-text
│   ├── services/               # business logic shared by routes and the agent
│   │   ├── catalog.py          # product search and filters
│   │   ├── payments.py         # checkout, confirmation, webhooks, expiry of unpaid orders
│   │   ├── razorpay_gateway.py # Razorpay API and signatures
│   │   ├── whatsapp.py         # WhatsApp conversations
│   │   ├── notifications.py    # order update messages (WhatsApp, template, SMS)
│   │   ├── twilio_messaging.py # Twilio sending, media, signatures, Verify
│   │   ├── analytics.py        # event logging, dashboard numbers, conversation review
│   │   ├── stock_alerts.py     # low stock, wishlists, back-in-stock
│   │   ├── vector_store.py     # ChromaDB index sync and status
│   │   ├── auth.py             # staff and customer accounts, sessions, sign-in codes
│   │   └── maintenance.py      # daily retention and clean-up
│   └── routes/                 # HTTP endpoints (see API reference)
│       ├── chat.py  shop.py  payments.py  admin.py  auth.py
│       └── twilio.py  whatsapp.py  system.py
├── frontend/
│   ├── index.html  shop.css  script.js  site.js     # storefront
│   ├── admin.html  admin.js  admin-insights.js      # admin dashboard
│   ├── pay.html  pay.js                             # payment-link page (WhatsApp orders)
│   ├── style.css  theme.css                         # admin and pay page styles
│   ├── fonts/                                       # Archivo, Archivo Black, Bodoni Moda
│   └── products/                                    # sample product photos
├── data/
│   ├── products.csv            # sample catalogue (loaded on first start)
│   ├── shop_faq.txt            # shop policies and FAQ (indexed for RAG)
│   ├── shop.db                 # SQLite database (created automatically, not committed)
│   └── vector_store/           # ChromaDB index (created automatically, not committed)
├── migrations/                 # Alembic migrations (alembic.ini at the root)
├── scripts/
│   ├── manage_staff.py         # list, create, reset-password, disable, enable staff
│   └── migrate_sqlite_to_postgres.py
├── tests/                      # unittest suites (no API keys needed)
├── Dockerfile  docker-compose.yml  render.yaml  .dockerignore
├── .github/workflows/ci.yml
├── .env.example
└── requirements.txt
```

Where new code goes: AI and prompts in `backend/ai/`, shared business logic in `backend/services/`, endpoints in `backend/routes/`, settings in `backend/core/config.py`.

---

## Quick start (local)

The commands below are for **Windows PowerShell**. On macOS or Linux, use `python3 -m venv venv` and `source venv/bin/activate`.

### 1. Get the code

```powershell
git clone https://github.com/apurvaagarwal54-collab/Fashion_Voice_Assistant-.git
cd Fashion_Voice_Assistant-
```

### 2. Create a virtual environment and install dependencies

```powershell
py -3.13 -m venv venv          # 3.11 or 3.12 also work
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first. You can also skip activation and call `.\venv\Scripts\python` directly.

### 3. Create your settings file

```powershell
Copy-Item .env.example .env
```

Open `.env` and set at least:

- `GEMINI_API_KEY`: create a key at https://aistudio.google.com/apikey. Without it, the assistant runs in fallback mode.
- `ADMIN_TOKEN`: a random value of 16 or more characters, used once to create the owner account. Generate one with:

  ```powershell
  python -c "import secrets; print(secrets.token_urlsafe(32))"
  ```

Everything else is optional. See [Configuration](#configuration-env).

### 4. Start the server

```powershell
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Add `--reload` during development to restart on code changes. The **first start** takes a minute or two:
- it creates `data/shop.db` and loads the sample products
- it downloads the Whisper model and the embedding model (about 220 MB) into `.cache/`
- it builds the search index

Later starts are quick.

### 5. Open it

| Page | URL |
|---|---|
| Storefront | http://127.0.0.1:8000 |
| Admin dashboard | http://127.0.0.1:8000/admin |
| Interactive API docs | http://127.0.0.1:8000/docs |
| Health / status | http://127.0.0.1:8000/health |

On the **first visit to /admin**, enter your `ADMIN_TOKEN` and choose the owner's username and a password of 10 or more characters. After that, everyone signs in with their own account. Press `Ctrl+C` in the terminal to stop the server.

---

## Configuration (.env)

All settings live in `.env`; see `.env.example` for the full commented list. **Never commit `.env`.** It is already in `.gitignore`. Restart the server after any change.

### Core

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | empty | Gemini key. Empty means rule-based fallback mode. |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Model name; check Google's current model list. |
| `ADMIN_TOKEN` | placeholder | One-time token to create the first owner account (16+ characters, not the placeholder). |
| `EMBEDDING_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | Any FastEmbed model. Changing it rebuilds the index. |
| `PUBLIC_BASE_URL` | empty | Public `https://` address. Needed for Twilio signatures behind a tunnel, WhatsApp photos and payment links. |

### Payments

| Variable | Default | Purpose |
|---|---|---|
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | empty | Enable "Pay online". Use `rzp_test_...` keys while testing. |
| `RAZORPAY_WEBHOOK_SECRET` | empty | The secret you chose for the Razorpay webhook (not the key secret). |
| `PAYMENT_HOLD_MINUTES` | `15` | How long an unpaid online order holds its stock (5–60). |
| `COD_ENABLED` | `true` | Offer cash on delivery. |
| `PAYMENT_LINK_SECRET` | derived | Signs WhatsApp payment links. |

### Twilio (calls, WhatsApp, SMS, sign-in codes)

| Variable | Purpose |
|---|---|
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` | Account credentials. The auth token is also used to verify webhook signatures. |
| `TWILIO_PHONE_NUMBER` | Number for incoming voice calls. |
| `TWILIO_SPEECH_LANGUAGE` | Speech locale for calls (default `en-IN`). |
| `TWILIO_WHATSAPP_FROM` | WhatsApp sender, for example the sandbox `whatsapp:+14155238886`. |
| `TWILIO_WHATSAPP_TEMPLATE_SID` | Approved template for order updates after the 24-hour window. |
| `TWILIO_SMS_FROM` | SMS fallback sender. |
| `TWILIO_VERIFY_SERVICE_SID` | Twilio Verify service for customer sign-in codes. |
| `OWNER_ALERT_PHONE` | Owner's phone for low-stock alerts. |

### Production and operations

| Variable | Default | Purpose |
|---|---|---|
| `APP_ENV` | `development` | `production` turns on secure cookies, HSTS and JSON logs, hides `/health` details and disables development sign-in codes. |
| `DATABASE_URL` | empty (SQLite) | For example `postgresql+psycopg://user:pass@host:5432/db`. |
| `POSTGRES_PASSWORD` | empty | Password for the docker compose PostgreSQL container. |
| `DEV_LOGIN_CODES` | `true` | Development only: print customer sign-in codes in the server log. |
| `COOKIE_SECURE` | auto | Force HTTPS-only cookies on or off. |
| `ALLOWED_ORIGINS` | empty | Other sites allowed to call the API from a browser (CORS). |
| `RATE_LIMIT_ENABLED` | `true` | Per-IP limits on sign-in, codes, checkout and chat. |
| `LOG_FORMAT` / `LOG_LEVEL` | auto / `INFO` | `text` or `json`. |
| `SENTRY_DSN` | empty | Error reporting (`pip install sentry-sdk`). |
| `CHAT_RETENTION_DAYS` | `90` | Days to keep chat text (`0` keeps it forever). |
| `LOW_STOCK_THRESHOLD` | `5` | Stock level that counts as "needs restocking". |
| `OUTBOUND_CALLS_ENABLED` | `false` | Automated promotional calling is deliberately disabled. |

---

## Using the app

### Talking to the assistant

Type in the chat box, or press **Speak** and talk. Some things to try:

| You say | What happens |
|---|---|
| "Show me red kurtis" | Searches the catalogue; product cards appear next to the chat. |
| "Kurtis under ₹1500" | Searches with a price filter. |
| "डेनिम जैकेट कितने की है?" | Answers in Hindi with the live price. |
| "What sizes does it come in?" | Uses the conversation context to read that product's sizes. |
| "Add the M to my cart" | Adds the product in size M; the cart badge updates. |
| "Return policy kya hai?" | Answers from the shop FAQ through RAG, in Hinglish. |
| "Any offers on shirts?" | Lists only offers that are currently valid. |
| "Check order FS-AB12CD34, phone 98765 43210" | Shows the order status (the phone must match the one used at checkout). |

Each `/chat` and `/voice` reply includes `mode` (`agent` or `fallback`) and `cart_updated`. Voice replies also show a "You said:" line so you can see what Whisper heard.

### Storefront sections

- **Hero:** buttons that go to the catalogue or the assistant.
- **Looks:** a three-model carousel (autoplay, arrows, numbers or drag). The side panel lists the real products in the look with size buttons, and **Add look – ₹total** adds every item.
- **New in:** in-stock products that slide sideways as you scroll. Click one to open it in the catalogue.
- **Shop the collection:** the assistant on the left, and filters plus the product grid on the right. Each card has a size picker, **Add to cart**, **♡ Save**, **Similar items**, and **Notify me** for sold-out products.
- **Campaign:** a link to start chatting.
- **Cart drawer:** cart, checkout, the signed-in account and order tracking.

The page works from 320 px phones up to large monitors and respects the "reduce motion" system setting.

### Checkout and orders

1. Add items (pick a size), open the **cart**, and enter your name, phone and address. Signed-in customers can pick a saved address.
2. Choose **Pay online** or **Cash on delivery**:
   - **Cash on delivery:** the order is *Received* and the stock is taken. It becomes *paid* when staff mark it *Delivered*.
   - **Pay online:** the order is *Pending payment* and its stock is held for `PAYMENT_HOLD_MINUTES`. Razorpay Checkout opens, and after a verified payment the order is *Confirmed*. A **Pay now** button allows retries until the hold ends. After that the order becomes *Payment failed*, the stock is released and the items go back into the cart.
3. To **track** an order, open the cart panel and enter the order number with the phone number used at checkout.
4. Cancelling restores stock exactly once. A cancelled order that was paid online is marked **REFUND DUE**; refund it from the Razorpay dashboard.

### Customer accounts

Open **Account** (the person icon), enter your mobile number and type the 6-digit code you receive:
- Codes expire after 10 minutes, allow 5 attempts, and at most 3 can be requested every 15 minutes.
- When you sign in, earlier guest orders placed with your number are added to your account.
- You can save up to 10 addresses.
- **Locally without Twilio**, the code is printed in the server terminal (`DEV_LOGIN_CODES=true`).

### Admin dashboard

| Role | Can do |
|---|---|
| **Staff** | Manage products, offers, orders, reviews and stock; view insights and conversations. |
| **Owner** | Everything staff can do, plus delete products and offers, edit call consent, preview campaigns and manage staff accounts. |

- **Staff accounts:** the owner adds and disables staff here. Changing an account signs it out everywhere, and the last active owner can't be removed.
- **Forgot a password?** On the server, run `python scripts/manage_staff.py reset-password <username>`. The script also supports `list`, `create`, `disable` and `enable`.
- **Rebuild search index:** use this after editing `data/shop_faq.txt`. Product and offer edits are re-indexed automatically.
- **Product images:** use `/products/<file>.jpg`, with the file placed in `frontend/products/`, or any `https://` image URL. Only use images you have the right to show.

---

## Optional integrations

### Razorpay online payments

Without keys, checkout offers cash on delivery only.

1. Create an account at https://dashboard.razorpay.com and stay in **Test mode**.
2. Go to **Account & Settings → API Keys → Generate Test Key** and put the values in `.env`: `RAZORPAY_KEY_ID=rzp_test_...` and `RAZORPAY_KEY_SECRET=...`. The secret never leaves the server.
3. Make sure **payment capture is automatic** (Account & Settings → Payment capture).
4. Restart the server. The cart now shows "Pay online" with a *Test mode* note. Pay with Razorpay's test cards or test UPI IDs; no real money moves.

**Webhooks** are recommended, and required in production. A background job every minute already checks payments whose hold time has run out, so local testing works without webhooks. The webhook confirms payments right away even if the customer closes the browser:

1. Expose the server over HTTPS (with a tunnel such as cloudflared or ngrok, or a deployed host).
2. In Razorpay, go to **Webhooks → Add New Webhook**:
   - URL: `https://YOUR-HOST/api/payments/webhook`
   - events: `payment.captured`, `order.paid` and `payment.failed`
   - a secret of your choice
3. Put that secret in `RAZORPAY_WEBHOOK_SECRET` and restart.

Webhooks with a bad signature are rejected, and repeated deliveries of the same event are ignored. **Going live** needs a business account with completed KYC, `rzp_live_...` keys, the live webhook and HTTPS.

### Twilio phone calls

This needs a Twilio account, a voice-capable number and a public HTTPS address. Provider charges apply.

1. Set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` and `TWILIO_SPEECH_LANGUAGE` in `.env`, then restart.
2. Expose port 8000 over HTTPS and set `PUBLIC_BASE_URL` to that address, so signature checks use the URL Twilio signed.
3. In the number's voice settings, set **A call comes in** to `https://YOUR-HOST/twilio/voice` (HTTP POST).
4. Call the number. Twilio transcribes each turn, sends it to `/twilio/gather` and speaks the assistant's reply. Follow-up questions keep the conversation going.

Calls use Twilio's own speech recognition and voices, not Whisper. Check which locales your account supports before relying on Hindi (`hi-IN`); Hinglish works best with `en-IN`. **Automated outbound promotional calls are deliberately not implemented**; the admin "campaign preview" only shows a script.

### WhatsApp assistant and order updates

To try it with the free **Twilio WhatsApp sandbox**:

1. In the Twilio Console, open *Messaging → Try it out → Send a WhatsApp message* and join the sandbox from your phone.
2. Set these in `.env` and restart:
   ```
   PUBLIC_BASE_URL=https://your-tunnel.example
   TWILIO_ACCOUNT_SID=AC...
   TWILIO_AUTH_TOKEN=...
   TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
   ```
3. In the sandbox settings, set **When a message comes in** to `https://your-tunnel.example/whatsapp/webhook` (POST).
4. Message the sandbox number, for example "show me hoodies under 2000", then "add the M size", then "I want to order". The assistant collects your name, address and payment method, repeats the order back and places it after you say yes. Online payment sends a link to `/pay.html`.
5. In the admin dashboard, mark the order *Shipped*. The customer gets a WhatsApp update, and **Customer messages** logs it.

Rules built in:
- Updates only go to customers who opted in at checkout or who ordered on WhatsApp. **STOP** turns them off and **START** turns them back on.
- Free-form WhatsApp messages are only allowed within 24 hours of the customer's last message. For later updates, set an approved `TWILIO_WHATSAPP_TEMPLATE_SID` (`{{1}}` = order number, `{{2}}` = status) or `TWILIO_SMS_FROM`. Otherwise the update is logged as skipped.
- Product photos need `PUBLIC_BASE_URL`, and voice notes need `faster-whisper`.

### Customer sign-in codes (Twilio Verify)

Create a Verify service in the Twilio Console and set `TWILIO_VERIFY_SERVICE_SID=VA...`. Twilio then sends and checks the codes. Without Verify, codes go out through your SMS or WhatsApp sender. Without either, they only appear in the development log (never in production).

---

## API reference

Full interactive documentation is at **`/docs`** (Swagger) while the server runs. Main endpoints:

### Assistant
| Method | Path | Description |
|---|---|---|
| POST | `/chat` | Text message → reply, products, `mode`, `cart_updated` |
| POST | `/voice` | Audio upload → transcript + reply |
| POST | `/phone/message` | Phone-style text turn (for testing) |
| POST | `/twilio/voice`, `/twilio/gather` | Twilio voice webhooks |
| POST | `/whatsapp/webhook` | Twilio WhatsApp webhook |

### Shop
| Method | Path | Description |
|---|---|---|
| GET | `/api/products` | Catalogue with filters (`q`, `category`, `color`, `size`, `min_price`, `max_price`, `include_sold_out`) |
| GET | `/api/recommendations/{product_id}` | Similar items |
| GET | `/api/offers` | Currently valid offers |
| GET / POST / DELETE | `/api/cart/...` | View, add to and remove from the cart |
| GET / POST / DELETE | `/api/wishlist/...` | Saved items |
| POST | `/api/back-in-stock` | "Notify me" request |
| POST | `/api/checkout` | Place an order (COD or start an online payment) |
| GET | `/api/order/{order_number}?phone=` | Track an order |

### Payments
| Method | Path | Description |
|---|---|---|
| GET | `/api/payments/config` | Which payment methods are on (public key id only) |
| GET | `/api/payments/{order_number}/options` | Retry options for a pending order |
| POST | `/api/payments/verify` | Verify a Checkout payment signature |
| POST | `/api/payments/webhook` | Razorpay webhook |

### Accounts
| Method | Path | Description |
|---|---|---|
| GET / POST | `/api/auth/staff/{status,setup,login,logout}` | Staff sign-in and first-owner set-up |
| GET / POST | `/api/auth/customer/{status,request-code,verify,logout}` | Customer code sign-in |
| GET / PATCH | `/api/account` | Customer profile and order history |
| POST / DELETE | `/api/account/addresses` | Saved addresses |

### Admin (staff sign-in required)
`/api/admin/summary`, `products`, `orders`, `offers`, `analytics`, `conversations`, `reviews`, `stock-alerts`, `notifications`, `call-consents`, `campaign-preview`, `search-index` (+ `/rebuild`) and `staff` (owner only).

### System
| Method | Path | Description |
|---|---|---|
| GET | `/health` | Status of Gemini, Whisper, payments, WhatsApp and the search index (minimal in production unless signed in) |
| GET | `/ready` | 200 when the database is reachable and migrated, otherwise 503 (use it as a host health check) |

Non-GET requests from signed-in sessions must send the `X-CSRF-Token` header; the frontend does this for you.

Example in PowerShell:

```powershell
$body = @{ message = "Show me red kurtis"; session_id = "test-session" } | ConvertTo-Json
Invoke-RestMethod -Uri http://127.0.0.1:8000/chat -Method Post -ContentType "application/json" -Body $body
```

---

## Testing

The tests use Python's built-in `unittest`. Gemini, Razorpay and Twilio are replaced with fakes, so **no API keys or internet are needed**.

```powershell
python -m unittest discover -s tests -v
```

| Suite | Covers |
|---|---|
| `test_regressions.py` | Follow-up matching, stock and order handling, retrieval, offers, database upgrades |
| `test_agent.py` | Gemini tool calling, cart sizes, order lookup, fallback |
| `test_payments.py` | Checkout, signatures, forged and duplicate webhooks, expiry, late payments, refunds, last-unit race |
| `test_analytics.py` | Event logging, topics, conversion, sales numbers, flags, wishlists, stock alerts |
| `test_whatsapp.py` | WhatsApp replies, voice notes, STOP, 24-hour rule, WhatsApp ordering, payment links |
| `test_vector_store.py` | ChromaDB persistence, re-indexing, filters, keyword fallback |
| `test_accounts.py` | Staff roles, first-owner set-up, customer codes, order history, addresses |
| `test_security.py` | CSRF, rate limits, security headers, log redaction, `/ready`, retention |

Optional extra runs:

```powershell
# Real multilingual embedding model (downloads it on first run)
$env:RUN_MODEL_TESTS = "1"; python -m unittest tests.test_vector_store -v

# Database suites on PostgreSQL
$env:TEST_POSTGRES_URL = "postgresql+psycopg://postgres:password@127.0.0.1:5432/fashion_test"
python -m unittest discover -s tests -p "test_postgres.py"

# Real Gemini answers in English, Hindi and Hinglish (uses your key, small cost)
# Cases: tests/ai_cases.json   Report: data/ai_eval_report.json
$env:RUN_AI_EVALS = "1"; python -m unittest tests.test_ai_answers -v
```

**CI:** `.github/workflows/ci.yml` runs lint, the tests on SQLite and PostgreSQL, a migration-versus-schema check and a Docker build on every push and pull request.

---

## Running with Docker and PostgreSQL

Set `POSTGRES_PASSWORD` (and your keys) in `.env`, then run:

```powershell
docker compose up --build
```

- The app runs at http://127.0.0.1:8000 against a PostgreSQL 17 container.
- Models and the search index are kept in Docker volumes, so only the first start downloads them.
- The container runs as a non-root user and uses `/ready` as its health check.

**Using PostgreSQL without Docker:** set `DATABASE_URL`. The tables are created or migrated automatically at start-up. To copy existing SQLite data across:

```powershell
$env:DATABASE_URL = "postgresql+psycopg://fashion:password@localhost:5432/fashion"
python scripts/migrate_sqlite_to_postgres.py
```

**Changing the schema:** edit `backend/core/schema.py`, then run `alembic revision --autogenerate -m "what changed"`, review the generated file in `migrations/versions/`, and restart (or run `alembic upgrade head`).

---

## Deployment

**Render (blueprint):**
1. Choose **New → Blueprint** and pick this repository. `render.yaml` creates the web service and a PostgreSQL database.
2. Enter your secrets when Render asks. They stay in Render, not in git.
3. Set `PUBLIC_BASE_URL` to the final `https://` address.
4. Point the Twilio voice and WhatsApp webhooks and the Razorpay webhook at that address.
5. Choose a plan with about **2 GB of memory** for Whisper and the embedding model.

**Any other Docker host** works the same way with the `Dockerfile`:
- run **one** app container per database, because background jobs run inside the app
- run it behind HTTPS
- set `APP_ENV=production`
- use `/ready` as the health check

---

## Security and privacy

- **Secrets** live only in `.env` or the host's secret store. The Razorpay key secret, webhook secret and Twilio token never reach the browser.
- **Passwords** are hashed with scrypt. **Sessions** use HttpOnly, SameSite=Lax cookies, and the database stores only a hash of each session token. Every session has its own **CSRF** token.
- **Webhooks** (Razorpay, Twilio) are checked against their signatures.
- **Rate limits** apply per IP to sign-in, sign-in codes, checkout and chat.
- **Security headers:** a strict Content-Security-Policy, HSTS on HTTPS, `X-Frame-Options` and others.
- **Logs** are JSON in production and have keys, tokens and phone numbers removed. Every response carries an `X-Request-ID`.
- **Retention:** chat text is deleted after `CHAT_RETENTION_DAYS`; conversations under open review are kept until resolved.
- **Customer data:** order tracking needs the order number *and* the phone number, and customers only see their own orders. Treat the database as private.
- **Calls:** automated outbound promotional calls are disabled. India requires telecom registrations and consent handling; the consent screen is a record-keeping aid only.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Replies look rule-based (`mode: fallback`) | `GEMINI_API_KEY` is missing or Gemini can't be reached. Check `/health` → `gemini_configured` and the terminal, then restart after editing `.env`. |
| Gemini "model not found" | Set `GEMINI_MODEL` to a current model name. |
| The storefront still shows the old design | Press `Ctrl+F5` to reload without the browser cache. |
| Whisper unavailable | Check the terminal error and reinstall the requirements in the venv. The model downloads on the first start. |
| Wrong voice transcript | Check the "You said:" line. Use a quiet room, keep the mic close and keep messages short. |
| Search index stuck on "building" | The first start downloads about 220 MB; keyword search works meanwhile. Check `/health` → `search_index`. Deleting `data/vector_store/` forces a rebuild. |
| Admin set-up rejects the token | `ADMIN_TOKEN` must be 16+ characters and not the example placeholder. Restart after changing it. |
| "Security check failed" | Your session changed in another tab; reload the page. |
| "Too many requests" | A rate limit was reached (for example 10 sign-in attempts a minute). Wait a minute. |
| No customer sign-in code arrives | Without Twilio, look in the server terminal (development only). |
| `/ready` returns 503 | The database is unreachable or a migration is pending. Restart, or run `alembic upgrade head`. |
| No "Pay online" option | Set the `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` values and restart. |
| Paid, but the order is still "Pending payment" | The background check confirms it within about a minute of the hold ending, or immediately with the webhook. |
| Razorpay webhook returns 400 | `RAZORPAY_WEBHOOK_SECRET` must match the webhook's secret (not the API key secret). |
| Twilio webhook doesn't connect | The HTTPS tunnel must be running, the URL must be exact and use POST, and `PUBLIC_BASE_URL` must match. |
| Port 8000 is busy | Run with `--port 8001`, or stop whatever is using 8000. |

---

## Before going live

- [ ] Deploy behind HTTPS with `APP_ENV=production` and PostgreSQL.
- [ ] Replace the sample catalogue and FAQ with real products, photos and policies.
- [ ] Test with Razorpay test keys, then switch to live keys and the live webhook.
- [ ] Register WhatsApp templates and Indian SMS sender IDs (DLT) for order updates and sign-in codes.
- [ ] Set up Twilio Verify for customer sign-in.
- [ ] Publish a privacy policy that matches `CHAT_RETENTION_DAYS`.
- [ ] Turn on Sentry (`SENTRY_DSN`) and GitHub branch protection.
- [ ] Test a real phone call, a WhatsApp chat and a payment against the live address.

---

### Credits

- Fonts: Archivo, Archivo Black and Bodoni Moda (SIL Open Font License), self-hosted in `frontend/fonts/`.
- Sample product photos are in `frontend/products/`. The storefront's hero, look and campaign photos load from remote image URLs; replace them with images you own before launch.
