# Customer Support Agent

An AI-powered customer support agent built with **Google Agent Development Kit (ADK)** and Python. The agent handles common customer queries intelligently, demonstrating multi-tool agent design patterns using Google's ADK framework.

---

## Features

- Conversational AI agent for customer support scenarios
- Built on Google ADK with multi-tool agent architecture
- Handles query routing, response generation, and escalation logic
- Modular structure under the `support_agent/` package

---

## Tech Stack

- **Python 3.11+**
- **Google Agent Development Kit (ADK)**
- **Google Gemini** (via ADK)

---

## Project Structure

```
customer-support-agent/
├── support_agent/
│   ├── __init__.py
│   ├── agent.py          # Agent definition and tool bindings
│   └── ...               # Additional modules
├── .env                  # API keys (not committed)
├── .gitignore
└── README.md
```

> ⚠️ Update the structure above to match your actual files.

---

## Getting Started

### Prerequisites

- Python 3.11 or higher
- A Google API key with Gemini access
- `pip` or `uv` for package management

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/JoeZulu/customer-support-agent.git
cd customer-support-agent

# 2. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS/Linux

# 3. Install dependencies
pip install -r requirements.txt
```

### Environment Setup

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

> Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

### Running the Agent

```bash
adk run support_agent
```

Or via the ADK web UI:

```bash
adk web
```

---

## How It Works

The agent is defined in `support_agent/agent.py` using the Google ADK `Agent` class. It is equipped with tools that allow it to:

1. Understand and classify customer queries
2. Generate relevant responses
3. Escalate complex issues when needed

> Add more detail here as you build out the agent's capabilities.

---

## Roadmap

- [ ] Add more customer support tools (order lookup, FAQs, etc.)
- [ ] Integrate a knowledge base for RAG-based responses
- [ ] Add multi-agent handoff for escalation
- [ ] Deploy as a web service

---


## License

This project is licensed under the MIT License.