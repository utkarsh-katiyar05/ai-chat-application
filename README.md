# AI Chat Application

A responsive chat app built with React + Vite that uses the Google Gemini API (gemini-2.5-flash) to generate AI replies. Sessions and messages persist in localStorage, and you can export any session as JSON.

---

## Quick start

Prerequisites
- Node.js v18+
- npm or yarn
- Google Gemini API key

Install and run
```bash
cd Ai-Chat-app
npm install
# set VITE_API_KEY and VITE_API_URL in .env (project root)
npm run dev
# production build
npm run build
```

.env example
```
VITE_API_KEY=your_key_here
VITE_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent
```

---

## Main features

- Create, rename, delete, and switch chat sessions
- Send messages to Gemini and show AI replies
- Markdown rendering for AI responses (code blocks, lists, formatting)
- Typing / loading indicator while AI responds
- Keyboard: Enter = send, Shift+Enter = newline
- Export session (JSON) with metadata and message timestamps
- Persistent storage in localStorage (sessions, messages, active session)
- Responsive UI: sidebar on desktop, hamburger toggle on mobile
- Error handling and retry for failed requests

---

## Project structure (key files)

- src/App.jsx — layout, mobile sidebar toggle
- src/component/Sidebar.jsx — session list & management
- src/component/ChatWindow.jsx — message area + input wrapper
- src/component/MessageList.jsx — renders conversation messages
- src/component/MessageItem.jsx — single message (user/AI) with markdown
- src/component/InputBox.jsx — input, keyboard handlers, send logic
- src/hooks/useChatStore.jsx — React Context, session/message CRUD, localStorage sync
- src/utils/api.js — wrapper for Gemini API calls
- public/.env — example environment file (do not commit real keys)

---

## Component responsibilities (short)

- Sidebar: list sessions, create, rename, delete, export, select active session.
- ChatWindow: contains message list and input; scrolls to latest message.
- MessageList: maps messages to MessageItem, handles empty state.
- MessageItem: styles user vs AI messages, renders markdown, shows timestamp.
- InputBox: handles Enter/Shift+Enter, disables during API call, shows errors and typing state.
- useChatStore: single source of truth, exposes actions to components, auto-saves to localStorage.

---

## Data model (localStorage)

Stored structure (simplified)
```json
{
  "activeSessionId":"1700000000123",
  "sessions":{
    "1700000000123":{
      "id":"1700000000123",
      "title":"New Chat 1",
      "createdAt":"2025-11-18T12:00:00Z",
      "messages":[
        {"id":"m1","role":"user","content":"Hello","timestamp":"..."},
        {"id":"m2","role":"assistant","content":"Hi there","timestamp":"..."}
      ]
    }
  }
}
```

Auto-save: changes persist on every relevant state update.

---

## API integration

- Model: gemini-2.5-flash
- Endpoint: generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent
- Auth: API key in VITE_API_KEY
- Behavior: send user prompt, show loading state, append assistant reply to session. Errors surface as friendly messages and allow retry.

Security: keep .env out of source control; never expose the API key in the frontend bundle or public repo.

---

## Exporting

Export format: JSON file containing session id, title, createdAt, and full message array with timestamps and roles. Export button available in the UI.

---

## Troubleshooting (common fixes)

- "No response from AI": verify API key, check quota and VITE_API_URL, restart dev server.
- localStorage issues: ensure storage enabled, clear browser storage if full.
- Sidebar not toggling on mobile: confirm Tailwind classes are loaded and viewport width is narrow.
- App won't start: remove node_modules and package-lock.json, run `npm install`, ensure Node v18+.

---

## Limitations & assumptions

- Single-user, client-only storage (no cloud sync).
- Sessions stored locally; not encrypted.
- Session IDs are timestamp-based and assumed unique for local use.
- Gemini API usage may incur quota or billing — monitor usage.

---

## Roadmap (short)

Planned improvements:
- Multi-turn context preservation for improved AI continuity
- User authentication + cloud sync
- Export as PDF/Markdown
- Search within conversations
- Theme toggle and PWA support

---

## License

MIT — feel free to use and adapt. Do not commit your .env with real API keys.

---

Last updated: 2025-11-18
