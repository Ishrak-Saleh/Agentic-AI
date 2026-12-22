<h1 align="center">Agentic Weather Assistant</h1>

<p align="center">
  A chat app that checks live weather and air quality using Gemini 2.0 Flash, LangGraph, and WeatherAPI.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776ab?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/UI-Streamlit-ff4b4b?logo=streamlit&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/Agent-LangGraph-1c3c3c">
  <img alt="Gemini 2.0 Flash" src="https://img.shields.io/badge/Model-Gemini%202.0%20Flash-4285f4?logo=google&logoColor=white">
</p>

## Contents

- [Overview](#overview)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Install](#install)
- [Design decisions](#design-decisions)
- [Error handling](#error-handling)
- [Known limits](#known-limits)
- [Future work](#future-work)

## Overview

You ask a question in the Streamlit chat page. If you ask about the weather, the model calls a live weather tool, reads the current numbers, and writes a clear reply. If you ask a normal question, it answers directly without calling the tool.

- Fetches live temperature, "feels like" temperature, sky condition, humidity, wind speed and direction, visibility, UV index, and US EPA air quality index.
- Uses **Gemini 2.0 Flash** (`google_genai:gemini-2.0-flash`) bound to a custom Python weather tool.
- Routes decisions through a **LangGraph** state loop so the model only calls the external API when needed.
- Built with Python, LangChain, LangGraph, Streamlit, and `uv` for package management.

## How it works

The app splits the chat interface from the agent loop across two Python files.

| Part | File | What it does |
| --- | --- | --- |
| Backend | `backend.py` | Sets up Gemini, defines the WeatherAPI tool, and compiles the LangGraph loop |
| Frontend | `frontend.py` | Runs the Streamlit chat interface and passes user messages to the graph |

```mermaid
flowchart TD
    A["You enter a message in Streamlit"] --> B["frontend.py sends the message to graph"]
    B --> C["chatbot node runs Gemini 2.0 Flash"]
    C --> D{"Did Gemini request get_weather_data?"}
    D -->|"Yes"| E["tools node calls WeatherAPI with city name"]
    E --> F["Weather data returns to chatbot node"]
    F --> G["Gemini writes a plain-English weather reply"]
    D -->|"No"| H["Gemini replies directly"]
    G --> I["END: reply shown in chat"]
    H --> I
```

**Step 1: store messages in state.** `State` is a `TypedDict` holding a `messages` list. It uses LangGraph's `add_messages` reducer so every user message, tool request, and tool result gets added to the list instead of overwriting older entries.

**Step 2: decide whether to use the tool.** `llm.bind_tools(tools)` gives Gemini access to `get_weather_data(city: str)`. When you ask *"What is the weather in Sylhet?"*, Gemini reads the function docstring and outputs a tool call with `city="Sylhet"` instead of guessing.

**Step 3: fetch live weather and reply.** `tools_condition` checks Gemini's output. When a tool call is present, it routes execution to `ToolNode`, which runs `get_weather_data()` against `http://api.weatherapi.com/v1/current.json` with `aqi=yes`. The formatted text goes back to the `chatbot` node so Gemini can summarize it for the user.

## Project structure

```
Agentic-AI/
├── backend.py        # LangGraph state graph, Gemini model setup, and WeatherAPI tool
├── frontend.py       # Streamlit chat page
├── pyproject.toml    # Project dependencies
├── uv.lock           # Locked dependency versions
└── README.md         # Project documentation
```

## Install

Python and `uv` (or `pip`) are needed, along with free API keys from Google AI Studio and WeatherAPI.

1. Clone this repository:

   ```bash
   git clone https://github.com/Ishrak-Saleh/Agentic-AI.git
   cd Agentic-AI
   ```

2. Install the packages:

   ```bash
   uv sync
   ```

3. Create a `.env` file in the root folder and add your keys:

   ```env
   GOOGLE_API_KEY=your_gemini_api_key
   WEATHER_API_KEY=your_weatherapi_key
   ```

4. Run the app:

   ```bash
   uv run streamlit run frontend.py
   ```

## Design decisions

| Decision | Why | Cost |
| --- | --- | --- |
| LangGraph `StateGraph` with `tools_condition` | Lets the model decide when to call the weather tool and loops the API output back for a final answer | More setup than a single prompt call |
| `add_messages` reducer in `State` | Keeps user prompts, tool calls, and tool outputs in order across a turn | State grows longer as turns accumulate |
| WeatherAPI (`current.json` with `aqi=yes`) | Returns temperature, wind, visibility, UV, and air quality in one HTTP request | Requires an external API key and internet access |
| Format weather fields in Python before returning | Gives the LLM clean, labeled lines instead of a raw nested JSON payload | Output fields are fixed in code |
| `uv` with `pyproject.toml` and `uv.lock` | Locks exact library versions so installs match across machines | Users need `uv` installed to use `uv sync` |

## Error handling

`get_weather_data()` protects the graph from crashing when an API request goes wrong:

| Case | What happens in `backend.py` | Result |
| --- | --- | --- |
| Unknown or misspelled city | WeatherAPI returns an `error` key in the JSON response | Returns `"Error: <message>"` to Gemini so it can tell the user the city was not found |
| Network drop or bad API key | `requests.get()` raises an exception caught by `try/except` | Returns `"Error fetching weather data: <details>"` instead of crashing Streamlit |
| Missing `.env` secrets | `load_dotenv()` reads keys from `.env` at startup | Keeps API keys out of the source code |

## Known limits

- Fetches **current weather only** (`current.json`). It cannot answer questions about tomorrow's forecast or past weather.
- Uses HTTP (`http://api.weatherapi.com/...`) instead of HTTPS in `BASE_URL`.
- Has no `timeout` parameter on `requests.get()`, so a slow API response can make the chat wait.
- Only has one tool (`get_weather_data`), so it cannot look up local time zones separately or compare cities without making multiple tool calls.

## Future work

- Switch `BASE_URL` to `https://` and add `timeout=10` to `requests.get()`.
- Add a forecast tool (`forecast.json`) so users can ask about upcoming days.
- Add persistent thread memory (`MemorySaver`) in LangGraph so follow-up questions keep full chat history across turns.
