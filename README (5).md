# Aura AI — Mobile Chat App Demo

> A production-quality, single-file mobile AI chat application demo built with vanilla HTML/CSS/JS and the Anthropic Claude API. Designed as a client-facing proposal demo for a cross-platform AI chat app project.

---

## Preview

| Login Screen | Chat — Assistant Mode | Chat — Expert Mode |
|---|---|---|
| Email/password auth with validation | Conversational 2–4 sentence replies | Detailed technical responses |

The app renders as a realistic mobile phone frame in any desktop browser — no installation, no build step.

---

## Features

- **Realistic mobile UI** — 375px phone frame with notch, status bar, and iOS-style chrome
- **Claude API integration** — live AI responses via `claude-sonnet-4-20250514`
- **3 AI modes** — Assistant, Expert, and Quick, each with distinct system prompts
- **Streaming animation** — word-by-word reveal simulating real token streaming
- **Conversation memory** — last 6 messages sent as context with every request
- **Live token counter** — usage tracker with animated progress bar (max 4096)
- **Auth screen** — email/password login with validation and shake-error animation
- **Smooth transitions** — CSS slide animations between login and chat screens
- **Typing indicator** — bouncing 3-dot animation while awaiting AI response
- **Graceful error handling** — API failures surface as friendly in-bubble messages
- **Zero dependencies** — single `.html` file, no npm, no build tools, no frameworks

---

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/your-username/aura-ai-demo.git
cd aura-ai-demo

# 2. Open in browser
open ai-chat-demo.html
# or just double-click the file in Finder / Explorer
```

**Demo credentials**
```
Email:    demo@aura.ai
Password: demo123
```

> The app calls the Anthropic API directly from the browser. In production, this call should be proxied through a secure backend to protect your API key.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES2020) |
| Fonts | DM Sans + DM Mono via Google Fonts |
| AI | Anthropic Claude API (`/v1/messages`) |
| Auth | Demo credential validation (frontend only) |
| Storage | In-memory conversation history |
| Deployment | Static file — no server required |

---

## AI Modes

| Mode | Behavior | Response Length |
|---|---|---|
| **Assistant** | Friendly, warm, conversational | 2–4 sentences |
| **Expert** | Technical, detailed, structured | 4–6 sentences with depth |
| **Quick** | Ultra-concise, direct | 1–2 sentences max |

Each mode uses a different system prompt passed to the API. Switching modes resets the conversation history.

---

## Project Structure

```
aura-ai-demo/
└── ai-chat-demo.html     # Complete app — single self-contained file
└── README.md             # This file
```

---

## Production Roadmap

This demo is designed to showcase UX and AI integration quality. A production version would include:

- **Backend API layer** — Node.js/Express proxy to secure the Anthropic API key
- **Authentication** — Supabase Auth (email, Google OAuth, magic link)
- **Database** — Supabase Postgres for persistent chat history per user
- **Mobile packaging** — Flutter or React Native for App Store / Play Store distribution
- **Streaming** — Server-Sent Events for true token-level streaming
- **Voice I/O** — Speech-to-text input and text-to-speech responses
- **Subscription billing** — Stripe integration for monetization
- **Admin dashboard** — Usage analytics, user management, cost monitoring

---

## API Usage Notes

- Model: `claude-sonnet-4-20250514`
- Max tokens per response: `1,000`
- Context window: last 6 messages (3 turns)
- Token estimation: `characters / 3.5` (approximate, for display only)
- Error handling: HTTP errors and network failures render as in-chat messages

---

## Customization

To change the AI behavior, edit the `MODES` object in the `<script>` block:

```js
const MODES = {
  assistant: {
    system: "You are Aura, a warm and helpful AI assistant...",
    welcome: "Hey! I'm Aura..."
  },
  expert: { ... },
  quick:   { ... }
};
```

To change the brand color, update the CSS variable:

```css
:root {
  --purple: #6C47FF;  /* Change this to any hex color */
}
```

---

## License

MIT — free to use, modify, and distribute.

---

## Author

Built as a proposal demo for an Upwork AI app development project.  
Demonstrates full-stack AI integration capability: UI design, API integration, UX polish, and production architecture planning.
