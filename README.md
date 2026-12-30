# NovaMX

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

NovaMX (NovaMX B.V., registered in Beverwijk, the Netherlands) is a European platform for mail security, domains, DNS, hosting, business email and CDN, led by MailControl, which helps stop others sending mail as your domain (SPF, DKIM, DMARC) without moving your website. For agents it publishes a read-only public MCP endpoint, an authenticated customer MCP server on My NovaMX (eu.novamx/customer, OAuth or personal Bearer token, writes proposal-only until confirmed), public registrar HTTP checks, an OpenAPI description and a Bearer-token MailControl API. Infrastructure runs in Europe.

**Areas:** Company · Email Security · DMARC · Domains · DNS · Hosting · Email · MCP · Europe

## NovaMX on APIs.io

Everything profiled for NovaMX is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/novamx-eu/](https://apis.io/providers/novamx-eu/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [NovaMX Customer MCP](https://apis.io/apis/novamx-eu/customer-mcp/) — Authenticated customer MCP server (eu.novamx/customer) on My NovaMX, using OAuth or a personal Bearer token (novamx_mcp_), with read access and…
- [NovaMX Mailcontrol API](https://apis.io/apis/novamx-eu/novamx-eu-mailcontrol-api/) — Customer MailControl API (Bearer token) on my.novamx.eu
- [NovaMX MCP API](https://apis.io/apis/novamx-eu/novamx-eu-mcp-api/) — Public Model Context Protocol (eu.novamx/public 1.3.13; mostly read-only, request_security_report starts double opt-in email). Customer MCP is on my.novamx.eu.
- [NovaMX Public API](https://apis.io/apis/novamx-eu/novamx-eu-public-api/) — Unauthenticated marketing APIs on novamx.eu (Host must be a marketing host)
- [NovaMX Research API](https://apis.io/apis/novamx-eu/novamx-eu-research-api/) — Public research reports and aggregate datasets under /onderzoek/

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [NovaMX Agentic Access](https://apis.io/agentic-access/novamx-eu/novamx-eu-agentic-access/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [NovaMX Openapi Overlay](https://apis.io/overlays/novamx-eu/novamx-eu-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [NovaMX API Rules](https://apis.io/rules/novamx-eu/novamx-eu-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [NovaMX Authentication](https://apis.io/security/novamx-eu/novamx-eu-authentication/)
- [NovaMX Domain Security](https://apis.io/security/novamx-eu/novamx-eu-domain-security/)
- [NovaMX Vulnerability Disclosure](https://apis.io/security/novamx-eu/novamx-eu-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [NovaMX Scopes](https://apis.io/scopes/novamx-eu/novamx-eu-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [NovaMX Plans Pricing](https://apis.io/plans/novamx-eu/novamx-eu-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [NovaMX Rate Limits](https://apis.io/rate-limits/novamx-eu/novamx-eu-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://novamx.eu/)
- [Documentation](https://novamx.eu/docs/)
- [Getting started](https://novamx.eu/docs/dmarc-setup.html)
- [API reference](https://novamx.eu/docs/agent-api.html)
- [Pricing](https://novamx.eu/pricing.html)
- [Sign up](https://my.novamx.eu/register)
- [Support](https://novamx.eu/help.html)
- [Blog](https://novamx.eu/nieuws/)
- [Security](https://novamx.eu/abuse-policy.html)
- [Terms of service](https://novamx.eu/terms.html)
- [Privacy policy](https://novamx.eu/privacy.html)
- [Status](https://status.novamx.eu/)

## API Evangelist rating

**Kin Score 62.8** — strong · rubric 0.42.1 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 81.7 |
| Contract quality | 48.5 |
| Contract governance | 79.1 |
| Operational transparency | 38.1 |
| Developer ergonomics | 59.8 |
| Access clarity | 59.1 |

**Agent readiness 43.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |

**Regulatory alignment 43.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/novamx-eu/](https://apis.io/providers/novamx-eu/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for NovaMX: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/novamx-eu/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
