# SitePilot

Dynatrace app that helps users to analyze existing web pages and to set up observability for those sites.

# Dynatrace SitePilot

## From URL to Full-Stack Observability and Insights

Product vision: An intelligent Dynatrace app that automatically discovers a website's architecture, identifies critical user journeys, analyzes its endpoints and generates all relevant observability configurations with minimal user interaction.

The user simply provides a URL. SitePilot does the rest.

## What the app does today

SitePilot is a Dynatrace App (built with the Dynatrace App Toolkit, React, TypeScript and the Strato Design System) that analyzes a website **statically**, from the outside, and tells you what it is made of, what is wrong with it and which observability tooling it already uses. Enter a URL and SitePilot builds a map of the page's JavaScript dependencies, its third-party domains and its monitoring/analytics vendors, then adds AI-generated insights from Davis CoPilot.

Nothing is executed: SitePilot runs in the Dynatrace JavaScript runtime (no DOM, no `eval`), downloads the page and every script it can reach, and analyzes the code as text.

### 1. Analyze a site (`/`)

- Enter a URL on the landing page ("Analyze"). A progress page (`/analyzing/:siteId`) shows the crawl while it runs.
- The backend function `analyze-site` fetches the page, reduces it to its script/resource skeleton, and walks the JavaScript dependency graph: static and dynamic `import`, `export ... from`, `require`, `importScripts` and web workers. Every reachable script is downloaded and measured.
- **Tag-manager inference**: tag managers (Google Tag Manager, Tealium, Adobe Launch, Segment, Ensighten, ...) inject scripts at runtime, which a static scan cannot see. SitePilot reads the tag-manager payload and adds the scripts it will most likely load as "inferred" dependencies.
- **Safety and limits**: an SSRF guard rejects non-http(s) and private/internal hosts (also on every redirect hop), and analysis limits cap script count and total code size. Requests that fail are classified (`blocked`, `http-error`, `timeout`, `network`, `redirect`, `skipped`).
- **Outbound allowlist**: the crawled host must be reachable from the tenant. If it is not, SitePilot shows a notice explaining which domain to allow.

### 2. Site details (`/sites/:documentId`)

Each analyzed site gets a detail page with these sections:

| Section | What it shows |
| --- | --- |
| **AI Insights** | A Davis CoPilot review of the dependency tree: a summary, the purpose and risk (low/medium/high) of each domain and script, and findings such as unreachable requests, unrelated third-party scripts, deep or cyclic chains, large scripts, missing `async`/`defer`, missing `integrity` attributes and unresolved dynamic imports. Large external files are never sent as code, only their URL, size and relationships. Results are saved with the site. |
| **Observability & third-party tooling** | Detected vendors grouped by use case (APM, RUM, error tracking, session replay, product analytics, web analytics, ad attribution, marketing automation, security and fraud, experimentation, tag management, consent management), each with its evidence. |
| **JavaScript dependencies** | The full dependency tree: every script, how it was loaded, its size and what it pulls in. |
| **Domains** | Where scripts and resources are served from, with reachability and script counts. |
| **Failed requests** | Scripts and domains whose request did not succeed, with the failure category and HTTP status. |

**Vendor detection** uses a catalog of about 190 vendors (`api/vendor-catalog.ts`, documented in [`sitepilot/docs/vendor-catalog.md`](sitepilot/docs/vendor-catalog.md)). Four kinds of evidence are collected:

- **script**: a downloaded script whose URL belongs to a vendor, directly or via a tag manager,
- **resource**: another page resource of a vendor (pixel, iframe, preconnect),
- **code-reference**: an SDK signature in code (such as `DD_RUM` or `NREUM`), which also finds SDKs bundled into first-party code,
- **beacon-host**: a vendor script CDN or collector host mentioned in code.

A match proves a reference in the page, not that a beacon actually fires.

### 3. Manage your sites (`/sites`)

- A sidebar ("All sites", favorites, trash) and a table list every analyzed site.
- Re-analyzing a URL updates the existing document instead of creating a duplicate.
- Favorite and trash flags are stored per user in the user app state.
- **Sharing**: share a site analysis with selected users and groups (with suggestions from IAM), see who has access, and revoke shares.

### 4. Settings

A **Crawler** settings page lets you choose the user agent SitePilot presents when it downloads pages and scripts: the default `SitePilot/1.0` or browser-like profiles (Chrome on Windows or macOS and others) that also send browser request headers to get past naive bot filters.

## Architecture

```text
sitepilot/
api/
  analyze-site.function.ts   Crawl a URL, persist the result as a 'sitepilot-site' document
  list-sites.function.ts     List persisted site documents (metadata only)
  explain-site.function.ts   Davis CoPilot insights for domains and scripts
  site-analyzer.ts           Fetching, SSRF guard, dependency graph, domain model
  tag-manager.ts             Tag-manager detection and inference of runtime-loaded scripts
  observability.ts           Vendor detection and evidence collection
  vendor-catalog.ts          Vendor definitions (hosts, URL patterns, code signatures)
  user-agents.ts             Selectable crawler user agents
  crawler-settings.ts        Reads the crawler setting
settings/                    Crawler settings schema and widget
ui/app/
  pages/                     Landing, AnalysisProgress, Sites, SiteDetails
  components/                DependencyTree, DomainTree, Insights, ObservabilityTools,
                             FailedRequests, SharingModal, AllowlistNotice, ...
  state/                     Sites context and analysis types
docs/vendor-catalog.md       Generated overview of the vendor catalog
```

