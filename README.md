# GHL AI booking bot: what it books, what it costs ($50 vs $97 vs per-token), and why it sometimes offers no slots

In GoHighLevel, the AI booking bot is Conversation AI with the Appointment Booking goal switched on. It reads a connected calendar inside an SMS or chat thread, offers times that are actually free, and writes the appointment the moment the contact picks one. You pay for it one of three ways: **$50 a month per sub-account** for 1,000 replies, **$97 a month** for unlimited use under a fair-use policy, or per token if the sub-account has no AI plan.

What follows is the money first, including the CloseBot plans agencies stack on top of GHL, then the three calendar modes and which bot types can use them, the workflow-action version with its 5 to 25 message cap, and the calendar settings that decide whether the bot ever finds a slot worth offering.

> **Quick pick.** One location with one calendar: turn on Appointment Booking inside GHL and buy AI Employee Growth at $50/mo. An agency running setters across client sub-accounts: start on CloseBot's free tier, which allows 100 AI replies a month, then move to Business at $97/mo or $81/mo billed yearly. 👉 [Start on CloseBot's free plan](https://app.closebot.com/a?fpr=li87)

## CloseBot plans, and the GHL bill that sits underneath them

CloseBot is a separate subscription from your GoHighLevel account. It connects natively to HighLevel and HubSpot, and it does one job: reply to inbound leads, qualify them, follow up and put a call on the calendar. It is text-only. There is no voice product, so a phone-first clinic still needs GHL's Voice AI for callers.

| Plan | What you get | Price | Billing | Best for | Start |
| --- | --- | --- | --- | --- | --- |
| Free | 100 AI replies a month | $0 | Resets monthly | Testing one sub-account before paying | [Start free](https://app.closebot.com/a?fpr=li87) |
| Business | Inbound AI setter with per-message cost included up to your allowance, plus wallet-based overage protection if you go past it | $97/mo, or $81/mo billed yearly | Monthly or yearly, 7-day trial | A single business running its own leads | [Open the Business plan](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| Agency | White-label client portal, and message re-billing at a flat $0.012 per message | Listed on the plans page | Monthly or yearly, 7-day trial | Agencies reselling setters to clients | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things to know before you put a card down. CloseBot does not refund, except where the law requires it. And its prices have moved twice in 2026, with its own pages disagreeing on the entry number: $97 a month for Business on the monthly toggle, $81 a month when billed yearly. Pick the billing cycle you can live with for twelve months, not the one that looks best in month one.

👉 [Check the current Business and Agency pricing](https://app.closebot.com/a?fpr=li87)

On the GHL side, Conversation AI is billed either by usage or through an AI Employee plan attached to each sub-account:

| Option | What it includes | Price | Billing | When it makes sense |
| --- | --- | --- | --- | --- |
| AI Employee Growth | 1,000 Conversation AI replies, 100 Voice AI minutes, unlimited Reviews AI and Content AI | $50 | Per sub-account, monthly | One calendar, one location, steady lead flow |
| AI Employee Unlimited | Unlimited Conversation AI under fair use | $97 | Per sub-account, monthly | Several bots or heavy message volume |
| Pay-per-use | Billed by model tokens, e.g. GPT-4.1 Mini at $0.40 in and $1.60 out per million tokens | Varies with volume | Usage | Testing, or a sub-account too small for a plan |
| Starter | Conversation AI is not included | $20 plus tokens | Monthly | Not a booking-bot plan |

Three billing details that surprise people. When the allowance runs out, usage pauses unless Extra Usage is switched on in AI Suite. Texts the bot sends bill at your normal SMS rate on top. And Voice AI is metered separately at $0.045 per minute for the Voice Engine since 20 May 2026, before TTS, LLM tokens and phone system charges.

## How one appointment actually gets booked

Eight steps, in order:

1. A contact messages you by text, chat, social DM or call.
2. The bot identifies booking intent in the conversation.
3. It collects the fields you configured, name, email and phone by default, plus any qualification answers saved to contact custom fields.
4. It queries the calendar you linked, which applies availability, buffers, minimum notice and conflict rules.
5. It offers the open slots that survive those rules.
6. The contact picks one and the bot confirms it.
7. The appointment is created on the calendar and tied to the contact record.
8. Calendar notifications and your workflows take over for confirmations, reminders, pipeline stages and follow-up.

Channel coverage differs between the two ways of running the same bot, and the lists are not interchangeable:

| Where it runs | Channels |
| --- | --- |
| A Conversation AI bot overall | SMS, email, Facebook, Instagram, WhatsApp, website chat widget and live chat |
| The standalone Appointment Booking workflow action | Facebook, Instagram, SMS, WhatsApp |

## Three ways to build it, three modes to run it

Build paths, pick one:

- **Guided Form Setup.** You answer questions, GoHighLevel writes the configuration. Sensible for a first bot.
- **Prompt Based Bot.** You control the wording, the qualifying questions and the booking rules.
- **Flow Based Builder.** A fixed sequence of steps, with the Book Appointment AI action doing the scheduling.

All three reach the same booking mechanics underneath. The difference that bites later: Guided and Flow bots are locked to a single calendar.

Modes, and this is where first-week failures come from:

- **Off** is the default for a new bot.
- **Suggestive** drafts replies and waits for a human to send them.
- **Auto-Pilot** replies and books on its own.

Run Suggestive for a week or two. Read the drafts, tighten the prompt wherever a reply missed, then switch to Auto-Pilot. A bot that goes straight to Auto-Pilot with an untested prompt is how you get the story about 800 messages and zero booked calls. Beyond booking, the bot can stop itself, hand the thread to a person, send follow-ups, trigger workflows and transfer the conversation to another bot. Complaints and custom quotes should always route to a human.

## Single, Multiple or Services: the choice that limits everything else

The calendar mode you pick decides how much routing intelligence the bot can have, and two of the three modes are restricted to one bot type.

| Mode | Available on | What it does |
| --- | --- | --- |
| Single Calendar | Guided, Flow Builder, prompt-based | One calendar absorbs every booking |
| Multiple Calendars | Prompt-based only | A description and trigger keywords per calendar, plus an optional fallback |
| Services (v2) | Prompt-based only | Public services with staff selection and add-ons; no private services, no online payment |

Multiple Calendars works by matching intent. A message like "I want to consult a Neurologist for migraine headaches" routes to the Neurology calendar on the name, description and keywords you wrote for it. Anything that matches nothing lands on the fallback calendar, which is why you should set one. Keep the calendar list short; long lists reduce matching accuracy.

The detail almost nobody mentions: **calendar descriptions are read for routing only.** The bot cannot discuss what it finds in them. If it needs to explain which service someone should book and why, that explanation has to be duplicated into the main prompt, above the Appointment Booking block. A three-department clinic that writes beautiful calendar descriptions but leaves the prompt empty gets correct routing and a bot that goes blank when a patient asks "do I need the X-ray first?"

After a booking, the conversation thread and the appointment detail drawer both show which calendar was used, in the Calendar field. That is your audit trail when routing goes wrong.

## Running it as a workflow action instead

The same engine ships as a standalone action, Appointment Booking Conversation AI, inside Automations > Workflows. Point a trigger at it (the docs use Customer Replied as an example, not a requirement), pick a calendar, then configure:

- **Personality** for tone and how the business is represented.
- **Additional Instructions** for workflow-specific rules.
- **Maximum Messages Limit**, minimum 5 and maximum 25, before the contact drops to Appointment Was Not Booked.
- **Timeout Value and Unit**, in minutes, hours or days.
- **Channel**, from Facebook, Instagram, SMS or WhatsApp.
- **Wait time before responding**, so a burst of short messages ("Hi", then a few seconds later "I want to book a consultation") gets read together instead of answered twice.
- **Whether the bot sends the booking confirmation.**

The action ends in one of three branches: Timeout, Appointment Was Booked, or Appointment Was Not Booked. Timeout and Not Booked are different outcomes and deserve different follow-ups. Timeout means the contact went quiet inside your window. Not Booked means the bot used all 25 messages and still didn't close. Silence needs a nudge; a long unanswered Q&A needs a human.

Two traps in this version. Recurring calendars are not supported and will not appear in the calendar picker. And if you switch off the default confirmation, you must add a confirmation action to the Booked branch yourself, or the customer hears nothing after booking.

## Which settings decide what the bot can offer

The AI does not invent availability. It reads your calendar settings, so a bot that "offers no slots" is usually a calendar problem:

| Setting | What it controls | Effect on the bot |
| --- | --- | --- |
| Slot Duration | Appointment length | Length of each offered slot |
| Slot Interval | How often start times occur | Which start times exist |
| Buffer | Time kept before or after bookings | Removes back-to-back slots |
| Appointments per Slot | Bookings sharing a slot | Above 1 allows overlaps and double bookings |
| Appointments per Day | Daily cap | A full day offers nothing |
| Minimum Scheduling Notice | Required lead time | Hides the next few days |
| Date Range | How far ahead booking is allowed | Caps how far out the bot can offer |
| Office Hours | When bookings are allowed | Separate from the AI agent's own working hours |

Symptom to cause, for when it misbehaves:

- **Never offers times at all:** Appointment Booking isn't enabled on the bot, or the action isn't on the agent.
- **Offers no open slots:** availability, buffers, minimum notice, date range or daily caps are too tight.
- **Books the wrong calendar:** descriptions or keywords overlap. Rewrite them and set a fallback.
- **No Multiple Calendars option:** the bot is Guided or Flow-based.
- **No Services option:** it's Voice AI, or the bot isn't prompt-based.
- **Reschedule and cancel missing:** not enabled, or Lab features are off.
- **No confirmation sent:** calendar notifications are off.
- **Bot talks but never replies on a channel:** the bot is Off, or that channel isn't selected.
- **Double bookings:** Appointments per Slot is above 1.

## What it can't do

- It cannot create availability your calendar doesn't have.
- It cannot take an online payment during the booking conversation.
- It cannot book private services; Services covers public ones only.
- Voice AI does not offer Services booking at all.
- Guided and Flow-based bots cannot use Multiple Calendars or Services.
- It does not guarantee more bookings or fewer no-shows. Those depend on the offer, the prompt, the calendar and the follow-up.
- Reschedule and cancel are conditional. Prompt-based bots with Multiple Calendars get two toggles, Allow bot to cancel the appointment and Allow bot to reschedule the appointment. Form-based bots handle it under Bot Goals > Appointment Details, which requires Lab features, and the documentation is inconsistent about whether the switch can be reversed, so read the in-account warning first. Voice AI documentation doesn't cover rescheduling at all, so don't promise it to phone callers.

## Where CloseBot earns the second subscription

If GHL's own bot books appointments, why pay again? Three reasons show up in the material CloseBot publishes and in user reviews.

The first is conversational pacing. CloseBot splits replies into short texts and times them like a person would, and it can choose silence when a reply would be odd, such as after a "thanks" or a liked message. It also runs follow-up cadences with explicit state changes, so a lead who says yes moves out of the warm sequence instead of sitting in it forever.

The second is the agency layer. The white-label client portal and the flat $0.012 per message that you re-bill at your own markup are the actual product for an agency. A client sending roughly 200 message segments in a week costs about $2 at that rate and bills out at whatever you set.

The third is GHL-specific plumbing. Reviewers single out the ability to use GoHighLevel custom values inside the bot, and the booking plus re-billing combination, as the reason they stayed. The complaints are equally specific: reporting is weak at attributing bookings between the bot and the human team, one reviewer keeps hitting a "lost in space" error, and GoHighLevel API changes have broken integrations more than once. Setup is not trivial either; more than one review mentions a learning curve.

The hard limit: no voice. If your bookings arrive by phone, this is the wrong tool and GHL's Voice AI is the right one.

## Which setup fits you

- **One service, one calendar, one location:** GHL's Single Calendar mode, a Guided Form bot, AI Employee Growth at $50/mo. Nothing else needed.
- **Several departments or services:** a prompt-based bot with Multiple Calendars and a fallback, service explanations copied into the main prompt, and AI Employee Unlimited at $97/mo if volume is high.
- **Phone-first:** Voice AI with a single calendar. Skip Services.
- **Agency reselling setters:** CloseBot Agency for the white-label portal and re-billing, or Business at $97/mo if you're running your own leads rather than clients'.

Before you pay for anything, check two things in the account. Whether Lab features are enabled, since the reschedule and cancel toggles depend on it. And whether your buffer plus minimum scheduling notice hides the next two days, because if they do, the bot will look broken on day one when it offers a slot a week out to someone who wanted tomorrow.

👉 [Run 100 replies through CloseBot's free tier on one client before you commit](https://app.closebot.com/a?fpr=li87)
