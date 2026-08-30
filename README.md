# ClutchAI

A zero-judgment, social-aware financial co-pilot for students — a Dynamic
Safe-to-Spend Runway, a "Can I Go?" natural-language scenario simulator, an
Academic Pace Predictor, and a micro-surplus savings vault.

**Runs with real AI connected by default:** the "Can I Go?" simulator is
already wired up to a live Gemini-powered backend — anyone who opens this
site gets genuine AI analysis with no setup on their end. If that backend
is ever unreachable, it automatically falls back to a rule-based "simulated
AI" that mimics the real thing, so the feature never just breaks. You can
switch any visitor's own browser to demo mode, or point it at a different
backend, from the pill top-right (see section 6).

This README assumes you've never used GitHub before. Follow it top to bottom.

---

## 1. What you're getting

- `index.html`, `style.css`, `app.js` — the whole app. No build step, no
  installs. Open `index.html` in any browser and it works immediately.
- `worker.js` — an optional, tiny backend you can deploy for free (see
  section 6) that lets "Can I Go?" use real Gemini AI instead of the
  built-in demo logic. Not needed for the app to work at all.
- No backend is required by default, and no database ever. Your
  transactions and settings live in your browser's `localStorage`.
  Clearing your browser data clears them.
- The "Can I Go?" simulator runs entirely in your browser in demo mode —
  nothing is sent anywhere. No account, no API key, no backend needed.

## 2. Create a GitHub account

1. Go to [github.com](https://github.com) and click **Sign up**.
2. Pick a username, email, and password, and verify your email.
   That's it — GitHub itself is free for what we're doing.

## 3. Create the repository (this is just a project folder, hosted online)

1. Once logged in, click the **+** icon top-right → **New repository**.
2. Repository name: `clutchai` (lowercase, no spaces).
3. Keep it **Public** (required for the free version of GitHub Pages).
4. Leave "Add a README" unchecked — we already have one.
5. Click **Create repository**.

## 4. Upload the files (no command line needed)

1. On your new (empty) repo page, click **uploading an existing file**.
2. Drag in the four core files: `index.html`, `style.css`, `app.js`,
   `README.md`. You can also include `worker.js` for reference/version
   control — it doesn't get deployed by GitHub Pages, it's just source
   you'll copy into Cloudflare later (section 6), so it's fine to keep here.
3. Scroll down, add a short commit message like "Initial ClutchAI build",
   and click **Commit changes**.

Your code is now on GitHub.

## 5. Turn on GitHub Pages (this makes it a live website)

1. In your repo, click **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
4. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
5. Wait ~1 minute, refresh the page. GitHub will show you a live URL like:
   `https://<your-username>.github.io/clutchai/`

That URL is your working ClutchAI app, live on the internet, free, forever
(as long as the repo stays public).

## 6. Real AI backend — already connected, but here's how it works

This copy of the app already has a live backend baked in
(`DEFAULT_BACKEND_URL` near the top of `app.js`), so "Can I go?" uses real
Gemini AI for anyone who opens the site — nothing to set up. Worth knowing:

- **Shared quota:** every visitor's requests go through the same backend
  and the same Gemini free-tier key. That's fine for sharing with a few
  friends, but if the link gets shared widely, the free tier's daily limit
  could be hit, and everyone would see the demo-mode fallback until it
  resets. There's no cost risk (the free tier doesn't require a card) —
  just a shared-availability one.
- **Any visitor can opt out or override it personally** by clicking the
  "AI connected" pill top-right: clearing the Backend URL field and saving
  switches *that browser* to demo mode; pasting a different URL points
  *that browser* at a different backend instead. Neither of these change
  what other visitors see.
- **To change the site-wide default** (e.g. if you rotate your key or
  redeploy to a new Worker URL), edit the `DEFAULT_BACKEND_URL` constant
  near the top of `app.js` and re-upload it to GitHub.

The rest of this section explains how the backend itself was built, in
case you want to deploy your own from scratch (e.g. for a fork of this
project, or after rotating keys).

**Why there's an extra step here, unlike a normal API key:** an AI key must
never sit in frontend code, because anything in `index.html`/`app.js`/GitHub
is public the moment it's on GitHub Pages — anyone could copy your key and
run up your bill. So instead of pasting a key into the app, you'll deploy a
tiny free backend that holds the key privately, and the app talks to
*that* backend instead. The frontend never sees the key at all.

The whole thing costs nothing and takes about 10 minutes.

### 6.1 Create a Gemini API key

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
   and sign in with a Google account.
2. Click **Create API key** (choose "Create key in new project" if asked).
3. Copy the key somewhere safe temporarily — you'll paste it once into
   Cloudflare in the next step, and nowhere else. The free tier gives you a
   generous number of requests per day on Gemini's Flash models, which is
   what this app uses — plenty for personal use and testing.

### 6.2 Deploy the backend (Cloudflare Workers — free, no install)

This repo includes `worker.js` — a single file, no build step, no npm
install. You paste its contents directly into Cloudflare's website.

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) and sign up
   (free) if you don't have an account.
