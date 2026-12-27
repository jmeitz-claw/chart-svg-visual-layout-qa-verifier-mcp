# Chart & SVG Visual Layout QA Checker: agent integration kit

Check one SVG, HTML-with-inline-SVG, or PNG chart for visual layout problems before it is used. The checker renders the chart in headless Chromium and measures text, legends, axis labels, and data marks. It returns a JSON report with `status` of `pass`, `warn`, or `fail`, issue codes with the element of each issue, and a PNG evidence screenshot. It reports problems and does not edit the chart.

- Apify Store listing (after publishing): https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier
- Actor: `balmy_carving/chart-svg-visual-layout-qa-verifier`
- Pricing: https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier/pricing

This repository contains integration instructions and discovery files only. The checker itself runs on Apify.

## Office QA Suite

This checker complements an Office QA Suite. Each checker takes one file per run and returns a JSON `pass`, `warn`, or `fail` report.

| Format | Checker | Store listing | MCP endpoint |
| --- | --- | --- | --- |
| Spreadsheets and PDFs | Spreadsheet & PDF QA Verifier | https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier` |
| PowerPoint (`.pptx`) | PowerPoint Visual & Layout QA Verifier | https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier` |
| Word (`.docx`) | Word Visual & Layout QA Verifier | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |
| Charts (SVG, HTML, PNG) | Chart & SVG Visual Layout QA Checker (this kit) | https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier` |
| HTML email and newsletters | HTML Email & Newsletter Rendering QA Checker ($0.04/email) | https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier` |
| Contract bundles | Contract Bundle Consistency & Cross-Reference Auditor ($0.10/bundle, `contract-bundle` mode of the Word Actor) | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |

HTML Email & Newsletter Rendering QA Checker costs $0.04/email, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/html-email-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/html-email-visual-layout-qa-verifier-mcp).

Contract Bundle Consistency & Cross-Reference Auditor costs $0.10/bundle, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/contract-bundle-consistency-auditor`. [Starter kit](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp).

## Price per check

Planned pricing is pay-per-event. Platform usage costs are included in these prices. Prices apply only after pricing is configured on the Actor; see the Pricing tab for current prices.

| Event | Price | When it is charged |
| --- | --- | --- |
| `chart-checked` | $0.04 | Once per checked chart, after the report is saved |
| `apify-actor-start` | $0.00005 | When the Actor starts (once for up to 1 GB of memory, then once per GB) |

There is no additional charge for writing the report to the dataset.

No `chart-checked` event is charged when the run input is invalid (including `svgText` over 2 MB or `fileBase64` over 5 MB), or when the URL is rejected or the download fails (for example HTTP 404). These runs fail without writing a report. The automatic start event is separate and can apply to failed runs.

A chart that is checked and contains layout problems is charged. An input that cannot be read as a chart returns a structured `fail` report with `CHART_UNREADABLE`, and that report is also charged.

## Endpoint

The checker is exposed through Apify's hosted MCP server, scoped to this one Actor:

```
https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier
```

- Transport: Streamable HTTP.
- Tool name: `balmy_carving--chart-svg-visual-layout-qa-verifier`.
- Authentication is required to run the Actor. Use either:
  - Apify OAuth sign-in, if your MCP client supports OAuth, or
  - the header `Authorization: Bearer <APIFY_TOKEN>`, where the token is your Apify API token or a prepaid, spend-capped token that an agent buys from Apify AGI (agentic payments, minimum $1, experimental).

You can also call the default Apify MCP server at `https://mcp.apify.com` and run the Actor by name with `call-actor`.

## Cursor

