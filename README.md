# ClaimKit

**An after-sales dispute assistant for online shoppers.** When an order arrives damaged or not as described, ClaimKit helps you log the case, capture the right evidence, draft a firm complaint, check whether the seller's offer is fair, answer common deflections and escalate to the platform, without missing a deadline.

CS6983 Project 1 (Personal Utility App, Claude Web artifact) · Fall 2026 · Yang (Samuel) Zhang

![ClaimKit](docs/thumbnail-1280.png)

## Links

- **Live app (Claude artifact):** https://claude.ai/artifact/SWjUZiiVb3FvXK4YymePVH
- **Demo video:** https://youtu.be/LO8X7rE35YM
- **Chat history (how it was built):** https://claude.ai/share/2a3f11a6-b19b-4cdf-9989-928d52dc4d32

## The problem

Shoppers whose orders arrive damaged often face sellers who deflect ("images for reference only", "you opened it", "talk to the courier"), offer token compensation, or stall. In three Mom Test interviews (October 7–9, 2026), two participants had real dispute costs: one spent 4–5 days on a fish oil dispute and got half the price back, and another recovered about 60 of 100 yuan on a jewelry order. Both accepted outcomes they felt were unfair.

## What it does

| User story | In the app |
|---|---|
| US1 Log a problem | Create, view, edit and delete cases (item, platform, price, order date, problem type, description), with validation and a history of changes |
| US2 Know what evidence to capture | A checklist for each problem type, with progress |
| US3 Draft a firm complaint | A complaint drafted only from the case facts (Claude or a fixed template), with a fact check that flags invented numbers, durations and rule words |
| US4 Check whether an offer is fair | Loss = price × unusable share; accept if the offer covers it, otherwise counter at the full loss |
| US5 Respond to common deflections | Suggested replies to four common deflections, or to a pasted seller message |
| US6 Escalate to the platform | A dated case summary and timeline for platform customer service |
| US7 Track cases and deadlines | Status, return deadline and follow-up date, with a "Needs attention" list |
| US8 Unboxing reminder | Five steps to record before opening a fragile or valuable package |

Data is saved in the browser (`localStorage`). The layout works on phones and desktops.

| Case list (desktop) | Case detail (desktop) | Phone |
|---|---|---|
| ![Case list](docs/screenshots/list-desktop.png) | ![Case detail](docs/screenshots/case-desktop.png) | ![Phone](docs/screenshots/list-mobile.png) |

_Screenshots use fictional cases._

## Code

The whole app is one file, [`index.html`](index.html): React 18 with [`htm`](https://github.com/developit/htm) templates (no build step) and `localStorage` for persistence. It is the source of the published Claude artifact.

To run it locally, open `index.html` in a browser, or serve the folder (for example `python3 -m http.server`). Claude drafting only works inside the Claude artifact, where it asks the viewer's permission; everywhere else, every AI feature falls back to its template.

## License

[MIT](LICENSE) © 2026 Yang Zhang
