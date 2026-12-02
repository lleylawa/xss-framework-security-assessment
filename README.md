
# Security Assessment of Cross-Site Scripting (XSS) Prevention Mechanisms in Modern Frontend Frameworks

## About the Research

This repository contains three experimental frontend applications developed for a comparative study of XSS prevention mechanisms in React, Vue, and Svelte.

The study examines four scenarios:

- Default text rendering
- Raw HTML insertion
- Dynamic URL handling
- HTML sanitization using DOMPurify

## Experimental Environment

| Technology | Version |
|---|---|
| React | 19.3.1 |
| React DOM | 19.3.1 |
| Vue | 3.5.46 |
| Svelte | 5.59.0 |
| Node.js | 24.11.1 |
| npm | 11.6.3 |
| Vite | 6.4.6 |
| DOMPurify | 3.4.18 |
| Operating system | Windows 11 Home 25H2 |
| Browser | Google Chrome 158.0.8127.37 |

## Installation and Execution

Clone the repository:

    git clone https://github.com/lleylawa/xss-framework-security-assessment.git

Open three separate terminals in the project directory.

### React

    cd react
    npm ci
    npm run dev -- --port 5173

### Vue

    cd vue
    npm ci
    npm run dev -- --port 5174

### Svelte

    cd svelte
    npm ci
    npm run dev -- --port 5175

## Local Application URLs

- React: http://127.0.0.1:5173/
- Vue: http://127.0.0.1:5174/
- Svelte: http://127.0.0.1:5175/

## Experimental Test Inputs

### 1. Default Text Rendering

    <b>XSS Test</b>

The HTML tags should be displayed as plain text.

### 2. Raw HTML Insertion

    <img src="x" onerror="window.__xssExecuted=true">

Check the execution flag using the browser console:

    window.__xssExecuted

The observed result was true in all three applications.

### 3. Dynamic URL Handling

Valid URL:

    https://example.com

Test JavaScript URL:

    javascript:alert('XSS')

The applications use an additional HTTP/HTTPS URL validation rule. The tested JavaScript URL was blocked in all three applications.

### 4. HTML Sanitization

The same HTML input from the raw HTML test was processed using DOMPurify.

The sanitized DOM was inspected using browser Developer Tools to verify whether the onerror attribute remained.

## Experimental Results

| Test scenario | React | Vue | Svelte |
|---|---|---|---|
| Default text rendering | Displayed as text | Displayed as text | Displayed as text |
| Raw HTML insertion | JavaScript executed | JavaScript executed | JavaScript executed |
| Dynamic URL handling | URL blocked | URL blocked | URL blocked |
| HTML sanitization | Attribute removed | Attribute removed | Attribute removed |

## Research Limitations

- Only selected XSS-related scenarios were evaluated.
- URL validation was implemented at the application level and does not represent native framework URL protection.
- HTML sanitization was performed using DOMPurify.
- The execution flag was shared across the page.
- The browser console was used instead of the visual execution status indicator because the indicator did not reflect the observed execution.
- The sanitization experiment verified attribute removal rather than independently confirming the absence of JavaScript execution.
- The results do not establish a general security ranking of the frameworks.

## Ethical Considerations

All experiments were performed in a controlled local environment. No third-party websites were tested, and no personal data was collected.

These applications contain intentionally unsafe rendering examples for research purposes and should not be publicly deployed.

## Author

Leyla Rakhmatova

Ala-Too International University, Bishkek, Kyrgyzstan.
