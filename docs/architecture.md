# Architecture

![System architecture](images/fig1_architecture.png)

## Components
- **Browser** (`templates/index.html`, `static/app.js`, `static/style.css`): setup, question, feedback and summary cards. Keeps the list of asked questions and the scores for the session. Rejects answers under 15 characters, disables buttons during requests, clamps scores to 0 to 10, and escapes model text before showing it.
- **Flask server** (`app.py`): holds the API key, builds prompts, calls Gemini, parses the JSON reply and returns it. The key never reaches the browser.
- **Google Gemini API**: `GET /models` for discovery and `POST /models/{model}:generateContent` for questions and evaluations.
- **Configuration** (`.env`): `GEMINI_API_KEY`, optional `GEMINI_MODEL`, `GEMINI_TIMEOUT`, `GEMINI_BASE`.

## Prompts
System instruction:
```
You are a campus-placement interviewer for Indian university students.
Be fair, specific and encouraging. Reply with valid JSON only, no extra text.
```
Question prompt: role, level, "Ask ONE interview question (mix of concepts, scenarios, behavioural)", the asked questions as JSON with "Do not repeat any of these", and the shape `{"question": "..."}`.

Evaluation prompt: role, level, question, candidate answer, "Evaluate honestly", and the shape
`{"score": integer 0-10, "strengths": [..], "improvements": [..], "model_answer": "ideal answer in 3-5 sentences"}`.

Generation settings: temperature 0.8, max 1024 output tokens, `responseMimeType: application/json`.
The server extracts the first `{...}` block from the reply before `json.loads`.

## Model discovery and fallback

![Fallback flow](images/fig2_fallback.png)

1. On first use, list models; keep those that support `generateContent`, contain `flash`, and are not image, tts, live, audio, thinking, robotics or computer variants.
2. Order: `GEMINI_MODEL` (if set), preferred list (`gemini-2.5-flash-lite`, `gemini-2.5-flash`, `gemini-2.0-flash-lite`, `gemini-2.0-flash`, `gemini-flash-lite-latest`, `gemini-flash-latest`), other Lite models, other Flash models. Cap at 10 and cache. If discovery fails, use the preferred list.
3. Each request tries the last working model first and skips models still in cool-down.

| Failure | Action | Cool-down |
|---|---|---|
| Timeout | next model | 120 s |
| HTTP 429 / 500 / 503 | next model | 120 s |
| HTTP 404 | next model | 3600 s |
| HTTP 400 or unparsable reply | next model | none |
| HTTP 401 / 403 or key error | stop, key message | n/a |
| SSL or network error | stop, network message | n/a |

If every model fails, the user gets a readable message: too slow, free-tier limit reached, or run `check_connection.py`.
