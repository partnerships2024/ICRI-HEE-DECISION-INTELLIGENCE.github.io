# ICRI-HEE Decision Intelligence — Unified Website Package

A modern, responsive, static website presenting a **proposed human-governed institutional decision-intelligence architecture** for ICRI-HEE. Built for direct deployment to GitHub Pages; no build system, package installation, server, or API key is required.

## Included

- Institutional overview and seven-agent directory (`index.html`).
- Seven standalone agent pages, each with a distinct remit, proposed inputs and outputs, and domain-specific guardrails.
- Governance and proposed Bylaws page (`bylaws.html`).
- Original proposed Bylaws PDF and editable DOCX retained in `assets/documents/`.
- Seven supplied WebP visuals integrated into `assets/images/` and preserved unchanged in `assets/agent-visuals/` alongside their original manifest and README.
- Responsive visual system, mobile navigation, live agent search, reduced-motion support, favicon, and custom 404 page.
- Editable institutional, navigation and agent JSON data under `assets/data/`.

## Seven institutional management agents

1. Institutional Business Intelligence
2. Research Project Management
3. Scientific Community and Partnership
4. Financial and Resource Management
5. Strategic Planning and Decision Intelligence
6. Training, Events and Future Leaders
7. Institutional Audit and Reporting

These seven institutional management domains are the scope of this website. They are **not** the separate six-agent scientific Virtual Lab programme. Do not merge the programmes or reuse their role definitions as though they were the same architecture.

## Important status and governance boundary

All agents, dashboards, integrations, alerts and workflows are presented as **proposed capabilities**, not deployed services. Actual implementation requires institutional authorization, data ownership and access rules, security/privacy assessment, resourcing, validation, operational procedures and formal approval. AI-generated analysis is advisory; authorized people retain decision authority. The system must not autonomously approve budgets, appoint people, sign agreements, publish institutional positions, issue formal audit opinions or make binding decisions.

The Bylaws are a **draft for institutional review**, not an adopted or legally validated constitution. Confirm legal form and jurisdiction, complete bracketed fields and schedules, obtain local legal review and secure formal adoption before treating them as operative.

## Repository structure

```text
ICRI-HEE-Decision-Intelligence/
├── index.html
├── bylaws.html
├── 404.html
├── [seven-agent-pages].html
├── robots.txt
├── sitemap.xml
├── LICENSE
├── README.md
└── assets/
    ├── css/styles.css
    ├── js/main.js
    ├── data/agents.json
    ├── data/institutional-data.json
    ├── data/navigation.json
    ├── images/                 # website-ready agent art + favicon
    ├── agent-visuals/          # original supplied asset ZIP contents
    └── documents/              # proposed Bylaws PDF + DOCX
```

## Run locally

Open `index.html` in a browser, or run a simple local static server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Extract this package and open the `ICRI-HEE-Decision-Intelligence` folder.
2. Upload **the contents of that folder** to the intended GitHub repository so `index.html` is at the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Wait for GitHub Pages to publish the site.

For a project site hosted under a repository subpath, all internal asset and page links are relative and should continue to work. If you add a sitemap after deployment, use the actual canonical deployment URL rather than a placeholder.

## Customize

- Edit `assets/data/agents.json` to update the seven agent descriptions, inputs, outputs and guardrails. The static homepage cards are intentionally present in the HTML for graceful operation without JavaScript; keep them synchronized when changing agent metadata.
- Edit `assets/data/institutional-data.json` for institutional details and `assets/data/navigation.json` for navigation metadata.
- Update `assets/css/styles.css` for visual changes and `assets/js/main.js` for client-side interactions.
- Replace the proposed Bylaws documents only with an institutionally reviewed and approved version; retain the draft label until formal adoption.

## Asset provenance

The seven WebP illustrations were supplied in `icri_hee_agent_visual_assets.zip`. Original files, `manifest.json` and `README.txt` are retained under `assets/agent-visuals/`. Website display copies are mapped to the seven agent page slugs under `assets/images/`. The source asset README states that visuals are illustrative and are not evidence of deployed capabilities.

## Quality checks

The release package is a static site. Validate locally after edits, verify the PDF/DOCX downloads, confirm the deployment URL, and review accessibility, data permissions, legal status and security before public launch.


## Governance documents — Version 2.0

The `assets/documents/ICRI-HEE-Proposed-Bylaws-v2.0.pdf` and `.docx` files are the current proposed Bylaws. They supersede the Version 1.0 draft and align governance with the seven-agent Institutional Decision Intelligence System. The draft establishes human-reserved decision authority, agent-specific limits, evidence labels, approval gates, lifecycle controls, data protection, traceability and independent assurance. It remains **not adopted** and requires completion of Schedule C, jurisdiction-specific legal review and formal approval.
