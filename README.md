# Cheapest LLM API: What the Lowest Prices Actually Are, Why Your Bill Won't Match Them, and When a Router Beats Going Direct

Ask "what's the cheapest LLM API" and you'll get three different answers, all technically correct. The lowest raw token price tracked right now sits around $0.02 per million input tokens. The cheapest model that's actually strong enough for production work costs closer to $0.30. And the cheapest API *for your specific workload* might be none of the above, because caching, output volume, and retries change the math completely.

This piece sorts those three answers apart. First the plan options for the one tool in this article that sells anything, then the real price data, then the part most comparison pages skip: why the sticker price rarely matches the invoice.

A quick disclosure so there's no surprise later: the links to Vynaris in this article are affiliate links. I earn a commission if you sign up through them, at no extra cost to you. Everything else in here is information only — no purchase links for any other provider, because that's not what this article is for.

## Vynaris plans and pricing, in one table

If you already know you want a router that bills at the provider's list price plus a small fee, here's everything Vynaris currently sells. 👉 [Vynaris pricing page](https://vynaris.com/?via=i7m8f9h4)

| Plan | Price | What you get | Buy |
| --- | --- | --- | --- |
| Prepaid top-up | From $20, one-off | Credit never expires. Routing fee: 3% of usage until you hit $500 in a calendar month, then 1% | [Start with a top-up](https://vynaris.com/?via=i7m8f9h4) |
| S | $20/month | Adds $20 of API credit each month, rolls over unused credit | [Get the S plan](https://vynaris.com/?via=i7m8f9h4) |
| L | $50/month | Adds $50 of credit monthly, plus access to privately hosted reduced-refusal models and Monero payment (+20%) | [Get the L plan](https://vynaris.com/?via=i7m8f9h4) |
| XL | $150/month | Adds $150 of credit monthly, same hosted-model and Monero access as L | [Get the XL plan](https://vynaris.com/?via=i7m8f9h4) |

Details that apply across the board: no overages (requests stop when your balance hits zero), unused credit rolls over, and every routed request is billed against the model that actually served it, with the provider cost, the Vynaris fee, and the final charge shown in the response and the ledger. The hosted reduced-refusal models run at $1/$5 per million tokens (Qwen3.6-35B-A3B), $1/$7 (Qwen3.8-27B), $2/$11 (DeepSeek-V4-Flash), and $5/$20 (GLM-5.3), all with 128K context and no prompt or output retention. Those rates are deliberately premium — they're priced for guaranteed anonymity and data security, not for cost. If cheap is the goal, the routed models are where the value is.

## The lowest prices right now, by anyone's count

Different trackers use different filters, so take this as a survey rather than a single leaderboard. Before you commit to any of these, check the number against the provider's own pricing page on the day you sign up — these rates move monthly and some trackers refresh more reliably than others.

| Model | Input / 1M | Output / 1M | Notes |
| --- | --- | --- | --- |
| Carina 60B | $0.02 | $0.09 | Lowest paid generative rate on one December tracker (209 models, 40 providers) |
| Mistral Nemo | $0.029 | $0.03 | Lowest blended price among quality-filtered models; 131K context |
| Qwen3.7-Flash | $0.03 | $0.13 | Cheapest on Alibaba's own price list, but only for prompts up to 32K tokens; 32K–256K jumps to $0.10/$0.40 |
| Qwen4-35B-A3B | $0.06 | $0.36 | Cached input at $0.003/1M — the standout caching rate; Apache 2.0, 1M context, image and video input |
| Inkling 2 Mini | $0.075 | $0.30 | Lowest standard output rate tracked; Apache 2.0 open weights, 1M context |
| Gemini 2.5 Flash-Lite | $0.10 | $0.40 | Free tier exists (Google may use free-tier content for training) |
| Claude Haiku 5.5 | $0.10 | $0.50 | Tied with GPT-6 Luna as cheapest current-generation model from a major US lab; batch API halves both rates |
| GPT-6 Luna | $0.10 | $0.50 | Prompts over 272K tokens cost 2× input, 1.5× output |
| DeepSeek V4.1 Flash (1214) | $0.30 | $1.20 | Cheapest model scoring above 70 on quality benchmarks; 78.8 score; off-peak hours drop it to $0.15/$0.60 |

A few of these numbers deserve context before you anchor on them.

The sub-$0.03 models are tiny. Mistral Nemo is a 12B model; Carina 60B sits at the bottom of a list of 209 paid models. They're fine for classification, extraction, simple chat, and high-volume summarisation. They are not what you want for code review, long-document reasoning, or anything where a wrong answer costs more than the tokens.

The tiered pricing trap is real. Qwen3.7-Flash's headline $0.03/$0.13 only applies below 32K tokens — the moment your prompt crosses that line, you're paying more than three times the input rate. Claude Haiku 5.5's published rate is for prompts up to 100K; longer prompts cost $0.50/$2.50. Grok models double the price of the entire request at 200K tokens. Always find the price step for your actual prompt length.

And the "cheapest production-grade" answer, if you want one: DeepSeek V4.1 Flash 1214 at $0.30/$1.20, scoring 78.8 on the public benchmark index. If your bar is "good enough to ship," that's roughly where the floor is. The cheapest frontier-tier model (score 80+) tracked in December was GPT-6.1 Terra at $1.00/$5.00.

## Why the sticker price is not your bill

Here's the part that separates a cheap model from a cheap API bill, and it's where most per-token comparisons quietly fail.

**Output costs more than input, usually by a lot.** Across the budget models tracked in December, output rates ran 3× to 12.5× higher than input. A model with the lowest input price can lose to a slightly pricier rival that writes shorter answers — or that you don't have to call twice.

**Caching is the most under-used number in every comparison.** If your workload repeats prompts — RAG systems, agents, anything with a fixed system prompt — the cached-input rate is the number that matters. Qwen4-35B-A3B's cached read rate is $0.003 per million, 95% off its standard input rate. One tracked read-heavy workload dropped from $0.12 uncached to $0.0174 with 90% cache hits on Qwen, beating Inkling 2 Mini's $0.102. Filter your shortlist by cached price first if your prompts repeat.

**Batch mode halves most prices.** Claude Haiku 5.5 drops to $0.05/$0.25, GPT-6 Luna to the same, and several Qwen and Mistral models take 50% off for async work. If your job can wait hours instead of seconds, that's the cheapest lever available — bigger than most model choices.

**Retries multiply everything.** A model that needs two attempts on your prompts costs double its list price. That's why testing on a few hundred of your *own* requests beats trusting any leaderboard: one tracker's worked example put 1,000 daily summarisation jobs at about $1,440/month on Qwen4-35B-A3B versus roughly $180,000 on GPT-6.2 Astra — a 125× gap that no amount of prompt-tuning closes. But on a task where the cheap model fails 40% of the time and the expensive one fails 2%, the picture inverts.

**Quality-adjusted price is the number to actually optimize.** The cheapest completed task, not the cheapest token. One tracker's Score-per-dollar column exists for exactly this reason, and its cheapest-rate model (Carina 60B) is nowhere near the top of it.

## Where a router earns its fee

If you've read this far, you've probably noticed the practical problem: the right model depends on the request, and the right request-level choice changes weekly as prices move. Running classification on a $0.03 model, caching aggressively, escalating only hard calls to a $4/$20 flagship — that's the cost-optimal setup, and doing it manually means juggling keys from four providers and re-pricing your stack every month.

That's the case for Vynaris, and it's a fair one to state plainly:

- You call one OpenAI-compatible endpoint (`api.vynaris.com/v1`). Model `"auto"` lets the router pick; you can also name a specific model.
- Every request gets a receipt showing the requested model, the model that actually served it, the cost, and the direct-equivalent price. No silent substitution — the served model is always named.
- Billing is provider list price plus a 3% routing fee on your first $500 of monthly usage, then 1%. For heavy users that fee approaches 1%, which is cheap for not maintaining four provider accounts and a rate-monitoring script.
- No lock-in by construction: it's the standard Chat Completions wire format, so leaving is a one-line base-URL change. If the service ever shuts down, the published terms promise 90 days' notice and refunds of unused credit.
- The cheap-first pattern is the natural fit here: let routine traffic land on sub-$0.10 models and keep the flagships for the calls that need them. Vynaris's own example: a 10K-input/1K-output request costs $0.0015 on Claude Haiku 5.5 versus $0.06 on Opus 5.5 — 40× less on the calls where the flagship adds nothing.

Who should *not* use it, stated honestly:

- **You always call one specific model and buy direct anyway.** Direct provider pricing is list price with no fee. If you never route, the fee is pure overhead.
- **Compliance forbids third-party gateways.** Your traffic passes through Vynaris's servers. For some regulated workloads that's a non-starter regardless of the receipt transparency.
- **You need a vendor with a track record.** This is an early-stage product. Its homepage savings figures are the vendor's own, and live routing statistics haven't been published yet. If your risk tolerance requires a decade-old vendor, go direct.

## A practical playbook for keeping the bill down

Whatever you end up buying through, the sequence that actually cuts costs:

1. **Measure before choosing.** Log token counts on a few hundred real requests — it's an afternoon, not a research project. Monthly cost = standard input × rate + cached input × cache rate + output × rate, across every call.
2. **Split by workload, not by app.** Classification and extraction: sub-$0.05 models. Cached agents and RAG: sort by cached-input price (Qwen4-35B-A3B's $0.003 is the benchmark to beat). Output-heavy drafting: Inkling 2 Mini at $0.30 output. Coding: Qwen3 Coder 30B at $0.15/$0.60 is the cheapest code-specific model; DeepSeek V4 Pro (0813) at $1.32/$3.96 posted 96.4% on SWE-bench Verified with open weights.
3. **Use batch for anything that can wait.** A flat 50% off on most providers is the single largest reliable discount in the market.
4. **Escalate only the failures.** Run the cheap model, send whatever fails your acceptance test to the flagship. Two calls on a $0.06-input model still cost less than one on a $8/$40 frontier model, and the flagship only sees the hard 5%.
5. **Re-check prices monthly.** December 2026 alone saw five dated billing changes on one tracker's log, a launch with a 30% price cut, and a batch of retirements. A rate you priced three weeks ago may already be stale.

## The short version

The cheapest LLM API by list price is a sub-$0.03 model you probably shouldn't run your business on. The cheapest API for your workload is whichever model handles *your* token mix — weighted for caching, output volume, and retries — at the lowest total. And the cheapest setup overall usually isn't one model at all: it's cheap models for the routine 95% and a flagship for the rest.

If you want that mix without maintaining it by hand, 👉 [Vynaris](https://vynaris.com/?via=i7m8f9h4) prices every request at the provider's own list rate plus a small routing fee, names the model that served each call, and won't bill you past your prepaid balance. Start with a $20 top-up and see what your real traffic costs before committing to a monthly plan — if the router doesn't route you anywhere cheaper than direct, you've learned that for twenty dollars, which is a better outcome than guessing.
