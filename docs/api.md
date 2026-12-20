# API reference (Flask server)

## GET /
Returns the interview page.

## POST /api/question
Request:
```json
{"role": "Software Developer", "level": "Fresher", "asked": ["previous question 1", "previous question 2"]}
```
Response 200:
```json
{"question": "..."}
```
Response 500: `{"error": "message"}` (for example missing key, free-tier limit, no model answered).

## POST /api/evaluate
Request:
```json
{"role": "Software Developer", "level": "Fresher", "question": "...", "answer": "at least 15 characters"}
```
Response 200:
```json
{"score": 7, "strengths": ["...", "..."], "improvements": ["...", "..."], "model_answer": "..."}
```
Response 400: `{"error": "Answer is too short."}` when the answer is under 15 characters.
Response 500: `{"error": "message"}`.