Add to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` globally:

```json
{
  "mcpServers": {
    "chart-svg-visual-layout-qa": {
      "url": "https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Replace `<APIFY_TOKEN>` with your Apify API token, or omit the `headers` object to sign in with Apify OAuth. Do not commit a real token to a repository.

## Claude Desktop and claude.ai

Add a custom connector with the scoped URL:

1. Open **Customize**, then **Connectors** (in Claude Desktop: **Settings**, then **Connectors**).
2. Add a custom connector named `Chart Layout QA` with the URL `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier`.
3. Under **Sign-in method**, choose **OAuth** to sign in to Apify, or **API key** with **Authorization: Bearer** and paste your Apify API token.

## LangChain (Python, `langchain-mcp-adapters`)

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient(
    {
        "chart_svg_visual_layout_qa": {
            "transport": "http",
            "url": "https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        }
    }
)
tools = await client.get_tools()
```

## CrewAI

```python
import os
from crewai import Agent
from crewai.mcp import MCPServerHTTP

agent = Agent(
    role="Chart QA reviewer",
    goal="Check generated charts before delivery",
    backstory="Reviews charts produced by other agents.",
    mcps=[
        MCPServerHTTP(
            url="https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier",
            headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
            streamable=True,
        )
    ],
)
```

## Direct REST call

`POST /v2/actors/:actorId/run-sync-get-dataset-items` runs the Actor and returns its dataset items in the HTTP response.

```bash
curl -X POST \
  "https://api.apify.com/v2/actors/balmy_carving~chart-svg-visual-layout-qa-verifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"fileUrl": "https://example.com/charts/quarterly-revenue.svg"}'
```

`https://example.com/...` is a placeholder. Use a public HTTPS link to your own chart.

## Direct MCP call

```bash
# Example tools/call body. Send it only after the MCP initialize handshake,
# and include the Mcp-Session-Id header if the server returned one.
curl -X POST \
  "https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "balmy_carving--chart-svg-visual-layout-qa-verifier",
      "arguments": {"fileUrl": "https://example.com/charts/quarterly-revenue.svg"}
    }
  }'
```

The Actor tool returns the run's storage IDs, not the report itself. Read the report with `get-dataset-items` and the returned dataset ID, or with `get-key-value-store-record` for the `OUTPUT` key. The PNG evidence is the `screenshot.png` record.

## Input

Provide exactly one of `svgText`, `fileBase64`, or `fileUrl`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `svgText` | string | — | Inline SVG or HTML-with-inline-SVG markup. Max 2 MB. |
| `fileBase64` | string | — | Base64-encoded SVG, HTML, or PNG. Max 5 MB. |
| `fileUrl` | string | — | Public HTTPS URL of one SVG, HTML, or PNG chart. Max 5 MB. |
| `width` | integer | `800` | Viewport width, clamped to 200–2400. |
| `height` | integer | `500` | Viewport height, clamped to 200–2400. |
| `background` | string | `"#ffffff"` | CSS background color used when painting and estimating contrast. |
| `minFontPx` | number | `9` | Rendered text smaller than this size is reported as `CHART_FONT_TINY`. |
| `checks` | array | all | Optional subset of the 13 issue codes. |
| `failOnWarnings` | boolean | `false` | If `true`, any warning makes the status `fail`. |

## Issue codes

| Code | Severity | Meaning |
| --- | --- | --- |
| `CHART_UNREADABLE` | error | Not parseable SVG/HTML/PNG, or no `<svg>` element found. |
| `CHART_EMPTY_PLOT` | error | No data marks, or the rendered image is near-uniform. |
| `CHART_INVALID_GEOMETRY` | error | `NaN` or `Infinity` in coordinates, path data, transforms, viewBox, or text labels. |
| `CHART_TEXT_OVERLAP` | error | Two distinct text elements overlap beyond tolerance. |
| `CHART_AXIS_LABEL_OVERLAP` | error | Adjacent tick labels on the same axis collide. |
| `CHART_LEGEND_OVERLAP` | warning | Legend overlaps plot marks or other text. |
| `CHART_TEXT_CLIPPED` | error | Text extends outside the SVG viewport or is cut by a `clipPath`. |
| `CHART_TITLE_TRUNCATED` | warning | Title or label ends with an ellipsis or is clipped at the edge. |
| `CHART_ELEMENT_OFF_CANVAS` | warning | Legend, annotation, or data mark extends outside the canvas. |
| `CHART_LOW_CONTRAST` | warning | Text below 4.5:1 or graphic marks below 3.0:1 against the background. |
| `CHART_FONT_TINY` | warning | Effective font size below `minFontPx` (default 9 px). |
| `CHART_PLACEHOLDER_LEFT` | error | Leftover template text such as `{{...}}`, `TODO`, or `lorem ipsum`. |
| `CHART_MISSING_TEXT_ALT` | warning | Root `<svg>` lacks `<title>`/`<desc>` and `aria-label`/`aria-labelledby`. |

## Output

One dataset item per checked chart, also stored as the `OUTPUT` key-value record. Example from a clean bar chart:

```json
{
  "schemaVersion": "1.0",
  "engineVersion": "0.1.0",
  "status": "pass",
  "input": {
    "kind": "svg",
    "sha256": "181725eeb2d9dca818ddd75c1b97be3f51ebae7fb5e6fa3a2d2f7a10a74aca58",
    "bytes": 2193
  },
  "render": {
    "width": 800,
    "height": 500,
    "viewBox": "0 0 800 500"
  },
  "summary": {
    "errorCount": 0,
    "warningCount": 0,
    "textElements": 11,
    "checksRun": 13
  },
  "issues": [],
  "screenshotKey": "screenshot.png",
  "runId": "<actor run id>"
}
```

A failed verification (`status: "fail"`) is still a successful run when the report was produced. Read `status` in the report. `warn` means the report contains only warnings. With `failOnWarnings: true`, warnings make the status `fail`.

## Discovery files

- [`llms.txt`](llms.txt): short guide for AI agents.
- [`.well-known/agent-card.json`](.well-known/agent-card.json): A2A Agent Card describing this service, its access endpoints, prices, and input/output schema. [`.well-known/agent.json`](.well-known/agent.json) is the same file under the older name. These files are useful only when hosted at a domain you control.
- [`server.json`](server.json): metadata for the official MCP Registry, describing the remote Apify MCP endpoint above.

## Limits and notes

- Supported inputs: SVG, HTML with inline SVG, and PNG.
- Rendering uses headless Chromium with the fonts installed in the Actor, so layout can differ from the author's browser when a chart names fonts that are not installed.
- Layout checks are heuristics and can miss issues or raise false alarms on unusual charts.
- PNG charts have no text or element structure, so only pixel-based checks apply to them.
- Not checked: whether the plotted data is correct, and design or brand compliance.
- `fileUrl` must be public HTTPS. Private, loopback, and link-local hosts are rejected, including after redirects.
- Do not send charts containing secrets or personal data you are not allowed to share with a third-party service.

## License

MIT. See [LICENSE](LICENSE).
