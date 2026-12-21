# Attribution

Pilotium tells you which ad, creative and offer produced each lead, each booked trial, each attended trial and each new member.

## What is tracked

Every lead that arrives from a Pilotium ad is stored with:

- the ad and the creative it came from,
- the offer and the version of the offer,
- for landing page leads, the page version and the campaign parameters of the visit.

The lead then moves through stages: **lead → conversation → trial booked → trial attended → member**. Because the lead keeps its link to the ad, each stage can be counted per ad, per creative and per offer.

## How each channel is linked

| Lead source | How the lead is tied to the ad |
|---|---|
| Instant form | Meta sends the ad identifier with the form |
| Click-to-WhatsApp | WhatsApp sends the ad the chat was started from |
| Landing page (Meta) | The link in each ad carries the ad identifier to the form |
| Google Search | The click lands on the landing page with the campaign, ad and keyword it came from |

## Sending results back to Meta

Pilotium reports the stages to Meta through the Conversions API: lead, trial booked, trial attended and purchase. This lets the campaign optimise towards people who actually come to class, instead of people who only fill in forms. Events are sent for instant form and landing page leads.

## Where the member stage comes from

Pilotium connects to the management software your club already uses ([integrations](integrations.md)) and reads from it, automatically, that a lead attended the trial and became a member. You do not have to mark anything by hand.

## What you see

Leads, ad spend, cost per lead, the funnel from lead to member, return on ad spend, and trial arrivals per offer.

## The limits

Being precise about what attribution covers:

- It covers leads captured through Pilotium from ads Pilotium runs. Walk-ins, referrals, organic Instagram messages and leads from ads run outside Pilotium are not attributed.
- It credits the ad the lead came from. It does not model people who saw several ads over weeks before signing up.
- The member and revenue figures come from your management software, so they are as accurate as the records your club keeps there.

Within those limits there is no guesswork: a member who came from a Pilotium ad is tied to that exact ad.

## Why it matters

A campaign with a €4 cost per lead can lose to one with a €12 cost per lead if the cheaper leads never show up. Without attribution to attended trials and members you cannot tell which is which. See [metrics in the playbook](playbook.md#the-numbers-that-matter).
