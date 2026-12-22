# Agentic Weather Assistant

A weather assistant built with **LangGraph**, **LangChain**, **Google Gemini (`gemini-2.0-flash`)**, **WeatherAPI**, and **Streamlit**. When a user asks about the weather, the agent calls a live weather API instead of guessing from old training data.

## How It Works

The backend (`backend.py`) runs a state loop using LangGraph:

1. **Message History:** A `TypedDict` state uses `add_messages` to keep the full conversation and tool outputs in memory during a session.
2. **Tool Setup:** The `get_weather_data(city)` function is wrapped with `@tool` and bound to `gemini-2.0-flash`. This lets the model extract a city name from the user's question and request live data.
3. **Graph Flow:**
   - The user's message enters the `chatbot` node.
   - `tools_condition` checks if Gemini asked to use a tool.
   - If a tool is needed, the graph runs `ToolNode` to fetch data from WeatherAPI, then loops back to `chatbot` so Gemini can write a clear answer.
   - If no tool is needed, the graph goes straight to `END`.

```
[START] --> [chatbot (Gemini 2.0 Flash)] --(tools_condition)--> [END]
                     ^                            |
                     |                      (tool call)
                     |                            v
                     +-------------------- [tools (WeatherAPI)]
```

## Error Handling and Security

- **Safe API Calls:** The weather function uses `try/except` blocks and checks for API error messages (such as misspelled or unknown city names). If a lookup fails, it passes a plain error message back to the model instead of crashing the app.
- **Environment Keys:** API keys (`GOOGLE_API_KEY` and `WEATHER_API_KEY`) are loaded from a local `.env` file using `python-dotenv`.

## Files

- `backend.py`: LangGraph workflow, Gemini model setup, and the WeatherAPI tool.
- `frontend.py`: Streamlit chat interface.
- `pyproject.toml` and `uv.lock`: Python dependencies managed with `uv`.

## Setup and Run

1. **Clone the repository and install packages:**
   ```bash
   git clone https://github.com/Ishrak-Saleh/Agentic-AI.git
   cd Agentic-AI
   uv sync
   ```

2. **Add your API keys:**
   Create a `.env` file in the root folder:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key
   WEATHER_API_KEY=your_weatherapi_key
   ```

3. **Start the app:**
   ```bash
   uv run streamlit run frontend.py
   ```
