# Placement Interview Coach (GenAI and LLM Project)

A web app in which a Large Language Model (Google Gemini) runs mock campus-placement interviews.
Pick a role and level, answer one question at a time, and get a score out of 10, what went well,
what to improve and a model answer. End the session to see your average score.

**Author:** Arnab Bhattacharya (USN SCA25MCA091), MCA, School of Computer Applications, Dayananda Sagar University, Bengaluru
**Course:** GenAI and Large Language Models, December 2026

| Deliverable | Where |
|---|---|
| Source code | this repository |
| Research paper | [docs/Research_Paper.pdf](docs/Research_Paper.pdf) |
| Project report | [docs/Project_Report.pdf](docs/Project_Report.pdf) |
| Architecture | [docs/architecture.md](docs/architecture.md) |
| API reference | [docs/api.md](docs/api.md) |
| Evaluation method | [docs/evaluation.md](docs/evaluation.md) |
| Demo video | [YouTube](https://youtu.be/u3nGWpyWuAs) |

## Problem
Many students preparing for placements cannot get mock interviews or one-to-one coaching.
General chatbots can ask questions, but they give free-form text with no fixed score, no session flow and no summary.
This app gives free, repeatable, role-specific practice with structured feedback.

## Features
- Six target roles: Software Developer, Cloud / DevOps Engineer, Data Analyst, ML Engineer, Cyber Security Analyst, HR / Behavioural round
- Two levels: Fresher and Intermediate
- One question at a time; earlier questions are sent back so they are not repeated
- Score 0 to 10 with a progress bar, strengths, improvements and a 3 to 5 sentence model answer
- Skip a question, or end the session to see the average and per-question scores
- Clear error messages and a connection checker
- Light and dark theme, works on mobile widths
- No database: nothing you type is stored by the app

## GenAI techniques used
- **Role prompting:** a system instruction makes the model a fair, specific campus-placement interviewer
- **Structured output:** the prompt declares the exact JSON shape, and `responseMimeType: application/json` makes Gemini return JSON
- **Context management:** the list of asked questions goes into each question prompt
- **LLM-as-a-judge:** the model scores the answer and explains the score
- **Reliable API use:** runtime model discovery, last-working-model first, automatic fallback with cool-down periods (see [docs/architecture.md](docs/architecture.md))

![Architecture](docs/images/fig1_architecture.png)

## Tech stack
Python 3, Flask, requests, python-dotenv, truststore, Google Gemini API (REST, Flash and Flash-Lite models), HTML, CSS, JavaScript.

## Why Gemini and not a local model (Ollama)?
Student laptops often cannot run a capable model fast enough, the Gemini free tier needs no payment card, and Gemini's JSON mode makes the score and feedback reliable.
The trade-offs: it needs internet, the free tier has rate limits, and free-tier prompts may be used by Google to improve its products.
An offline Ollama option is listed as future work.

## Run it
1. Get a free API key: https://aistudio.google.com/apikey
2. Create a virtual environment and install dependencies:
   ```
   python -m venv venv
   venv\Scripts\activate          # Windows
   source venv/bin/activate       # macOS / Linux
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and paste your key:
   ```
   GEMINI_API_KEY=your_key_here
   ```
4. Start the app and open http://127.0.0.1:5000
   ```
   python app.py
   ```
   In VS Code you can also press F5 (launch configuration included).

### Optional settings (.env)
| Variable | Default | Meaning |
|---|---|---|
| `GEMINI_API_KEY` | none | Your key (required) |
| `GEMINI_MODEL` | auto | Model to try first |
| `GEMINI_TIMEOUT` | 25 | Read timeout in seconds |
| `GEMINI_BASE` | `https://generativelanguage.googleapis.com/v1beta` | API base URL |

## Troubleshooting
- Run `python check_connection.py` first. It shows whether the key is found, whether Google can be reached and which models answer.
- "API key missing / invalid": `.env` must sit next to `app.py`, with no quotes or spaces; restart after editing.
- "Free-tier limit reached": wait a minute and try again.
- "Gemini too slow / cannot reach": try a mobile hotspot (college Wi-Fi may block it) and turn off VPN or proxy.

## Measure feedback quality
```
python evaluate_system.py        # 3 repeats, 27 calls
python evaluate_system.py 5      # 5 repeats
```
Prints valid-reply rate, mean score for good / average / poor answers, score spread, ordering and response time, and saves `evaluation_results.csv`.
Details: [docs/evaluation.md](docs/evaluation.md).

**Run on 20 December 2026:** 27/27 valid replies; mean scores 9.33 (good), 5.33 (average), 1.56 (poor); ordering correct for 3/3 questions; score spread 0.05; mean 1.4 s per evaluation.

## Project structure
```
app.py                Flask server, prompts, Gemini calls, model discovery and fallback
templates/index.html  Page layout
static/app.js         Interview flow in the browser
static/style.css      Styling (light and dark)
check_connection.py   Diagnoses key, network and model problems
evaluate_system.py    Measures feedback validity, separation, consistency and speed
requirements.txt      Dependencies
.env.example          Key template (copy to .env)
docs/                 Paper, report, architecture, API and evaluation notes
```

## Limitations
- Needs internet and a free API key; the free tier has per-minute and per-day limits.
- Typed answers only; speech and body language are not assessed.
- AI scores are a practice aid, not a real assessment, and are not yet checked against human interviewers.
- Do not enter confidential information.

## Future scope
Voice answers, an offline Ollama option, resume-based and company-specific questions, follow-up questions,
progress tracking across sessions, rubric-based scoring, and validation against faculty ratings.
