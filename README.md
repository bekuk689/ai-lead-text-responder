# AI Text Responder for Leads: How Fast Should It Reply, What Does One Message Cost, and Will It Text People Who Never Opted In? (With a Per-Message Cost Breakdown and the Limits Buried in Vendor Help Docs)

Vendors in this category promise first replies "under 3 seconds", "within 60 seconds" and "within 5 minutes", and all three are marketing copy rather than benchmarks. The cost side splits into two structures that behave very differently as volume grows: pay per message, or pay a monthly subscription that includes an allowance. Three settings cause most post-launch complaints, and none of them appear on a pricing page: the send window, the daily cap, and a default that holds your first reply for approval.

CloseBot is the tool this page covers. What follows is what its plans cost, where its own pages disagree with each other, what a message really costs once you leave the default settings, and the checklist to run before you connect a lead source.

> **Quick verdict.** Under about 100 AI replies a month, CloseBot's free tier covers the entire test, so start there. One business with a steady lead flow and a HighLevel or HubSpot pipeline fits Business at $97/mo monthly or $81/mo billed annually ($970/yr), the figures its plans page showed as of November 2026. An agency reselling setters to clients needs Agency at $397/mo for the white-label portal and $0.012-per-message re-billing. 👉 [Start on CloseBot's free tier and check the current plan prices](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, and the price disagreement worth knowing about

CloseBot sells three published tiers plus a custom one. All of them are self-serve except Growth, and the difference between Free and Business is mostly volume and seats rather than capability.

| Plan | What you get | Price as published | Billing | Start |
| --- | --- | --- | --- | --- |
| Free | 100 AI replies/month, 1 seat, unlimited AI agents, 1 MB knowledge storage | $0 | No card needed to test | [Open the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | 1, 3, 10 or unlimited agents, unlimited team seats and training uploads, included message allowance with per-message overage above it | $97/mo monthly, or $81/mo billed yearly ($970/yr) | Monthly or annual | [Check the Business plan](https://app.closebot.com/settings?tab=subscription&fpr=li87) |
| Agency | Unlimited agents, 50+ templates, white-label client portal, re-billing at $0.012/message, rebillable costs listed separately | $397/mo | Monthly | [See the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| Growth | HIPAA, quarterly audits, priority uptime and support | Custom quote | Contract | [Ask about Growth pricing](https://app.closebot.com/a?fpr=li87) |

The numbers move, and CloseBot's own pages disagree. A Black Friday promo page from November 2025 that still surfaces in search lists Business at $64/mo with 500 messages included and $0.01–$0.04 per message over the limit. The plans page and a November 2026 review point at $97/mo, or $81/mo on annual billing, with an allowance that runs up to 100,000 AI replies and no per-message charge inside it. Both sets are CloseBot's own figures, published roughly a year apart. Read the amount on the checkout screen rather than any article, this one included.

Trials exist on both ends: the free tier caps at 100 replies a month, and the plans page references a 7-day trial that a November 2026 review describes as applying to paid plans. Nothing on CloseBot's public pages describes a refund window, so treat the trial as your evaluation period rather than assuming you can reverse a charge later.

## What an AI text responder for leads actually costs per message

CloseBot's model is an allowance with overage. The vendor pricing that publishes the most granular numbers uses a different one: AI credits, charged per text written.

Service VIN's documentation lists the ladder. Standard, the default model, costs 1 credit per first text. Sharper costs 2, Best costs 4. Turn on vehicle lookup and Sharper jumps to 8 credits while Best jumps to 15, because the lookup is a second call on top of the writing. Pick the "Trim expert" preset and the system moves you to Sharper with lookup on, which is 8 credits a text against a default of 1. Follow-up texts cost the same as first texts.

That preset is the single most expensive click in the setup flow, and it's presented as a starting point rather than an upgrade. Anyone running a high volume of leads through a cheaper model can see per-message cost rise eightfold without changing anything about how many messages they send.

Leadbol prices the other way, by usage with no plan: $0.0079 per SMS segment sent in the US, email free up to 10,000 a month, AI responses at roughly $0.01–0.03 each, and a claim that most businesses land at $10–25 a month. CloseBot's overage band of $0.01–$0.04 per sent message sits in the same range, and its Agency plan bills $0.012 per message that the agency re-bills to clients.

The practical split: below a few hundred conversations a month, included allowances absorb everything and the plan price is your whole cost. Above a couple of thousand, the per-message rate becomes the bill, and which model tier you left switched on matters more than which plan you bought. 👉 [Compare CloseBot's current plans and included message volumes](https://app.closebot.com/a?fpr=li87)

## Seven limits that only show up after you switch it on

The defaults below are documented by two other tools in this category, Service VIN and Ylopo, both of which publish unusually detailed help docs. CloseBot's public pages don't cover the same ground, so use these as the questions to put to support before you connect a lead source. Every one of them has cost somebody real leads.

| Limit | What happens | What to do |
| --- | --- | --- |
| Send window defaults to 4 AM–midnight, shop time | A lead who fills a form at 1 AM hears from you at 4 AM, three hours after they were shopping | Ask whether the window is editable and match it to your actual coverage |
| One first text per lead, and imported leads don't trigger it | A CSV import produces silence; a lead your team already answered gets nothing | Test with a live form submission, not a bulk import |
| Daily cap defaults to 40 first texts | Text 41 onward is held, and the reason only shows in the activity log | Raise the cap before a campaign or you pay for leads nobody contacts |
| First switch-on defaults to "Draft first" | Replies queue for approval in an inbox tab; the vendor's own doc concedes that "a first reply loses most of its value while it waits" | Run drafts for a week, then move to autopilot |
| Price stays out of the first text by default | When a lead asks for a number outright, the agent alerts a human instead of guessing | Decide who answers price questions and how fast |
| A second automation can double-text | Running a "speed to lead" automation alongside the agent sends two first texts to one lead | Keep one, switch the other off |
| Drip schedule and wording can be locked | Ylopo's docs state the schedule is fixed for all clients and the verbiage can't be changed; quiet hours default to 8 PM–8 AM local time | Confirm what you can edit before signing |

Two more items belong on that list. Ylopo can blacklist CRM stages or individual agents from text engagement, and it can pause texting at the lead level through a tag. Both are the kind of control you only miss when a specific customer asks you to stop.

## Consent, opt-out, and the lists that disqualify you

Texting rules in the US and Canada apply to every message an AI responder sends, and the platforms that publish their policies are consistent on three points.

Consent has to come from the form or the ad. MyZone's documentation says texts go only to leads whose form or ad included consent, and that every message carries an easy opt-out that's honoured immediately. Ylopo goes further and makes the source itself the gate: you have to state whether each lead source carries TCPA-compliant opt-in, and sources like FSBO, expired listings, local prospecting and scraped lists don't qualify until they've been registered properly.

Every message needs a visible way out, not a policy buried in a terms page. Spara advertises built-in opt-out handling and TCPA-aware messaging as product features. Treat that as table stakes and verify it in a test send.

The lead has to know it's talking to software. MyZone's design requires every conversation to state that replies come from the business's AI assistant, and the lead can ask for a person at any time. That disclosure line is part of the approved template set, so it can't be quietly dropped when someone edits the copy.

If your list came from a scraper, a purchased database or a lead broker who can't document opt-in, this category of tool can't run it. That isn't a configuration problem you can solve with a disclaimer. 👉 [Check how CloseBot's plans handle message volume and compliance settings](https://app.closebot.com/a?fpr=li87)

## When a person should take over

The handover threshold is the part most setups get wrong, because it's usually left as "when the lead is hot", which nobody can define at 9 PM.

Ylopo's documentation is more specific. Leads tagged as needing follow-up should be contacted the same day, ideally within 4–6 hours. MyZone routes unusual questions, complaints and big opportunities to a rep along with the full conversation. Both rules point at the same design: the AI handles the first few turns and the routine qualification, and anything outside the playbook stops there.

Note that MyZone's Lead Responder isn't generally available. Its own FAQ says "Not yet", with the team telling accounts when it's ready, even though the same page describes pricing and features in sales language. Read it as a description of how the category is being designed, not as something you can buy this week.

For CloseBot specifically, G2 reviewers describe a drag-and-drop flow builder, a debugging panel for testing flows before deployment, and native HubSpot and HighLevel integrations. One reviewer's caveat is worth repeating: it isn't something you switch on and expect perfect results from.

## Who shouldn't buy this

Three groups should skip the category entirely.

Teams doing cold outreach to purchased or scraped numbers. The consent gate blocks the use case, and the platforms that document their policies say so outright.

Teams with no CRM to write back to. The value of an AI responder is the conversation record landing against the lead, with the qualification answers attached. Without that, you've automated a chat and lost the data.

Teams that can't answer a handover within a few hours. A responder that books a call for a rep who replies the next afternoon converts worse than a slower reply from a person who's actually available. Ylopo's 4–6 hour guidance is a service-level commitment, not a suggestion.

## FAQ

**Do I need opt-in consent to text a new lead?**
For marketing texts in the US and Canada, yes. Consent captured on the form or ad is the standard the published policies describe, and every message needs a working opt-out.

**How many qualifying questions should the first conversation ask?**
One to three. Service VIN's default is a single either/or question about the vehicle, which keeps the first text short enough to read on a lock screen. MyZone suggests a few covering budget, timing or location. More than three and reply rates drop before you've learned anything useful.

**Can I change the wording later?**
It depends on the platform, and it's worth asking before you buy. Ylopo's docs say no, the verbiage is fixed and feedback goes by email. MyZone requires a fresh approval for any new wording. CloseBot's flow builder is described by reviewers as editable at a granular level, which is the more flexible end of the range.

**Will the AI quote prices?**
Most defaults say no. Service VIN keeps price out of the first text and alerts a human when a lead asks for a number rather than guessing. MyZone forbids promises on price, delivery or results beyond the approved copy. Confirm this behaviour explicitly, since a wrong number in a first text is hard to walk back.

**Can a person take over mid-thread?**
Yes on the platforms that document it. Ylopo lets an agent reply from the lead detail page or from an inbox app, and MyZone hands over the full conversation with the lead. Ask where the takeover happens and whether the AI stops talking once it does.

**How long before it produces bookings?**
Ylopo publishes its own first-month distribution: roughly 20% engaging, 20% not interested, and 50% with no response yet, with continued outreach over later months. That's a vendor estimate without a stated sample size, so treat it as a shape rather than a forecast. It does suggest you should judge the tool over a quarter, not a week.

## How to choose

Match the plan to your monthly reply volume, not to the feature list.

Under about 100 AI replies a month, the free tier covers the whole evaluation and costs nothing. Between a few hundred and a couple of thousand conversations, Business is the right shape, and annual billing saves $16 a month if you're confident you'll stay. Agencies running five or more client accounts should look at Agency, where the $0.012-per-message rate is designed to be re-billed. Regulated businesses needing HIPAA and audit trails go to Growth by quote.

Two things to confirm on the checkout screen before you pay. First, the actual price and included message volume, because CloseBot's published figures have moved between $64 and $97 for the same tier within twelve months. Second, whether a long text that splits into multiple SMS segments counts as one message against your allowance or several, and what the overage rate is when you cross the line.

👉 [Start with CloseBot's free tier and confirm the current price and message allowance](https://app.closebot.com/a?fpr=li87)
