# AI Shopping Advisor and Market Comparison Agent

A conversational REST API that helps shoppers choose electronics from an internal store catalogue. The agent uses deterministic, Zod-validated tools for catalogue searches, filters, stock checks, and bundle calculations, while using Tavily only for explicit external market comparisons.

Built with **Node.js**, **Express**, **LangChain**, **Gemini**, **Tavily Search**, and **Zod**.

## What it does

- Searches the internal electronics catalogue by product name.
- Filters laptops and accessories by category, maximum price, and minimum RAM.
- Checks whether a specific product is in stock.
- Calculates exact bundle costs, quantities, stock availability, and budget fit.
- Does not recommend out-of-stock products as immediately purchasable.
- Compares a store product with external online listings only when the user explicitly requests a market comparison.
- Answers unrelated general concepts, such as "What is a GPU?", without unnecessary tool calls.
- Validates requests and handles malformed JSON, upstream failures, and timeouts.

Store prices are in **INR**. Catalogue data is an in-memory demonstration dataset, not a live inventory or commercial system.

## Screenshots

### 1. Laptop filtering under INR 60,000

![Laptop options under a 60,000 INR budget, with stock status](./screenshots/image.png)

The request filters the internal catalogue by category and maximum price. The response lists the Lenovo IdeaPad and ASUS Vivobook, identifies Dell Inspiron as out of stock, and does not treat unavailable stock as purchasable.

### 2. Stock availability for Dell Inspiron

![Dell Inspiron stock lookup showing that the product is out of stock](./screenshots/image%20copy.png)

The `check_stock` tool confirms that Dell Inspiron has zero units in stock. The assistant suggests checking alternatives or finding a model with matching specifications that is available.

### 3. Laptop recommendations with RAM and budget requirements

![A 16 GB laptop recommendation within a 60,000 INR budget](./screenshots/image%20copy%202.png)

The assistant filters for laptops with a maximum price of INR 60,000 and at least 16 GB RAM. It recommends the in-stock ASUS Vivobook and clearly warns that Dell Inspiron is out of stock.

### 4. External ASUS Vivobook price comparison

![ASUS Vivobook compared with external India listings using Tavily](./screenshots/image%20copy%203.png)

This explicitly requested comparison first uses the internal `search_product` tool, then uses Tavily to retrieve external listings. The response separates store price and specifications from online findings and includes actual source URLs.

### 5. Laptop and accessories bundle within INR 60,000

![A laptop and accessory bundle with exact cost and budget calculations](./screenshots/image%20copy%204.png)

A combined request uses `filter_products` and `calculate_bundle_cost`. The screenshot demonstrates two valid options:

- Lenovo IdeaPad + Logitech Mouse: **INR 46,500**
- Lenovo IdeaPad + Mechanical Keyboard: **INR 48,500**

### 6. Direct conceptual answer

![A GPU explanation with no shopping tools invoked](./screenshots/image%20copy%205.png)

The general question "What is a GPU?" is answered directly by the model, and the agent trace confirms that no shopping tools were invoked.

### 7. Request validation for an empty prompt

![A 400 validation response for an empty prompt](./screenshots/image%20copy%206.png)

The Express API rejects an empty or whitespace-only prompt with HTTP `400` and a clear JSON error message.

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

2. Create a local environment file:

   **Windows PowerShell**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS / Linux**

   ```bash
   cp .env.example .env
   ```

3. Add credentials to `.env`:

   ```dotenv
   PORT=3000
   GEMINI_API_KEY=your_gemini_api_key
   GOOGLE_API_KEY=your_gemini_api_key
   GEMINI_MODEL=gemini-2.5-flash
   TAVILY_API_KEY=your_tavily_api_key
   ```

   `GOOGLE_API_KEY` is accepted as an alternative to `GEMINI_API_KEY`. `GEMINI_MODEL` and `PORT` are optional; their defaults are `gemini-2.5-flash` and `3000`.

   Keep both API keys private and never commit `.env`.

4. Start the server:

   ```bash
   npm start
   ```

   The API listens at `http://localhost:3000` by default.

## API reference

### `POST /shopping/chat`

Sends a shopping or market-comparison question to the agent.

**Request body** (`Content-Type: application/json`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `prompt` | string | Yes | A non-empty shopping question or general question. |

### Example: filter laptops

```json
{
  "prompt": "Show laptops under or equal to INR 60,000"
}
```

### Example: check stock

```json
{
  "prompt": "Is Dell Inspiron available?"
}
```

### Example: filter by budget and RAM

```json
{
  "prompt": "I am a software engineering student looking for a laptop within INR 60,000 with at least 16GB RAM."
}
```

### Example: external market comparison

```json
{
  "prompt": "Compare ASUS Vivobook with online prices"
}
```

### Example: calculate a bundle

```json
{
  "prompt": "I want a laptop and accessories within INR 60,000. What combinations can I buy and what will the total be?"
}
```

**Example using curl**

```bash
curl -X POST http://localhost:3000/shopping/chat \
  -H "Content-Type: application/json" \
  -d "{\"prompt\":\"Show laptops under or equal to INR 60,000\"}"
```

### Error responses

| Status | Meaning | Example |
| --- | --- | --- |
| `400 Bad Request` | Malformed JSON or missing/empty `prompt`. | `{"error":"Field 'prompt' is required and must be a non-empty string."}` |
| `502 Bad Gateway` | The agent timed out, failed, or returned an empty response. | `{"error":"Failed to process shopping inquiry from upstream AI/search services."}` |

The agent has a 45-second request timeout.

## Internal catalogue

| Product | Category | Price | Stock | RAM |
| --- | --- | ---: | ---: | --- |
| Lenovo IdeaPad | Laptop | INR 45,000 | 8 | 8 GB |
| ASUS Vivobook | Laptop | INR 55,000 | 5 | 16 GB |
| MacBook Air | Laptop | INR 90,000 | 3 | 16 GB |
| Dell Inspiron | Laptop | INR 60,000 | 0 | 16 GB |
| Logitech Mouse | Accessories | INR 1,500 | 20 | — |
| Mechanical Keyboard | Accessories | INR 3,500 | 12 | — |

## Deterministic tools

| Tool | Purpose |
| --- | --- |
| `search_product` | Finds one or more catalogue products by exact or partial name. |
| `filter_products` | Filters products by category, maximum price, and minimum RAM. |
| `check_stock` | Checks a product's stock count and availability status. |
| `calculate_bundle_cost` | Calculates item subtotals, total cost, stock fulfillment, and optional budget fit. |
| Tavily Search | Retrieves external India market information only for explicitly requested comparisons. |

All tool inputs are validated with Zod schemas. Store arithmetic and stock checks are performed by JavaScript rather than by the language model.

## How it works

1. The application loads Gemini and Tavily credentials and starts Express.
2. A request is validated for a non-empty string prompt.
3. The prompt is sent to a Gemini model through a LangChain agent.
4. Store questions use the internal product, filter, stock, or bundle tools.
5. External comparisons use the internal product lookup first, followed by Tavily Search.
6. The agent separates store facts from external web findings and discloses model or variant uncertainty.
7. The server returns the final natural-language response as JSON.
8. The terminal logs selected tools and their arguments as an agent trace.

## Project structure

```text
.
├── index.js          # Express endpoint, catalogue, tools, Gemini agent, and Tavily search
├── package.json      # Dependencies and npm start script
├── .env.example      # Environment variable template
└── screenshots/      # Labelled request, response, and agent trace examples
```

## Available command

```bash
npm start
```
