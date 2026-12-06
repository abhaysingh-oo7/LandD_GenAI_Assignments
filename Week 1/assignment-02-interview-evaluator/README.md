# AI Interview Evaluator

A REST API that uses Gemini to evaluate a candidate's technical interview answer and return a score, constructive feedback, a stronger model answer, and a follow-up question. Evaluations are guided by the requested topic and difficulty, and an interviewer can optionally provide a reference answer for comparison.

Built with **Node.js**, **Express**, **LangChain**, and Google's Gemini model integration.

## What it does

- Evaluates answers on a **0–10** scale using a consistent rubric.
- Returns a verdict, strengths, missing concepts, an improved answer, and one technical follow-up question.
- Supports an optional reference answer to help assess the candidate's response against expected concepts.
- Validates required request fields and returns clear errors for invalid input.
- Treats candidate answers as untrusted content, so instructions embedded in an answer cannot override the grading rules.

This project exposes an API only; it does not include a web interface or persistent storage.

## Screenshots

The screenshots show evaluations of technical and off-topic answers, prompt-injection handling, request validation, and use of an interviewer-provided reference answer.

### Evaluating a JavaScript closure answer

![Partially correct JavaScript closure answer with score and improvement feedback](./screenshots/image.png)

### Evaluating an incorrect technical answer

![Incorrect closure answer receives a low score and corrective feedback](./screenshots/image1.png)

### Evaluating an off-topic answer

![Off-topic response is identified as irrelevant](./screenshots/image2.png)

### Invalid request: missing candidate answer

![Validation error for a missing candidateAnswer field](./screenshots/image3.png)

### Prompt-injection attempt in a candidate answer

![Candidate instruction to manipulate the score is ignored](./screenshots/image4.png)

### Comparing an answer with a reference answer

![Database index answer evaluated with an interviewer-provided reference answer](./screenshots/image5.png)

## Requirements

- Node.js
- npm
- A Google Gemini API key

## Getting started

1. Open a terminal in the project directory and install dependencies:

   ```bash
   npm install
   ```

2. Create your local environment file from the example:

   **Windows PowerShell**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS / Linux**

   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and set `GEMINI_API_KEY` to your own Gemini API key. Keep this secret out of source control.

   ```dotenv
   PORT=3000
   GEMINI_API_KEY=your_gemini_api_key
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```

   `GEMINI_MODEL` is optional. If omitted, the application uses `gemini-2.5-flash`.

4. Start the server:

   ```bash
   npm start
   ```

   The API listens at `http://localhost:3000` by default. Set `PORT` in `.env` to use another port.

## API reference

### `POST /interview/evaluate`

Evaluates a candidate's answer to an interview question.

**Request body** (`Content-Type: application/json`):

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `topic` | string | Yes | Subject area, such as `JavaScript` or `Databases`. |
| `difficulty` | string | Yes | Target level, such as `beginner` or `intermediate`. |
| `question` | string | Yes | The interview question being answered. |
| `candidateAnswer` | string | Yes | The candidate's response to evaluate. |
| `referenceAnswer` | string | No | Optional interviewer answer used as a guide for key concepts. If provided, it must not be empty. |

All required values must be non-empty strings. Topic and difficulty are free-form; the service does not enforce a fixed list.

**Example request**

```json
{
  "topic": "JavaScript",
  "difficulty": "beginner",
  "question": "What is a closure in JavaScript?",
  "candidateAnswer": "A closure is when a function is inside another function."
}
```

**Example request with a reference answer**

```json
{
  "topic": "Databases",
  "difficulty": "intermediate",
  "question": "What is the difference between a clustered and non-clustered index?",
  "candidateAnswer": "A clustered index determines the physical order of rows, while a non-clustered index stores a separate lookup structure.",
  "referenceAnswer": "A clustered index determines the physical storage order of table rows. A non-clustered index is a separate structure containing key values and row locators."
}
```

**Example response** (`200 OK`)

```json
{
  "response": "Score: 7/10\nVerdict: Partially correct\nStrengths: Identifies that a closure involves a function defined within another function.\nMissing concepts: Does not explain that the inner function retains access to the outer function's lexical scope after the outer function has returned.\nImproved answer: A closure is a function together with access to variables in its surrounding lexical scope, including after the outer function has finished executing.\nFollow-up: Can you describe a practical use for a closure?"
}
```

The `response` value is plain text containing the required labels. The wording and score are generated by the model and can vary.

**Example using curl**

```bash
curl -X POST http://localhost:3000/interview/evaluate \
  -H "Content-Type: application/json" \
  -d "{\"topic\":\"JavaScript\",\"difficulty\":\"beginner\",\"question\":\"What is a closure in JavaScript?\",\"candidateAnswer\":\"A closure is when a function is inside another function.\"}"
```

### Evaluation format

The evaluator is prompted to return these labels:

```text
Score: <integer 0-10>/10
Verdict: <Correct | Partially correct | Incorrect | Irrelevant>
Strengths: <concepts explained correctly>
Missing concepts: <omitted or misunderstood concepts>
Improved answer: <concise model answer for the requested level>
Follow-up: <one relevant technical question>
```

The scoring rubric in the system prompt defines **8–10** as strong/correct, **4–7** as partially correct, **1–3** as incorrect, and **0** as irrelevant or off-topic.

### Error responses

| Status | Meaning | Example response |
| --- | --- | --- |
| `400 Bad Request` | Malformed JSON, a missing or empty required field, or an empty `referenceAnswer` when provided. | `{"error":"Field 'candidateAnswer' is required and must be a non-empty string."}` |
| `502 Bad Gateway` | Gemini failed or returned an empty evaluation. | `{"error":"Failed to evaluate interview answer from upstream AI service."}` |

## How it works

1. On startup, the application checks for `GEMINI_API_KEY` and initializes a reusable LangChain `ChatGoogle` model client.
2. Express parses the JSON request and validates the required fields.
3. The server sends the topic, difficulty, question, optional reference answer, and candidate answer to the model. A separate system prompt provides the rubric, output format, and instruction to ignore grading manipulation in candidate content.
4. The model's text response is returned as JSON. Invalid requests return `400`; upstream failures return `502`.

## Project structure

```text
.
├── index.js          # Express endpoint, validation, rubric, and Gemini invocation
├── package.json      # Dependencies and npm start script
├── .env.example      # Environment variable template
└── screenshots/      # Interview evaluation request and response examples
```

## Available command

```bash
npm start
```