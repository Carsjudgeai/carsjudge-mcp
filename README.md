# CarsJudge MCP server: used car checks for AI assistants

A hosted, remote MCP server. Nothing to install, no account, no API key.

```
https://carsjudge.ai/mcp
```

Transport: Streamable HTTP (stateless JSON-RPC). Also as plain JSON (`GET https://carsjudge.ai/api/agent/v1/{tool}`) and as an OpenAPI description: https://carsjudge.ai/agent-openapi.json

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `decode_vin` | Make, model, year, trim, engine, body and where it was built, for North American, European and Asian VINs; check digit for North American VINs | free |
| `plate_lookup` | The car and VIN behind a number plate: France, Spain, Italy, Portugal, UK, Netherlands, Poland, Romania, Greece, Denmark, Sweden, Norway, Czechia, Slovakia; US plates with their state | a few free searches per connection a day |
| `model_insights` | Reliability verdict for a model and year: common problems, years to avoid, pros and cons, maintenance estimate, US recalls (NHTSA) | free |
| `compare_cars` | Two to four models side by side from our verdict on each model and year: reliability, maintenance estimate, years-to-avoid flag, common problems, pros and cons, US recall count | free |
| `report_coverage` | What a full vehicle history report contains for this car, what it does not, and its price | free |
| `buy_report_link` | A link where the person opens and buys the full history on carsjudge.ai. The assistant never pays and never sees card details | free (the report is paid by the person) |
| `get_report` | After the person paid through your link, the findings of their report (title checked/clean, warnings, mileage and rollback, inspections), so you can explain them | free |

All tools are read-only (`readOnlyHint: true`, `destructiveHint: false`) and return `structuredContent` plus the same JSON as text. Every answer has `ok`; when a limit is reached the answer says so and gives a website link instead.

## Add it to your assistant

Step-by-step for Claude, ChatGPT, Meta Muse, Mistral Le Chat, Gemini, Perplexity, Grok and Copilot Studio: https://carsjudge.ai/ai-assistants/

Claude Code:

```
claude mcp add --transport http carsjudge https://carsjudge.ai/mcp
```

Any client that takes a JSON config:

```json
{ "mcpServers": { "carsjudge": { "type": "http", "url": "https://carsjudge.ai/mcp" } } }
```

## Try

- "Decode this VIN: 1HGCM82633A004352"
- "Is a 2016 Peugeot 308 reliable? Which years should I avoid?"
- "I'm about to buy a 2014 Volkswagen Golf. What should I check?"

## Limits and privacy

Free calls are limited per connection and per network address each day. No personal data is asked for. We count calls per agent name and tool, and keep searched VINs and plates with the car found so the next answer is faster. Privacy policy: https://carsjudge.ai/privacy/ · Terms: https://carsjudge.ai/terms/

## AI partners

Companies whose assistant brings buyers earn EUR 1 per sale and get a key with higher limits: https://carsjudge.ai/partners/

## Contact

business@carsjudge.ai · https://carsjudge.ai/support/

The server's code is not in this repository; this repository describes the hosted service for directories and developers. Official MCP Registry name: `ai.carsjudge/carsjudge`.
