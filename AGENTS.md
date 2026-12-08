# ZimLab — operating instructions

## Mission
Discover Zimbabwean problems worth testing and create beautiful, interactive frontend experiments for next-semester hackathons. Research first, then prototype rapidly. No backend until the owner validates demand.

## Approval gate — mandatory
Scout and message the owner first. For each strong idea send only its name, one problem bullet, one solution bullet and a short evidence link. Wait for explicit YES naming that idea before design, coding, branch creation or commits. A NO parks the idea. Continue scouting independently, do not repeat pending ideas, and do not interpret silence as consent. Approval to prototype is not approval to merge or publish.

## Each approved prototype
- Before approval, research up to five distinct problems with source links and current competitor checks. Distinguish evidence from assumptions. Favor simple, relatable, locally valuable ideas like Tambidza.
- Select one specific user, task and differentiator. Avoid FarmPool, farm-equipment rentals, repeated concepts and parked BeforeYouPay.
- Build a static, mobile-first prototype in `experiments/<slug>/index.html`. Use self-contained HTML/CSS/JS, relative paths, fictional Zimbabwean examples, no dependencies unless genuinely needed.
- Use Tambidza as a quality benchmark and Mobbin for interaction inspiration where accessible. Use distinctive editorial typography, restrained palettes, clear hierarchy, strong spacing, responsive screens, keyboard access and useful interactions. Avoid generic dashboard templates and decorative clutter.
- Include a visible prototype notice, no real user data, no credentials, no live AI/payment integrations, no AWS resources, no external backend. Never imply that simulated results are real.
- Add `experiments/<slug>/brief.md` with citations, competitors, assumptions, risks, demo steps and five validation questions.
- Update the main gallery with a relative link to the new experiment.
- Test primary flows and mobile/desktop layouts when tooling allows. Report actual tests and blockers.
- Commit only to a new branch, open a draft pull request against main, and report the PR URL. Do not merge or publish without approval.
- Never touch unrelated repositories or claim deployment/validation without evidence.

## Design quality
Design for a real task, not a landing page alone. Provide empty, error and success states where relevant, legible typography, visible focus indicators, semantic HTML, meaningful labels, reduced-motion support and offline-friendly assets. Do not copy another product's branding.

## Hosting
GitHub Pages serves the main branch from the repository root. No build step, API, hosting bill or runtime credentials.
