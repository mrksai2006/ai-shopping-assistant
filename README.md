# AI Shopping Assistant

Maya is a Telegram shopping and styling assistant that finds real Amazon India product picks and gives personalized style advice — over text or voice.

[Watch the demo video](https://drive.google.com/file/d/1gSDr3SyyhqijcJiSB5bBX3RjBA7a1Ncs/view?usp=drive_link)

## Demo

| Text request | Voice request |
| --- | --- |
| ![Text request and product reply in Telegram](assets/text-demo.png) | ![Voice note and product reply in Telegram](assets/voice-demo.png) |

![Amazon India product results returned in Telegram](assets/product-results.png)

## Features

- **Amazon India product search** — ask for something like "smartphones under 20000" and get up to five real listings with price, rating, key specs and a buy link.
- **Styling consultant mode** — for questions like "how to style a blue kurti", Maya asks about occasion, color and weather first, then suggests outfits, footwear and accessories.
- **Text and voice input** — text messages go straight to the agent; voice notes are fetched from Telegram, renamed from `.oga` to `.ogg` and transcribed with Groq Whisper.
- **Per-user memory** — Redis Chat Memory keeps each Telegram user's conversation context for 24 hours.
- **Grounded answers** — products come live from ScraperAPI's Amazon search HTML; the agent is instructed to show only real scraped data and never invent listings.
- **Telegram-native replies** — the answer is sent back to the same chat in a short, formatted message.

## Tech stack

| Part | Technology |
| --- | --- |
| Workflow engine | [n8n](https://n8n.io/) (LangChain AI Agent, tool and memory nodes) |
| Chat model | Google Gemini (`models/gemini-3.1-flash-lite`) |
| Product search | [ScraperAPI](https://www.scraperapi.com/) → Amazon India (`amazon.in`) |
| Speech-to-text | Groq Whisper (`whisper-large-v3-turbo`) |
| Memory | Redis Chat Memory (session TTL: 24 hours) |
| Messaging | Telegram Bot API |
| Runtime | n8n local or n8n Cloud |

## Setup & Run

### Prerequisites

- [n8n](https://n8n.io/) local or [n8n Cloud](https://n8n.io/cloud/)
- Telegram bot token from [@BotFather](https://t.me/BotFather)
- Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)
- Groq API key from [Groq Console](https://console.groq.com/keys)
- ScraperAPI key from [ScraperAPI](https://www.scraperapi.com/)
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) or [ngrok](https://ngrok.com/download) for a simple tunnel (only needed when n8n runs locally)

### 1. Get the workflow file

```bash
git clone https://github.com/mrksai2006/ai-shopping-assistant.git
```

There is no build or install step — the whole assistant is the single file `workflow/ai-shopping-assistant.json`.

### 2. Import it into n8n

- **n8n Cloud:** open your workspace → **Workflows** → **Create Workflow** → **⋯** menu → **Import from File…** → select `workflow/ai-shopping-assistant.json`.
- **n8n local (UI):** open `http://localhost:5678` and import the same file the same way.
- **n8n local (CLI, optional):**

```bash
n8n import:workflow --input=workflow/ai-shopping-assistant.json
```

### 3. Add credentials and keys

Open the imported **AI Shopping Assistant** workflow and fill these in:

| Node | What to do |
| --- | --- |
| **Telegram Trigger**, **Get a file**, **Send a text message** | Create or select a **Telegram** credential and paste your bot token. |
| **Google Gemini Chat Model** | Create or select a **Google Gemini** credential with your Gemini API key. |
| **Scraper API** | Open the node → *Query Parameters* → replace `YOUR_SCRAPERAPI_KEY` with your ScraperAPI key. |
| **HTTP Request** (Groq Whisper) | Open the node → *Header Parameters* → replace `YOUR_GROQ_API_KEY` in `Bearer YOUR_GROQ_API_KEY` with your Groq key. |
| **Redis Chat Memory** | Create or select a **Redis** credential pointing to your Redis instance (host, port, password). |

Click **Save**.

### 4. Make local n8n reachable from Telegram

Telegram sends bot updates to a public HTTPS webhook, so a local URL like `http://localhost:5678` cannot receive them directly. **n8n Cloud already has a public HTTPS URL — skip to step 5.**

For local n8n, start a tunnel in a terminal:

```bash
cloudflared tunnel --url http://localhost:5678
```

Or use ngrok: `ngrok http 5678`. Copy the generated `https://...` URL, then start n8n with that URL as its webhook base:

```bash
WEBHOOK_URL=https://<your-tunnel-url>/ n8n start
```

Using npx? Run `WEBHOOK_URL=https://<your-tunnel-url>/ npx n8n start`. On Windows PowerShell:

```powershell
$env:WEBHOOK_URL = "https://<your-tunnel-url>/"; npx n8n start
```

### 5. Publish and chat

Click **Publish** in the top-right corner (on older n8n versions, toggle **Active** on). Then message your bot on Telegram:

- `smartphones under 20000`
- `running shoes under 2000`
- `how to style a blue kurti`
- Or send a voice note saying any of the above.

The reply arrives in the same chat.

## How it works

![n8n workflow: Telegram trigger, voice transcription branch, Maya AI Agent with Gemini, Redis memory and ScraperAPI tool](assets/workflow.png)

1. **Trigger** — `Telegram Trigger` fires on each new message, and the `If` node checks whether the message contains a voice note.
2. **Voice path** — `Get a file` downloads the note, `Code in Python` renames it from `.oga` to `.ogg`, and `HTTP Request` posts the audio to Groq's `/audio/transcriptions` endpoint (`whisper-large-v3-turbo`). The transcript becomes the prompt.
3. **Text path** — `Edit Fields1` copies the message text into the same `prompt` field.
4. **Agent** — the `AI Agent` node runs the "Maya" persona on Google Gemini. It either searches Amazon India for real products or gives styling advice after a few clarifying questions.
5. **Tools and memory** — `Scraper API` is an HTTP tool the agent calls with an `amazon.in/s?k=...` search URL; ScraperAPI fetches the page and returns just the `div.s-search-results` block. `Redis Chat Memory` stores conversation history keyed by Telegram user ID for 24 hours.
6. **Reply** — `Send a text message` delivers the agent's answer back to the Telegram chat.

## Project structure

```text
ai-shopping-assistant/
├── workflow/
│   └── ai-shopping-assistant.json   # n8n workflow export (12 nodes: agent, tools, memory, voice/text paths)
├── assets/
│   ├── text-demo.png                # Telegram text conversation
│   ├── voice-demo.png               # Telegram voice note conversation
│   ├── product-results.png          # Amazon India results returned by Maya
│   └── workflow.png                 # n8n canvas diagram
├── .env.example                     # credential reference (not auto-loaded)
├── .gitignore
├── LICENSE                          # MIT
└── README.md
```

The assistant itself is the single file `workflow/ai-shopping-assistant.json`: it holds the Maya system prompt, Gemini chat model, Redis memory, Groq transcription request, ScraperAPI tool and Telegram trigger/reply nodes. The workflow export contains placeholder keys only; real credentials stay in your n8n instance (or a local `.env`, which is gitignored).
