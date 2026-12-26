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
| Local runtime | Docker Compose (n8n + Redis) |

## Setup & Run

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Docker Compose v2
- Telegram bot token from [@BotFather](https://t.me/BotFather)
- Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)
- Groq API key from [Groq Console](https://console.groq.com/keys)
- ScraperAPI key from [ScraperAPI](https://www.scraperapi.com/)
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) or [ngrok](https://ngrok.com/download) (only if your n8n is not already publicly reachable)

### 1. Clone the repo

```bash
git clone https://github.com/mrksai2006/ai-shopping-assistant.git
cd ai-shopping-assistant
```

### 2. Create `.env`

```bash
cp .env.example .env
```

Generate a random encryption key and put it in `N8N_ENCRYPTION_KEY`:

```bash
openssl rand -hex 32
```

Keep your Telegram, Gemini, Groq and ScraperAPI keys handy — you will enter them in n8n in step 6.

### 3. Start n8n and Redis

```bash
docker compose up -d
```

n8n is now at http://localhost:5678 (the first start downloads the n8n image and runs database migrations) and can reach Redis at host `redis`, port `6379`.

### 4. Expose n8n to Telegram

The Telegram Trigger node receives updates through a Telegram webhook, so Telegram needs a public HTTPS URL that reaches your n8n.

In a second terminal, open a quick tunnel:

```bash
cloudflared tunnel --url http://localhost:5678
```

Copy the generated `https://<random>.trycloudflare.com` URL, set it as `WEBHOOK_URL` in `.env` (with a trailing slash), then apply the change:

```bash
docker compose up -d
```

If n8n is already on a public HTTPS URL (n8n Cloud, VPS, reverse proxy), set `WEBHOOK_URL` to that URL and skip the tunnel. Quick-tunnel URLs change on every restart; use a named tunnel or deploy n8n publicly for a 24/7 bot.

### 5. Import the workflow

```bash
docker compose exec -T -u node n8n n8n import:workflow --input=/workflows/ai-shopping-assistant.json
```

### 6. Add credentials in n8n

Open http://localhost:5678 (or your public URL), create the owner account if prompted, and open the **AI Shopping Assistant** workflow.

| Node | What to do |
| --- | --- |
| **Telegram Trigger**, **Get a file**, **Send a text message** | Create or select a **Telegram** credential and paste your bot token. |
| **Google Gemini Chat Model** | Create or select a **Google Gemini** credential with your Gemini API key. |
| **Scraper API** | Open the node → *Query Parameters* → replace `YOUR_SCRAPERAPI_KEY` with your ScraperAPI key. |
| **HTTP Request** (Groq Whisper) | Open the node → *Header Parameters* → replace `YOUR_GROQ_API_KEY` in `Bearer YOUR_GROQ_API_KEY` with your Groq key. |
| **Redis Chat Memory** | Create or select a **Redis** credential: host `redis`, port `6379`, database `0`, password empty, SSL off. |

Click **Save**.

### 7. Publish and chat

Click **Publish** in the top-right corner to activate the workflow (on older n8n versions, toggle **Active** on instead). Now message your bot on Telegram:

- `smartphones under 20000`
- `running shoes under 2000`
- `how to style a blue kurti`
- Or send a voice note saying any of the above.

The reply arrives in the same chat.

### Stop or reset

```bash
docker compose down       # stop containers; keep workflows and credentials
docker compose down -v    # stop and delete n8n data and Redis
```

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
├── docker-compose.yml               # n8n + Redis runtime
├── .env.example                     # settings and API key placeholders
├── .gitignore
├── LICENSE                          # MIT
└── README.md
```

The assistant itself is the single file `workflow/ai-shopping-assistant.json`: it holds the Maya system prompt, Gemini chat model, Redis memory, Groq transcription request, ScraperAPI tool and Telegram trigger/reply nodes. The workflow export contains placeholder keys only; real credentials stay in n8n and `.env` (which is gitignored).
