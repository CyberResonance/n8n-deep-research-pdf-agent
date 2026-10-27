# Deep Research Agent → PDF (n8n)

Give it a topic; get back a cited research report as a PDF.
Research is done by **Gemini with Google Search grounding**; the PDF is rendered by a self-hosted **Gotenberg** container (free).

```mermaid
flowchart LR
    A[Manual trigger / POST /webhook/deep-research] --> B[Prepare request]
    B --> C[Gemini + Google Search]
    C --> D[Build HTML + sources list]
    D --> E[Gotenberg: HTML to PDF]
    E --> F[Name PDF]
    F --> G[Respond with the PDF]
```

## Setup

1. **Start Gotenberg** (needs [Docker](https://www.docker.com/products/docker-desktop/)):
   ```bash
   docker compose up -d                 # uses docker-compose.yml from this repo
   curl http://localhost:3000/health    # {"status":"up",...}
   ```
   The workflow calls `http://localhost:3000`. If n8n runs on another machine or in Docker, change the URL in the *Gotenberg HTML to PDF* node (for example `http://gotenberg:3000` on a shared Docker network, or the host's LAN IP).
2. Create a **Google Gemini (PaLM) API** credential in n8n with your key from [Google AI Studio](https://aistudio.google.com/apikey).
3. **Workflows → Import from file** → [`Deep_Research_Agent_PDF.json`](Deep_Research_Agent_PDF.json), then select the credential in the *Gemini Research* node.
4. Click **Test workflow**, or activate it and call the webhook.

## Usage

```bash
curl -X POST https://<your-n8n>/webhook/deep-research \
  -H "Content-Type: application/json" \
  -d '{"topic": "Solid-state batteries commercialisation", "depth": "standard", "language": "English"}' \
  -o report.pdf
```

| Field | Values | Default |
| :--- | :--- | :--- |
| `topic` | any text | sample topic |
| `depth` | `brief` (~600 words) / `standard` (~1200) / `deep` (~2500) | `standard` |
| `language` | any language name | `English` |

With the manual trigger, download the PDF from the output of the *Name PDF* node.

## Development

[`generate_workflow.py`](generate_workflow.py) regenerates the workflow JSON (the Code node sources stay readable there). `python test_workflow.py` checks the structure and runs the HTML builder with Node.js (5 tests).

## Costs and limits

- One Gemini 2.5 Flash call with Google Search grounding per report (grounded requests are billed per request on the paid tier, a few cents).
- Report quality depends on what Google Search returns; always check the cited sources.

## Status

Verified on 2026-10-27 on a self-hosted n8n: request preparation, HTML and sources building, with the Gemini response mocked; all 5 Python tests passing. The PDF step needs Gotenberg running (step 1).

## License

MIT, see [LICENSE](LICENSE). Built by [CyberResonance](https://cyberresonance.io).
