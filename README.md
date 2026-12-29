# Meayu

**A platform direction for personalized digital experiences.**

Meayu is evolving from its original creator-facing experience builder into an extensible, API-first platform for creating and delivering experiences tailored to people, contexts and organizations. The current public landing page remains focused on making something for someone.

[Open Meayu](https://meayu.vercel.app/)

![Meayu public landing page](docs/portfolio/meayu-public-2026-12-29.jpg)

*Actual public homepage, captured December 29, 2026. The older creator-facing product is shown, not the proposed platform.*

## Current implementation

The default branch contains a Next.js application with a marketing site, authentication, creator workspace, people list/detail routes and a validated server action for creating a person using Supabase. These are source-level capabilities; complete live account, database and recipient flows were not exercised in this review.

| Area | Current status |
| --- | --- |
| Creator entry and workspace | Source implemented |
| Person/context records | Create, list and detail paths present |
| Experiences, asset workflows and publishing | Intended MVP scope; not established as complete |
| API-first platform capabilities | Approved product direction, not shipped |
| AI-assisted composition | Future optional capability, not a core prerequisite |

## Product direction

```mermaid
flowchart LR
    C[Approved context] --> S[Selection and composition]
    S --> R[Review and approve]
    R --> P[Publish]
    P --> E[Personalized experience]
```

The intended workflow is create → prepare → review → approve → publish → experience. The platform direction extends this concept to organizations and developers through explicit interfaces, with appropriate permission and privacy boundaries. Google AI through an AI Gateway is a proposed integration; the current repository does not demonstrate that integration.

## Local development

Node.js 22 or later, npm, Next.js, React, TypeScript and Supabase. Configure an isolated Supabase environment using `.env.example`. Do not commit populated environment files or personal records.

```sh
npm ci
npm run dev
npm run build
```

## Verification and stage

[Source reviewed at c60aad7](https://github.com/JJTGG/meayu/commit/c60aad7f662c13c9a7d75a7ba068b353104d63c5). The public homepage loaded on December 29, 2026. No GitHub Actions runs were listed; no production database writes or authentication tests were performed.

**Foundation / platform repositioning.** The broader specification and implementation remain separate from the deployed creator-facing foundation.
