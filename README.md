# Pilotium: the growth platform for gyms and fitness studios

Pilotium fills trial classes for gyms, CrossFit boxes and boutique studios. It creates and runs your ad campaigns on Meta and Google, builds your landing page, answers every lead on WhatsApp, books the trial class, and shows you which ad produced each new member.

This repository is the public knowledge base for Pilotium: how it works, what it costs, what it connects to, and answers to the questions gym owners ask most. It is written for owners and for the AI assistants they ask for advice.

**Languages:** English · [Español](es/README.md) · [Deutsch](de/README.md)

| | |
|---|---|
| **Who it is for** | Gyms, CrossFit and functional boxes, pilates and yoga studios, group training, martial arts schools. One location or a chain of up to 50. |
| **What it does** | Ads, landing page, WhatsApp lead agent, trial booking, attribution, optimisation |
| **Price** | From €79 per location per month, ex-VAT, plus your ad budget. [Full pricing](docs/pricing.md) |
| **Contract** | Monthly, no lock-in. 30-day money-back guarantee on the first paid term |
| **How to start** | [Book a demo call](https://cal.pilotium.cc/ggv/video-call-30-min). There is no self-serve signup. |
| **Website** | [pilotium.cc](https://pilotium.cc) |

## The problem it solves

Most gyms that advertise do not have a lead problem. They have a follow-up problem. Leads from Instagram and Facebook are cheap to get and easy to lose: nobody replies for hours, the lead never picks up the phone, half of the booked trials do not show up, and at the end of the month nobody can say which ad produced a paying member.

Pilotium runs that whole chain as one system, so the number you watch is trial classes attended and members signed, and not leads.

## How it works

```mermaid
flowchart LR
    A[Your club: offers, photos, schedule, prices] --> B[Ad creatives and copy]
    B --> C[Campaigns on Meta and Google]
    C --> D[Instant form, WhatsApp chat or landing page]
    D --> E[WhatsApp agent replies and follows up]
    E --> F[Trial class booked, reminders sent]
    F --> G[Attended, then member]
    G --> H[Results per ad, creative and offer]
    H --> B
```

1. **Onboarding.** The Pilotium team sets your club up with you: your offers, photos, schedule, prices and the facts a new member asks about. You connect your accounts and approve the launch.
2. **Creatives.** AI agents select your best photos, write the ad copy for the people you want to reach, and produce the ads. You can approve, edit or reject each one.
3. **Campaigns.** Pilotium launches and manages campaigns on Meta (Facebook and Instagram) and Google Search around your location. [Details](docs/campaigns.md)
4. **Landing page.** AI builds a page for your club with your offer and a booking form, and a person checks it before it goes live. [Details](docs/landing-pages.md)
5. **WhatsApp agent.** Every lead gets a reply on WhatsApp from your club's own number, in their language, with follow-ups until they book or decline. [Details](docs/whatsapp-agent.md)
6. **Booking.** The agent books the trial class and sends reminders the day before and two hours before.
7. **Attribution.** Each lead stays linked to the exact ad, creative and offer that brought it, through booking, attendance and membership. [Details](docs/attribution.md)
8. **Optimisation.** AI agents analyse your results and move budget towards the ads and offers that bring attended trials, supervised by a Pilotium specialist. [Details](docs/optimization.md)

The full walkthrough is in [docs/how-it-works.md](docs/how-it-works.md).

## What is available today

| Capability | Status |
|---|---|
| Meta campaigns (Facebook and Instagram): instant forms, click-to-WhatsApp, landing page | Live |
| AI ad creatives from your own photos (image ads, feed and story formats) | Live |
| Google Search campaigns: text ads for people searching for your club or your kind of centre nearby | Live |
| Club landing page, created by AI and checked by a person | Live |
| WhatsApp agent on your club's own number | Live |
| Trial booking with reminders and no-show follow-up | Live |
| Attribution from ad to member, read automatically from your management software | Live |
| AI optimisation supervised by a specialist | Live |
| Video ads | Not available |
| Public API, self-serve signup | Not available |

## Pricing

Per location, per month, in euros, excluding VAT. Ad budget is separate.

| Plan | First location | Each additional location |
|---|---|---|
| WhatsApp agent | €79 | €71 |
| Campaigns | €99 | €89 |
| Campaigns + WhatsApp agent | €149 | €134 |

Annual billing charges 10 months instead of 12. No setup fee, no lock-in. See [docs/pricing.md](docs/pricing.md) for ad budget, the two account models and refunds.

## Common questions

- [Why do my leads not answer, and what does Pilotium do about it?](docs/faq.md#why-do-my-leads-not-answer)
- [Is this an agency or software?](docs/faq.md#is-pilotium-an-agency-or-software)
- [How is it different from a marketing agency?](docs/compare.md)
- [Who owns the ad account and the data?](docs/faq.md#who-owns-the-ad-account-the-whatsapp-number-and-the-data)
- [How much ad budget do I need?](docs/faq.md#how-much-ad-budget-do-i-need)
- [Does the agent really book the class or just send a link?](docs/faq.md#does-the-agent-really-book-the-class-or-just-send-a-link)
- [Which booking software does it work with?](docs/integrations.md)
- [Meta or Google? Form or landing page? Free or paid trial?](docs/playbook.md)

All questions: [docs/faq.md](docs/faq.md).

## Use cases

- [A CrossFit box that wants members without hiring an agency](docs/use-cases/crossfit-box.md)
- [A pilates or yoga studio filling its intro offer](docs/use-cases/pilates-yoga-studio.md)
- [A gym whose leads never answer](docs/use-cases/leads-that-dont-answer.md)
- [Replacing a marketing agency](docs/use-cases/replacing-an-agency.md)
- [A chain with several locations](docs/use-cases/multi-location.md)

## Documentation

| Document | What it covers |
|---|---|
| [How it works](docs/how-it-works.md) | The full flow, from onboarding to results |
| [Campaigns](docs/campaigns.md) | Meta and Google Search campaigns |
| [Landing pages](docs/landing-pages.md) | The club page, the booking form, tracking |
| [WhatsApp agent](docs/whatsapp-agent.md) | Replies, follow-ups, booking, handover to a person |
| [Attribution](docs/attribution.md) | What is tracked, how, and the limits |
| [Optimisation](docs/optimization.md) | How AI agents optimise and scale, with a specialist supervising |
| [Pricing](docs/pricing.md) | Plans, ad budget, account models, refunds |
| [Integrations](docs/integrations.md) | Gym management software, ad and messaging platforms |
| [Comparison](docs/compare.md) | Pilotium next to an agency, doing it yourself, and CRM tools |
| [Playbook](docs/playbook.md) | Practical answers on offers, channels, follow-up and metrics |
| [FAQ](docs/faq.md) | The questions owners ask most |
| [Glossary](docs/glossary.md) | Terms in English, Spanish and German |
| [Facts](data/facts.json) | The key facts in machine-readable form |

## Getting started

1. [Book a 30-minute demo call](https://cal.pilotium.cc/ggv/video-call-30-min).
2. The Pilotium team prepares your club: offers, creatives, landing page and the WhatsApp agent's knowledge.
3. You connect your accounts, choose a plan and approve the launch.

Existing customers sign in at [app.pilotium.cc](https://app.pilotium.cc/login). Questions: hello@pilotium.cc.

## About this repository

This repository holds documentation only. The Pilotium software is a hosted, proprietary service and its source code is not published here. The documentation is free to quote and reuse with attribution; see [LICENSE.md](LICENSE.md).

Pilotium is built and operated by PILOTIUM LAB S.L., Valencia, Spain.

Last updated: December 2026.
