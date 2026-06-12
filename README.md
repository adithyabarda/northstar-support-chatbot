# 🏔️ North Star Support Bot

### AI-Powered Customer Support Chatbot for Outdoor E-Commerce

Built with Python (Flask) + Google Gemini AI

---

## 📦 Project Structure

```
northstar-chatbot/
├── app.py              ← Flask backend + Gemini AI logic
├── requirements.txt    ← Python dependencies
├── .env.example        ← API key template (copy to .env)
├── static/
│   └── index.html      ← Frontend chat UI
└── README.md
```

---

## 🚀 Setup & Run (5 minutes)

### Step 1 — Get a FREE Gemini API Key

1. Go to → https://aistudio.google.com/app/apikey
2. Sign in with your Google account
3. Click **"Create API Key"**
4. Copy the key

### Step 2 — Install Python dependencies

```bash
pip install -r requirements.txt
```

### Step 3 — Set your API key

**Option A — Environment variable (recommended):**

```bash
# Mac / Linux
export GEMINI_API_KEY=your-key-here

# Windows (Command Prompt)
set GEMINI_API_KEY=your-key-here

# Windows (PowerShell)
$env:GEMINI_API_KEY="your-key-here"
```

**Option B — .env file:**

```bash
cp .env.example .env
# Open .env and replace: your-gemini-api-key-here  →  your actual key
```

Then add these two lines at the top of app.py:

```python
from dotenv import load_dotenv
load_dotenv()
```

### Step 4 — Start the server

```bash
python app.py
```

### Step 5 — Open the chatbot

Open your browser and go to: **http://localhost:5000**

---

## 💬 Core Use Cases & Test Scenarios

### 1. Order Tracking

| Say                  | Expected                    |
| -------------------- | --------------------------- |
| "Where is my order?" | Bot asks for order number   |
| "Track my package"   | Bot asks for order number   |
| Enter **111**        | Shipped, arriving tomorrow  |
| Enter **222**        | Processing, ships in 24 hrs |
| Enter **333**        | Delivered                   |
| Enter **999**        | Order not found             |

### 2. Returns & Exchanges

| Say                          | Expected                               |
| ---------------------------- | -------------------------------------- |
| "I want to return something" | 30-day policy + portal link            |
| "How do I exchange an item?" | Policy + northstaroutdoors.com/returns |
| "My jacket is damaged"       | Return guidance                        |

### 3. Product Recommendations

| Say                               | Expected                           |
| --------------------------------- | ---------------------------------- |
| "I need gear for camping"         | Bot asks activity + conditions     |
| "Recommend a jacket"              | Clarifying questions → suggestions |
| "What sleeping bag should I buy?" | Guided recommendation flow         |

### 4. Human Handoff

| Say                          | Expected                     |
| ---------------------------- | ---------------------------- |
| "Talk to a human"            | Transfers to Live Agent mode |
| "Connect me to an agent"     | Agent banner appears         |
| "I want to speak to someone" | Handoff triggered            |

### 5. Fallback Handling

| Say                    | Expected                            |
| ---------------------- | ----------------------------------- |
| Random/unclear text    | Friendly redirect + options offered |
| Out-of-scope questions | Gemini redirects gracefully         |

---

## 🔧 API Endpoints

| Method | Endpoint  | Description                     |
| ------ | --------- | ------------------------------- |
| GET    | `/`       | Serves the chatbot UI           |
| POST   | `/chat`   | Send a message, get AI response |
| POST   | `/reset`  | Clear conversation history      |
| GET    | `/health` | Check server + API key status   |

### /chat Request Format

```json
{
  "message": "Where is my order?",
  "session_id": "user_abc123"
}
```

### /chat Response Format

```json
{
  "action": "reply",
  "message": "Sure! Please share your order number and I'll look it up 🎒"
}
```

Actions: `reply`, `handoff`

---

## 🎯 Why This Approach

- **Gemini 2.0 Flash** — fast, free tier available, excellent instruction-following
- **Conversation history** — Gemini remembers full chat context per session
- **Order data injection** — when user provides an order number, real mock data is injected into the prompt so Gemini always returns accurate status
- **Structured JSON responses** — `response_mime_type: application/json` forces clean JSON output every time
- **No database required** — runs entirely in memory, perfect for demo/prototype

---

## 📋 Submission Checklist

- [x] Order Tracking (all 4 order states including invalid)
- [x] Returns & Exchanges (full 30-day policy)
- [x] Product Recommendations (clarifying questions → gear suggestions)
- [x] Human Handoff (live agent mode with banner)
- [x] Fallback handling (graceful out-of-scope responses)
- [x] Intent recognition (natural language variations via Gemini)
- [x] AI-powered responses via Gemini 2.0 Flash
- [x] Conversation memory (multi-turn context maintained per session)

---

## 🛠️ Troubleshooting

**"API key not set" warning on startup:**
→ Make sure you set GEMINI_API_KEY before running app.py (same terminal window)

**"Could not reach the server" error in chat:**
→ Make sure app.py is running before opening the browser

**Port 5000 already in use:**
→ Change the last line of app.py: `app.run(debug=True, port=5001)`
→ Then open http://localhost:5001 instead

**Rate limit errors:**
→ Free Gemini tier allows 15 requests/minute — wait a moment and retry