2. In the left sidebar, click **Workers & Pages** → **Create** →
   **Create Worker**.
3. Give it a name, e.g. `clutchai-backend`, and click **Deploy** (it'll
   deploy a placeholder first — that's fine).
4. Click **Edit code**. Delete everything in the editor, then open
   `worker.js` from this repo, copy its entire contents, and paste it in.
5. Click **Deploy** (top right) to publish your code.

### 6.3 Add your Gemini key as a secret environment variable

This is the step that keeps your key out of GitHub entirely.

1. Still on your Worker's page, go to **Settings** → **Variables and
   Secrets**.
2. Click **Add** (or **Add variable**). Set:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** paste the Gemini key from step 6.1
   - **Type:** choose **Secret** (not "Text"), so it's encrypted and
     never shown again in the dashboard.
3. Click **Save and deploy**.

Your key now lives only on Cloudflare's servers. It is never written to
this repo, never visible in the browser, and never sent to GitHub.

### 6.4 Connect the frontend to your backend

1. On your Worker's page, copy its URL — it looks like
   `https://clutchai-backend.<your-subdomain>.workers.dev`.
2. Open your live ClutchAI app, click the **Demo mode** pill top-right,
   paste that URL into **Backend URL**, and click **Save**.
3. The pill should change to **AI connected (Gemini)**. This URL is just a
   public address, not a secret, so it's fine that it's stored in your
   browser and typed into the app.

### 6.5 Test it

1. Scroll to **Can I Go?**, type a scenario (or click one of the example
   chips), and click **Ask ClutchAI**.
2. You should see a short "reading your message" / "working out the
   trade-off" loading state, then a real, personalized explanation — this
   is now coming from Gemini, based on your actual balance, commitments,
   and runway.
3. If something's misconfigured (wrong URL, Worker not deployed, missing
   secret, Gemini quota hit, etc.), the app will show a short error and
   automatically fall back to the demo-mode estimate instead of breaking —
   check the error message, then re-check steps 6.2–6.3.
4. To go back to demo mode any time, open the pill again and clear the
   Backend URL field.

## 7. Making changes later

Any time you want to edit the app:

1. Go to the file on GitHub (e.g. `app.js`), click the **pencil icon** to
   edit directly in the browser, or drag a replacement file in via
   **Add file → Upload files** to overwrite it.
2. Commit your change. GitHub Pages redeploys automatically within a minute.

No installs, no terminal, no build step, ever — that was a deliberate
choice so this stays easy to maintain.

---

## How the simulator actually works (for your presentation / write-up)

Per the original design brief, the app keeps deterministic math and language
understanding cleanly separated — true whether it's running in demo mode
or with a real backend connected:

1. **Understand** — your message is parsed to pull out structured data:
   amount, timing, category. In demo mode this is keyword and pattern
   matching (`demoExtractExpense()` in `app.js`); with a backend connected,
   this step is a genuine Gemini call instead (`extractExpense()`), made via
   your own backend (`worker.js`) so the app itself never holds an AI key.
2. **Forecast & Simulate** — your current Safe-to-Spend Runway, and what it
   would become after that spend, is calculated in plain JavaScript
   (`simulateSpend()`) — ordinary, deterministic arithmetic, identical in
   both modes, and never sent to any AI model to "recalculate."
3. **Recommend** — those computed numbers, plus your actual balance,
   protected commitments, and runway, feed a set of trade-off templates in
   demo mode (`demoExplainScenario()`), or a real Gemini call
   (`explainScenario()`) that writes a bespoke, personalized explanation of
   the cost, the effect on your runway, and concrete alternatives — never a
   flat yes/no.

This mirrors the "Calculators do math. AI does inference." principle from
the source material: the runway numbers are always exact, and only the
language-understanding layer changes between demo and real-AI mode. If a
real AI call ever fails (bad URL, Worker down, Gemini quota hit), the app
automatically falls back to the demo-mode estimate rather than breaking.

## About the backend and the AI model

- The backend (`worker.js`) is a single-file Cloudflare Worker. It receives
  a system prompt + user prompt from the frontend, calls Gemini's
  `generateContent` endpoint using `GEMINI_API_KEY` (a secret environment
  variable, never in code), and returns just the text.
- It uses `gemini-3.6-flash` — a fast, inexpensive model that's available on
  Gemini's free tier and well-suited to short, structured requests like
  this app's. To use a different Gemini model, change the `GEMINI_MODEL`
  constant near the top of `worker.js` and redeploy.
- The frontend only ever knows your backend's public URL (stored in
  `localStorage`), never the Gemini key itself.

## Limitations (by design)

- No real bank connections — you log transactions manually or via CSV
  upload, deliberately, to avoid the complexity (and security surface) of
  banking APIs like Plaid.
- No database, no accounts, no cross-device sync for your financial data —
  it lives in one browser via `localStorage`. The optional Gemini backend
  is stateless: it only ever sees the single question and numbers you send
  it per request, nothing is stored server-side.
- The Academic Pace Predictor uses periods you add manually (e.g. "Finals
  week") rather than a connected academic calendar, again to keep the
  prototype dependency-free.
