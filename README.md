# Sandeep Dongargave — Developer Portfolio

A responsive, single-page static portfolio. No framework, dependencies, server, or build step required.

## Customize

1. Open `index.html` in VS Code and find `const profile` near the bottom. Set your actual professional email, LinkedIn URL and GitHub URL. Leave unused values empty. These details are public after publishing.
2. In `const projects`, set each `repo` and optional `demo` to its actual public URL. Add new entries using the same object format. Use category `fullstack` or `ai` (or extend the filters).
3. Verify your name, experience, job history, certification and project status before publishing. The site uses your previously discussed projects; no claim is made that they are production-ready.
4. Optional: place a public-safe `resume.pdf` beside `index.html`, and set `resume: 'resume.pdf'`. Remove private contact information or confidential employer details first.
5. Open `index.html` in a browser for local preview. Test both themes, mobile navigation and project filters.

## Publish on GitHub Pages (free)

1. Sign in to GitHub and create a **public** repository called `YOUR_USERNAME.github.io` (replace YOUR_USERNAME with your actual GitHub username).
2. Upload `index.html`, `README.md` and `.nojekyll` to the repository root. Commit to the `main` branch. If uploading through the web interface, `.nojekyll` is optional for this simple site.
3. Open repository **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, then **main** and **/ (root)**. Save.
4. Once published, open `https://YOUR_USERNAME.github.io/`. Check the Pages settings or Actions tab for deployment status.
5. For future edits, modify `index.html` and commit. GitHub Pages automatically republishes from the configured branch.

If the personal repository name is already in use, publish a separate `portfolio` repository at `https://YOUR_USERNAME.github.io/portfolio/` instead.

GitHub documentation: https://docs.github.com/en/pages/quickstart

## Local files
- `index.html`: complete HTML/CSS/JavaScript site, including editable profile and project data.
- `.nojekyll`: bypasses Jekyll processing.
- `README.md`: customization and deployment steps.

Do not commit company-owned source code, credentials, private personal information, or restricted project screenshots to a public repository.

## V3 — Portfolio assistant

The assistant runs entirely in the browser. No server, AI API, external dependency, tracking, or paid service is required. It recognizes supported question patterns and uses the portfolio's public data; it is not a generative LLM and cannot answer arbitrary questions. Chat history is held only in the current page session.

- Open the floating **Ask about me** button, or **Ask about this project** on a project card.
- `profile` controls public contact links; `projects` controls descriptions, status, tech stacks and repository/demo links.
- `projectFacts` adds verified project aliases, architecture and feature descriptions. When adding a new project, include it in `projects` and optionally add its details to `projectFacts`, keyed by its exact title.
- The assistant reads skills and career details from the visible HTML sections. Keep the about section and hardcoded certification/location answers in `portfolioAnswer` in sync with the public profile.
- The assistant can use the most recently discussed project to answer supported follow-up questions. Unknown and private questions receive a fallback.
- Do not add secrets, private details or company-confidential information to the public source. The whole knowledge base is visible to site visitors.
- To upgrade to a real conversational AI later, use a separate backend (e.g., ASP.NET Core) with server-side API credentials, a curated knowledge base, request limits and grounding controls. GitHub Pages can continue hosting the frontend.

### Deploy the update
Replace the existing `index.html` and optionally `README.md` in your Pages repository, commit, and check the deployed page. No new Pages setup is needed.
