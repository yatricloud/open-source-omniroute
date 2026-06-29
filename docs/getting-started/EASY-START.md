# Easy Start — Run OmniRoute the Simple Way

> **For absolute beginners.** No jargon. Copy, paste, done.
> By the end you'll have OmniRoute running on your computer and answering AI prompts.

OmniRoute is **one address that talks to many AI providers** (Claude, Gemini, free models, and more). You point your app at OmniRoute, and it picks the best AI for you.

```
Your app  ──►  http://localhost:20128/v1  ──►  OmniRoute  ──►  the AI  ──►  answer
```

---

## 1. What you need

- A computer (macOS / Linux / Windows)
- **Node.js** version 22 or 24 installed — check with:
  ```bash
  node -v
  ```
  If you don't have it, install from <https://nodejs.org> (pick the LTS version).

---

## 2. Get the code and start it

Open a terminal and run these one at a time:

```bash
git clone https://github.com/diegosouzapw/OmniRoute.git
cd OmniRoute
npm install        # downloads everything (takes a few minutes the first time)
npm run dev        # starts OmniRoute
```

When you see a line like:

```
[Next] dev server listening on http://0.0.0.0:20128
```

…it's **running**. Keep this terminal window open. (Pressing `Ctrl + C` stops it.)

> 💡 On first start, OmniRoute creates its own secure keys automatically ("zero-config mode"). You don't need to do anything — this is normal and safe.

---

## 3. Open it in your browser

Go to: **<http://localhost:20128>**

You'll be asked for a password. The default password is **`omniroute`** unless you set your own.

> **Want your own password?** Before step 2, copy `.env.example` to `.env` and set `INITIAL_PASSWORD=yourpassword`. You can also change it later in the dashboard under Settings.

---

## 4. Connect an AI provider

OmniRoute needs at least one AI to talk to. You have two easy options:

### Option A — Free models (no signup, fastest)

OmniRoute ships with several **free** providers already available. Skip straight to step 5 and use a model like `auto/best-free` or `auto/cheap`. (Free providers can be rate-limited or flaky — that's normal.)

### Option B — Connect your own account (more reliable)

1. In the dashboard, go to **Providers**.
2. Pick a provider you have:
   - **API key providers** (OpenAI, Anthropic/Claude, Groq, OpenRouter, …): paste the key, click **Save**.
   - **Login / OAuth providers** (Google / Gemini): click **Connect**, sign in, approve.

> **About the Google login redirect:** after you approve, your browser jumps to an address like
> `http://127.0.0.1:20128/callback?...`. That's automatic — OmniRoute catches it and finishes the
> connection. If the page didn't load (e.g. server wasn't running yet), just **paste that full URL
> into your browser's address bar** while OmniRoute is running. The login codes expire in a few
> minutes, so if it says "expired/invalid", simply click **Connect** again for a fresh link.

---

## 5. Use it — the 3 things every app needs

Whatever app or tool you connect, you give it the same three values:

| Field        | Value                                                    |
| ------------ | -------------------------------------------------------- |
| **Base URL** | `http://localhost:20128/v1`                              |
| **API key**  | anything, e.g. `sk-local` (ignored when running locally) |
| **Model**    | `auto/cheap`, `auto/best-coding`, `auto/best-free`, …    |

### Quick test (terminal)

```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"auto/cheap","messages":[{"role":"user","content":"hello"}]}'
```

If you get a reply, **everything works.** 🎉

### Use it in code

**Python**

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:20128/v1", api_key="sk-local")
r = client.chat.completions.create(
    model="auto/cheap",
    messages=[{"role": "user", "content": "hello"}],
)
print(r.choices[0].message.content)
```

**JavaScript / Node**

```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "http://localhost:20128/v1", apiKey: "sk-local" });
const r = await client.chat.completions.create({
  model: "auto/cheap",
  messages: [{ role: "user", content: "hello" }],
});
console.log(r.choices[0].message.content);
```

### Use it in popular tools

- **Cursor** → Settings → Models → enable "Override OpenAI Base URL" → `http://localhost:20128/v1`, key `sk-local`, add model `auto/best-coding`.
- **Continue (VS Code)** → `config.json`:
  ```json
  {
    "models": [
      {
        "title": "OmniRoute",
        "provider": "openai",
        "apiBase": "http://localhost:20128/v1",
        "apiKey": "sk-local",
        "model": "auto/best-coding"
      }
    ]
  }
  ```
- **Any "OpenAI-compatible" chat app** (Chatbox, LibreChat, …) → set the API Host / Base URL to `http://localhost:20128/v1`.

---

## 6. The smart "auto" models (recommended)

Instead of memorizing model names, use an `auto/*` route and OmniRoute picks the best **available, healthy** model for the job:

| Model              | Use it for                      |
| ------------------ | ------------------------------- |
| `auto/cheap`       | everyday chat, cheapest         |
| `auto/best-coding` | writing / fixing code           |
| `auto/reasoning`   | hard reasoning & math           |
| `auto/best-vision` | images                          |
| `auto/best-free`   | free providers only             |
| `auto/claude-opus` | force a Claude Opus class model |

See the full list anytime at **<http://localhost:20128/v1/models>**.

---

## 7. Start & stop later

```bash
cd OmniRoute
npm run dev     # start  (then open http://localhost:20128)
# Ctrl + C       # stop
```

Your data (settings, connected providers, history) is saved in `~/.omniroute/` and survives restarts.

---

## 8. Common problems

| You see…                                                        | Fix                                                                                                                                       |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `localhost refused to connect` / `ERR_CONNECTION_REFUSED`       | The server isn't running. Run `npm run dev` and wait for the "listening on …20128" line, then reload.                                     |
| Login code "expired" or "invalid"                               | The Google code expired (a few minutes). Click **Connect** again for a fresh link.                                                        |
| A free model errors (e.g. "anti-abuse challenge", rate limited) | Free public providers are flaky. Use `auto/best-free` (it tries several) or connect your own provider in step 4B.                         |
| Out of memory while building with **Docker**                    | Give Docker more RAM (Docker Desktop → Settings → Resources → Memory: 12 GB+), or just run locally with `npm run dev` (no Docker needed). |

More help: [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) · Provider details: [PROVIDERS-GUIDE.md](./PROVIDERS-GUIDE.md) · Free options: [FREE-TIERS-GUIDE.md](./FREE-TIERS-GUIDE.md)

---

**That's it.** Run `npm run dev`, open <http://localhost:20128>, connect one provider, point your app at `http://localhost:20128/v1`, and use an `auto/*` model. 🚀