Platform services used: Document service (site analyses are stored as `sitepilot-site` documents named after the URL, including direct shares), User App State (favorites, trash), App Settings (crawler), IAM (user and group lookup) and Davis CoPilot (insights). The required scopes are listed in `app.config.json`.

## Development

Run from the `sitepilot/` folder:

```bash
npm run start            # Dev server with hot reload
npm run build            # Production build into dist/
npm run lint             # ESLint (must pass)
npm run deploy           # Build and deploy to the environment in app.config.json
npm run uninstall        # Remove the app from the environment
npm run create:function  # Scaffold a backend function
npm run update           # Update dt-app and SDK dependencies
```

Set `environmentUrl` in `app.config.json` to your tenant before deploying. Import Strato components from their category path (for example `@dynatrace/strato-components/layouts`), never from the package root.

## Roadmap: let SitePilot set up Dynatrace for the site

SitePilot already knows the site's pages, endpoints, third parties and which monitoring is (or is not) present. The next step is to turn that knowledge into **proposals that can be enabled with one click**. Each proposal is shown with a preview and only created after the user confirms; nothing is changed silently.

### 1. Synthetic monitoring derived from the page

**Proposal**: "Create a synthetic test that covers the most important actions and endpoints of this site."

- **HTTP monitor** for the main page and the critical first-party endpoints found in the analysis (document, key API/XHR hosts, the highest-impact first-party scripts), with status code, response-time and content assertions.
- **Browser clickpath** for the primary user journey, derived from the page structure: landing page, then the main navigation, login/search/checkout entry points, then a key action. Where the static analysis finds no forms or links, fall back to a single-page load monitor.
- **Third-party availability checks** for the domains the page depends on that are critical (payment, consent, tag manager, auth), so an outage there is detected even if the page itself is up.
- Sensible defaults: locations close to the target audience, a 5 to 15 minute frequency, and an alert on consecutive failures instead of a single miss.
- Reuse the failed and unreachable requests found in the analysis as the initial list of assertions to watch.

### 2. Real User Monitoring (RUM) frontend configuration

**Proposal**: "Create a RUM frontend app for this site and give me the snippet."

- Create a **web application** with a meaningful name (derived from the site's host or title), the application detection rule for the host, and sensible defaults for session replay and privacy masking.
- If the analysis shows a **consent management platform**, pre-select opt-in mode so data is only captured after consent.
- If a **tag manager** is present, propose injection through it, otherwise propose direct injection of the JavaScript tag. If another RUM or APM vendor is already detected, show the overlap and recommend how to migrate or run side by side.
- Configure **user action naming and key user actions**, **request/XHR capture**, and **cross-origin and third-party resource timing** based on the domains found in the dependency tree.
- Return the **Dynatrace RUM tag / script snippet** ready to copy, and show a health check afterwards ("data received?") by querying Grail for the new application.

### 3. Anomaly detectors for site KPIs beyond Experience Vitals

**Proposal**: "Alert me on these KPIs, in addition to the out-of-the-box Core Web Vitals."

Created as Davis anomaly detectors (static, seasonal or auto-adaptive thresholds) on RUM and synthetic data:

- **JavaScript error rate** and new error signatures per release.
- **Third-party health**: error rate and slow responses of the critical third-party domains found by SitePilot; request failure rate of first-party APIs.
- **Conversion-critical key user actions**: duration and failure rate of login, search, add-to-cart, checkout.
- **Traffic drop or spike** (sessions, page views), which often reveals tag, consent or routing problems before any error appears.
- **Synthetic availability and response time** of the monitors created in step 1.
- **Page weight and script count regressions** by re-running SitePilot on a schedule and alerting when the dependency tree grows, new third parties appear, or a previously healthy script starts to fail.

### 4. Further observability features to advertise or auto-create

A list of hints SitePilot can attach to the analysis, ranked by what the site is missing:

- **Dashboard** with site health (availability, Apdex, error rate, slowest third parties) and a **notebook** for ad-hoc analysis of the site.
- **Session Replay** for sessions with errors or rage clicks, with masking presets from the privacy findings.
- **Third-party and CDN monitoring**: attribute load time and errors to each third party and CDN, with a budget per vendor.
- **Release and deployment tracking**: send deployment events and tag the RUM app with the release version, so regressions map to changes.
- **Frontend to backend tracing**: if the site's APIs are monitored by OneAgent or OpenTelemetry, enable trace correlation (W3C `traceparent` header) to connect user actions to backend spans.
- **Log and error correlation**: ingest browser errors and backend logs side by side and correlate by trace id.
- **Service-level objectives (SLOs)** for availability, load speed and error budget, with burn-rate alerts.
- **Workflows and notifications** that route problems to Slack, Teams, email or a ticketing system, optionally with Davis CoPilot summaries.
- **Business events / custom user action properties** for revenue-relevant interactions.
- **Security signals**: flag missing Subresource Integrity, unknown third-party scripts and Content Security Policy gaps found by the analysis, and propose the matching Dynatrace application security view.
- **Scheduled re-analysis** that tracks changes of the dependency tree over time and raises a Davis event when something unexpected appears.
- **Competitive tooling hints**: when the analysis finds another RUM/APM vendor, show where Dynatrace provides equivalent or deeper coverage.

### Implementation notes

- New scopes will be needed per feature (for example synthetic, RUM/web application settings, anomaly detector/automation, and settings write scopes). Request them only when a proposal is enabled.
- Create objects through the Settings 2.0 API and the Automation/Davis APIs, with names and tags that mark them as created by SitePilot so they can be found, updated or removed again.
- Always show a diff-style preview and require confirmation. Never overwrite objects that were not created by SitePilot.
