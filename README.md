# HIPAA compliant AI appointment scheduling: what the BAA has to cover, whether the agent writes into your EHR, and which CloseBot plan includes compliance

Three things decide whether an AI scheduler can answer a clinic's phone line: a signed BAA that reaches every subcontractor touching the data, a design that collects only the minimum necessary PHI, and a booking that lands in the EHR you already run. Get one wrong and the other two stop mattering.

CloseBot is the platform I checked this against, and its compliance setup has a shape worth knowing before you compare anything else. HIPAA compliance and the BAA sit in the Growth (Enterprise) tier, not in the plans most people sign up for. That single fact changes how a practice should evaluate it, and it's the reason the plan table below comes before the checklist rather than after.

> **Short version.** For patient data, ask about CloseBot's Growth (Enterprise) plan, which the company lists with HIPAA compliance and signed BAAs. Free and Business are built for lead capture and CRM booking. Settle the BAA and your EHR connection before anyone mentions price.
>
> 👉 [See CloseBot's current plans and start on the free tier](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, and which one a clinic can actually use

| Plan | Who it fits | What's confirmed on CloseBot's own pages | Published price | Start |
| --- | --- | --- | --- | --- |
| Free | Testing the builder, one-person operations, low message volume | Custom agents, templates, knowledge library; 100 AI replies a month included | $0 base, then $0.08 per reply over the cap | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | A single business running agents inside its own CRM | Message costs included in the subscription; wallet-based overage protection if you exceed the limit | Subscription price shown at checkout | [Check the Business plan](https://app.closebot.com/a?fpr=li87) |
| Agency | Agencies building and reselling agents for clients | Re-billable message costs, client billing, one user included, $5 per additional user | $0.012 per message on the plans page; the help docs still list $0.006 | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| Growth (Enterprise) | Practices that need SLAs, compliance, quarterly audits, high volume | HIPAA compliance, signed BAAs, a dedicated enterprise builder | Custom quote | [Ask about the Growth plan](https://app.closebot.com/a?fpr=li87) |

Two notes on those numbers. CloseBot publishes its per-message rates openly but not the base subscription figure for Business, so the honest answer is that it appears at checkout. And the Agency rate is listed differently in two official places, $0.012 per message on the plans page and $0.006 in the help documentation; the plans page is the newer of the two, so budget on the higher figure and confirm before you build a margin on it.

One more cost line that doesn't show up in either table: CloseBot's help docs state that V2 requires your own AI provider API keys and that token costs from Anthropic or OpenAI are not included, while the plans page FAQ says bring-your-own-key isn't allowed because of the security risk. Those statements can't both be true for your account. Get the answer in writing before you model a monthly total.

## What the phone line costs you now

The case for an AI scheduler rests on numbers that are easy to check against your own front desk.

A scheduling call runs 8 to 12 minutes, and patients spend roughly 8 more minutes on hold before reaching a person. About 30% of staff time goes to scheduling-related tasks. One representative handles 40 to 60 calls a day. At peak, 20 to 30% of calls go unanswered, holds stretch past 10 to 15 minutes, and abandonment runs around 30%. Of the patients who hang up, 34% never call back.

Meanwhile 89% of patients say they'd rather book online, yet scheduling remains one of the top reasons they pick up the phone. Only 54% of organizations offer any self-service option. And the downside of getting PHI handling wrong is not abstract: HIPAA penalties can exceed $1.5 million a year, with criminal exposure on top.

That gap between what patients want and what the phone system delivers is the market the AI scheduler sells into. Whether it closes for your practice depends on the three checks below.

## The BAA is the first document, and it has to travel

A business associate agreement does five specific things: it limits what the vendor may do with PHI, requires the safeguards you'd expect, obliges prompt reporting of incidents, pushes the same obligations down to subcontractors, and requires PHI to be returned or destroyed when the contract ends. Ask for the signed version that covers the tier you're buying, not the tier in the sales deck.

The subcontractor clause is where most deals quietly fail. A scheduling agent sits on top of a telephony provider, an SMS provider, and a model provider. If the main vendor signs a BAA and its texting channel or model API doesn't, the chain breaks at the exact point where appointment details travel. CloseBot says it has BAAs signed with all the platforms it uses to run the product. Ask for the list rather than the claim, and match it against every channel you plan to switch on.

CloseBot's own changelog lists HIPAA compliance as an enterprise feature, and its published med spa case study runs on the Growth (Enterprise) plan. Worth knowing: there is no such thing as HIPAA certification. A vendor is either willing to sign a BAA and show its controls, or it isn't.

👉 [Ask CloseBot's team which tier carries the BAA and request the subcontractor list](https://app.closebot.com/a?fpr=li87)

## The controls to request, in the order an auditor would ask

| What to request | The answer you want | Why it matters |
| --- | --- | --- |
| Signed BAA | Permitted uses, breach reporting deadline, subcontractor obligations, return or destruction at termination | A vendor handling PHI without one is a problem you own |
| SOC 2 Type II report | A period-of-time audit covering change management, access, monitoring and incident response | Shows controls held up over months, not just during the sales call |
| Encryption | AES-256 at rest, TLS in transit, documented key custody | Table stakes. Vagueness here ends the evaluation |
| Access control | Role-based access with least privilege, MFA for admin and clinical users, SSO, quarterly access reviews, same-day deprovisioning | Limits who can pull a patient list, and leaves a record when someone does |
| Logging and monitoring | Application and infrastructure audit trails, access logs, SIEM aggregation, alerts on abnormal authentication and data access, tracked detection and resolution times | You cannot answer "who opened this record" after the fact without them |
| Data minimization | Visit type and location rather than diagnosis, PHI redacted from chat logs and tickets, retention limits with automated deletion, no training of general models on PHI without authorization | The minimum necessary rule applies to your vendor, not just your staff |
| Incident response | Written runbook, containment and notification SLAs, breach notification inside the HIPAA timeline, tabletop exercises | The clock starts when the vendor notices, not when you do |
| Infrastructure | Tenant isolation, private networking, egress controls, a BAA with the cloud provider, documented shared responsibility | Inherited cloud compliance is only as good as the configuration on top of it |

Add the human layer: onboarding and annual refreshers on PHI handling and the minimum necessary rule, phishing simulations, a written procedure for verifying patient identity before disclosing any detail, and policies covering remote access and personal devices.

Then do the part most buyers skip. Ask the vendor to show that data minimization, retention and deletion are enforced in the production environment, not just described in a policy document. That request separates vendors who built for healthcare from vendors who wrote a compliance page.

## Six moves a compliant scheduling agent has to make

Strip away the interface and a working scheduler runs the same sequence every time.

1. The patient starts on voice, SMS, chat or a web form, at any hour, and reaches an agent immediately rather than a phone tree.
2. The agent identifies intent in the patient's own words, then verifies identity with name, date of birth and phone number before touching any health information.
3. It reads live availability from the EHR or practice management system and applies your rules on visit type, length, location and referral requirements.
4. The chosen slot is written directly into the schedule, and the patient gets a confirmation with date, time, location and preparation instructions.
5. Reminders go out on the patient's preferred channel, and the patient can confirm, reschedule or cancel inside that message.
6. Anything clinically sensitive, too complex, or simply requested as "a person" goes to staff with the full conversation attached, so the patient doesn't repeat themselves.

Two details inside that flow decide whether you've bought a scheduler or an answering service.

**The booking has to exist in the EHR before the patient is told yes.** Keragon's product page states that its agent won't tell a patient they're booked until the appointment is saved in the EHR, and that it keeps no second calendar: every offered slot comes from a live read of the practice calendar. A "confirmed" booking that a human has to retype is a no-show waiting to happen.

**Clinical judgment has to stop at the boundary.** In Keragon's published example, a patient says their symptoms got worse overnight and asks for the soonest possible visit. The agent replies that it can't judge urgency, declines to pick a slot, posts the request and context to the clinical queue, pauses scheduling, creates a callback task, and tells the patient to call 911 if it's an emergency. That is the behavior to script into a demo. Test it the same way for medical advice questions, and for anyone who tries to talk the agent into reading out other patients' names.

## Integration decides whether it schedules or just takes a message

This is the question to answer before price, because the two possible outcomes are different products.

Echo Booking publishes two-way, live integration with eClinicalWorks, athenahealth, PrognoCIS, Practice Fusion, NextGen Office, Prompt, Acuity Scheduling, Open Dental and Dentrix Ascend, with Epic in beta and radiology RIS in beta. On systems outside that list, staff receive a confirmed booking to enter by hand. Keragon lists athenahealth, Healthie, Elation, DrChrono, Tebra, ModMed, IntakeQ and Open Dental.

CloseBot's native integrations are HubSpot and HighLevel. In its med spa case study, auto-booking into Zenoti was still being finished, with Boulevard, Vagaro, Mangomint and Aesthetic Record planned next. If you run Epic, athenahealth, eClinicalWorks or Dentrix, put your system's name in the first email and ask one question: does the agent write back into the schedule, or does it hand staff a confirmation to type in?

👉 [Check what each CloseBot plan includes before you assume your EHR is covered](https://closebot.com/plans?fpr=li87)

## How to read the efficiency numbers vendors publish

The most-quoted figures in this category come from ScienceSoft's AWS build: booking time down 40%, with 5 to 7 minute interactions becoming 3 to 4 minute conversations, 70% more call processing capacity than human representatives, up to 30% lower abandonment, and up to 50% lower operating cost.

Those are projections from a solution provider, not audited outcomes, and they move with four variables: how many of your calls are administrative rather than clinical, how complex your scheduling rules are, whether the agent can write into your EHR, and how much of your no-show problem comes from patients who never got a reminder. A practice with simple rules and a connectable EHR should land near the optimistic end. A practice whose schedulers apply insurance and referral logic on every call won't.

## Who should not buy this

Under about 10 calls a day, the math doesn't work. Self-scheduling through your patient portal plus two-way reminders will recover most of the lost bookings for far less money and no compliance review.

If your EHR has no integration path and won't have one, an agent that can't write to the calendar leaves your staff doing double entry on every booking, which is the work you were trying to remove.

And if nobody at the practice can own the vendor review (BAA, risk analysis, access reviews, incident contact), don't sign yet. Compliance work doesn't disappear because the vendor is compliant.

## Three questions practices ask first

**Is CloseBot HIPAA compliant?** The company lists HIPAA compliance as an enterprise feature and says BAAs are signed with the platforms it runs on; its published healthcare case study uses the Growth (Enterprise) plan. Verify the BAA for the tier you're buying and get the subcontractor list.

**Will it book into my EHR?** Native integrations are HubSpot and HighLevel, with Zenoti auto-booking in progress at the time of the case study. Ask specifically about write-back for your system.

**What will it cost?** Free is $0 with 100 AI replies a month and $0.08 per reply after. Business folds message costs into the subscription. Agency is billed per message with $5 per extra user. Growth is quoted. Confirm the AI provider token question before you commit to a monthly figure.

## What to do next

Match the plan to the situation rather than to the feature list.

Testing whether an agent can hold a booking conversation at all: start on Free, where 100 replies a month costs nothing and you'll learn the builder. Running HubSpot or HighLevel and wanting bookings inside your CRM: price Business. The moment PHI enters the conversation, you need Growth, because that's where the BAA lives. Serving multiple clinics as an agency: Agency, with the per-message rate passed through.

Two things to confirm before you pay. First, that the BAA covers your SMS and telephony channels and the model provider, not just the platform. Second, that your EHR appears on the integration list and isn't flagged beta, because a beta connection that fails silently sends patients back to the phone queue you were trying to empty.

👉 [Start on CloseBot's free plan, then move to Growth when you're ready to handle PHI](https://app.closebot.com/a?fpr=li87)
