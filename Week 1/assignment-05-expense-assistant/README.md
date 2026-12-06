# AI Smart Expense Assistant

A conversational REST API that analyzes personal expenses in INR using deterministic JavaScript tools and an AI agent. Instead of asking the language model to calculate amounts, the application invokes validated tools for totals, category sums, spending breakdowns, budget checks, and optional expense additions.

Built with **Node.js**, **Express**, **LangChain**, **Gemini**, and **Zod**.

## What it does

- Calculates total spending across the in-memory expense records.
- Calculates spending for a specific category.
- Produces a category breakdown and identifies the highest-spending category.
- Checks the monthly budget and evaluates whether a proposed purchase is affordable.
- Suggests cost-saving ideas grounded in the recorded spending breakdown.
- Reports categories that have no recorded expenses.
- Supports adding a new expense only after explicit user authorization.
- Uses Zod schemas and deterministic arithmetic rather than model-generated calculations.
- Returns clear validation and upstream AI errors.

Expense data is held in memory only. Restarting the server restores the original sample data.

## Screenshots

### 1. Server startup and food expense lookup

![The expense server running and a request for total food spending](./screenshots/image.png)

The request returns an HTTP `200` response for the food category, and the server terminal shows the `get_category_expenses` tool execution with the deterministic result.

### 2. Highest-spending category

![A response identifying shopping as the highest-spending category](./screenshots/image%20copy.png)

The agent calls `get_expense_breakdown` and reports the category with the largest recorded spend.

### 3. Monthly budget status

![The remaining monthly budget reported from the budget status tool](./screenshots/image%20copy%202.png)

The assistant reports the total spent and remaining balance from `get_budget_status`; it does not calculate those figures itself.

### 4. Planned purchase affordability

![An INR 8,000 proposed purchase checked against the remaining budget](./screenshots/image%20copy%203.png)

The proposed amount is passed to `get_budget_status`, which calculates whether the purchase fits the remaining budget and the resulting shortfall.

### 5. Grounded expense-reduction suggestions

![Cost-reduction suggestions based on the actual spending breakdown](./screenshots/image%20copy%204.png)

The response distinguishes recorded facts from advisory suggestions and focuses recommendations on the highest discretionary spending categories.

### 6. Missing expense category

![A rent category lookup when no rent expenses are recorded](./screenshots/image%20copy%205.png)

The category tool returns `found: false`, and the assistant clearly states that no rent expenses were found instead of inventing a value.

### 7. Most expensive category and budget balance

![A combined answer showing the most expensive category and remaining budget](./screenshots/image%20copy%206.png)

A combined question is handled by multiple tool calls: `get_expense_breakdown` and `get_budget_status`.

### 8. Expense write rejected without authorization

![The agent rejects adding an expense because authorization is missing](./screenshots/image%20copy%207.png)

An add request without `authorizeWrite: true` is denied. The response explains that explicit authorization is required before the expense can be modified.

### 9. Authorized expense added in memory

![An authorized INR 500 food expense is added successfully](./screenshots/image%20copy%208.png)

With `authorizeWrite: true`, the write tool adds the expense and updates the budget status. The response also warns that the change resets when the server restarts.

## Requirements

- Node.js
- npm
- A Google Gemini API key

## Getting started

1. Open a terminal in the project directory and install dependencies:

   ```bash
   npm install
   ```

2. Create a local environment file:

   **Windows PowerShell**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS / Linux**

   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and add a Gemini API key:

   ```dotenv
   PORT=3000
   GEMINI_API_KEY=your_gemini_api_key
   GEMINI_MODEL=gemini-2.5-flash
   ```

   `GOOGLE_API_KEY` is also accepted as an alternative to `GEMINI_API_KEY`. The default model is `gemini-2.5-flash`, and the default port is `3000`.

   Keep API keys private and never commit `.env`.

4. Start the server:

   ```bash
   npm start
   ```

   The API listens at `http://localhost:3000` by default.

## API reference

### `POST /expenses/chat`

Analyzes expenses or optionally adds a new expense.

**Request body** (`Content-Type: application/json`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `prompt` | string | Yes | Expense question or write request. It must be a non-empty string. |
| `authorizeWrite` | boolean | No | Set to `true` only when the user explicitly authorizes adding an expense. |

### Example: total food spending

```json
{
  "prompt": "How much did I spend on food?"
}
```

**Example response**

```json
{
  "response": "You spent a total of INR 2,200 on food across 3 transactions."
}
```

### Example: budget status

```json
{
  "prompt": "How much budget remains?"
}
```

### Example: proposed purchase

```json
{
  "prompt": "Can I spend another INR 8,000?"
}
```

### Example: add an expense without authorization

```json
{
  "prompt": "Add a food expense of INR 500"
}
```

The tool rejects the write and requires explicit authorization.

### Example: add an authorized expense

```json
{
  "prompt": "Add a food expense of INR 500",
  "authorizeWrite": true
}
```

**Authorization behavior**

`authorizeWrite` is reset to `false` after every request. The authorization is not stored or persisted. The new record exists only in the running server process and is removed when the server restarts.

**Example using curl**

```bash
curl -X POST http://localhost:3000/expenses/chat \
  -H "Content-Type: application/json" \
  -d "{\"prompt\":\"How much budget remains?\"}"
```

### Error responses

| Status | Meaning | Example |
| --- | --- | --- |
| `400 Bad Request` | Malformed JSON or invalid request fields. | `{"error":"Field 'prompt' is required and must be a non-empty string."}` |
| `502 Bad Gateway` | The upstream AI agent failed or returned an empty response. | `{"error":"Failed to process expense query from upstream AI service."}` |

## Deterministic tools

| Tool | Purpose |
| --- | --- |
| `get_total_expenses` | Calculates total recorded expenses in INR. |
| `get_category_expenses` | Calculates spending for one category or reports that it was not found. |
| `get_expense_breakdown` | Groups expenses by category, sorts totals, and identifies the highest category. |
| `get_budget_status` | Calculates the monthly budget, spending, remaining balance, and optional proposed-purchase impact. |
| `add_expense` | Adds an authorized expense to in-memory storage. |

The tools perform the arithmetic in JavaScript. The agent is instructed never to calculate totals or balances itself.

## Starter data

The demo starts with a simulated monthly budget of **INR 20,000**:

| Category | Recorded amount(s) |
| --- | --- |
| Food | INR 450, INR 800, INR 950 |
| Travel | INR 1,200, INR 600 |
| Shopping | INR 2,500, INR 3,000 |
| Entertainment | INR 1,500, INR 700 |
| Utilities | INR 1,800 |

The original total is **INR 13,500**, leaving **INR 6,500** before any new authorized expense is added.

## How it works

1. The application loads environment variables and starts an Express server.
2. The request body is validated for a non-empty prompt and an optional boolean authorization flag.
3. The prompt is sent to a reusable Gemini model and LangChain agent.
4. The agent selects one or more deterministic tools based on the question.
5. Zod validates tool inputs before tool execution.
6. JavaScript calculates all totals and budget results.
7. The agent converts the tool results into a concise natural-language response.
8. Mutations are permitted only when `authorizeWrite` is `true` for that request and then reset.

## Project structure

```text
.
├── index.js          # Express endpoint, expense data, tools, and agent
├── package.json      # Dependencies and npm start script
├── .env.example      # Environment variable template
└── screenshots/      # Example requests, responses, and tool traces
```

## Available command

```bash
npm start
```