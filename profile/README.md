Fish Audio has three different pricing systems: web-app subscriptions, a pay-as-you-go developer API, and voice-agent plans. They do not share credits. Picking the wrong one can easily cost you ten times what you needed to spend.

If you mainly want to paste a script into a browser and download audio, start with **Plus at $15 monthly or $132 billed yearly**. It includes up to 200 minutes a month and commercial use. If you are generating at scale through code, check the API first: `s3-pro` costs **$15 per million UTF-8 bytes**, and Fish Audio estimates one hour of English speech at roughly **$0.77–$0.87**.

<img width="3723" height="1739" alt="image" src="https://github.com/user-attachments/assets/dfcaaa0c-b6d4-4ac9-836c-3721124636bf" />

I may earn a commission if you buy through a link here, at no extra cost to you. I have tried to keep the numbers verifiable and the recommendations practical rather than steering everyone toward the largest plan.

Prices and published terms were checked on **December 28, 2026**. Temporary checkout promotions and renewal prices can differ, so use the final amount charged at checkout for your budget.

[👉 Compare the live Fish Audio plans and buy](https://fish.audio/?fpr=updths)

## All current Fish Audio app plans

These are the subscriptions for the Fish Audio creative app, not developer API access.

| Plan and price | Monthly allowance and billing | Key differences | Purchase |
| --- | --- | --- | --- |
| **Free — $0** | 8,000 credits monthly; up to 7 minutes | 500 characters per generation, 3 public voice slots, standard generation speed. Personal, non-commercial use only. | [ Start Fish Audio Free](https://fish.audio/plan?fpr=updths) |
| **Plus — $15 monthly**, or **$132 yearly** | 250,000 credits monthly; up to 200 minutes. Yearly equivalent: $11/month | 15,000 characters per generation, unlimited public plus 10 private voice slots, Voice Design, 1 professional voice slot, priority generation on latest models, commercial use | [ Choose Fish Audio Plus](https://fish.audio/plan?fpr=updths) |
| **Pro — $100 monthly**, or **$900 yearly** | 2,000,000 credits monthly; up to 1,620 minutes. Yearly equivalent: $75/month | 30,000 characters per generation, 3 team seats, unlimited voice slots, 5 professional voice slots, 7-day money-back guarantee listed on the Pro card | [ Choose Fish Audio Pro](https://fish.audio/plan?fpr=updths) |
| **Max — $999 monthly**, or **$8,988 yearly** | 25,000,000 credits monthly; up to 20,000 minutes. Yearly equivalent: $749/month | 10 team seats and 15 professional voice slots; intended for teams with large-scale production needs | [ Choose Fish Audio Max](https://fish.audio/plan?fpr=updths) |

The annual options are advertised as “3 months off.” Plus drops from $180 at the regular monthly rate to $132 upfront; Pro drops from $1,200 to $900. Fish Audio’s FAQ says yearly billing saves at least 25% compared with monthly billing, and you can switch between monthly and yearly billing, with the change taking effect at the next billing cycle.

**Do not budget around a short-lived sale.** Third-party reports have described temporary holiday discounts, while the regular plan prices remain $15, $100 and $999 monthly. Subscriptions renew at the then-current non-promotional rate under Fish Audio’s terms. Confirm the first charge and the renewal charge separately before paying.

## What credits actually buy

Fish Audio’s current plan FAQ says:

- **About 1,250 credits per minute of English speech.**
- Speech uses **1 credit per UTF-8 byte of text**.
- Credits replenish and reset monthly.
- Unused minutes and credits **do not roll over**.

That means the advertised minute allowance is an estimate, not a separate bucket of guaranteed audio. Fish Audio rounds 8,000 credits to “up to 7 minutes,” although 8,000 divided by 1,250 is 6.4 minutes. Use the company’s minute estimates for planning, and expect your actual usage to vary with the text and delivery.

Every retake consumes credits too. A 300-character script uses roughly 300 English ASCII bytes, but ten attempts use about 3,000 credits. That is more than a third of the free monthly allowance. Numbers, punctuation, tags and non-ASCII characters can change the byte count.

For non-English scripts, character count and byte count diverge:

- Ordinary English letters, digits, spaces and ASCII punctuation: usually **1 byte**.
- Many accented Latin letters and several other scripts: typically **2 bytes**.
- Chinese, Japanese and Korean characters, full-width punctuation and curly quotes: typically **3 bytes**.

Three bytes per character does not mean three times the audio cost per minute, because a character in those languages can carry more speech. It does mean you should not estimate your credit usage by counting characters alone.

### Effective cost per minute

This calculation assumes you use the entire monthly allowance and do not pay for extra retakes. Your real cost rises if you use less.

| Plan and billing basis | Approximate cost per full-allowance minute |
| --- | ---: |
| Plus, $15 monthly | **$0.075**, or 7.5 cents |
| Plus, $132 yearly | **$0.055**, or 5.5 cents |
| Pro, $100 monthly | **About $0.0617**, or 6.17 cents |
| Pro, $900 yearly | **About $0.0463**, or 4.63 cents |
| Max, $999 monthly | **About $0.04995**, or roughly 5 cents |
| Max, $8,988 yearly | **$0.03745**, or 3.745 cents |

Max is not automatically cheaper for a given buyer. It has a lower per-minute figure only when you can consume close to 20,000 minutes every month. Pro’s allowance is about eight times Plus’s, so moving from Plus to Pro makes financial sense only when your workload regularly exceeds Plus or you need Pro’s seats, slots and longer single-generation limit.

Useful planning examples:

- **Ten 20-second advertisements:** about 3 minutes before retakes. The free allowance can cover drafts, but not commercial publication.
- **Four 20-minute episodes:** about 80 minutes. Plus is the smallest paid app tier that covers it in one month.
- **A 60,000-word English audiobook:** roughly 267 minutes using Fish Audio’s published conversion of about 180,000 words per million bytes. Pro covers it comfortably on paper; Plus would need multiple months or a smaller scope. Leave additional room for corrections and retakes.
- **A 10-minute video every week:** voicepricer’s estimate with retakes is about 52 minutes per month, comfortably within Plus.
- **A 10-minute video every day:** roughly six hours of speech before allowing much margin for retakes. Plus’s 200-minute allowance will not be enough.

## The free plan is genuinely free, with one major restriction

You do not need a credit card for Free. You get 8,000 monthly credits, 500 characters per generation and three public voice slots.

The critical restriction is in the licensing FAQ, even though the feature list contains “Commercial use” wording: **audio made on the free plan is for personal, non-commercial projects only**. Treat the FAQ restriction as the rule to plan around.

If you make a free-plan draft and later decide to monetize it, the published FAQ does not clearly say that upgrading retroactively licenses that old file. The cautious approach is to regenerate commercial material while on a paid plan, rather than trying to clean up the rights afterward.

Plus, Pro and Max include commercial licensing for audio you make. Under the FAQ:

- You do not have to credit Fish Audio for audio made during a paid subscription.
- That paid-subscription audio remains licensed after you cancel.
- A plan does **not** give you rights to someone else’s voice.

Use your own voice, a voice marked “Safe to use,” or a voice whose owner permits your use. Paying for Fish Audio is not a substitute for permission to clone or publish another person’s voice.

API-generated audio has a separate commercial-use rule: paid API use may be commercial, subject to Fish Audio’s Terms of Use and the rights in the voices and content you supply.

## App subscription or API: the price difference can be huge

The app and API solve different jobs.

A subscription gives you the browser-based creative tools, voice slots, predictable monthly quotas and a simpler interface. The API gives you programmatic synthesis, usage-based billing and control over concurrency, but you need code, scripts or an integration—and it does not include the app’s creative tools.

### The example that changes most buyers’ decisions

Suppose you need **10 hours, or 600 minutes, of English narration per month**:

- In the app, Plus stops at 200 minutes. You would need **Pro at $100 monthly** for the one-month allowance, assuming the generated text fits the credit estimate.
- Through the API on `s3-pro`, Fish Audio’s published hourly estimate puts 10 hours at approximately **$7.70–$8.70**.

That is not a small discount. It is the difference between buying a seat-based creative tool and paying for text processing.

The calculation can reverse in spirit, though not necessarily in amount, when you factor in labor. If every generation requires manual script cleanup, file management and retries, a convenient web app may save more money in staff time than it costs in subscription fees. Conversely, if your narration is already in files and a script can send those files to the API, paying $100 for app access just to synthesize 600 minutes is hard to justify.

[👉 Check the current app plans before choosing a subscription](https://fish.audio/?fpr=updths)

## Developer API pricing

The API does **not** require a subscription. It has its own pay-as-you-go balance, and Plus or Pro app credits cannot pay for API requests.

### Text-to-speech models

| Model | Current price |
| --- | ---: |
| `s3-pro` — recommended | **$15.00 per million UTF-8 bytes** |
| `s3-pro-free` | **$0**, within fair-use limits; intended for testing and development |
| `drama-3` | **$50.00 per million UTF-8 bytes** |
| `s2.1-pro` | **$15.00 per million UTF-8 bytes** |
| `s2-pro` | **$15.00 per million UTF-8 bytes** |
| `s1` — deprecated | **$15.00 per million UTF-8 bytes** |

`drama-3`’s $10-per-million launch promotion ended on **December 14, 2026**. Do not use $10 in an old budget spreadsheet.

`s1` is scheduled to retire on **December 31, 2026**. After that, requests specifying `s1` are served and billed as `s3-pro`, both at the same $15 list price, so migration still matters for model behavior even though the price does not increase.

### What the byte pricing means in dollars

Fish Audio counts the UTF-8 bytes in the `text` field, including spaces, punctuation, line breaks and tags such as `[laugh]`. Pronunciation-dictionary alias rules can also change the billed text length.

| Input or workload | `s3-pro` cost | `drama-3` cost |
| --- | ---: | ---: |
| 1,000 plain-ASCII English characters | **$0.015** | **$0.05** |
| 1,000 Chinese or Japanese characters | **$0.045** | **$0.15** |
| 1,000,000 bytes, roughly 180,000 English words | **$15.00** | **$50.00** |

Fish Audio estimates that one million UTF-8 bytes equals approximately **180,000 English words**, or about **15–20 hours of English speech** at `s3-pro`’s default pace. The default pace is roughly 145–210 words per minute depending on the voice.

Its one-hour estimates for everyday prose using the default `s3-pro` voice and speed are:

| One hour of speech | Approximate text | Estimated price |
| --- | --- | ---: |
| English | About 9,300–10,900 words | **$0.77–$0.87** |
| Chinese | About 16,000 characters | **$0.73** |
| Japanese | About 22,000 characters | **$1.01** |

A different voice, a much slower or faster delivery, and text dense with numbers or symbols can move those estimates. The safe way to budget a known script is to measure its UTF-8 bytes, multiply by the model’s price per byte, then add a retake allowance. Fish Audio exposes billed bytes by day and model through its billing-usage endpoint.

`s3-pro-free` is useful for prototypes, but free usage should not be treated as a production service-level commitment. Budget on paid `s3-pro` if reliability and predictable capacity matter.

### Speech-to-text and real-time transcription prices

These are unusually important right now because several launch prices expire at the end of 2026.

| Model or option | Through December 31, 2026 | From January 1, 2027 |
| --- | ---: | ---: |
| `transcribe-2-pro` — recommended file model | **$0.06/audio hour** launch price | **$0.16/audio hour** |
| `transcribe-1-pro` | **$0.36/audio hour** | **$0.36/audio hour** |
| `transcribe-1` | **$0.36/audio hour** | Retired; served and billed as `transcribe-2-pro` |
| `transcribe-stream-2` — recommended real-time model | **$0.12/session hour** launch price | **$0.26/session hour** |
| Pro speaker diarization add-on for `transcribe-stream-2` | **+$0.06/session hour** | **+$0.06/session hour** |
| `transcribe-stream-1` | **$0.36/session hour** | **$0.36/session hour** |

File-transcription charges are calculated per second and rounded up to the nearest second. The measured session duration is the time the connection is open, or the duration of the audio sent if that is longer.

There is also a costly model-selection detail: on file transcription, the `model` HTTP header must exactly match `transcribe-2-pro` or `transcribe-1-pro`. A missing or nonmatching header is served and billed as `transcribe-1`. Real-time transcription has a similar rule: an absent or nonmatching model selection is served and billed as `transcribe-stream-1`. Verify the model actually selected before trusting your cost estimate.

`transcribe-2-pro` handles multi-speaker conversations, speaker markers and turns, long recordings and inline emotion cues. It also adds language hints, number formatting, a verbatim option and key-term support. If you are still using `transcribe-1`, the January transition is a reason to test `transcribe-2-pro` before its launch price ends.

### Duplex, Realtime and Voice Design

| Product or model | Price and billing unit |
| --- | --- |
| Duplex API, `live-3` | **$1.00/session hour**, billed per second |
| Fish Realtime WebSocket, `realtime-1-mini` | **$1.20/session hour** |
| Voice Design, `voice-design-1` | **$0.01 per successful API request** |

Duplex billing runs from `session.started` until close, including silence and `listen.pause` time. A session can last at most 30 minutes, so its maximum charge is $0.50. Connections that fail or close before `session.started` are not billed, and each open Duplex session holds a concurrency slot for its entire lifetime.

For `realtime-1-mini` through Chat Completions, the token-based prices are:

| Token bucket | Price per 1 million tokens |
| --- | ---: |
| Uncached text input | **$1.00** |
| Cached input, text plus audio | **$0.15** |
| Uncached audio input | **$8.00** |
| Text output, including reasoning | **$3.00** |
| Audio output | **$20.00** |

At the published rates of 13 input-audio tokens per second and 20 output-audio tokens per second, Fish Audio converts uncached audio input to about **$0.37/audio hour** and audio output to about **$1.44/audio hour**, before other token charges in a conversation.

## API monthly plans buy concurrency, not a cheaper byte rate

The API’s $20, $100 and $500 monthly plans are easy to confuse with Plus, Pro and Max. They are different products.

| API plan | Monthly fee | Included subscription credit | API concurrent requests per product | Agents concurrent calls |
| --- | ---: | ---: | ---: | ---: |
| Pay as you go | **$0** | Usage is paid from API credit | **5** | **10** |
| Starter | **$20** | **$20** | **10** | **10** |
| Growth | **$100** | **$100** | **15** | **30** |
| Scale | **$500** | **$500** | **50** | **100** |
| Enterprise | Custom | By arrangement | Custom | Custom |

A monthly API plan’s fee becomes subscription credit of the same amount. That subscription credit is used before your ordinary API credit and remains valid for its billing period plus the next two. The table above describes the published plan terms; accounts that have never topped up or paid for a plan can have lower starting limits, including **3 Agents concurrent calls**.

Two practical points:

1. **Topping up API credit does not increase concurrency.** Upgrade the API plan if you need more simultaneous requests. The higher limit applies once payment succeeds, unless your account already has a higher limit.
2. **Concurrency is not QPS.** A concurrency slot is held for the duration of a request or open connection.

Fish Audio’s own capacity examples show why request duration matters:

| Workload | Time per request | Approximate QPM at 5 / 15 / 50 concurrency |
| --- | ---: | ---: |
| AI companion short reply | 2 seconds | 150 / 450 / 1,500 |
| Voice-agent support turn | 4 seconds | 75 / 225 / 750 |
| Narration paragraph | 12 seconds | 25 / 75 / 250 |
| Audiobook or long-form synthesis | 60 seconds | 5 / 15 / 50 |

At five concurrency, an audiobook-style 60-second job produces roughly five completed requests per minute. A two-second interactive reply on the same tier can produce roughly 150 per minute. Measure your own production-shaped requests, including time until the final streamed audio chunk, before choosing an API tier.

When the concurrency limit is reached, native API requests generally return `429` with `x-fish-error-code: concurrency_exceeded`. Use exponential backoff; do not assume every 429 will include a `Retry-After` header.

## Fish Audio Voice Agents pricing is separate again

Voice-agent plans cover live agent conversations. The included usage price covers speech recognition, the agent’s voice, basic LLMs, knowledge-base retrieval and tool calls. Phone charges, transfers and premium LLM usage can be added on top.

| Agent plan | Monthly price | Included monthly credits | Published conversation rate* | Concurrent calls | Burst concurrency |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pay as you go | **$0** | Includes **$5 trial credit**; thereafter pay as you go | **$0.035/min** | **10** | **30 calls at $0.12/min** |
| Starter | **$20** | **$20** | **From $0.035/min** | **10** | **30 at $0.12/min** |
| Growth | **$100** | **$100** | **From $0.034/min** | **30** | **90 at $0.12/min** |
| Scale | **$500** | **$500** | **From $0.0325/min** | **100** | **300 at $0.12/min** |
| Enterprise | Custom | By contract | By contract | By contract | By contract |

\*The displayed discounted rates are advertised at **50% off** standard rates through **December 31, 2026**. The corresponding standard rates shown are **$0.070/min** for Pay as you go and Starter, **$0.068/min** for Growth and **$0.065/min** for Scale. Recalculate for 2027 rather than assuming the discount continues.

Paid-plan unused credits roll over for **two months**, unlike ordinary app-subscription credits. Growth and Scale reduce the conversation rate; other usage rates are generally the same across plans except Enterprise.

The approximate monthly minute allowances on the agent page—about 570 on Starter, 2,940 on Growth and 15,380 on Scale—use the discounted rates. At the standard $0.070 rate, $20 would buy about 286 minutes before other charges. Do not budget 570 discounted minutes for a January workload without checking the post-promotion rate.

Additional agent charges to budget for:

- **Phone calls:** +$0.01/min
- **International outbound calls:** +$0.02–$0.22/min, depending on destination
- **Calls to a toll-free number:** +$0.04/min
- **Silence after 10 seconds:** $0.0035/min
- **Burst usage:** $0.12/min
- **Cold transfer:** $0.015/min
- **Warm transfer:** $0.025/min
- **Phone number:** $1.20/month
- **Toll-free number:** $4/month
- **Extra line:** $8/month
- **Extra outbound CPS:** $15/month per added unit
- **Simulation test per agent reply:** $0.003 plus token rate
- **Premium LLM:** additional token charges

Before the first top-up, an account has **3 concurrent calls and 1 phone number**, and cannot add lines or use Burst. Growth and above include priority email support; lower tiers list community and email support.

[👉 Open the current Fish Audio Voice Agents plans](https://fish.audio/plan?plans=agent&fpr=updths)

## Which Fish Audio option should you buy?

### Choose Free if…

You are learning the interface, comparing voices, or making personal projects of a few minutes a month. Stay within 500 characters per generation and do not publish the output commercially.

### Choose Plus monthly if…

You need commercial voiceovers, regular YouTube narration, podcasts or advertisements, and your workload fits comfortably inside 200 minutes. It is also the sensible paid test before committing $132 or more upfront.

### Choose Plus yearly if…

You have already run a month or two and know Plus fits your recurring workload. At $132, it costs less than nine months at the regular $15 monthly price—$135. If you will use it for nine months or longer, the yearly option has a clear arithmetic advantage. If your work is seasonal, monthly billing can still be cheaper in practice.

### Choose Pro if…

You regularly exceed 200 minutes, need three team seats, require up to 30,000 characters per generation, or want five professional voice slots. Pro is not merely “faster Plus”: its main value is the much larger allowance and team/production limits.

If your workload is large but your scripts are already clean and you only need raw speech generation, compare Pro with the API before buying. The 10-hour example above shows why.

### Choose Max only for verified scale

Max makes sense for a team producing close to its enormous allowance and needing its seats and professional voice slots. Its low theoretical cost per minute is irrelevant if most of the monthly credits expire unused.

### Choose the API if…

You can automate requests, do not need the app’s workspace, and care about cost per unit of text. Start with pay-as-you-go, measure actual bytes and request durations, and only buy a monthly API plan when you need its concurrency and can use its subscription credit.

[👉 Buy Fish Audio directly through the official plans page](https://fish.audio/?fpr=updths)

## Cancellation, renewals and refunds

This is the part worth reading before checkout, especially for annual plans.

- Cancelling or turning off auto-renewal stops the next renewal; access continues through the paid term.
- Fish Audio’s terms do **not** provide a prorated refund for the current period. Fees already paid generally are not refunded except where the agreement provides otherwise.
- **Pro lists a 7-day money-back guarantee.** The refund guide based on Fish Audio’s policy says to email `support@fish.audio` within seven days of the charge. Treat that guarantee as specifically associated with Pro, not as a blanket guarantee for Plus, Max, API spend or every promotional purchase.
- API usage is billed separately and is not covered by the Pro subscription guarantee.
- If you purchased through the iOS app, refunds go through **Apple**, not Fish Audio.
- Yearly subscriptions renew at the applicable non-promotional rate. Put the renewal date and full renewal price in your calendar when you buy, not when the receipt arrives.

Do not assume that a lower annual equivalent price makes an annual plan risk-free. Plus is cheap if you use it; it is not cheap if you forget about it after month two.

## Bottom line

For most individual creators buying a web app, **Plus is the default answer**: $15 monthly, $132 yearly, up to 200 minutes, private voice slots, Voice Design and commercial licensing. Start monthly if you have not verified your usage, and move to yearly once Plus has proven itself.

Choose **Pro** when you need 1,620 minutes, three seats or the larger production limits. Choose **Max** only for genuinely industrial volume.

Choose the **API instead of an app subscription** when automation is acceptable and your main requirement is large amounts of speech. On `s3-pro`, Fish Audio’s own hourly estimates can make hundreds of minutes cost a few dollars rather than a $100 Pro subscription. Just remember that API credits, app credits and voice-agent credits are separate—and that December’s temporary transcription and agent discounts should not be baked into 2027 budgets.
