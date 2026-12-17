# Privacy Vision Browser Agent

A privacy-focused browser automation research project. The browser extension extracts page context locally, detects and redacts sensitive information, verifies the privacy boundary, and sends sanitized context to a backend planner. The backend returns a constrained action that is validated locally before execution.

> **Project status:** Research and engineering prototype. Do not use it for unattended access to sensitive accounts or production browser automation without a security review, adversarial testing, and explicit user approval controls.

## Core idea

Most browser agents send large amounts of page content to a remote model. This project explores a different boundary: process sensitive context in the browser first and disclose only the minimum sanitized structure needed to plan an action.

## Architecture

```text
Browser Extension
  ├─ DOM extraction and local perception
  ├─ Sensitive-data detection
  ├─ Redaction / tokenization
  ├─ Privacy gate and leakage verification
  └─ Local action validation and execution
             |
             | sanitized JSON over HTTPS
             v
FastAPI Backend
  ├─ Policy checks
  ├─ Perception and context interpretation
  ├─ LangGraph planner workflow
  └─ Typed action response
```

## Privacy boundary

The intended design prevents raw sensitive values from being sent to the planner.

**Never send to the backend:**
- Passwords, authentication secrets, cookies, access tokens, or API keys.
- Unredacted personal data such as email addresses, phone numbers, names, addresses, or payment-card details.
- Raw sensitive OCR text or unredacted screenshots.
- Unrelated browser storage or page content.

**Potentially share after sanitization:**
- DOM/UI structure with anonymous element identifiers.
- Safe labels and bounding boxes.
- Redaction tokens such as `[EMAIL]`, `[PASSWORD]`, `[PERSON]`, `[PHONE]`, `[ADDRESS]`, `[SECRET]`, `[CREDIT_CARD]`, `[SSN]`, `[API_KEY]`, and `[TOKEN]`.
- A user-provided task instruction and privacy-verification metadata.

The privacy boundary is an intended system property, not a guarantee of perfect detection. Detection failures, novel data formats, page-controlled text, and model prompt injection remain risks and require testing.

## Repository layout

```text
extension/       Browser extension (TypeScript / Manifest V3)
server/          FastAPI backend and LangGraph planner
shared/          Shared contracts and JSON schemas
ml/              ML training and inference components
tests/           Unit, integration, end-to-end, and privacy tests
docs/            Design, security, and implementation documentation
scripts/         Build and development scripts
```

## Agent protocol

All messages use protocol version `1.0.0`. The planner returns a structured action rather than arbitrary JavaScript.

| Action | Required fields |
| --- | --- |
| `click` | `element_id` |
| `scroll` | `direction`, `amount` |
| `select` | `element_id`, `value` |
| `navigate` | `url` |
| `wait` | `duration_ms` |
| `finish` | none |

Targets use anonymous element IDs (for example, `el_a1b2c3d4`) instead of model-generated CSS selectors. Action confidence is represented in the range `[0, 1]`. The extension must independently validate the action against its allowlist and current page state before execution.

## Planner backends

The backend can be configured through `PLANNER_BACKEND`:

- `api` — an OpenAI-compatible provider configured through environment variables.
- `transformers` — a local Hugging Face Transformers model; LoRA adapters may be configured where supported.

See [`.env.example`](./server/.env.example) for the available configuration keys. Never commit credentials or place secrets in extension code.

## Quick start

### Backend

```bash
cd server
python -m venv .venv
```

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
# Edit .env locally; do not commit it.
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

**macOS / Linux**
```bash
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env locally; do not commit it.
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Browser extension

```bash
cd extension
npm install
npm run build
```

Load the generated `extension/dist` directory in Chrome or Edge using the browser's developer-mode extension loader. The exact build output and browser permissions should be checked against the current extension configuration.

## Validation

Run the backend tests:

```bash
cd server
pytest tests/ -v
```

Type-check the extension:

```bash
cd extension
npx tsc --noEmit
```

The repository also contains dedicated test directories for unit, integration, end-to-end, and privacy-focused checks. Run the full suites described by the project scripts before relying on a change.

## Security considerations

- Keep API keys and model-provider credentials in server-side environment variables.
- Treat all webpage content as untrusted input.
- Enforce payload-size limits, schema validation, rate limits, and policy checks.
- Avoid logging raw page content, secrets, or personal data.
- Require local validation and user-visible safeguards for sensitive actions.
- Test redaction against adversarial and previously unseen content.
- Review browser permissions and restrict them to the minimum required.

## Roadmap

- Expand privacy regression tests with synthetic sensitive-data fixtures.
- Measure redaction precision and recall across page layouts and content types.
- Add explicit user confirmation for high-impact browser actions.
- Harden prompt-injection handling and action-policy enforcement.
- Add reproducible local setup, pinned dependencies, and CI checks.
- Document supported browsers, permissions, and known limitations.

## Contributing

Bug reports and pull requests are welcome. Include reproducible steps, expected behavior, test results, and any privacy or security implications. Never attach real credentials, personal records, or sensitive screenshots to an issue.

## License

MIT
