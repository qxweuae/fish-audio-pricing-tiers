# Fish Audio Is Free or Paid? How Much the Free Tier Really Gives You, When Commercial Use Needs a Paid Plan, and Where Plus and Pro Split (Full Price Table)

Fish Audio is free. The Free tier costs $0, needs no credit card, and gives you 8,000 credits a month, which the pricing page translates into about 7 minutes of generated speech at up to 500 characters per generation. It is a standing plan rather than a timed trial, so the allowance resets every month. It is also scoped to personal, non-commercial work.

Paid starts at Plus: $15 a month, or $132 billed yearly, which lifts the ceiling to 200 minutes a month, 15,000 characters per generation and commercial use. Everything below covers what the free allowance actually covers, what each paid tier adds, what the per-minute cost looks like once you do the arithmetic, and where the subscription stops being the cheaper option.

> **Quick pick**
> - Testing voices for a personal project: Free tier, $0.
> - Publishing monetized video, narrating for a client, or needing more than 7 minutes a month: **Plus, $15/month or $132/year**.
> - More than 200 minutes, a second or third person, or 30,000-character scripts: **Pro, $100/month or $900/year**.
> - Ten seats or more than 1,620 minutes inside the web app: **Max, $999/month or $8,988/year**.
> - Writing code and generating at volume: skip the plans and use the pay-as-you-go API.
>
> 👉 [Open the Fish Audio plan page to compare tiers](https://fish.audio/plan?fpr=updths)

## Every Fish Audio plan and what it costs right now

Five tiers sit on the pricing page today. Yearly billing is advertised as "3 months off" across the board, which the FAQ rounds to at least 25% against monthly, and it is charged once for the full year.

| Plan | Credits and generation | What this tier adds | Price | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | 8,000 credits/mo, up to 7 min, 500 characters per run | 3 public voice slots, standard generation speed | $0 | [ Start on the free tier](https://fish.audio/plan?fpr=updths) |
| **Plus** | 250,000 credits/mo, up to 200 min, 15,000 characters per run | Unlimited public + 10 private voice slots, Voice Design, priority generation on the newest models, 1 professional voice slot, commercial use | $15/mo, or $11/mo billed yearly ($132/yr) | [ Take Plus at $15 a month](https://fish.audio/plan?fpr=updths) |
| **Pro** | 2,000,000 credits/mo, up to 1,620 min, 30,000 characters per run | 3 team seats, unlimited voice slots, 5 professional voice slots, 7-day money-back guarantee | $100/mo, or $75/mo billed yearly ($900/yr) | [ Move up to Pro](https://fish.audio/plan?fpr=updths) |
| **Max** | 25,000,000 credits/mo, up to 20,000 min | 10 team seats, 15 professional voice slots | $999/mo, or $749/mo billed yearly ($8,988/yr) | [ Price out Max for a team](https://fish.audio/plan?fpr=updths) |
| **Enterprise** | Not published | Separate tab on the pricing page; third-party write-ups describe self-hosted or private-cloud deployment with zero data retention | Not published, contact sales | [ Reach sales from the pricing page](https://fish.audio/plan?fpr=updths) |

Two things the table can't show. Prices are in US dollars and the page doesn't state whether tax is included. And the 7-day money-back guarantee appears only on the Pro card, where a review of the page notes it is shown alongside annual billing. Don't assume it applies to Plus or Max.

## What the free 7 minutes actually covers

The headline number is small, and the character cap is what most people hit first. At 500 characters per generation you get a paragraph or two per run, so a three-minute narration has to be generated in pieces and stitched together afterwards. That works for a test, less well for anything where pacing has to stay even across a long script.

The monthly allowance doesn't accumulate either. The FAQ says quotas reset at the start of each billing cycle and unused minutes do not roll over, so a quiet month buys you nothing in a busy one. Budget against the minutes printed on the plan card and treat the credit number as a way to estimate usage, not a bank balance.

There is also a practical step that catches people out: the web app needs an account before it makes a sound. A published walkthrough from October 2026 describes opening the app without signing in, browsing voices, picking one and typing a script, then getting a sign-in window the moment Generate is pressed. Free doesn't mean anonymous.

## Three real limits on the free plan

**1. 500 characters per generation.** This is the constraint that decides whether the free tier is usable for your project. Plus raises it to 15,000 characters and Pro and Max to 30,000, which is the difference between generating a chapter in one pass and assembling it from fragments.

**2. 7 minutes a month, with no rollover.** Enough to audition a voice, check how a clone handles your script, or produce one short clip. Not enough to run a channel or finish a client deliverable.

**3. Commercial use is where the page contradicts itself.** The Free card on the pricing page lists "Commercial use" among its features. The FAQ on the product page says the opposite in plain terms: commercial use requires an eligible paid plan plus the rights to the voice and content you use, and free-plan audio is for personal, non-commercial use. A review published in October 2026 reaches the same conclusion, describing the free plan as personal and non-commercial only. The safe reading is that free output stays off monetized uploads and client work. If a paid invoice depends on the audio, get the plan.

The same Free card also lists "Enhanced voice cloning", which at least one published review of the free tier disputes. Test cloning on the free account before you build a workflow around it.

If the audio is going anywhere commercial, that's the line: 👉 [Plus at $15 a month is the cheapest tier that grants commercial use](https://fish.audio/plan?fpr=updths).

## How to choose between the paid tiers

Strip out the feature lists and two numbers decide it: cost per minute and cost per seat.

Per minute of generation, using the prices on the page:

| Plan | Monthly billing | Yearly billing |
| --- | --- | --- |
| Plus | $0.075 | ≈ $0.055 |
| Pro | ≈ $0.062 | ≈ $0.046 |
| Max | $0.05 | ≈ $0.037 |

A solo creator publishing up to 200 minutes a month gets the cheapest working setup on Plus. Pro's advantage is not really the minute price, it's the ceiling: 1,620 minutes, 30,000-character runs and three seats. Max only makes sense when the work has to stay inside the web app at a scale Pro can't reach.

Seats are where the arithmetic gets less comfortable. Pro includes 3 seats, which works out to $25 per seat per month on yearly billing. Max includes 10 at $74.90 per seat. The pricing page publishes no seat add-on for either tier, so a team of four doesn't buy a fourth seat, it jumps from Pro at $75 a month to Max at $749. That is the single most expensive upgrade trigger on the page, and it's worth knowing before you hire.

👉 [Compare Pro and Max on the official pricing page](https://fish.audio/plan?fpr=updths) if you're near either ceiling.

## Subscription or API: the 1,000-minute comparison

The API is billed separately from any subscription, pay-as-you-go, no plan required. That makes the comparison direct: at $15 per million UTF-8 bytes on the s3-pro model, and with the documentation putting a million bytes at roughly 12 hours of English speech (about 180,000 words), you land near $0.0208 per minute.

| Monthly volume | Pro, billed yearly | s3-pro API |
| --- | --- | --- |
| 1,000 minutes | $75 | ≈ $20.80 |
| 6,000 minutes | Max, $749 | ≈ $124.80 |

At both volumes the API is the cheaper way to buy minutes. What the subscription fee actually pays for is the web app, the team seats, the private and professional voice slots, and Voice Design, which is included from Plus upward. If you can call an API, price the API first.

The catches are real though. You write the integration yourself. Pay-as-you-go runs at 5 concurrent requests, and requests over the limit come back as a 429, which means long-form jobs need queueing. Concurrency only rises with developer plans: 10 at $20 a month, 15 at $100, 50 at $500, with the monthly fee converted into credit of the same value. Topping up doesn't raise it.

There is a free API model, s3-pro-free, at $0 within fair-use limits, intended for prototyping. It comes without the time-to-first-audio, DPA or zero-data-retention guarantees the paid models carry, so it's for testing rather than production.

👉 [Check the developer pricing before you commit to a plan](https://fish.audio/developers/?fpr=updths).

## Two dates and one licence that affect API users

**December 31, 2026.** The s1 text-to-speech model and the transcribe-1 speech-to-text model retire. After that, s1 requests bill at s3-pro rates and transcribe-1 requests bill at transcribe-2-pro pricing of $0.16 per audio hour, down from $0.36. If you have s1 hard-coded anywhere, the price per call changes with no change on your side.

**November 12, 2026.** Drama 3's $10-per-million-byte launch price ended. The list price is now $50 per million bytes, five times the s3-pro rate. Useful to know if you were budgeting from an older review.

On licensing: Fish Audio publishes weights for some models on Hugging Face under its own licences, not open-source ones. The Drama 3 community licence from October 2026 permits some commercial use for organisations under $500k revenue but forbids running the model as a hosted TTS or voice-cloning service. Downloadable weights are not the same as a right to resell the output pipeline.

## Commercial use, clones and the voice library

A paid plan is necessary but not sufficient. Commercial use also requires that you hold the rights to the voice you clone and to the text you feed it. Cloning needs a clean reference of about 10 to 30 seconds according to the product page, with the FAQ quoting as little as 10 seconds and the homepage 15, and reviewers consistently note that a noise-free single take clones far more stably than a stitched one.

The community library holds more than 2 million voices, most uploaded by users. If you're publishing, check the licence attached to the voice you pick rather than assuming the library listing is a clearance; the library carries a "Licensed" filter for exactly this reason. Keep written consent on file for any real person's voice before a commercial release.

## What users and reviewers say

Trustpilot shows a TrustScore of 2.1 from 31 reviews on an unclaimed profile, with 74% one-star. Complaints cluster around refunds, billing, slow support (one reviewer reports 17 days without a response) and inconsistent output, plus a report that a published clone could not be edited or deleted. Positive reviews there single out long-form performance on the S2 model and one quick refund.

DIY AI, a review site that earns affiliate commissions, scores it 8.7/10 and places it second to ElevenLabs, crediting emotional range, clean-audio cloning and the developer API, while flagging weaker noise handling, inconsistent free-plan licensing wording and less developed enterprise controls.

For context, ElevenLabs Starter costs $6 a month for 30,000 credits, roughly 23 minutes of narration at around $0.26 per minute, and bundles dubbing, agents and music alongside more mature support. Fish Audio is substantially cheaper per minute and states minutes per plan directly. If you need a broad production suite rather than a voice engine, that trade is worth weighing.

## What to check before you pay

Two mechanical details decide whether the plan you pick matches the bill you get. Yearly billing is taken in one payment up front, not monthly, so $132, $900 or $8,988 leaves your account at once. And the 7-day money-back guarantee is printed on the Pro card only, shown with annual billing, which makes Pro the lowest-risk tier to commit to a year on.

Promotions on this page have moved around. Earlier listings included a half-price first year on annual plans around Black Friday; what the page shows today is the flat "3 months off when billed yearly". Don't budget on a discount you saw in an older review, and don't stockpile credits, because the monthly allowance resets whether you use it or not.

Final rules by situation: personal test or one short clip, stay on Free. Anything monetized or above 7 minutes, Plus at $15 monthly, then switch to $132 a year once you know 200 minutes holds. Past 200 minutes, or with a second or third person attached, Pro. Ten people or more than 1,620 app minutes, Max. Code and volume, the API at $15 per million bytes.

👉 [Pick your plan on the Fish Audio pricing page](https://fish.audio/plan?fpr=updths) and check the current tier limits against your own script length before checkout.
