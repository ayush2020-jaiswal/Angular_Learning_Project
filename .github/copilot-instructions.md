<!-- .github/copilot-instructions.md - Guidance for AI coding agents working on this repo -->
# Copilot Instructions — Angular_Learning_Project

Purpose: give AI coding agents the minimal, actionable context they need to be productive in this repository.

**Big Picture**:
- **Repo:** `Angular_Learning_Project` (see `README.md` at repo root). This is an Angular learning project scaffold — expect an Angular CLI layout when present: `angular.json`, `package.json`, `src/` with `src/app`.
- **Typical architecture:** UI components under `src/app` (per-Angular-module structure), services for API calls under `src/app/services`, environment-specific config under `src/environments`.

**What to check first (quick triage)**
- `README.md`: quick project intent (present in repo root).
- Look for `package.json` / `angular.json` to confirm Angular CLI usage.
- Check `src/` for `app.module.ts`, `main.ts`, `index.html` to understand app entry points.
- Look for lockfiles (`package-lock.json` / `yarn.lock`) to infer package manager.

**Common Commands** (run from repo root in PowerShell):
```powershell
npm install
npm run start    # or: ng serve (if Angular CLI is present)
npm run build    # or: ng build --configuration=production
npm test         # runs tests if configured (Karma/Jest)
```
If you see `yarn.lock`, use `yarn` / `yarn start` instead.

**Patterns & Conventions (derived / expected)**
- Components: one folder per component under `src/app`, file suffixes `.component.ts`, `.component.html`, `.component.scss`.
- Services: placed under `src/app/services` and injected via `providedIn: 'root'` where appropriate.
- Styling: prefer component-scoped styles; global styles in `src/styles.*`.
- Environment config: use `src/environments/environment.ts` and `environment.prod.ts` for API base URLs and feature flags.

**Integration points to look for**
- REST API calls inside services (search for `HttpClient` imports).
- Proxy configuration via `proxy.conf.json` referenced in `angular.json` for local API routing.
- Third-party integrations: check `package.json` for dependencies like `@angular/*`, `ngx-*`, or `firebase`.

**When editing or adding code**
- Follow existing folder and naming conventions; mirror any present component/service patterns.
- Don't assume new tooling — if `angular.json`/`package.json` is missing, ask before generating a full Angular scaffold.
- If adding commands to `package.json`, follow existing script naming (`start`, `build`, `test`, `lint`).

**Testing & Linting**
- Run `npm test` if tests exist. Look for `karma.conf.js`, `jest.config.js`, or `tsconfig.spec.json`.
- Linting: look for `eslint` or `tslint` configuration files before adding lint rules.

**PR & Commit Guidance for AI agents**
- Keep changes small and focused (one feature/fix per PR).
- Include short, descriptive commit messages; reference the file paths changed.
- If generating scaffold files (components, modules), include the CLI command used in the PR description.

**Examples from this repo**
- This repo currently contains `README.md` describing it as a learning Angular project. If `package.json` is added, prefer `npm install` as the default install step.

If anything is missing or ambiguous (no `package.json`, no `src/`), ask the maintainer before generating a full Angular project layout.

— End of instructions —

Please review and tell me which sections need more detail or examples from the actual code.  