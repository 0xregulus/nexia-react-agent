# Nexia — LangGraph ReAct Agent for Appointment Booking

A conversational agent that lists wellness services, checks professionals' availability against Google Calendar, and books appointments, served through a Streamlit web chat and a Telegram bot.

## What it does and why

Small clinics and wellness practices often take bookings by hand over chat: a patient asks what is offered, staff check who is free, and someone types the appointment into a calendar. Nexia automates that loop with an LLM agent that calls real tools instead of guessing:

- **List services** defined in a YAML catalog (`data/services.yaml` ships with Fisioterapia, Acupuntura and Rolfing, each with price, duration, description and professionals).
- **Find open slots** for a service or a specific professional. Slots come from each professional's weekly availability, split by the service duration, and are kept only if the Google Calendar has no event in that window.
- **Schedule an appointment** by creating a Google Calendar event (`"<user> - <service>"`, professional in the description).

The system prompt and user-facing messages are in Portuguese (Brazil). Weekday parsing accepts Portuguese and Spanish day names.

## How the agent works

Nexia is a ReAct (Reason + Act) loop built with LangGraph:

1. `call_model` sends the system prompt (with the service names and current time injected) and the conversation to the LLM, which has the tools bound.
2. If the reply contains tool calls, the graph routes to a `ToolNode` that runs them, then back to `call_model`.
3. When the reply has no tool calls, the graph ends and the reply is returned to the user.

A step limit (`is_last_step`) and a `max_attempts` setting (default 3) return a fallback message instead of looping forever.

## Architecture

```mermaid
flowchart LR
    subgraph Frontends
        ST[Streamlit chat<br/>frontend/streamlit_app.py]
        TG[Telegram bot<br/>frontend/telegram_app.py]
    end

    subgraph Agent["LangGraph agent (app/graph.py)"]
        CM[call_model] -->|tool calls| TN[ToolNode]
        TN --> CM
    end

    ST --> Agent
    TG --> Agent
    TG <--> SS[(data/sessions.json)]
    CM <--> LLM[LLM via LangChain<br/>default openai/gpt-4o]
    TN --> SV[Service catalog<br/>data/services.yaml]
    TN --> GC[Google Calendar API<br/>service account]
```

Agent tools (`app/tools.py`): `list_services`, `get_available_slots`, `get_slots_for_professional`, `schedule_appointment`.

## Tech stack

- **Python** (3.9+; uses `zoneinfo` and built-in generic types)
- **LangGraph** (`StateGraph`, `ToolNode`) and **LangChain** (`init_chat_model`, so the provider is set by a `provider/model` string)
- **OpenAI** as the default model provider (`openai/gpt-4o`)
- **Google Calendar API** with a service-account credential
- **Streamlit** (web chat) and **aiogram 3** (Telegram bot)
- **pendulum**, **PyYAML**, **unidecode** (accent-insensitive service lookup), **pytest**

## Run it locally

### 1. Install

```bash
git clone https://github.com/0xregulus/nexia-react-agent.git
cd nexia-react-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install python-dotenv   # imported by app/settings.py but not listed in requirements.txt
```

### 2. Configure

```bash
cp .env.example .env
```

Then fill in `.env`. Variables read by `app/settings.py`:

| Variable | Purpose |
| --- | --- |
| `LLM_API_KEY` | API key for the LLM provider |
| `GOOGLE_CALENDAR_ID` | Calendar to read and write (e.g. `primary`) |
| `GOOGLE_CREDENTIALS_FILE` | Path to a Google service-account JSON key |
| `TIMEZONE` | Timezone for slot checks and events (e.g. `America/Sao_Paulo`) |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token (Telegram frontend only) |
| `LOG_LEVEL`, `LOG_FILE` | Logging (defaults: `INFO`, `app.log`) |
| `SERVICES_FILE`, `SESSIONS_FILE` | Optional paths (defaults: `data/services.yaml`, `data/sessions.json`) |

The calendar must be shared with the service account's email so it can read and create events. `credentials.json` and `.env` are git-ignored; never commit them.

### 3. Run

Web chat (Streamlit, opens on http://localhost:8501):

```bash
PYTHONPATH=. streamlit run frontend/streamlit_app.py
```

> The Makefile's `make run-streamlit` target passes `frontend.streamlit_app` (a module name) to `streamlit run`, which expects a file path; use the command above.

Telegram bot (long polling):

```bash
make run-bot
```

### 4. Test

```bash
make test
```

The tests in `tests/test_services.py` cover the service catalog, slot generation and scheduling, with the calendar calls mocked and a fixture catalog in `tests/mock_services.yaml`. Note that `app/calendar.py` loads the Google credentials when it is imported, so a valid `GOOGLE_CREDENTIALS_FILE` is still needed for the tests to start.

## Project structure

```
nexia-react-agent/
├── app/
│   ├── graph.py          # LangGraph ReAct graph (call_model <-> tools)
│   ├── tools.py          # Tools exposed to the LLM
│   ├── services.py       # Service catalog, slot generation, scheduling
│   ├── calendar.py       # Google Calendar: list events, check slot, create event
│   ├── configuration.py  # Runtime config: model, prompt, API key, max attempts
│   ├── state.py          # Graph state (messages + booking fields)
│   ├── prompts.py        # System prompt
│   ├── settings.py       # Environment variables
│   └── utils.py          # Model loader, weekday map, message helpers
├── frontend/
│   ├── streamlit_app.py  # Web chat
│   ├── telegram_app.py   # Telegram bot (aiogram)
│   └── sessions.py       # JSON persistence for Telegram conversations
├── data/services.yaml    # Service catalog
├── tests/                # pytest suite + mock catalog
├── .env.example
├── Makefile
└── requirements.txt
```

## Limitations and next steps

- **Booking only.** There are no tools to modify or cancel an appointment yet.
- **Availability is calendar-wide.** A slot is "free" only if the whole calendar has no event in that window; it is not tracked per professional, and `schedule_appointment` does not let the user pick a professional.
- **Weekday-based scheduling.** Bookings resolve a weekday name (e.g. `quarta-feira`) to its next occurrence; specific dates are not supported when booking.
- **Portuguese-only prompts.** Responses and fallbacks are hard-coded in Portuguese; `DEFAULT_LANGUAGE` in `.env.example` and the `langdetect` dependency are not used yet.
- **Session handling.** Streamlit history lives in the browser session only. Telegram history is saved to `data/sessions.json`, but it is keyed by integer user IDs that come back as strings after a restart, so prior conversations are not picked up.
- **Test setup** needs Google credentials at import time (see above); lazy client creation would let the tests run offline.
- **No CI** is configured.
