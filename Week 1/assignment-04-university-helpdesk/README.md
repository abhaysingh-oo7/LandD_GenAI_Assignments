# AI University Helpdesk Agent

A conversational API that answers student questions using a small, built-in set of university policies and schedules. The agent looks up relevant information with a typed tool before answering, handles questions involving multiple topics, and clearly says when a requested detail is not in its records.

Built with **Node.js**, **Express**, **LangChain**, **Gemini**, and **Zod**.

## What it does

- Answers questions about attendance, exams, fees, library hours, assignments, and scholarships.
- Uses a custom `get_university_information` tool with a Zod-validated topic input.
- Looks up each topic separately when a student asks about more than one.
- Avoids inventing consequences or promising outcomes not supported by the university data.
- Directs students to university administration when requested information is unavailable.
- Validates requests and returns clear errors for invalid input.

The policy information is currently hard-coded in the application; it is not connected to a live university database. Check with the appropriate university office for current or official guidance.

## Screenshots

The screenshots show policy answers, tool execution in the server terminal, multi-topic lookup, unsupported questions, and request validation.

### Fee deadline lookup

![Fee deadline question answered from the university information tool](./screenshots/image.png)

### Attendance policy lookup

![Attendance response explains the 75 percent minimum and shows the tool execution trace](./screenshots/image%20copy.png)

### Looking up exam and fee dates together

![The agent answers a question about exams and fees using separate topic lookups](./screenshots/image%20copy%202.png)

### Scholarship eligibility, not a guarantee

![The agent clarifies that a CGPA above 9 makes a student eligible to apply, not guaranteed to receive a scholarship](./screenshots/image%20copy%203.png)

### Invalid request: empty prompt

![Validation error when the prompt field is empty](./screenshots/image%20copy%204.png)

### Unsupported question: hostel Wi-Fi

![The agent says hostel Wi-Fi details are unavailable and suggests contacting administration](./screenshots/image%20copy%205.png)

## University information in the demo

The built-in data currently contains:

| Topic | Information |
| --- | --- |
| Attendance | Students must maintain a minimum attendance of 75%. |
| Examination | End-term examinations begin on December 15. |
| Fees | The semester fee payment deadline is December 5. |
| Library | The library is open from 8 AM to 10 PM. |
| Assignments | Late submissions carry a penalty of 10% per day. |
| Scholarship | Students with a CGPA above 9 are eligible to apply for a merit scholarship. |

These are sample facts stored in the project's code. Update the internal data when policies or dates change.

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

3. Edit `.env` and set your Gemini API key:

   ```dotenv
   PORT=3000
   GEMINI_API_KEY=your_gemini_api_key
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```

   `GOOGLE_API_KEY` is also accepted as an alternative to `GEMINI_API_KEY`. `GEMINI_MODEL` and `PORT` are optional; the defaults are `gemini-2.5-flash` and `3000`, respectively. Keep API keys private and do not commit `.env`.

4. Start the server:

   ```bash
   npm start
   ```

   The API listens at `http://localhost:3000` by default.

## API reference

### `POST /helpdesk/chat`

Send a student's question to the helpdesk agent.

**Request body** (`Content-Type: application/json`):

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `prompt` | string | Yes | Student's question; must be a non-empty string. |

**Example request**

```json
{
  "prompt": "When are exams and fees due?"
}
```

**Example response** (`200 OK`)

```json
{
  "response": "The semester fee payment deadline is December 5, and end-term examinations begin on December 15."
}
```

The response wording can vary, but answers should be grounded in the facts returned by the internal lookup tool.

**Example using curl**

```bash
curl -X POST http://localhost:3000/helpdesk/chat \
  -H "Content-Type: application/json" \
  -d "{\"prompt\":\"When are exams and fees due?\"}"
```

### Supported topics and aliases

The tool recognizes these topics:

- `attendance`
- `examination` (also `exam`, `exams`, `examinations`)
- `fees` (also `fee`, `tuition`)
- `library`
- `assignments` (also `assignment`, `homework`)
- `scholarship` (also `scholarships`, `merit`)

Other topics return a not-found result. The agent is instructed to explain that the information is unavailable in university records and suggest contacting university administration.

### Error responses

| Status | Meaning | Example response |
| --- | --- | --- |
| `400 Bad Request` | Malformed JSON or missing/empty `prompt`. | `{"error":"Field 'prompt' is required and must be a non-empty string."}` |
| `502 Bad Gateway` | The agent failed or returned an empty response. | `{"error":"Failed to process helpdesk inquiry from upstream AI service."}` |

## How it works

1. On startup, the application checks for a Gemini API key and initializes a reusable model and LangChain agent.
2. Express parses the JSON body and validates the student's prompt.
3. The agent determines which policy topics are relevant and calls the custom lookup tool before answering policy questions. Multi-topic questions trigger separate lookups.
4. The tool normalizes topic aliases, searches the in-memory university information list, and logs each lookup result in the server terminal.
5. The final answer is returned as JSON. Invalid requests return `400`; upstream failures or empty responses return `502`.

## Project structure

```text
.
├── index.js          # Express endpoint, university data, lookup tool, and agent
├── package.json      # Dependencies and npm start script
├── .env.example      # Environment variable template
└── screenshots/      # Example requests, responses, and tool traces
```

## Available command

```bash
npm start
```