# AI Chatbot That Books Appointments: What CloseBot Costs, How a Booking Actually Lands, and the Limits That Only Show Up After You Pay (Free vs Business vs Agency)

CloseBot does book appointments inside a conversation. It is a flow-builder agent aimed at agencies and GoHighLevel users, so the booking step is something you assemble rather than a scheduler you switch on. The free plan includes 100 messages a month, paid plans run a 7-day trial, and there are no refunds. Below: the three plans, the monthly math once message and model costs stack up, the booking path step by step, and the limits that sit in the help docs instead of the pricing page.

> **Quick pick:** Agencies reselling agents to clients → Agency plan, 7-day trial, $0.012 per message you can re-bill. A single business already on GoHighLevel → Business plan, no per-message charge until you pass your cap. Testing the builder → Free plan, 100 messages a month.
> 👉 [Compare the three CloseBot plans](https://closebot.com/plans?fpr=li87)

## Free, Business and Agency: what each one includes

CloseBot splits its plans by who is buying, not by feature count. Free is for small operations and testing. Business is for one company running its own agent. Agency is for shops that build agents for clients and re-bill them. The base subscription for Business and Agency isn't printed on the plans page, so the table shows the parts CloseBot does publish: message allowances, per-message rates, and what gets billed on top.

| Plan | Best for | Price and billing | Billed on top | Start |
| --- | --- | --- | --- | --- |
| Free | Testing the flow builder, one-person operations, low volume | $0; 100 messages a month included, then $0.08 per message; monthly | Model tokens if you supply your own API keys | [Start on the free plan](https://closebot.com/plans?fpr=li87) |
| Business | One business running its own agent | Base fee not published; no per-message charge inside your cap, wallet overage after; monthly | Model tokens; overage past the cap | [See Business plan pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Agencies building done-for-you agents and re-billing clients | Base fee not published; $0.012 per message you can re-bill (the help center lists $0.006); monthly | Model tokens plus your markup | [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two details change how you read that table. Business carries no per-message charge while you stay inside your limit; once you pass it, overage comes out of a wallet you top up. Business also doesn't include re-billing or white-label views. Those sit in Agency, which is the plan the pricing page is really selling: it opens with "Be the Agency that offers the best," and the page cites 1,000+ agencies and 1M+ booked appointments as its proof.

Any paid plan can be trialled for 7 days before the first bill. Refunds don't exist at all, so the trial is the only window where you can walk away without paying. If a vendor won't put the base fee on the page, treat the trial as a quoting step, not just a test drive.

## How an appointment actually gets booked

CloseBot doesn't hand you a booking page. You build the conversation in a flow editor and wire a calendar action into it. A typical build goes: greet the lead, ask what they need, run two or three qualifying questions, then present times and write the appointment.

Three things decide whether that ends with a real slot or a double booking.

**Where the times come from.** If the booking step reads the calendar in your CRM, the slots are real. If the flow lets the model suggest a time in free text, it can offer one that's already taken. CloseBot's flow builder gives you enough control to build either version, so test the version you built, not the feature list.

**Whether the customer picks.** The flow can present a short list of slots and require a pick before anything is saved. Set it that way, then try it with a time you know is booked and watch what the agent offers.

**Where the booking lands.** CloseBot's help center describes agents "in your CRM for lead qualification and booking," and the reviews that discuss booking also discuss GoHighLevel: custom values, custom fields, rebilling. If your calendar is Google or Outlook and lives outside your CRM, get the connector confirmed in writing before you pay. The plans page and help articles describe booking as a CRM action and don't list Google Calendar or Outlook connectors the way scheduling-first tools do.

## What a month really costs

The Free plan is the one people underestimate. 100 messages are included; at 500 messages you pay $32 in overage, at 1,000 you pay $72, at 2,000 you pay $152. Those figures are CloseBot's fee only. If the bring-your-own-key rule applies to your account, add your Anthropic or OpenAI bill on top.

On Business, the per-message fee disappears inside your cap and overage comes from a wallet. Ask two questions before you start: what the message cap is, and what the overage rate is. Neither is on the plans page.

On Agency, the per-message rate is your cost of goods. At $0.012, 2,000 messages cost you $24. At the $0.006 in the help center, the same volume costs $12. You re-bill through the client's wallet at whatever markup you set, so the gap between those two rates is margin. Model it at your expected volume before you quote a retainer, especially if you're one of the agencies charging around $100 a month rather than $10k.

The token question can move the number most, and CloseBot's own pages disagree about it. The help center says V2 requires your own Anthropic or OpenAI API keys, which puts token costs on your provider bill. The plans page says CloseBot doesn't allow bring-your-own-key for security reasons. Both can't be current. Get the answer in writing, because it decides whether model costs sit inside CloseBot's per-message rate or on a separate bill you control.

👉 [Start on the Free plan and watch the message counter](https://closebot.com/plans?fpr=li87)

## Limits that aren't on the pricing page

The refund policy is the first one: none. A 7-day trial is all the protection you get.

The Free plan's 100-message cap is smaller than it sounds once a real agent is answering live enquiries, and the $0.08 overage adds up faster than the $0 price suggests.

Knowledge library storage is metered by the text size of what you upload, not by file count. CloseBot's own comparison is 1MB of text to roughly 1,000 pages, so this line stays small unless you're loading a large document set.

Reviews from August 2026 praise the control the flow builder gives and the GoHighLevel custom-field automation. The same reviewers point at reporting: attributing a booking to the bot or to a human teammate is hard, which matters if you report results to a client. One also flagged a recurring "lost in space" error and friction connecting legacy systems around GoHighLevel API changes.

Trustpilot is thin, a handful of reviews with several from 2025, including complaints about support response times and features changing often. Not enough to condemn the product, enough to make you test support during the trial.

## How CloseBot compares with chatbots built around scheduling

| Tool | Channels | Where slots come from | Reminders | Starting price |
| --- | --- | --- | --- | --- |
| HeyKiko | Website chat, WhatsApp (chat and calls), Telegram | Google Calendar only; Outlook, Calendly and Cal.com not connected | None yet | Not published on the page reviewed; 14-day trial |
| MagizAI | Website, WhatsApp | Its own booking form; does not read Google or Outlook | Yes, email and WhatsApp | From $10/month; no free plan |
| HiQBot | Website chat, WhatsApp, Instagram, Messenger, Telegram, LINE | Google Calendar only | Yes, 1 hour to 1 week before | Not published on the page reviewed; 7-day trial |
| CitaFlow | WhatsApp, Instagram, Messenger, Telegram, website chat | Your connected calendar | Yes; 200 WhatsApp or SMS reminders a month, then €10 per 200 | €29/month, plus €19 AI Chat and €29 AI Voice |
| Chatfuel | WhatsApp, Instagram, Messenger, TikTok, website widget | Chatfuel's own calendar | Yes, a day and two hours before | Not published on the page reviewed |

The table separates two product shapes. HeyKiko, HiQBot, CitaFlow and Chatfuel start from the calendar and add conversation. CloseBot starts from the conversation and expects you to connect the calendar.

For a clinic, salon or garage on Google Calendar that wants to be live this week, the first group is a shorter path. HeyKiko reads Google Calendar and lets customers reschedule in the same chat, but it doesn't send appointment reminders yet. HiQBot also connects only Google Calendar, has your team confirm each booking with one tap, and sends reminders from an hour to a week ahead. Chatfuel keeps bookings in its own calendar and sends WhatsApp reminders a day and two hours before the visit. CitaFlow publishes the fullest price sheet of the five and handles English and Spanish; it states it isn't for businesses that process health data.

MagizAI is the odd one. It never reads Google or Outlook, so its slots come from its own booking form. That works if your schedule lives in MagizAI, and it double-books you if you block time elsewhere and forget to close it there too.

CloseBot is the pick when the flow itself is the product: qualification logic, CRM field updates, agency rebilling, and enough control to build a booking step that behaves the way your process does.

## Which plan fits, and what to confirm before you pay

An agency with clients to re-bill → Agency plan. Use the 7-day trial to build one client's flow end to end, including the booking step, before you promise anyone a launch date.

One business already on GoHighLevel → Business plan. Ask for the cap and the overage rate first; those two numbers decide whether the flat per-message model actually beats a scheduling-first tool.

Still testing → Free plan. It's the only way to see the builder without a card, and 100 messages will tell you whether the flow editor suits how you think.

A solo clinic or salon on Google Calendar with no CRM → CloseBot is more machinery than the job needs. A scheduling-first tool will be live sooner and cost less to run.

Before you pay, get five things in writing: the base subscription for Business or Agency, the message cap and overage rate, whether you supply model keys, which calendar connector is supported, and the refund policy. That last one is short.

👉 [Start on the Free plan or the 7-day Agency trial](https://closebot.com/plans?fpr=li87)
