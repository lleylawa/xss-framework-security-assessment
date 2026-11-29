# XSS framework research websites

Three separate local websites: React, Vue and Svelte. Each implements four comparable scenarios: escaped text, intentionally unsafe raw HTML, URL validation, and sanitized HTML.

## Requirements
Install Node.js (LTS) and npm.

## Run
Open a terminal in any framework directory and run:

```bash
npm install
npm run dev
```

Open the localhost URL shown by Vite. Run the other sites in separate terminals; Vite will assign different ports.

## Suggested controlled inputs
- `<b>Hello researcher</b>` — text vs HTML formatting
- `<img src=x onerror="document.getElementById('execution-status').textContent='JavaScript executed'">` — benign local execution marker; only in isolated local environment
- URL input: `javascript:alert(1)` — should be blocked by the demo's explicit URL allowlist; do not click unknown links

Record framework and browser versions, input, visible output, whether HTML is interpreted, whether JavaScript runs, and whether sanitization changes the outcome.

**Important experimental limitation:** The URL test deliberately adds the same application-level HTTP(S) allowlist to all three sites. It does **not** measure each framework's default URL safety. To study native URL behavior, design a separate controlled test and label it clearly. These sites are demonstrations, not production security scanners. Never expose raw HTML test routes to the public internet.
