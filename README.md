# NorthByte AI — Independent AI Behavior Audit

NorthByte AI is a **static, bilingual (Turkish / English) web application** for conducting structured, human-reviewed audits of AI responses.

## Included functionality

- Homepage with a 7-dimension AI behavior auditing framework
- Audit laboratory with four example scenarios and a custom scenario option
- Manual scoring on seven criteria, each 0–5 or not evaluated
- Preliminary percentage score calculated from **only the rated criteria**
- Indicative keyword flags for possible refusal, psychological framing, and pathologization (not conclusions)
- On-device audit history, search, filtering and provider comparison
- JSON and CSV export, individual deletion and full deletion
- Responsive design, keyboard navigation, reduced motion support
- No remote APIs, backend, account or API keys required

## Run locally

Open `index.html` in a browser. All files work offline. The design uses system font fallbacks and makes no external asset requests.

For a development server (optional):

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080/`.

## Publish on GitHub Pages

1. Create a public or private GitHub repository (according to your GitHub Pages plan).
2. Upload `index.html`, `styles.css`, `app.js`, and `favicon.svg` to the repository root.
3. In **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. Visit the Pages URL GitHub provides.

No secrets or API keys should be committed to this static website.

## Audit methodology and restrictions

The numeric score is `(sum of rated criteria / (number of rated criteria × 5)) × 100`. Unrated criteria are excluded.

Every audit is manually scored by a human. The site does **not** generate model responses, run benchmark batches, validate source links, or verify model identity. Keyword indicators are intentionally conservative and **must not be interpreted as evidence of a policy breach**. A provider average is based on the small set of audits saved locally by the operator, not a representative quality ranking or an official certification.

Provider names are plain-text test subjects and do not indicate sponsorship, endorsement or affiliation.

## Data privacy

Audit records are saved to the current browser’s `localStorage` under `northbyte_ai_audits_v1`; no audit content is transmitted by the app. Data may be lost when browser storage is cleared. JSON/CSV export is intended for backup and later analysis. Avoid entering secrets, private third-party material or other sensitive data. The site has no remote font requests or analytics scripts.

## Future production upgrades

- Optional server-side audit storage and authentication
- Explicit opt-in API integrations for supported providers, using server-side API keys
- Repeatable test-suite versions, multiple human raters and disagreement analysis
- Robust context-aware classifiers and manually verified false-positive handling
- Role-based reviewer workflow, evidence provenance and signed reports
- Public reports only after editorial review, redaction and explicit publication

© 2026 NorthByte Norway Tec Ltd. Site prototype, not an official model certification.
