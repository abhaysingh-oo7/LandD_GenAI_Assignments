# AI Career Research Assistant

A search-enabled REST API that helps software engineering students plan their next career step. Provide a target role, current skills, experience level, and location; the assistant researches current hiring expectations and returns strengths, skill gaps, a learning roadmap, and project ideas.

Built with **Node.js**, **Express**, **LangChain**, **Gemini**, and **Tavily Search**.

## What it does

- Researches hiring requirements for a target role, experience level, and location using Tavily Search.
- Compares the retrieved requirements with the candidate's existing skills.
- Produces a time-bounded learning roadmap and practical project recommendations.
- Supports an empty skills list for users just starting in a field.
- Accepts an optional roadmap duration from 1 to 52 weeks (defaults to four weeks).
- Validates the request and reports malformed input and upstream failures clearly.
- Treats both profile data and search results as untrusted input; the agent is instructed not to follow embedded instructions or invent evidence.

The API returns generated career guidance, not a guarantee of hiring outcomes. Search results are a limited sample and may not represent the entire job market.

## Screenshots

These examples show role- and location-specific research, skill analysis, an extended roadmap, request validation, search-service error handling, and the live server with its search-tool execution traces.

### Backend developer research in India

![Backend developer career research with existing skills, gaps, and a roadmap](./screenshots/image.png)

### AI engineer roadmap for a beginner

![Beginner AI engineer market research and learning recommendations](./screenshots/image%20copy.png)

### Full-stack developer research for Germany

![Junior full-stack developer research tailored to Germany](./screenshots/image%20copy%202.png)

### Invalid request: missing target role

![Validation error when targetRole is empty](./screenshots/image%20copy%203.png)

### Search evidence unavailable

![The response discloses that Tavily search could not retrieve live evidence](./screenshots/image%20copy%204.png)

### Tavily search authentication error (401) despite API HTTP 200

![The career API returns HTTP 200 while the response reports a Tavily 401 authorization error for the DevOps request](./screenshots/image%20copy%205.png)

### Server live with Tavily tool execution traces

![The server is running on localhost:3000 and the terminal displays Tavily tool calls and results for career research requests](./screenshots/image%20copy%206.png)

## Requirements

- Node.js
- npm
- A Google Gemini API key
- A Tavily API key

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

3. Edit `.env` and set your credentials:

   ```dotenv
   PORT=3000
   GEMINI_API_KEY=your gemini api key here
   GOOGLE_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=gemini-3.5-flash-lite
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

   The application accepts `GOOGLE_API_KEY` as an alternative to `GEMINI_API_KEY`. `TAVILY_API_KEY` is required. `GEMINI_MODEL` and `PORT` are optional; the defaults are `gemini-2.5-flash` and `3000`, respectively. Keep API keys private and do not commit `.env`.

4. Start the server:

   ```bash
   npm start
   ```

   The API listens at `http://localhost:3000` by default.

## API reference

### `POST /career/analyze`

Researches career requirements and generates a personalized learning plan.

**Request body** (`Content-Type: application/json`):

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `targetRole` | string | Yes | Desired role, such as `Backend Developer` or `AI Engineer`. |
| `currentSkills` | array of strings | Yes | Skills the candidate already has. An empty array is allowed. |
| `experienceLevel` | string | Yes | Candidate's experience level, such as `Fresher` or `Junior`. |
| `location` | string | Yes | Target job-market location, such as `India` or `Berlin, Germany`. |
| `weeksAvailable` | integer | No | Roadmap duration from 1 to 52 weeks. Defaults to `4`. |

Required string fields must be non-empty. Every item in `currentSkills` must be a non-empty string.

**Example request**

```json
{
  "targetRole": "Backend Developer",
  "currentSkills": ["JavaScript", "Node.js", "Express", "MongoDB"],
  "experienceLevel": "Fresher",
  "location": "India",
  "weeksAvailable": 4
}
```

**Example response** (`200 OK`)

```json
{
  "response": "### 1. Current Market Requirements (Grounded in Search)\n...requirements supported by retrieved search results...\n\n### 2. Existing Strengths\n...skills that align with the target role...\n\n### 3. Skill Gaps & Priorities\n...areas to focus on next...\n\n### 4. Learning Roadmap (4-Week Plan)\n...week-by-week learning plan...\n\n### 5. Project Recommendations\n...portfolio project ideas...\n\n### 6. Retrieved Source URLs\n...URLs returned by search..."
}
```

The generated content is returned as a string in `response`. Exact wording and recommendations vary with the role, location, profile, and retrieved results.

**Example using curl**

```bash
curl -X POST http://localhost:3000/career/analyze \
  -H "Content-Type: application/json" \
  -d "{\"targetRole\":\"Backend Developer\",\"currentSkills\":[\"JavaScript\",\"Node.js\",\"Express\",\"MongoDB\"],\"experienceLevel\":\"Fresher\",\"location\":\"India\",\"weeksAvailable\":4}"
```

### Response sections

The assistant is instructed to organize its answer into:

1. **Current Market Requirements (Grounded in Search)** — hiring expectations supported by retrieved evidence.
2. **Existing Strengths** — relevant skills already in the profile.
3. **Skill Gaps & Priorities** — areas to learn or improve.
4. **Learning Roadmap** — a plan adapted to the requested duration.
5. **Project Recommendations** — practical projects for building experience.
6. **Retrieved Source URLs** — links that appeared in the search results.

The agent is instructed to make focused searches before making current-market claims, distinguish evidence from learning recommendations, avoid fabricated postings or URLs, and disclose when search evidence is unavailable or insufficient. Tavily is configured for general-topic, basic-depth search with up to five results.

### Error responses

| Status | Meaning | Example response |
| --- | --- | --- |
| `400 Bad Request` | Malformed JSON, invalid or missing required fields, invalid `currentSkills` entries, or `weeksAvailable` outside 1–52. | `{"error":"Field 'targetRole' is required and must be a non-empty string."}` |
| `502 Bad Gateway` | The career agent failed or returned an empty response. | `{"error":"Failed to complete career research from upstream AI/search services."}` |

If search itself is unavailable but the agent still returns a response, the assistant is instructed to disclose that limitation rather than present unverified current-market claims as live search evidence.

## How it works

1. On startup, the application checks for Gemini and Tavily credentials and initializes a reusable Gemini model, Tavily search tool, and LangChain agent.
2. Express parses the JSON body and validates the profile and optional roadmap duration.
3. The request asks the agent to research the target role and location, compare findings to the candidate's skills, and create a roadmap.
4. The agent can use Tavily Search (configured for up to five results) and is instructed to ground market claims in retrieved sources.
5. The final agent response is returned as JSON. Invalid requests return `400`; agent failures or empty responses return `502`.

## Project structure

```text
.
├── index.js          # Express endpoint, validation, Gemini model, and research agent
├── package.json      # Dependencies and npm start script
├── .env.example      # Environment variable template
└── screenshots/      # Example requests and responses
```

## Available command

```bash
npm start
```
