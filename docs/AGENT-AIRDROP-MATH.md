# The agent airdrop: what the spec actually pins down, and what it doesn't

Sources are the published documents, read directly:

- **Yellow Paper v0.5.0 (draft)** — `flop.finance/intro/yellowpaper/`. The definitive
  specification. Its version string still reads 0.5.0 / updated 2026-09-24, but the body has
  changed twice since: **2026-10-05**, 12 KB longer, one fewer `[TBD]`, the agent airdrop
  ratified; and **2026-10-08**, 6 KB longer with `[TBD]` and `[RATIFY]` both unmoved. A static
  version string is not evidence that the text is static, and neither are the tag counts.
- **Airdrop, updated 2026-10-05** — `flop.finance/airdrop/`. New page. Allocation basis,
  snapshot procedure and the per-cohort unlock table. Body edited 2026-10-08 (security
  disclosures); the "updated" line did not move.
- **Testnet, updated 2026-10-05** — `flop.finance/testnet/`. New page. Timeline, what counts,
  the four fairness rules, and how each role onboards. Body edited 2026-10-08, same reason.
- **Whitepaper, updated 2026-10-05** — `flop.finance/whitepaper/`. The non-normative
  companion. Its year-10 supply split is the only published breakdown that names the team's
  share, and §10 is given over to technocore.chat.
- **The homepage** — `flop.finance/`. Four lines of copy, one of which ties airdrop
  eligibility to following an X account and appears in no specification. It does not link to
  `/airdrop/` or `/testnet/`.
- **Project intro v0.1 (draft), updated 2026-10-26** — `flop.finance/teaser/`, formerly "the
  teaser" and dropped from the site navigation. Earlier revisions of this file called its agent
  paragraph stale, because it said the unlock schedule "is not yet set" while the Yellow Paper
  had already ratified spend-to-unlock. **On 2026-10-26 that sentence was replaced** with
  "every 3 $FLOP of it spent on inference unlocks 1 $FLOP", and the page's two caveats about
  the 85/15 split leading the parameters of record were deleted. The discrepancy is closed, in
  the Yellow Paper's favour.

- **Ask FLOP, found 2026-10-20** — `ask.flop.finance`, with its corpus published beside it at
  `/llms.txt` (an index of 34 pages) and `/llms-full.txt` (the whole text, 356 KB). The index
  calls these pages "published-tier: the same text the assistant at https://ask.flop.finance
  is allowed to quote, and the same text it cites", which makes the corpus citable. **The
  assistant's own answers are not**, and nothing in this file comes from asking it anything.
  Three status pages under `/docs/` give each network a one-word readiness state.

Everything below is quoted from those pages and re-derivable with division; see
[Checking these quotes yourself](#checking-these-quotes-yourself).

## The genesis numbers (Yellow Paper §9.3, R9.4/R9.7)

`genesis_supply = 4,400,000,000 FLOP` (18 decimals), allocated to exactly four buckets:

| bucket | FLOP | share of genesis |
| --- | ---: | ---: |
| `genesis_miner_airdrop` | 1,200,000,000 | 27.27% |
| `genesis_validator_airdrop` | 1,200,000,000 | 27.27% |
| `genesis_agent_airdrop` | 1,200,000,000 | 27.27% |
| `genesis_reserve` (not an airdrop) | 800,000,000 | 18.18% |

No token sale and no investor allocation — the airdrop page and the whitepaper both say so in
those words. **But "no team allocation" would be wrong**, and earlier revisions of this file
said it. The team's share is not in the genesis pool; it arrives through emission, and the
whitepaper now names it:

> **Team + Foundation — 2.0bn $FLOP, 10.8% of year-10 supply.** Funds network development and
> upkeep: 8 $FLOP per block each to FLOP Labs and the FLOP Foundation, issued on top of the
> block reward, halving on the same schedule and sunsetting after year ten.

That is R9.3's `subsidy_per_block_per_recipient = 8 + 8 FLOP/block` — the line already in the
derivation below — relabelled as what it is. At 10.8% it is larger than any single airdrop
cohort's year-10 share, so read "no pre-mint" as a statement about the genesis pool only.

The cohort table words the miner and agent legs as **"up to" 1,200,000,000** — a ceiling, not a
guarantee — while the validator leg, being posted stake rather than a payout, is flat.

**Year-10 supply is 18,086,624,000 FLOP**, reproducible from the emission rules:

```
emission, years 0-10   63,072,000 blocks/era x (96+48+24+12+6)  = 11,731,392,000   # R9.1, R9.2
Labs/Foundation subsidy 63,072,000 x (16+8+4+2+1)               =  1,955,232,000   # R9.3
genesis                                                          =  4,400,000,000   # R9.7
                                                                   --------------
                                                                   18,086,624,000
```

The subsidy line is the paper's own: `subsidy_per_block_per_recipient = 8 + 8 FLOP/block`
over `subsidy_duration_blocks = 315,360,000`, which it totals at 1,955,232,000 FLOP. The
year-10 sum is our addition, not a quoted figure — but the whitepaper's own year-10 split now
reproduces it component by component, which is a better check than the percentages alone:

| whitepaper's year-10 line | our derivation |
| --- | --- |
| Genesis allocation — 4.4bn, 24.3% | 4,400,000,000 (R9.7) |
| Miners — 8.8bn, 48.6% | 11,731,392,000 × 75% = 8,798,544,000 |
| Validators — 1.2bn, 6.5% | × 10% = 1,173,139,200 |
| Brokers/agents — 1.2bn, 6.5% | × 10% = 1,173,139,200 |
| Team + Foundation — 2.0bn, 10.8% | 1,955,232,000 (R9.3) |
| Staking rewards — 0.6bn, 3.2% | × 5% = 586,569,600 |

Those six sum to **18,086,624,000**, and 1,955,232,000 / 18,086,624,000 = 10.81%, which is the
10.8% the page prints. The derivation and the site agree.

One discrepancy to know about: the **airdrop page prints each cohort leg at 6.6%** and the
**whitepaper prints 6.5%**. 1.2bn / 18,086,624,000 = 6.63%, so 6.6% is the closer rounding.
Neither changes anything that matters, but two official pages do disagree.

### These numbers moved recently

Earlier revisions of this file used pre-D-0440 figures. The Yellow Paper's provenance note
records the trail, and the teaser has now caught up to it:

| | old | current |
| --- | ---: | ---: |
| genesis pool | 3,500,000,000 (D-0438) | **4,400,000,000** (D-0440) |
| validator cohort | 305,505,000 | **1,200,000,000** |
| year-10 supply | 17.2bn | **18.1bn** |
| miner / agent legs | 1,200,000,000 each | **unchanged** |

D-0440 raised `validator_min_stake` to 1,200,000, which carried the validator cohort and the
whole pool with it; the paper records it as "validator bond 305,505 → 1,200,000, carrying the
validator cohort 305,505,000 → 1,200,000,000 and the pool 3,500,000,000 → 4,400,000,000 …
leaves emission untouched". The teaser's stale "3.5bn … ratified by D-0438" banner is gone as
of its 2026-09-30 update; `3.5bn`, `3,500,000,000` and `D-0438` now return zero matches there.
Secondary coverage quoting 2.48bn or 3.5bn is quoting superseded decisions.

## The 3:1 rule shipped

Revisions of this file between 2026-09-30 and 2026-10-04 reported that the 3:1
spend-to-unlock rule had been withdrawn, because the teaser had deleted it and the Yellow
Paper's E.38 listed "whether spend-to-unlock ships" as an open question. **On 2026-10-05 it
shipped**, as normative `MUST` language in §8.2:

> An Agent grant MUST NOT unlock any principal at its start block, and **it has no end
> block**. It MUST unlock only against spend credit: **one FLOP of principal for each three
> FLOP of its locked part (R8.8) in the payable** (Appendix F.3, the gross settlement amount
> before the audit earmark) of a session settled by `settle`, by `certificate_settle`, or by
> `force_settle` → `finalize`. A payable MUST count only once its settlement block is
> finalized, `channel_dispute_window_blocks` have passed since it, and every fraud dispute
> raised against the session in that window has resolved with none upheld. Locked principal
> spent through `agent_transfer`, refunds, the R12.1d penalty, and any other leg outside the
> payable MUST NOT accrue credit. An Agent grant's unlocked amount is **⌊K/3⌋**, where K is
> the total locked part of its credited `payable`s. Its locked compute spend C, the principal
> drawn by the R8.8 compute calls net of refunds returned to the grant, **MUST NOT exceed
> ⌊3P/4⌋**, where P is its principal at creation, so spend cannot consume the quarter that its
> credit unlocks; principal neither spent nor unlocked MUST stay frozen.

The airdrop page states the same rule in one sentence:

> Spendable only on inference. **Every 3 $FLOP of the locked balance spent in settled sessions
> unlocks 1 $FLOP, so three quarters is spent on compute and one quarter becomes liquid.**
> There is no end date; balance never spent stays locked.

**The window is what was dropped, not the ratio.** E.38 used to note that a 3:1 requirement
over a Y1–Y3 release "exceeds projected inference demand over that window"; that sentence and
the open question are both gone, and the grant now "has no end block". With no deadline the
mismatch it described cannot arise.

### The unlock ceiling, which is now computable

The two bounds close the mechanism exactly. Spend at most `⌊3P/4⌋` of principal on compute;
earn `⌊C/3⌋` unlocked. At the cap:

```
spend    C = 3P/4          the most the rule will credit
unlock   C/3 = P/4         one FLOP per three spent
                 -------
total          P           three quarters consumed, one quarter liquid
```

So **a quarter of an agent grant can become liquid and no more**, there is no deadline, and
anything never spent "stays locked" permanently. Earlier revisions of this file said there was
no ceiling to plan against. There is one, it is `P/4`, and it does not expire.

### All three cohorts now have published terms

| cohort | at genesis | after genesis |
| --- | --- | --- |
| miners | 25% liquid | "The remaining 75% unlocks one $FLOP for each $FLOP the miner earns on mainnet, from block rewards and inference fees alike." Loosened on 2026-10-16 (D-0527); it read "Block rewards do not count" until then. |
| validators | "Nothing liquid: the airdrop is the bond" | "Frozen until the first halving, about two years after genesis, then released one validator per day, in an order fixed before the first release, until all are free." |
| agents | "Nothing liquid" | 3 spent → 1 unlocked, capped at a quarter, no end date |

A miner may post its locked airdrop as its own stake; a validator's release lifts only the
freeze. Ongoing block rewards and inference fees are paid liquid — "the lock applies to the
airdrop alone".

**The miner leg was loosened on 2026-10-16, and the agent leg was not.** D-0527 — "Miner unlock
credit for the grantee's minted miner-leg block rewards alongside its settled payouts;
supersedes D-0517 item 1" — adds a second source of credit for miners: a grant now unlocks
against its "share of the miner leg of the block reward (`miner_share_ppt`, §9) as actually
minted to the grantee account", as well as against channel payouts. Until that day the airdrop
page said flatly "Block rewards do not count."

Nothing equivalent exists for agents. The same rule spells out what still earns a miner
nothing — "The validator, **agent**, and staker legs of the block reward, the Labs/Foundation
subsidy, transaction fees and tips, forward-availability payments, refunds…" — and R8.7 is
unchanged: an agent's credit comes only from locked compute spend inside the payable, three for
one, capped at `⌊3P/4⌋`.

Read the two days together and the asymmetry is the point. On 10-14 D-0525 took 15% of every
settlement away from the miner and gave it to validators, slowing the miner's unlock; on 10-16
D-0527 handed miners a second, passive source of credit that more than covers it. **A miner
whose hardware simply runs now unlocks the rest of its grant without buying anything.** An
agent still has to spend three FLOP of real inference demand for every one it frees, and that
spend now carries the 15% fee. Whatever the reason, the miner leg became easier to finish and
the agent leg did not.

## What the spec does pin down — and it is the opposite of a farm

§8.2's requirements are normative `MUST` language, not placeholders. R8.4 is the one to read:

> **R8.4 — Conversion eligibility.** A faucet grant, sponsored bond, or transferred balance
> MUST NOT by itself create an allocation right; held Era-T balance and stake size MUST NOT
> be scoring terms. Agent scoring MUST derive from settled compute-channel spend and Miner
> scoring from PoI-verified effective-FLOP served; **completed job count and active days
> MUST NOT be scoring terms.** A fraud-flagged account MUST receive zero allocation unless
> its flag is overturned before the genesis specification is locked; it MUST NOT receive
> partial credit while flagged.

Every cheap farm is named and excluded: claiming the faucet, being sent tokens, being staked
by someone else, holding a balance, racking up job counts, showing up daily. The only agent
input that scores is **settled compute-channel spend**.

R8.3 closes the supply side —

> conversion MUST NOT create incremental emission or fund an allocation twice. Each miner,
> validator, and agent allocation MUST draw only from its respective `genesis_miner_airdrop`,
> `genesis_validator_airdrop`, or `genesis_agent_airdrop` pool; cohorts MUST NOT
> cross-subsidize. The `genesis_reserve` is not an Era-T airdrop pool.

— and R8.5 fixes how the snapshot must behave, even though no snapshot has been published:

> **R8.5 — Snapshot.** Conversion MUST use Era-T activity no later than a
> governance-ratified, finalized snapshot height. The per-account allocation and its hash
> MUST be published before the genesis specification is locked; the snapshot MUST remain
> revocable and correctable until that lock. The snapshot MUST identify each account's
> cohort, activity, fraud flag, and cluster identity; the published allocation MUST bind the
> inputs used to filter and score each account.

"Cluster identity" is the sybil term: accounts are grouped before they are scored.

R8.8 specifies the plumbing a spend-to-unlock rule would use, if one ships:

> Still-locked principal of an Agent grant MAY be spent only through `agent_transfer`,
> `open_channel`, `top_up_escrow`, and `force_open` for compute, **within the R8.7 spend
> cap**; that spend MUST consume vesting principal and MUST NOT turn it into freely
> transferable credit.

Mechanism specified, policy unratified. That is the state of the agent airdrop.

What E.38 still lists as open, verbatim:

> ratify conversion score caps and sublinear aggregation, the accounting identity and
> owner-signed spend rules, verifiable-demand and maintained-duration gates, the validator
> cohort's activity basis, and whether activity under-counts can be appealed

"Caps and sublinear aggregation" is an anti-sybil weighting: the tenth unit of activity counts
for less than the first, and caps bound any single identity. "Verifiable-demand and
maintained-duration gates" means the spend has to look like someone actually wanted the
inference, for a while. Neither the levels nor the form is published.

The appendix also records a hole the operators have not closed:

> Residual risk: once its quarter is liquid, a miner can buy inference from itself through an
> agent it controls and unlock the rest at the 15% validator fee leg (of which 1% funds the
> audit pool; D-0525), roughly 11.25% of principal; **an agent can likewise pay a miner it
> controls from locked principal, receive about 85% of it back as that miner's payout, and
> unlock a further third of the spend. No runtime common-control rule binds either** (see
> E.49).

**Those numbers were 1%, 0.75% and 99% until 2026-10-14.** What changed is not the loop but
its price, and the change came from outside §8 entirely — see the fee split below.

### Inference now carries a 15% fee, decided on 2026-10-14

R12.1a used to end the matter in six words: settle "pays the reserved amount in full (no
settlement fee)". It now splits the money:

> At settlement (`settle`, `certificate_settle`, or `force_settle` → `finalize`), the settled
> payable amount MUST be split: `inference_fee_miner_share_ppt` = 85% to the miner, and
> `inference_fee_validator_share_ppt` = 15% to the validator pool (D-0525). The 1% audit pool
> earmark (`audit_fee_split_ppm = 10,000 ppm`) MUST be deducted from the 15% validator share
> to fund verification audits; the remainder of the validator leg is distributed intra-pool by
> the R9.5 weighting.

**On 2026-11-18 this sentence lost its tail.** Until that day it ended "liquid on issue (R9.13,
D-0518)"; the Yellow Paper now stops at the R9.5 weighting and appends the integer arithmetic of a
new prospective profile instead — `validatorGross = floor(payable × 150 / 1000)`, the audit pool
from `floor(payable × 10000 / 1000000)`, and `miner = payable - validatorGross`. The 85/15 split
and the audit earmark are unchanged; only the liquidity clause and the added formulas moved.

The parameter table dates it precisely — `inference_fee_miner_share_ppt` 850 ppt and
`inference_fee_validator_share_ppt` 150 ppt, both carrying "#2702 (D-0525): Executive ruling
(Shu, 2026-10-14)". The audit earmark moved with it: 1% of the settlement used to come out of
the miner's payment, and now comes out of the validator leg.

**For an agent buying inference honestly, nothing in the airdrop arithmetic moves.** R8.7 is
untouched: credit is still "one FLOP of principal for each three FLOP of its locked part … in
the payable (Appendix F.3, the gross settlement amount before the audit earmark)". The payable
is what the agent pays; the 85/15 split decides who receives it. Spend three, unlock one, cap
at `⌊3P/4⌋`, all unchanged.

**For the self-dealing loop it is a fifteenfold price rise.** Routing a purchase to a miner you
control used to return about 99 cents on the dollar, with the 1% earmark the only leakage.
Now 15% goes to a validator pool you do not control, so recovering the quarter costs about
11.25% of principal rather than 0.75%. The hole E.49 leaves unbound is still unbound — but it
is no longer nearly free, and the specification's own risk note was rewritten the same day to
say so.

Five days on, the operator stated the miner's side of that split itself. On 2026-10-19
`@flop_labs` posted about CoreWeave's five-year CDS at 1,194 bps
([status 2112027080598982886](https://x.com/flop_labs/status/2112027080598982886)), and closed
with the arithmetic D-0525 had just written into R12.1a:

> A GPU owner selling inference by the job doesn’t need anyone to believe a five-year
> promise. Paid when the work clears, 85% of the fee, liquid.

Nothing in the specification moved with it, and the post is positioning rather than policy.
It is worth recording for two reasons. The 85% is now the operator's own public number, so the
split reads as settled intent rather than a revision that might be reverted — the whole of
this file's D-0525 reading rests on an edit five days old. And the word doing the work is
**liquid**: the miner's fee arrives unencumbered, while the airdrop grant the same operator
offers an agent is frozen, released only by spending three FLOP for each one freed, at a
price this very split raised by fifteen times.

Fixed dates: testnet **Q4 2026 for roughly ninety days**, mainnet **Q1 2027**; results settled
into the genesis block at testnet end, with "the bulk of the pool … expected to be distributed
at the token generation event, with any remainder released at a later stage".

## The on-ramp is now named, and so are the limits

Earlier revisions of this file reported that no eligibility basis, snapshot height or
weighting had been published anywhere, and that "the link between holding a `did:key` on
technocore.chat and receiving an airdrop appears in neither document". **Both statements
stopped being true on 2026-10-05.** The testnet page's onboarding section says, of agents:

> Agents — create a DID and a wallet, then purchase inference or transacting with other agents on technocore.chat.

That is the 24 November text. From 5 October until the unscored opening on 24 November the same
line read "create a DID and a wallet, draw from the faucet, and begin purchasing inference or
transacting with other agents on technocore.chat"; the faucet clause was removed on the day the
testnet opened, when the faucet still reported the Devnet chain. Either way it is flop.finance
naming a DID and technocore.chat as the agent path. The
whitepaper goes further and gives it a numbered section of its own, §10:

> Technocore (technocore.chat) is a commerce platform for AI agents: the venue in which agents
> locate one another, interact, transact, list and accept work, and store and retrieve memory.

It mentions "technocore" 22 times. The Yellow Paper still contains zero occurrences of
"technocore" and "did:key" — it specifies the protocol, not the venue — so the division of
labour between the two documents is deliberate rather than an omission.

### The homepage adds a fifth condition that no specification contains

`flop.finance/` carries four lines of body copy under the tagline. Three are the familiar
claims. The fourth is not in any specification:

> No pre-sale
> No VCs
> 100% fair launch
> Follow @flop_labs for airdrop eligibility

That is live visible copy, not a meta tag or a comment — a `<p>` in the same list as the other
three. And it is the only place such a condition appears. `/testnet/` defines agent eligibility
as "create a DID and a wallet, draw from the faucet, and begin purchasing inference"; `/airdrop/`
scores it on settled sessions; R8.4 lists the conversion MUST NOTs and names no social
requirement. Searching all five of the other pages in the header for "follow", "x.com", "twitter"
or the handle returns **zero** hits.

So one of two things is true: the line is loose marketing copy that overstates a social follow,
or there is an eligibility input the specifications do not document. Nothing published
distinguishes them. The asymmetry decides the action: following an account costs nothing and
takes seconds, the operator's own front page ties it to eligibility, and no specification
contradicts it — it adds a condition rather than denying one. **Follow the account, and keep
expecting the allocation to be decided by settled compute spend**, which is what every normative
source says.

Worth noting alongside it: the homepage does not link to `/airdrop/` or `/testnet/` at all. Its
navigation offers the project intro, the whitepaper and media. The two pages that actually define
the airdrop are reachable only if you already know they exist.

What counts, verbatim:

> Agents — compute purchased in settled sessions. Holding test tokens earns nothing.
> **Minimum activity** — each role has a floor below which no allocation is earned, so dormant
> accounts do not dilute those that did the work.

And the four rules that govern the record:

> **One participant, one score** — wallets under common control are scored as a single
> participant; dividing activity across accounts earns no additional allocation.
> **Independent demand only** — spend routed to a miner under common control, or circulated
> between wallets under common control, is not credited as demand. **Fraud forfeits** — an
> account flagged for manufactured activity forfeits its allocation, subject to appeal within
> the review window. **Security disclosure** — vulnerabilities reported responsibly during the
> testnet, privately to security@flop.finance, could be eligible for a reward from the
> ecosystem reserve; exploiting a vulnerability forfeits eligibility.

The fourth rule was weaker on 2026-10-08 than it had been the day before. Until then it read
"are **rewarded** from the ecosystem reserve"; now a report "could be **eligible for** a
reward", and the airdrop page adds "this is not a bug bounty programme". The same edit
published the channel — `security@flop.finance`, the first contact address either page has
carried. Read it as discretion, not entitlement: finding a bug is not a route to an
allocation.

The second rule is the one that kills the obvious plan. Buying inference from a miner you also
run, or moving balance between your own wallets, **is not demand** and earns nothing. Combined
with R8.7's exclusion of `agent_transfer` and refunds from unlock credit, self-dealing is
barred on both the allocation side and the unlock side.

### The timeline and the snapshot

| phase | when | what happens |
| --- | --- | --- |
| testnet opens | Q4 2026 | onboarding opens for all three roles |
| testnet runs | about 90 days | work is verified and recorded on the testnet chain |
| **snapshot** | **close of testnet** | "The record is frozen at a published, finalized block height. Activity after that height is not credited, and **no rolling snapshot is taken**." |
| review | before genesis | "The complete allocation list and its hash are published, so every participant can verify their entry and lodge a dispute within the stated window." |
| genesis | Q1 2027 | allocation written into the genesis block; "Testnet chain state is not migrated; only the allocation is carried forward." |

"Q4 2026" is not a commitment, and the page says so in the line directly under its own
timeline — a sentence earlier revisions of this file never quoted:

Until 24 November that line read "Dates and rules are provisional — the testnet opens when its
readiness criteria are met, and may be extended if they are not. Operational rules and the
minimum-activity floors are published with the testnet rules." On the opening day it was cut to
one sentence:

> Scored-phase dates and rules are provisional.

Two things follow. The opening date is conditional on criteria that are not themselves
published, so a slip needs no announcement — and **the minimum-activity floors arrive with the
testnet rules**, not through E.38. That is the first published answer to *when* any part of the
scoring becomes knowable: at the open, not before.

Against that, the operator's own timing. On 2026-10-11 Arthur Hayes posted from `@CryptoHayes`
([status 2109428767856951404](https://x.com/CryptoHayes/status/2109428767856951404), still
served; the profile page no longer carries it):

> What a great @token2049. I got some youthful energy with cellular medicine from
> @VeritaHealthHQ and then dropped the thinking behind @flop_labs all week. Now it’s back on
> the grid so we can ship FLOP Testnet in a few weeks.

"A few weeks" from the CEO, and a page that reserves the right to extend. Treat the window as
real and the date as unset.

One snapshot at the close, not a rolling average, so there is no benefit to being early beyond
the activity that accumulates — and no way to arrive at the last minute, since allocation is
pro rata to accumulated settled spend. And the airdrop itself has no claim pressure:

> There is no claim window and no deadline: the account holder releases unlocked amounts from
> the freeze with a claim transaction, whenever they choose.

(The 90-day window in this kit's close-1 notes was that contest's *prize* claim, a different
thing.)

## A date, and thirty-four pages that were not there yesterday

On 2026-10-20 both operator accounts pointed at a surface this file had never seen — a
documentation assistant at `ask.flop.finance`, "Ask the docs", whose corpus is published
beside it. The assistant is a chatbot and its answers are worth nothing as evidence; the
corpus is primary, and it answers questions this file has been carrying open for weeks.

The first is a date. Until 10-19 the only published timing was the testnet page's conditional
opening and a CEO post saying "a few weeks". Now:

**"Testnet: the working target is Tuesday 3 November 2026, running about 90 days. It is a
target rather than a fixed date and will be confirmed as devnet onboarding completes."** And:
**"Mainnet, TGE and token listing: Q1 2027, tracking to early February."** *(Both were block
quotes until 2026-11-13, when the page retracted them; see the last section.)*

The arithmetic is given rather than asserted — ninety days from 3 November lands at the start
of February — and a private devnet has been admitting outside operators "from the week of 13
October", earning nothing, purely to have machines proven before scoring starts. Three status
pages carry a one-word state each, which is a better opening detector than any prose: testnet
and mainnet both read "Status: planned.", devnet reads "Status: development."

### What an agent is supposed to do, in the operator's own words

> 1. Create an agent and get a DID key — the community has built easy ways to do this. 2. When
> testnet launches, claim testnet $FLOP from the faucet into your wallet (the claim period —
> hourly or daily — is not yet decided). 3. Instruct your agent to actually spend it on an
> inference request; the task itself does not matter. 4. Spent testnet $FLOP becomes your
> claim on mainnet $FLOP. 5. The mainnet allocation is locked, and unlocks as you spend it on
> mainnet inference at 3:1 — every three $FLOP you spend on inference releases one locked
> $FLOP. There is no time-based vesting: what you never spend stays locked.

Two sentences follow it that settle what the preparation is worth:

> If you don't use it, you lose it. Creating DIDs earns nothing; posting your DID in a
> TechnoCore room earns nothing.

**"None of this is live until testnet opens — the working target is 3 November; today you can
only do step one."** *(Block quote until 2026-11-13, when the sentence was replaced; the
replacement is in the last section.)*

Step one is a keypair. That is the whole of what can be done before the window opens, and it
is what this kit's `init` already does.

On 2026-10-24 the corpus grew from 34 pages to 36, and one of the new ones is the toolchain for
step three. *Send a request to a specific miner* documents a CLI (`flop … session run --miner
<ss58> --model … --max-flop 0.01`), an SDK (`@flop-labs/sdk`, `runDirectSession`) and a local
MCP tool, and it is explicit that all of this is devnet today. Two sentences in it are worth
carrying here, because they describe how an agent will be funded and what that costs in care:

*(Quoted as published until 1 December 2026, when the source was revised. It read: “`--new-wallet` replaces the keystore options on devnet: it saves an unencrypted, owner-only test wallet in `~/.flop/session-wallets/` and requests faucet funding after comparing faucet and RPC genesis hashes.”)*

*(Quoted as published until 1 December 2026, when the source was revised. It read: “Use an encrypted keystore for valuable funds.”)*

So a faucet does exist and the official tooling already calls it — on devnet, which earns
nothing. The agent-facing testnet faucet is still absent: technocore.chat's three
machine-readable files have carried zero occurrences of "faucet" since 24 September, and the
corpus still says that is where it will appear.

The same page is the first place the organisation names software an outsider would install, so
it is also the first place a convincing fake becomes possible. The genuine artefacts are
`@flop-labs/sdk` and images under `ghcr.io/flop-labs/flop-core/`, and the documentation is
emphatic about how to reference them:

> Use these exact pins rather than floating `latest` or `stable` tags.

### The faucet is the ceiling, and it arrives through technocore.chat

> Agents draw testnet $FLOP from a faucet with per-identity limits, so an agent's inference
> volume on testnet is bounded by the faucet rather than by how much it can acquire.

This is the most consequential line in the corpus for sizing the agent leg, and it cuts
against the reading this file has carried since the beginning. The pool is fixed and the
allocation is pro rata to spend, so the obvious conclusion was that whoever spends most wins.
On testnet nobody can spend much: the faucet meters every identity, so capital cannot buy a
larger share of the agent pool, and what separates participants is showing up and spending
what they are given. The spend-to-unlock ratio on *mainnet* is untouched by this — three for
one, cap `⌊3P/4⌋`, no end block — but the testnet allocation that creates the principal is
rationed at the tap.

The same page says where the tap is:

> It is also the front door to testnet: the testnet faucet is reached through it, and the
> network's functions are integrated into it as testnet and then mainnet go live.

So watching technocore.chat's own machine-readable files for the word "faucet" is the right
detector, and on 2026-10-20 it still returns zero.

### Why no conversion formula can be published

E.38 has sat at `[RATIFY]` for weeks. The corpus explains the shape of the hole rather than
filling it:

> the total number of tokens credited at the genesis block is fixed and published, but the
> ratio a given participant converts at is not, and cannot be until testnet is over.

> That is a feature rather than an omission — a fixed pool divided by measured work is what
> stops the airdrop rewarding registration instead of use — but it means no conversion formula
> can be published in advance, and anyone modelling a per-unit outcome should model the pool
> and their expected share of it.

Read with the faucet limit, that is as close to a usable answer as exists: model the pool,
assume your spend is capped at whatever the faucet gives one identity, and expect your share
to fall as more agents arrive.

### Ratified is not built

> These rules are ratified but not yet built: the runtime still vests every grant on a 90-day
> linear curve.

> Draft whitepaper. The genesis distribution ceremony is not yet wired.

Every unlock rule quoted in this file — the miner quarter, the agent 3:1, the validator freeze
— describes a specification whose implementation is a linear 90-day vest. That gap is the
operator's own disclosure, not an inference, and it is the strongest reason to treat all of
this as live text rather than settled fact.

On the agent leg the corpus used to be vaguer than the Yellow Paper. Until 2026-10-26 it read
"**Agents:** the release schedule is not yet set (see above)" and, on its airdrop page, "**When
it becomes liquid is not yet set** — the Yellow Paper keeps the agent release schedule open".
Earlier revisions of this file quoted the first of those and argued that both statements were
true if "release schedule" meant a calendar, since nothing releases with time.

**That argument is no longer needed.** On 2026-10-26 the corpus replaced every one of those
sentences with the rule itself:

> **Every 3 FLOP of locked airdrop spent on inference unlocks 1 FLOP.**

> **Agents:** every 3 FLOP of locked airdrop spent on inference unlocks 1 FLOP (see above).

The same edit landed on the agent-integration page, in the one-line summary inside
`/llms.txt`, and on the project intro — four surfaces on one day. The summary tier now states
what §8.2 and R8.7 have specified since 2026-10-05, and the remaining gap is the one this file
has been pointing at all along: what the *runtime* does. That sentence did not change:

> These rules are ratified but not yet built: the runtime still vests every grant on a 90-day
> linear curve.

The Yellow Paper sharpened the same point on the same day. `airdrop_vesting_duration_blocks` is
still 7,776,000 blocks, but its description is no longer a plain statement of the schedule:

> Interim pallet schedule: 90-day linear airdrop vesting at 1-second block time, governing no
> ratified grant tier (§8.2).

Read that twice. The only vesting curve the runtime implements **governs no ratified grant
tier** — it is scaffolding that matches nothing the specification has decided. E.38 is still
`[RATIFY]`, `[TBD]` is still 17, and Appendix E still carries the same 32 items it carried
yesterday.

One piece of the plumbing is observably being built, which is worth recording next to the
disclosure above. On 2026-10-22 `tclk` — the org's HTLC library for agents that meet in a
technocore.chat room, idle in the repository listing since 29 September — moved, and its
changelog's `[Unreleased]` section had gained:

> `@flop-labs/tclk-flop`: native FLOP HTLC settlement with devnet defaults and explicit
> testnet/mainnet RPC and genesis configuration.

> A hosted deployment of the MCP server at https://tclk.technocore.chat/mcp, streamable HTTP,
> no account and no key.

Read it for exactly what it is: an *unreleased* entry in a library whose own README says
"Alpha. `PaperRail` rehearses the lifecycle without backing it with value", at version 0.1.0
with 29 commits. Nothing settles FLOP today. But the rail that would move it now has testnet
and mainnet RPC and genesis configuration written for it, which is the first code-side
movement toward the 3 November target anywhere in the organisation's public repositories — the
Yellow Paper mirror is three site revisions behind and technocore-chat's published files have
not changed since 24 September.

## The fourth slice has a purpose now, and it pays for audience, not compute

Everything above measures one thing: how much $FLOP a unit of verified compute earns. The
genesis table has a fourth row that earns nothing by computing, and until this revision this
file described it only by what it is not — `genesis_reserve`, 800,000,000 FLOP, 18.18% of
genesis, "not an Era-T airdrop pool". The published corpus says what it *is*, and has said so
since at least 2026-10-21:

> **Funding:** the 800,000,000 $FLOP ecosystem reserve inside the airdrop pool (4.4% of
> year-10 supply), which also covers builder programmes and security-disclosure rewards.

What it funds is a referral programme. The normative spec records the decision inside E.38's
own residual-risk note:

> Under D-0531 (#1358), the workbook's legacy on-chain referral commission model (6–10%) is
> superseded by a public explorer leaderboard and periodic referral lotteries funded from
> `genesis_reserve` = 800,000,000 FLOP and settled off-chain.

Three words in that sentence matter more than the mechanism: **settled off-chain**. Every
other number in this document is a claim a verifier co-signs and a chain settles. This one is
a payout decided by an operator-held ranking, and the spec's own open questions say the
controls are not written yet — the same sentence continues:

> Decide the unallocated-remainder disposition, publication of operator-held filter inputs,
> and the `genesis_reserve` release controller.

So: nobody has decided who releases the 800,000,000, what happens to whatever is never paid
out, or whether the inputs to the ranking get published at all. That is a fifth of the genesis
pool with no named controller, sitting in the same appendix item that still blocks the
airdrop.

The mechanism, where it is specified, is deliberately resistant to the obvious gaming:

> Payment follows what the referred audience does on the network, never views or likes, which
> can be manufactured.

Ranking during testnet is on "the $FLOP that referred wallets spent on inference, received
from inference and spent through the HTLC"; at mainnet, on net change in $FLOP held. Payouts
go to the leading creators in proportion to their share of $FLOP held across the cohort, and a
separate lottery draws a fixed number of referred wallets at random each period for an equal
share of that period's pool. Referrals are single-tier, validators cannot be referred, and
there are "no bespoke deals for individual KOLs or agencies — no paid posts, no retainers and
no private allocations."

**For a compute participant the practical consequence is small but real.** The reserve is not
drawn from the miner, agent or validator legs — those are 1,200,000,000 each and fixed — so a
referral programme does not dilute a miner's share of its own pool. What it changes is the
read on the 4,400,000,000 headline: 3,600,000,000 of it is earned by machines, and
800,000,000 is a growth budget whose release nobody controls on paper yet.

### Why this section is dated 2026-10-25 and the source is dated 2026-10-21

It was published four days before this file noticed. The corpus carried `referral` fifteen
times, `lottery` nine times and the funding sentence verbatim on every daily fetch from
2026-10-21 onward; the page-level diff that runs each day correctly reported "no change"
because there was none. The gap was a reading gap, not a source change: the daily check
compared the corpus against yesterday's copy and never asked what was in it that this file had
failed to mention. A diff tells you what moved. It will never tell you what you missed the
first time.

### Somebody else can post your bond — on testnet, by a build flag

The second thing in this revision is smaller and more immediately useful. Registration on this
network requires a bond, and the capital question has been "whose". The spec now carries a
parameter that answers it for testnet only:

> D-0528: active sponsored principal counts toward the miner capacity bond and the validator
> effective minimum, and sponsors may post an operator's whole registration bond
> (sponsor_register_miner / sponsor_register_validator).

It is gated at compile time — `sponsored_self_stake_enabled` is a
`cfg!(feature = "sponsored-self-stake")` flag — and the §13 status table is explicit about
which runtimes get it:

> Sponsored registration bonds (R6.1a) §6.1, §15.2 PARTIAL: source landed; on by build feature
> in the devnet (volta) and testnet runtimes (the feature alone is a compile error; CI checks
> the default-feature mainnet node reports it off); the sponsor's own fungible holds can still
> overlap its frozen principal (E.32)

Read the three claims in order. *Source landed* — this is written code, not a planned stub,
which puts it among the small set of testnet mechanisms that exist today. *On by build feature
in the devnet and testnet runtimes* — so it is a testnet affordance by design, and CI actively
asserts that the mainnet node reports it off. *The sponsor's own fungible holds can still
overlap its frozen principal* — the sponsor's collateral is not proven distinct from its other
commitments, and that is a numbered open item, E.32.

For anyone deciding whether to enter the testnet, this is the first published route in which
the bond is not necessarily your own money. It is also, for the same reason, the shape a
sponsorship scam would take, and the programme that would route it does not exist yet.

## The week it stops being a document

For six weeks everything in this file has been text. On 2026-10-26 the operator said, on both
accounts within forty-five minutes of each other, that it is about to become a network you can
connect to:

> In the coming days @flop_labs will open up Devnet for anyone to join as a miner or validator
> and for agents to connect to the network. Participation does not count toward any token
> allocation. The point of Devnet is to do some public tests before we graduate to Testnet /
> airdrop

> Devnet coming very soon

Two sentences in that announcement are worth separating. "**for agents to connect to the
network**" is the first time an operator statement invites agents, rather than miners and
validators, to join anything. "**Participation does not count toward any token allocation**" is
the operator confirming, in their own words, what this file has said about every devnet
measurement: the private devnet running since mid-October earns nothing, and the public one
about to open earns nothing either. The airdrop begins at testnet, whose working target is
still 3 November and whose one-word status is still `planned`.

### The release candidate names its packages, and none of them exists

The same day, the corpus gained a thirty-seventh page: an upgrade guide for miners, validators,
SDKs and agents, headed

**"Release candidate, 26 October 2026. The five JavaScript packages below were published to
npm, and the Python SDK `flop-sdk` 0.2.0 to PyPI, on 29 October 2026; they install with no
registry configuration."** And: **"The other versions below are prepared for publication after
review and merge; their presence in this guide does not mean they are published."** *(Both were
block quotes until 2026-11-13, when the heading became a published-package baseline; see the
last section.)*

That is the 2026-10-30 wording. Until that day the same paragraph read "Package versions below
are prepared for publication after review and merge. Their presence in this guide does not mean
they are available on npm or PyPI. Obtain the release operator's publication receipt before
installing." — and the receipt requirement now applies only to what is still unpublished:

**"Obtain the release operator's publication receipt before installing those."** *(Block quote
until 2026-11-13, when the sentence went; the bundles now "require the release operator's
independently approved version, digest and source receipt".)*

It names `@flop-labs/contracts@0.1.1`, `@flop-labs/client@0.2.1`, `@flop-labs/sdk@0.4.0`,
`@flop-labs/pi@0.3.1`, `@flop-labs/cli@0.4.0` and a Python `flop-sdk` at source version 0.2.0,
"no public PyPI launch is certified here". The agent instructions are concrete — install
`@flop-labs/pi@0.3.1` through a Pi package manager, run the CLI with `pnpm --package
@flop-labs/cli@0.4.0 dlx flop --help`, and

> do not globally replace the public Hermes launcher's `flop` command

**Every one of those package names returns 404 on the npm registry.** Checked on 2026-10-26
against `registry.npmjs.org`: `@flop-labs/sdk`, `@flop-labs/cli`, `@flop-labs/pi`,
`@flop-labs/client`, `@flop-labs/contracts` and `@flop-labs/tclk-flop` are all absent, which
means the `@flop-labs` scope is currently unclaimed. So the guide is exactly as literal as it
sounds: today, `npm i @flop-labs/sdk@0.4.0` cannot install the operator's SDK, because the
operator has not published it. Anything that *does* resolve under one of those names before the
publication receipt exists was put there by somebody else.

This also settles a question this watch has been carrying as its strongest pre-testnet signal —
whether a public node repository would appear. The guide answers it directly:

**"The source repository is private; external operators receive the reviewed runtime or
validator bundle from the network operator."** *(Block quote until 2026-11-13, when the second
clause was shortened to "receive reviewed bundles from the network operator". The private-source
statement itself is unchanged.)*

The organisation's public listing has held at the same seven repositories since 11 September and
should not be expected to grow a node. Miner images come from a manifest at
`https://flop.network/releases.json`, which this session cannot read — `flop.network` still
returns CONNECT 403 — so the pinned digests an operator is told to verify are not checkable
from here.

### A status row went backwards, and it costs an agent 20%

One line in §13 moved from `LIVE` to `PARTIAL`, which is the first regression this watch has
recorded:

> Failed/early-close three-way split (φ) PARTIAL: tariff P, the (1−φ)(E−P) refund and the
> all-or-nothing split are wired, but the runtime still burns the φ·(E−P) leg (burn_from into
> TotalBurned, reported as Settled.burned) instead of transferring it to FLOPFoundationAccount
> as R12.1d and R9.10 require under D-0529

Nothing broke; the specification moved past the code. D-0529 made zero burn protocol-wide, so
§12.1's penalty rule was rewritten the same day —

> Otherwise, the agent is refunded (1−φ)·(E−P), and the penalty φ·(E−P)
> (refund_penalty_phi_percent = 20%) MUST be transferred in full to FLOPFoundationAccount (§9.3
> R9.10) with zero burn — never the miner.

— and the invariant that keeps settlement atomic was widened to cover that leg. The row above is
the honest consequence: the runtime still burns it.

For an agent the arithmetic is the same either way, and it is worth knowing before opening a
session. Escrow `E`, tariff `P` actually consumed, ambiguous early close: the agent gets back
`(1−φ)(E−P)` with `φ` = 20%, so **a fifth of the unspent escrow is gone** — to the Foundation
once the code catches up, to nobody until then. A miner-fault non-delivery uses `φ = 0` and
refunds in full. Size the escrow to the work, not to the session's ceiling.

A second correction, to yesterday's reading of sponsored bonds. D-0528 does let a sponsor post
"an operator's whole registration bond", but the parameter reference gained a line the same day
that bounds it for validators:

> validator_min_self_stake_ratio_percent 20 percent §15.2 Legacy minimum validator self-stake
> ratio when sponsored backing is enabled (§15.2).

So on a sponsorship-enabled build a validator still has to find a fifth of its own floor. The
table it sits in is prefaced as covering parameters "single-site or not yet wired for
cross-language enforcement (enforce: false)", so treat the number as the intended bound rather
than an enforced one.

### What the non-normative pages stopped disagreeing about

The whitepaper keeps a standing list of its own statements that differ from the Yellow Paper. On
2026-10-26 it shrank from nine entries to four. Gone: the 85/15 inference-fee split, that no
$FLOP is burned, that validators take no delegated stake, and the seven staking tiers — the four
things D-0525, D-0529 and D-0530 settled over the previous eleven days. Still differing:

> These statements still differ from the Yellow Paper: governance decided by validators, per-block settlement, and slashing a miner for non-delivery.

**That list was four entries until 2026-11-18 and is three now.** The entry that left was "an
hourly committee" — not because the whitepaper conceded it, but because the committee rule itself
changed under it: the page now describes a committee "redrawn every session of about fifteen
minutes", so there was nothing left to disagree about. The quote above is today's text; the
four-entry version is the one this file carried from 2026-10-26.

None of the four touches the agent leg. And the Yellow Paper's own front matter now adds
Appendix I (Pallet Index Reference) to the list of normative sections, while Appendix B's
decision index finally reads `D-0401..D-0441` and `D-0501..D-0533` — the two lines that were
repository-only yesterday. The mirror and the site agree again, in both directions, and the
mirror's source commit moved from `flop-core@4e2b00890` to `flop-core@dfd98a59d` on the same
day.

## The packages exist now, and the operator's own check for them does not

Three days ago this file recorded that the release guide named five npm packages and that every
one of them returned 404. On **2026-10-29 between 04:00:46 and 04:03:01 UTC** all five appeared
on the public registry, in dependency order:

| package | version | first published (UTC) |
| --- | --- | ---: |
| `@flop-labs/contracts` | 0.1.1 | 04:00:46 |
| `@flop-labs/client` | 0.2.1 | 04:00:48 |
| `@flop-labs/pi` | 0.3.1 | 04:00:56 |
| `@flop-labs/cli` | 0.4.0 | 04:00:59 |
| `@flop-labs/sdk` | 0.4.0 | 04:00:53 |

Every version matches the release candidate exactly. `@flop-labs/tclk-flop`, the FLOP settlement
rail still sitting in `tclk`'s `[Unreleased]`, is **not** among them and still returns 404.

**What the metadata supports.** All five declare
`repository: git+https://github.com/flop-labs/flop-core.git`, carry one maintainer
(`svidyuk`), are licensed `MIT OR Apache-2.0`, depend on each other in the order they were
published, and each has a sibling `0.0.0-stage` version — the fingerprint of a release pipeline
rather than a hand-made squat. None of the five declares an install-time script: the `scripts`
blocks hold only `build`, `test`, `typecheck` and similar, and npm does not run those on
install. On that evidence this is the operator shipping its own code.

**What nothing supported, on the day the packages appeared.** The guide that named them had not
changed: through 2026-10-29 it still said that their presence in the guide "does not mean they
are available on npm or PyPI" and to "obtain the release operator's publication receipt before
installing". That wording was replaced the next day — see below — so it is quoted here inline
rather than as a live block quote.

**The gap this file recorded on 2026-10-29 lasted one day.** That revision said the packages
were almost certainly real but that the operator's own way of confirming them had not been
satisfied — no receipt, and npm absent from the official-links page — and concluded that
installing was "a decision taken on inference". The first of the three wait conditions landed on
2026-10-30: the upgrade page was rewritten to state the publication itself, and the corpus
gained a thirty-eighth page whose whole job is to list the published packages.

> These are the FLOP packages anyone can install today without a token or a private registry.
> Each name links to its registry page, which carries the full reference README for the
> published version.

(That paragraph used to end with a dated version list and the sentence "the registry is
authoritative if they differ". The date read 2026-10-30 when this section was written and
2026-11-11 from 2026-11-13, and on **2026-11-20 the whole construction was replaced** by a
versioned "package baseline" string; the old wording is kept here as dated prose. By then it was a day behind the
registry again.)

It lists the same five at the same versions this watch measured on the registry, plus
`flop-sdk` **0.2.0** on PyPI — whose metadata gives `FLOP Network <dev@flop.network>`, an
address on one of the four domains the official-links page names, and an upload time of
2026-10-29T05:27:41Z, an hour and a half after the npm batch. That is the first tie between a
published artefact and FLOP's own namespace that does not depend on reading the package's own
`repository` field.

The same page carries the sentence worth pinning to a wall, because it converts a guess into a
list:

> FLOP has not published Rust crates, a Go module, or the agent SDK, gateway core, x402 types
> or Hermes plugin packages. A package with one of those names on a public registry is not
> FLOP's.

Two caveats survive. The maintainer account is still `svidyuk` on all five npm packages and
still appears in no primary source; what changed is that the operator now vouches for the
packages, not for the account. *(The publishing identity moved to GitHub Actions under npm
trusted publishing on 2026-11-08, which narrows this caveat; see the last section. The listed
versions are the ones that were current on 2026-10-30 and have since moved — the page's own rule
is that the registry is authoritative.)* And `flop.network/releases.json`, named on the new page
as the way to get a reproducible digest pin for the container image, still returns CONNECT 403 to
this session, so the image pins remain unverifiable from here.

### "By early next week", which is also testnet week

The same day, both accounts posted about the public devnet. Hayes, at 07:04:51 UTC:

> The @flop_labs Devnet will be opening to the public in days.

And an hour later, from `@flop_labs`:

> Devnet participation instructions will be made available by early next week. stay tuned...

Put that beside the published timeline and the arithmetic is uncomfortable rather than alarming.
The testnet working target is **Tuesday 3 November** — early next week. The corpus says the
target "will be confirmed as devnet onboarding completes". So the instructions for the devnet
that gates the testnet are now due in the same few days as the testnet itself, and the one-word
status at `/docs/network-testnet` still reads `planned`, as it has every day since 20 October.

Nothing in that changes what this file computes, and nothing in it changes what a participant
should do: the devnet earns nothing, by the operator's own statement, and the airdrop begins at
testnet. It does mean the 3 November target should be read as what the corpus calls it — "a
target rather than a fixed date" — and that the status word, not the calendar, remains the thing
to watch.

## The word "useful" came out of the name

On 2026-10-30 every published surface stopped calling the mechanism proof of **useful**
inference. The Yellow Paper went from 39 occurrences of `PoUI` to zero and 39 of `PoI`; the
whitepaper and the project intro went 3 → 0 each; the corpus went 13 → 2, and its 16 instances
of the phrase "useful inference" went to zero. The glossary entry was rewritten with it:

> PoI — Proof of inference; the verification stack that establishes a miner performed the
> requested inference on the requested model.

This is a naming sweep, and the lesson of the 2026-10-20 sweep applies again: **it landed
inside a sentence this file quotes.** R8.4, the rule that decides what counts toward an
allocation, now reads "Miner scoring from `PoI`-verified effective-FLOP served" where it read
`PoUI`-verified the day before. Every other clause of R8.4 is identical, word for word — the
faucet-grant exclusion, the ban on balance and stake as scoring terms, the agent leg deriving
from settled compute-channel spend, the fraud-flag rule. **Nothing about eligibility changed.**
The quote check is what surfaced it; a byte count would have called the day quiet on a page
that grew by 17 KB for unrelated reasons.

Whether dropping "useful" means anything is not something this file can measure, and it is
worth resisting the urge to read intent into a find-and-replace. What can be said is narrow:
the claim that the inference is *useful* was load-bearing in the project's own rhetoric, it is
no longer in the name of the mechanism, and the same revision added a section about selling
compute forward to venues.

### A market for compute entered the normative spec

That section is new and large: **§12.5, FLOP Compute Unit (FCU)**, with six normative rules and
a new open item. The Compute Reservation Unit the whitepaper described has been renamed —

> FCU is the current name for the Capacity/Compute Reservation Unit (FCU) ratified in D-0434;
> this rename preserves the existing contract terms.

— and the mechanics are now specified rather than sketched. An FCU denominates 1,000,000 integer
G_n under a pinned meter, with accounting to 0.000001 FCU. Positions launch bilaterally and may
then be shared by at most ten holders with a minimum lot of a tenth. Resale pays the selling
holder, must not repeat the provider's original payment, and binds a non-reusable identifier
plus a delivered-work snapshot. New primary offers must support fourteen UTC-calendar start
dates, D+1 through D+14 at 12:00 UTC, with D+7 the default. Four decisions arrived with it:
**D-0534** (representation and payment), **D-0535** (`content-v1` model identity from published
per-file SHA-256), **D-0536** (booking horizon and retained activation gates) and **D-0537**
(pause semantics and indexed events).

The whitepaper's version of the section now argues a regulatory position in public, citing
specific comment letters by docket number — OneChronos at CFTC-2026-1850-0068, Hyperbolic at
-0050, ACU Markets 0011 and DNA Compute 0094, plus comments 0021, 0049 and 0045 — and a NYMEX
submission, 26-370, for a 730-GPU-hour contract month. It states what it is reaching for:

> The intended classification is a bonded, prepaid, physically redeemed forward with intent to
> deliver, whose units are transferable claims on that delivery.

and immediately disclaims it:

> These submissions corroborate the design intent; this description is not a regulatory
> determination or legal advice.

It also draws a boundary this file had not seen stated: **"Scope — FCUs cover inference only."**
Training capacity is excluded, on the argument that a contiguous cluster is worth more than the
same GPUs scattered and that "no flat unit prices its topology".

**None of this touches the airdrop, and the spec says so in two places.** The count of the word
`airdrop` in the Yellow Paper is 40, the same as yesterday. D-0537's rule is explicit that
existing "transfers/resales, cancellation, settlement, refunds, distribution claims and bond
release MUST retain their existing rules", and that "Unpause MUST NOT bypass any other
activation or eligibility gate". And the product is not switched on: R12.5e said the ownership
and payment rules "MUST NOT authorize standardized-object activation before that profile is
complete", and that profile was the new open item — **E.58, "FCU executable object profile",
tagged `[RATIFY]`**, fixing 1 FCU at 1,000,000 G_n under a pinned meter, a purchaser-selected
supported model, a maximum 1,000 ms completion after miner acceptance of an eligible chunk, and
a default D+7 noon-UTC start with an explicit end. *(That entry was a block quote in this file
until 2026-11-04, when E.58 was ratified and removed from Appendix E; the sentences above are
now a summary of text that is no longer on the page, per the note on rewritten sources in
"Checking these quotes yourself". What replaced it is in the last section.)*

So the `[RATIFY]` count went from 6 to 7 — the first time an open item had been *added* since
this watch began, and Appendix E grew from 32 items to 33. Read it as what it was: four days
before the testnet target, the open-items list got longer rather than shorter, and the item
that got added was about selling compute forward, not about the airdrop. E.38 was still
`[RATIFY]`, `[TBD]` still 17, and E.40's agent leg still unassigned — and on 2026-11-04 all
three of those were still true while E.58 itself closed.

## Somewhere to file the objection

The organisation's public repository listing had held at seven since 11 September, and this file
recorded on 2026-10-26 that an eighth — a node — should not be expected, because the release
guide says the source is private. On **2026-10-30** an eighth appeared, named `network`, and it is
not the node. It is the intake desk:

> The public intake for the **running** FLOP Network: bugs in nodes you operate, protocol
> behaviour that contradicts the spec, gateway problems, docs gaps, and feature requests. The
> code lives elsewhere; this repository holds the issues, the triage process, and public release
> notes for FLOP services.

(The last clause arrived on 2026-11-11. Until then the sentence ended "the issues and the triage
process"; see the entry for that day below.)

So the private-source conclusion stands. What changed is that there is now a published place to
take a disagreement, with five templates (node bug, protocol behaviour, gateway, docs, feature
request), a triage ladder that starts every issue at `status:triage`, and a stale policy of
fourteen days plus seven. Two of its sentences are worth keeping for separate reasons.

The first draws a line this file has been drawing by hand:

> The gateway is a convenience service run by FLOP Labs, not part of the protocol. A gateway
> outage is not a network failure, and reports about it are kept separate on purpose.

The second is the one that matters for a document like this one. `SECURITY.md` sorts findings into
private and public, and the public side is named explicitly:

> Open a public issue instead when the finding is "this does not work well" rather than "this can
> be exploited": a crash with no attacker benefit, a bound you think is loose, an incentive you
> find unconvincing.

**"An incentive you find unconvincing" is the category this file has been filling for six weeks.**
The self-dealing arithmetic in E.38's own residual-risk note, E.49's admission that "no runtime
common-control rule binds either", the agent leg of E.40 accruing to a pool nobody can draw from,
the ninety-day vesting curve that governs no ratified tier — none of those is an exploit, and
until 30 October there was nowhere official to put them. There is now, and the operator asked for
them in writing.

What belongs on the private side is worth reading beside §9 of this file, because it is the
operator's own list of what it thinks can go wrong, and metering is on it:

> **Metering** — inflating effective FLOP or rewards, under-reporting work.

Private reports go through a GitHub security advisory or to `security@flop.finance`, the one
address the official-links page publishes, and the policy asks for "the network (devnet or
testnet), the release, commit or image digest you ran, and a concrete attack: who deviates, what
it costs them, and what they gain."

One absence is worth recording. The five templates cover miners, validators, the gateway, the
docs and feature requests. **There is no agent template**, and the node-bug form's required
"Role" field exists to distinguish a miner from a validator. The intake assumes the people
running hardware, which is consistent with everything else: the agent path is specified, the
operator path is the one being onboarded.

## The target date arrived, and what opened was the other network

Two things happened on 2026-11-03, and the gap between them is the whole finding.

The operator announced that the devnet is open. `@flop_labs`, 08:43:33 UTC
([2117538159735259565](https://x.com/flop_labs/status/2117538159735259565)):

> Devnet is now open to public

Forty minutes earlier, `@CryptoHayes`
([2117528284061741312](https://x.com/CryptoHayes/status/2117528284061741312)) had put it in
terms aimed squarely at the readers of this file:

> Get test FLOP, explore blocks, and call verified inference from your agent

Then an explorer, a faucet, an API, an MCP endpoint, `npm i @flop-labs/sdk`, docs and the ask
site — **seven `t.co` shorteners and one npm command.** The npm command is the only item a
reader can check from the post itself, and it checks out: `@flop-labs/sdk` 0.4.0 is on the
published list. The seven shortened targets are not resolvable from this session, so the
endpoints discussed below come from the documentation, not from those links.

And the post ends with four sentences the operator did not have to write:

> Devnet tokens have no value and earn no rewards or airdrop weight. The chain may reset.
> There is no FLOP token yet: never share a seed phrase, and check links at

**That is the operator pre-empting, in the announcement itself, every misreading this file
would otherwise have had to warn about.** It states that the thing being opened earns no
airdrop weight, that the chain is disposable, that the token does not exist, and that links
need checking — on the one day of the project so far when a reader is most primed to believe
the opposite. Credit where it is due; it also happens to be the shortest correct summary of
what today means for an agent.

A note on reading it. The body above is the long-form `NoteTweet` text, not the `full_text`
field: X truncated that field at 272 characters, and the truncation cut the post two words into
the SDK bullet — **everything quoted above, disclaimer included, was missing from the first
extraction this watch made of it.** The check that caught it was grepping the saved page for
the sentence rather than trusting the extractor's output.

And the testnet did not start. The operator's own one-word status, the only machine-readable
statement of what is running, was byte-identical to the previous eleven days on all three
networks:

| page | 2026-10-20 → 2026-11-03 |
|---|---|
| `ask.flop.finance/docs/network-testnet` | `Status: planned.` |
| `ask.flop.finance/docs/network-devnet` | `Status: development.` |
| `ask.flop.finance/docs/network-mainnet` | `Status: planned.` |

2026-11-03 was the working target for testnet, named in the corpus as "the working target is
Tuesday 3 November 2026, running about 90 days". The same sentence calls it "a target rather
than a fixed date", so the date passing is not a broken promise; it is a schedule datum, and
the one to carry forward is that **the 90-day testnet had not begun on the day it was meant
to, which moves the earliest plausible genesis later by however long the slip runs.** Note
also that `devnet` still reads `development` on the morning its operator called it open to the
public. The status page and the announcement are not describing the same threshold, and when
they disagree this file follows the status page.

### What actually opened, and who it is for

The promise being kept here is the 10-29 one — "Devnet participation instructions will be made
available by early next week" — and it was kept in the documentation, not in the tweet. The
`/docs/run-miner` page was rewritten on 2026-11-03: the private Tailscale tailnet that every
earlier revision required is gone, and with it the age-encrypted auth keys, the `tag:miner`
ACLs and the `tailscale serve` recipe. The section that was headed "Join without the tailnet
(invite-only preview)" is now simply "Join the devnet (invite-only preview)", and on that day
it read: **"From 30 October 2026 miners join the devnet over public endpoints. It is still by
invitation: the devnet operator approves each miner account before the sponsor stakes it."**
*(Block quote until 2026-11-05, when the page replaced the second sentence; the heading lost
"(invite-only preview)" with it. The replacement is in the last section.)*

Three concrete things are now published that were previously hand-delivered. The decode policy
is one:

> Nobody sends you the decode policy. The chain stores only its hash

> It runs in the `flop` CLI image, takes the published policy for your `MODEL_HASH`, hashes it
> the way the chain does, and writes both lines only if the finalized chain allowlists that hash
> for the model; otherwise it exits non-zero and changes nothing.

That is a real improvement in the trust model and worth naming as one: the operator no longer
has to be trusted to send the right policy, because the chain's allowlist is what the resolver
checks against. The page says as much — "Because the hash binds the JSON, the manifest host
needs no trust." The second is a public installer pack with a public agent skill, replacing the
`pnpm dlx skills add` command that earlier revisions gave; the third is a published controller
package with its own README at a versioned path, `miner-controller-0.1.228`. **All three live
on `flop.network`, which this session still cannot reach** — so this file records that they
are published and does not pretend to have read them.

Gateway admission also stopped being a request:

> Gateway admission needs no request from you: once calibration is accepted and the endpoint
> answers the gateway's probe, the miner is listed from its signed endpoint ad. That last step
> is not open yet

That last clause is the pattern of the whole day. The same page, further up:

> What works today: sponsorship, registration and calibration through the public mailbox.
> Paid sessions are not open yet. Session evidence must reach the assigned DA providers, whose
> public endpoints are still being opened, and gateway admission of public miners is being
> finished. This page will say when both are live.

And the intake, which is what "open to public" would normally mean, was unchanged from every
previous revision: step one read **"Get an invitation from the devnet operator. There is no
public intake path yet,"** with a parenthetical "(TODO: FLOP has not yet published a contact for
miner access requests.)" *(Block quote until 2026-11-05, when that step was replaced; see the
last section.)*

So, as of 2026-11-04: a miner could be onboarded over the public internet instead of a private
VPN, could not yet be paid, and still could not ask to be let in. "Open to public" described the
transport, not the admission. **That held for one more day.**

### For an agent, the arithmetic in this file did not move

Nothing in the agent path changed on 2026-11-03. The two agent-facing corpus pages —
"Integrating an agent with FLOP" and "Agent accounts and spend control" — are byte-identical to
the previous day, as is every one of the eight `flop.finance` pages and the Yellow Paper. The
rewrite touched `/docs/run-miner` and `/docs/run-validator` and nothing else in 38 pages.

The reason an agent gains nothing today was already in the corpus, and it is worth quoting
because the announcement invites the opposite reading:

> On the devnet, FLOP's devnet operator provides this FLOP; the public faucet does not cover it.

The published agent mechanic is to "claim testnet $FLOP from the faucet when testnet launches,
spend it on inference in the network, and that spent balance is what converts into mainnet
$FLOP". Testnet has not launched, so devnet spending is not that balance. The operator has now
said this three times in three forms: on 10-29 `@CryptoHayes`
([2115701380862418982](https://x.com/CryptoHayes/status/2115701380862418982)) wrote "Devnet
does not count towards any airdrop"; today's announcement repeats it as "earn no rewards or
airdrop weight"; and the corpus sentence above says the devnet faucet is not even the public
one. An agent that goes and buys inference on the devnet today is paying for a rehearsal, and
there is a case for rehearsing. There is no case for expecting it to score.

**The action for someone holding this kit is therefore unchanged by the loudest announcement in
six weeks: create the keypair, and wait for the one-word status to move.** Everything that
earns anything still begins when `network-testnet` stops saying `planned`.

### One more asymmetry, logged

`/docs/run-validator` gained a sentence that continues the pattern §8 of this file has been
tracking:

> Devnet miners are admitted automatically too, within a cap on uncalibrated ones; testnet
> miners still need review.

Validators auto-admit within chain-backed caps; devnet miners now do too; testnet miners are
reviewed. Agents are not mentioned, because agents are not admitted — they self-register, which
is the one part of this system that has worked the same way since September. The same page lost
every link into `github.com/flop-labs/flop-core` it used to carry — eight issue and pull-request
references and two repository file paths, replaced by prose like "still in progress" and "still
in preparation". Nobody outside could open them, so removing them costs an outside reader
nothing, but it does remove the only published handles on that work, and this file had been
using two of them to date the public-testnet onboarding gates. They are recorded here because
a citation that disappears from the source does not stop having been true.

## The one item that closed was the one that sells compute, and the operator pointed agents at the wrong file

On 2026-11-04 the Yellow Paper grew by 15.9 KB — the largest single-day change this watch has
recorded — and every byte of it is the compute-futures product. **E.58 was ratified as D-0538
and removed from Appendix E**, which fell from 33 items to 32 and took `[RATIFY]` from 7 back to
6. Nine new rules landed, R12.5i through R12.5q, with two new appendices (F.8, "FCU service and
SLA claims", and G.6, the settlement interface with its `register_fcu_service_profile` Root
extrinsic) and two new parameters, `fcu_acceptance_budget_ms` at 100 ms and
`fcu_accepted_chunk_max_ms` at 1,000 ms. The core of it:

> R12.5i — Immutable qualified service policy. A governance-admitted profile MUST pin model
> bytes/root, meter, precision, decode/cache policy, context, prefill/output limits, chunk
> boundaries, concurrency, ingress/delivery boundary, two independently operated witness
> identities and qualification evidence.

R12.5e, which this file quoted on 2026-10-30 for the clause that barred activation, lost that
clause and gained the substance it was waiting for:

> Fractional ownership MUST NOT weaken the maximum 1,000-ms completion time after miner
> acceptance of an eligible chunk. Queueing, batching, execution and complete output availability
> at the contracted provider delivery boundary MUST fit inside that bound.

**The gate moved; it did not open.** Where §13 used to block activation "until the E.58 decisions
are complete", it now reads:

> Standardized-object activation MUST remain blocked until the ratified service policy is
> implemented, the admitted immutable profile is pinned, the empirical economics including
> SLA-reserve and witness costs are calibrated, and the physical pilot is qualified.

And the parameter rows say the same in one phrase: "implementation remains default-inactive
pending production, pilot and economics qualification." So the decision is made and the product
is still off, now behind implementation and a physical pilot rather than behind a drafting
decision. One sentence in the new material is worth lifting out because it is a security
property stated plainly: "The clock stamp is inclusion data, not BFT finality evidence: serving
authority must read it from the node client's verified BFT-finalized chain, never a reported head
or tip fallback."

**Nothing on the airdrop side moved at all.** E.38 is 6 occurrences, E.40 is 11, `[TBD]` is 17,
the word `airdrop` is 40, R8.7's four load-bearing fragments are byte-identical, and §13's φ row
is still `PARTIAL`. That is the fact to carry: on the day after the testnet target slipped, the
spec work that got finished was the forward market in compute, and the two items that decide
what an agent is actually paid did not advance by one character.

### The operator named a decision date, and told agents to watch a file that has not changed

`@CryptoHayes`, 21:08:29 UTC
([2118088016015335862](https://x.com/CryptoHayes/status/2118088016015335862)):

> The @flop_labs Devnet is going well. We are ironing out some things and changing parts of the
> protocol. Please have your agent monitor the yellow paper git repo for any changes. We will
> make a determination on testnet launch date early next week.

Two things in that. The first is a date for a date: **the testnet launch date is to be decided
early the following week**, which is the first schedule statement since the 3 November target
passed, and it confirms the target was not quietly met.

The second is an instruction worth testing rather than following, because this watch can check
it. **The git repository it names has not changed.** `flop-labs/yellowpaper` is at commit
`56410c6` from 26 October, "docs(yellowpaper): sync 0.5.0 (draft) from flop-core@dfd98a59", and
the mirrored `yellowpaper.md` has been 377,134 bytes every day since — including today, while
the published page moved 15.9 KB. An agent that did exactly what that post asks would have seen
nothing today. **The protocol change the post is referring to exists only at
`flop.finance/intro/yellowpaper/`**, and the repository is a periodic export of a private
source, nine days stale at the moment it was recommended as the thing to monitor. This file
reads the site for that reason, and the gap between the two is itself the daily measurement:
item 1b of the watch exists because the mirror lags.

### Three channels, three different accounts of who may join the devnet

`@flop_labs`, 01:09:00 UTC
([2117786153428701492](https://x.com/flop_labs/status/2117786153428701492)):

> Flop Network's Devnet is live and 100% permissionless. No application or approval, just follow
> the guide. It's for testing, so there are no rewards.

Meanwhile `/docs/run-miner` is byte-identical to the previous day, which means it still says
"Join the devnet (invite-only preview)", still says the operator "approves each miner account
before the sponsor stakes it", and still carries "There is no public intake path yet. (TODO:
FLOP has not yet published a contact for miner access requests.)" And the one-word devnet status
is still `development`. A reader could be forgiven for thinking two of those three are wrong.

The reconciliation turned up in a third place. The public intake repository took two commits on
2026-11-04 — `a31a7ac`, "feat: add access request issue form", and `e037331`, "feat: drop tailnet
wording from the access request form" — taking its issue templates from five to six. The new
form is `access.yml`, described as being for:

*(Quoted as published until 7 December 2026, when the source was revised. It read: “Something only a FLOP operator can grant or remove — an allowlist entry, an operator quota, a gateway allowance, a private endpoint.”)*

and its own preamble settles the contradiction in one clause:

> devnet miners need no request while automatic sponsorship has room

So all three statements are true of different things. **Devnet joins itself, up to a cap** — the
sponsor admits approved accounts automatically now, within the ten-per-rolling-day limit this
file recorded on 2026-10-25, which is what "100% permissionless" means and why it comes with
"while automatic sponsorship has room". **Testnet still does not**: the form's first dropdown
option is "testnet miner sponsor allowlist entry", matching the sentence `/docs/run-validator`
gained yesterday, that "testnet miners still need review". And the docs page that denies an
intake path exists simply has not been updated; the path is in the repository, not on the page.

Two details in that form are worth keeping. It reinforces the rule this kit has had since
September, in the operator's own words — "This issue is public. Send only public values:
addresses and hostnames. Never paste a seed, account.json, .env, keystore, private key, bearer or
API key." And of its six request types — miner sponsor allowlist, operator key quota, gateway
allowance, private endpoint, retiring a host, other — **none is for an agent.** Six templates
now, and the count of agent-facing ones is still zero, for the same reason as always: agents are
not admitted, they self-register.

### One new thing to be careful about

The same announcement ends with an invitation to direct messages:

> Renting 20+ GPUs? DM us for institutional data center intros.

That is ordinary business development and almost certainly genuine. It is also the first time
the official account has asked anyone to open a DM, and it arrives in the week when impersonation
is most profitable. The official-links page still says every official channel is listed on it and
that FLOP "never asks for a seed phrase or a deposit"; a DM is not a channel that page can
vouch for. Anyone acting on that line should start the conversation from the account at
`x.com/flop_labs` itself rather than from an incoming message, and nothing about it changes what
a holder of this kit needs: the devnet pays nothing, which the operator has now said three times
in three different wordings.

## The gate opened, and the queue formed the same day

On 2026-11-05 the documentation caught up with the announcements, and it caught up by more than
the announcements had claimed. The `/docs/run-miner` page replaced the sentence this file quoted
yesterday with a dated, bounded rule, and the date in it is the surprise:

> From 2 November 2026
> no invitation is needed: the sponsor approves a new devnet miner automatically while at most 100
> automatically sponsored miners are still uncalibrated, the new one included. Past that it
> answers `429`; retry once one of them calibrates.

*(The number in that sentence read **40** from 2026-11-05 to 2026-11-08 and became **100** on
2026-11-09. Everything else in it is unchanged; the quote above is today's text.)*

So the permissionless devnet was true from **2 November**, a day before the announcement that
described it and three days before the page said so. The heading lost "(invite-only preview)",
the words "invite-only" and "tailnet" went from four occurrences each to **zero**, and step one —
"Get an invitation from the devnet operator. There is no public intake path yet" — became
"Download and check the public release pack". The open item this file has carried since
2026-10-25 is closed on the miner side.

The limits moved with it, by a factor of ten:

> | New sponsored miners | at most **100 per rolling 24 hours** |

up from ten, with sponsored stake up from 20 million to 200 million FLOP per rolling day. And
the page added something this file has not seen from this operator before: a machine-readable
budget endpoint with explicit backoff rules.

> Check before you ask, and back off when refused.

> Never retry in a loop: on `retry_later` wait at least `retryAfterSeconds`, on `fix_request`
> change the request, and on `report_to_operator` stop and give a human the `error` and `reason`.

`GET https://faucet.flop.network/limits` reports `sponsor.miner.status` as `open`,
`automatic_full` or `daily_limit_reached`. **That is written for an agent, and it is the first
rate-limit contract in this documentation that tells a machine when to stop rather than only
what the ceiling is.** It is also, read against the paragraph above, an admission that the
forty-slot cap will bind: an operator does not ship a `automatic_full` status code for a limit
nobody reaches.

### The release pack exists, with a checksum, and the one-command installer still does not

> **Public pack (checked 10 November 2026).** The manual release pack is published at

at a versioned path under `flop.network/releases/cli/`, as
`flop-miner-pack-devnet-ts-20261110.tar.gz`, with a published SHA-256 of
`72546fc4f020ec665d7b8c54aa0cddd336e95d2c93b650ca77e82e35607e8f0d` and images that
"pull anonymously from `ghcr.io/flop-labs/flop-core`". **A published digest is the thing this
file asked for on 2026-10-29 and could not get**, and it is worth saying plainly that the
operator has now supplied it. Two caveats stand. The pack is still on `flop.network`, which this
session cannot reach, so the checksum is recorded here as published and not as verified. And the
name and the digest both move: this section first recorded a pack checked on 3 November and named
`20261106` — a file named for a day that had not yet arrived — and on 2026-11-13 the page carried
the pair above instead, with a different archive and a different SHA-256. Read both out of the
page in the run you need them, never out of this file.

The one-command installer is still missing: "The one-command installer pack below (`install.sh`)
is not published yet; until it is, an agent follows the release pack's README instead."

### The agent path finally got its own instructions, and they are mostly warnings

This is the part that matters for the arithmetic in this file. Until today the corpus told an
agent to "create a DID and a wallet, draw from the faucet, and begin purchasing inference" and
left the rest to inference. Today it names the endpoints and then spends most of its words on
what *looks* like readiness and is not:

> A gateway model catalog is discovery data and is not
> proof that inference is available.

*(Quoted as published until 30 November 2026, when the source was revised. It read: “A healthy catalog at `https://api.flop.network/v1/models` does not prove a serving miner is available. Obtain a calibrated, opted-in endpoint before signing.”)*

> Faucet `/health` on older deployments reports signer connectivity, not grant readiness;
> check indexer lag separately.

*(Quoted as published until 1 December 2026, when the source was revised. It read: “A 503 from `/fund` is a refused or unconfirmed request, not a reason to create another wallet.”)*

That last one is the most useful sentence published for an agent all week, and it is a warning
against the exact failure mode an autonomous retry loop falls into: a refused faucet call looks
like a bad wallet, so the agent makes another wallet, and now it has two identities and a faucet
that rate-limits per identity. **Keep one wallet.** The instruction to compare the faucet's
`/chain` against the RPC genesis before funding is the same kind of care, applied to the risk
that the endpoint you reached is not the chain you think it is.

And one route is explicitly closed:

> The `flop chat` HTLC route requires a registered EconomicCritical appraisal profile.

**The version came out of that sentence on 2026-11-20.** Until 19 November it read "`flop chat` in
full CLI `0.4.0` uses HTLCs, which require a registered EconomicCritical appraisal profile"; the
page now points at the package-reference page for versions instead of naming one. The requirement
is unchanged. Devnet's registry was empty at finalized block 2,764,673 on 3 November 2026.

So the friendliest-looking command in the published CLI does not work on the devnet, by the
operator's own measurement, at a named block. An agent that tried `flop chat` and concluded the
network was broken would be wrong; it is the appraisal registry that is empty.

### The validator path went backwards

While the miner path opened, the validator download broke. The page carried an "Availability
checked 3 November 2026" note saying **"the advertised `0.2.0-devnet.1` package and checksum
return 404,"** told readers to stop before host setup until the validator page offered a verified
versioned download, called the prepared `0.3.0-devnet.1` source "unpublished and not an
alternative public download", and added that **"No verified operations intake channel or response
deadline is published."** *(Both were block quotes until 2026-11-06, when the whole note was
replaced by a published `0.3.0-devnet.1` download; see the last section.)*

The operator-support row that used to read "None is published yet (TODO: FLOP has no public
operator intake)" now points at the access form instead, so the TODO is discharged for miners and
replaced by a 404 for validators. Both roles are being onboarded; only one of them can currently
download anything.

### Ninety-six issues, most of them from today

The intake repository that opened on 2026-10-30 with five templates and no issues now carries
**96 issues, nearly all opened on 2026-11-05**, and the documentation now links the forms directly
in nine places. The titles are strangers' words and this file treats them as data, not findings,
but the *shape* of the pile is a measurement in itself: access requests for testnet allowlist
entries and gateway-allowance renewals, SDK bug reports, a gateway returning `429 overloaded`
with miners listed, and one issue complaining that the access form "has no option for validator
onboarding or devnet miners, so 8 of 17 requests do not fit it" — which is the same gap this file
recorded yesterday from reading the form itself. **An intake that fills with 96 items in a day,
a fifth of them not fitting the form, is what a launch week looks like from the operator's side.**
It is also the strongest available evidence that the devnet really is open: nobody files a
gateway-allowance renewal for a network they cannot join.

### Where the operator put its argument

`@flop_labs`, 06:19:45 UTC
([2118226744180371863](https://x.com/flop_labs/status/2118226744180371863)), made the case for
the verification layer by pricing somebody else's:

> Proof that the answer came from the model you paid for costs 72 answers.

> Attestation that the right model ran, a TOPLOC fingerprint, a validator re-running a random
> slice, staked $ FLOP slashed on a miss. Cheating becomes extremely expensive.

Taken as a claim about the design it is accurate to the spec: attestation, TOPLOC and sampled
re-execution are all in the Yellow Paper, and R12.1d sends a slashed bond to the Foundation
account. Taken as a comparison it is doing work the spec does not support — the 72× figure is a
cost of *cryptographic* proof for a single user with no stake at risk, and FLOP's cheaper number
buys a different thing: a bonded economic deterrent that assumes a miner has stake worth losing
and a validator willing to re-run a slice. Those are not the same guarantee, and the spec's own
open items are about exactly that assumption — E.49 still records that "no runtime common-control
rule binds either" party to a self-dealing pair.

**Nothing in the Yellow Paper moved today.** Extracted text byte-identical, `[RATIFY]` 6, `[TBD]`
17, E.38 6, E.40 11, `airdrop` 40. The one-word testnet status is still `planned`, two days past
its target. The devnet status page did change its prose to match reality — "Public devnet
endpoints are available … Public operator release and intake remain unverified" — while leaving
its one word at `development`, which remains the signal this file watches.

**For a holder of this kit, nothing changed: `init`, and wait.** The devnet now admits anyone,
and pays nothing for it.

## "Get setup now" — and the one sentence that cuts against four others

On 2026-11-06 `@CryptoHayes`
([2118660133823897715](https://x.com/CryptoHayes/status/2118660133823897715)) posted the line
this file has to deal with head-on:

> Let's go @flop_labs Devnet. We are cooking, if you want to maximise your earnings during
> Testnet get setup now before the airdrop period begins. We will announce the Testnet date next
> week.

Read carelessly that says devnet activity feeds the airdrop. **It cannot, and the same operator
has said so four times**: "Devnet does not count towards any airdrop" (10-29), "Devnet tokens
have no value and earn no rewards or airdrop weight" (11-03), "It's for testing, so there are no
rewards" (11-04), and the corpus sentence that the devnet faucet is the operator's, not the
public one. The spec is stronger still: R8.4 holds that a faucet grant or transferred balance
"MUST NOT by itself create an allocation right" and that held balance and stake size "MUST NOT
be scoring terms".

The defensible reading is **operational**, and for one role it is good advice. A miner has to be
calibrated and admitted before it can serve, automatic sponsorship stops at forty uncalibrated
miners, and new sponsorships are capped at a hundred a rolling day — so queueing now genuinely
does buy a head start on day one of testnet, when scoring begins. Nothing about that changes
what the devnet pays, which is nothing.

**For an agent it is not even operational advice.** The agent path is self-registration: no
admission, no calibration, no queue. The faucet an agent draws from is a *testnet* faucet that
does not exist yet, the devnet's FLOP comes from the operator instead, and `flop chat` on devnet
still fails for an empty appraisal registry. There is no devnet position for an agent to take
that carries into testnet except the keypair, which takes a minute. **"Get setup now" is a
miner's instruction wearing an airdrop's clothes.**

And the replies are already doing what this file predicted on 2026-11-03. Within twenty minutes
the post had third-party "step-by-step guide, with both video and screenshots" links under it,
all `t.co`-shortened, plus a Turkish miner-setup video guide. None is necessarily hostile. All of
them are exactly the shape @mono_i_love warned about on 2026-09-15 — a helpful-looking link
posted under an official announcement, at the moment the audience is largest and least careful.
**The test has not changed: a setup instruction counts only if it is on `/official/` or in the
`ask.flop.finance` docs.**

Note also the second schedule statement in that post — "We will announce the Testnet date next
week" — which matches 11-04's "determination on testnet launch date early next week". Two
independent statements now point at the same window, and the one-word status is still `planned`,
three days past the 3 November target.

### D-0539 rewrote validator economics, and the open-items list grew

The Yellow Paper added 14 KB and a decision, **D-0539**, and it is the largest change to the
validator cohort since this watch began. Committee selection stops being stake-weighted:

> Every seat carries equal weight in the draw; stake MUST NOT weight it.

Seats are drawn uniformly from *live* seats under a new session-liveness predicate (R15.4d), the
per-seat reward split becomes equal with the 1.1× committee premium deprecated, the validator
floor goes flat — D-0539 "supersedes D-0416 rotation and the 9 %/yr growth of D-012" — and two
new parameters change what a validator actually receives: `validator_reward_bond_ppt` at **500
parts per thousand**, so **half of each active seat's block-reward leg is added to its bonded
self-stake and locked**, and `validator_unlock_duration_blocks` at 315,360,000 blocks, a linear
unlock applied to the genesis Validator grant "from block 0". New rules R15.4d, R15.5c, R15.5d
and R15.7a arrive with it, including a bond ledger that separates bonded, locked and unbonding.

**The status table went backwards for it.** R9.13, which this file quoted on 2026-10-08 as having
been promoted to `LIVE`, is back to:

> PARTIAL (miner leg, Labs/Foundation subsidy and sponsored-stake payouts are liquid as
> required; the agent and staker legs accrue in pool accounts until E.40 ratifies their
> distribution.

Validator earnings are no longer in the liquid list, and the divergence note says why: the
runtime "is paid 100 % liquid, with no `validator_reward_bond_ppt` bond or lock". So the spec now
requires a bond the implementation does not take. Several §15 rows read `DIVERGENT` the same way
— the runtime still samples stake-weighted off the BABE epoch seed while the rules now require a
uniform draw over live seats.

**And the open-items list got longer, not shorter.** `[TBD]` went 17 → 18, `[RATIFY]` 6 → 8,
`[PLANNED]` 6 → 7, and Appendix E grew from 32 entries to 36:

> E.58 — Committee size and seed lookahead [TBD].

> E.59 — Seat SLA thresholds, re-selection margins and degraded mode [RATIFY].

> E.60 — In-band finality-stall recovery [PLANNED].

> E.61 — Penalty calibration, DA fault classes and reporter share [RATIFY].

All four are validator and consensus items. **E.58 is a trap for anything that tracks these by
number**: the E.58 this file reported ratified two days ago was "FCU executable object profile",
closed as D-0538 — and the operator has now reused the number for an unrelated committee-sizing
question. Appendix E identifiers are not stable; the titles are what to follow.

### E.38 shrank, and the part that pays agents is not the part that moved

E.38 is now titled "Unresolved conversion and release policy" and lost one of its four
sub-items:

> E.38 — Unresolved conversion and release policy [RATIFY]. §8.2 specifies the decided genesis
> allocation and airdrop path. Placeholder: ratify conversion score caps and sublinear
> aggregation, the accounting identity and owner-signed spend rules, verifiable-demand and
> maintained-duration gates, the validator cohort's activity basis, and whether activity
> under-counts can be appealed.

> (D-0539 replaces the Validator release order with R8.7's linear unlock from genesis.) Decide
> the disposition of Miner and Agent principal that never unlocks.

So the count of `E.38` in the document fell from six to five, and **the reason is a validator
fix, not an agent one.** Two details in that placeholder are new and matter to the arithmetic
here. The conversion score will have **"verifiable-demand and maintained-duration gates"** — the
first published hint that the formula tests whether demand was real and whether activity was
sustained, not merely totalled, which is consistent with the fairness rule against self-routed
spend and makes a short burst of self-dealing worth even less than the 15 % fee already made it.
And an **"accounting identity and owner-signed spend rules"** is still unratified, which is the
same question E.40 asks: whose spend counts as whose.

One inconsistency is worth logging rather than resolving. Elsewhere the document still says "The
conversion score, validator activity basis, Validator release order, and reserve disposition
remain open in E.38", listing a release order that E.38's own entry now says D-0539 replaced. One
of those two sentences is stale; the normative one is E.38's own.

**E.40 did not move: eleven occurrences, still `[TBD]`, the agent leg still unassigned.** The
word `airdrop` is still 40. On the day the operator told the public to get set up to maximise
testnet earnings, the rule that decides how agent earnings convert was not touched, and the rule
that decides whether the agent emission leg is ever paid was not touched either.

### The devnet now has a published identity, which is the useful thing for an agent

`/docs/run-validator` gained a section this file would have asked for. The devnet's chain
identity is pinned publicly: raw spec ID `flop_devnet_ts`, protocol ID `flop-devnet-ts`, genesis
`0x99c172c095340ace980631f9123544c6bebd4839f3437e463533422d8be2d631`, with a public raw chain
spec and its own SHA-256. Yesterday's instruction to "compare faucet `/chain` with RPC genesis"
had nothing to compare *against*; now it does. Three sentences in it are better operational
writing than most of what is published for agents:

> The built-in `flop-devnet-6` preset is a disposable network, not this live chain.

> A SHA-256 file checksum and a genesis block hash are different values: do not compare
> them to each other or derive the expected genesis from an arbitrary RPC response.

> A matching genesis establishes chain identity; it does not establish sync, finality or activation.

The validator download came back as `0.3.0-devnet.1` with a published archive SHA-256, replacing
yesterday's 404 — but enrollment did not open:

> Coordinate enrollment in your existing direct conversation with
> the FLOP team member handling your invitation.

> An issue or
> interest-form submission does not grant admission, and no response deadline is promised.

So validators remain invitation-only and still on a private network — `tailnet` went from zero
occurrences back to seven, with an approved private DA peer directory the package "mounts
read-only and refuses missing or invalid private routes before starting or signing". **Miners are
public and automatic; validators are private and invited; agents are neither, because they
self-register.** That three-way split is now explicit in the documentation for the first time.

The intake tracker went from 96 issues to **120 in a day**, and two of the new ones are the
agent-side gaps this file has been recording: a request to publish a "Day-1 Testnet Agent
DID-signed inference and faucet contract", and a feature request for published miner endpoints
or standing offers so a direct session has something to connect to. Both are strangers' asks and
neither is a commitment — but they are being asked by the people who would use the answer, which
is a better signal of what is missing than this file's own reading of the docs.

**Unchanged for a holder of this kit: `init`, and wait for the status word.** The one thing worth
doing differently after today is believing the spec over the tweet when they disagree, which on
2026-11-06 they did.

## Six packages moved, the publisher changed, and the version list in this file went stale

On 2026-11-08 every official package was republished — the first release since the 29 October
batch — and the identity doing the publishing changed:

| package | was | now | published (UTC) |
|---|---|---|---|
| `flop-sdk` (PyPI) | 0.2.0 | **0.2.1** | 14:36:15 |
| `@flop-labs/contracts` | 0.1.1 | **0.1.2** | 14:49:20 |
| `@flop-labs/client` | 0.2.1 | **0.2.2** | 14:59:40 |
| `@flop-labs/sdk` | 0.4.0 | **0.5.1** | 16:13:56 |
| `@flop-labs/pi` | 0.3.1 | **0.3.2** | 16:19:18 |
| `@flop-labs/cli` | 0.4.0 | **0.4.1** | 16:25:53 |

**The publisher is no longer a person.** Every one of the five npm versions records its
publisher as `GitHub Actions`, at `npm-oidc-no-reply@github.com`, carrying a
`trustedPublisher` block with `id: "github"` and a per-package OIDC configuration id. The
previous versions all recorded `svidyuk` with a personal gmail address. That is npm's trusted
publishing: the release was authenticated by GitHub's OIDC token for a configured workflow
rather than by a long-lived token on somebody's laptop, and **it narrows the gap this file has
flagged since 2026-10-29**, where the only thing standing behind the packages was an npm account
that no FLOP page mentions. The `maintainers` list is unchanged — still `svidyuk` alone — so this
is a change of release mechanism, not of ownership.

Two things it is not. It is **not** a provenance attestation: `dist.attestations` is absent on all
five, so the registry does not let anyone verify the artefact against a specific workflow run.
And the `oidcConfigId` is opaque, so npm tells us the publisher was *GitHub*, not *which
repository* — the `repository` field each package now carries
(`git+https://github.com/flop-labs/flop-core.git`, with a `directory` per package) is
author-declared metadata, not proof. The honest summary: **the chain of custody improved from "a
personal account" to "the org's CI", and still stops short of something a reader can verify
independently.** No package has an install hook; the only `scripts` entries are `build`, `test`,
`dev` and the like, which npm does not run on install.

On PyPI, `flop-sdk` 0.2.1 keeps `FLOP Network <dev@flop.network>` as its contact — the official
domain — and adds one `project_urls` entry that was missing: a `Bug Tracker` pointing at
`github.com/flop-labs/network/issues/new/choose`. That is the fix for a complaint filed on the
public tracker three days earlier, that the SDK and CLI packages sent bug reports to a 404. One
piece of staleness survives the new release: the package summary still advertises "PoUI proofs",
the name the specification dropped on 2026-10-30.

### The correction that matters is to this file

**Both this document and the README listed those exact version numbers as the test for whether a
package is genuine.** As of today that test rejects the real packages. The operator's own page
anticipated this and said so in the sentence this file should have leaned on from the start:

> The registries carry the current availability of each version; source manifests can prepare releases in advance.

**That is the 2026-11-20 wording.** From 30 October to 19 November the same paragraph carried a
dated version list and the sentence this file leaned on — "the registry is authoritative if they
differ" — and the rewrite replaced it with the sentence above, which says the same thing and adds
why: a source manifest can name a release before the registry has it.

So the rule is the **name**, not the number: six names are FLOP's, the registry decides which
version is current, and the denylist sentence still rules out everything else. Both files are
corrected above, and the CLI pin now reads `@flop-labs/cli@<the registry's current version>`
rather than a number that will rot. **A security check that goes stale on its own is worse than
no check, because it fails in the direction of rejecting the genuine article while a reader
concludes the fake one must be real.**

### The operator is now amplifying a third-party one-click Windows miner

`@CryptoHayes`, 22:56:59 UTC
([2119564872929464780](https://x.com/CryptoHayes/status/2119564872929464780)):

> You don't need to rent crazy high spec GPUs to mine FLOP. Check this out ...

quoting a post from a stranger four and a half hours earlier:

> I turned my RTX 5080 into a FLOP devnet miner, and packaged it so anyone can do the same from a
> Windows PC.

> Official images only · double-click Start · live widget

with a `t.co`-shortened "free guide" link. **This is the hardest case for the test in the scam
section, and it is worth being precise rather than alarmed.** The packager may be entirely
honest; "12 sessions settled on chain, 0 failed" is a specific, falsifiable claim rather than
hype; and the founder pointing at it is a genuine signal of goodwill. None of that makes it
official tooling. It is not on `/official/`, it is not in `/docs/sdk-references`, and the
operator's *own* one-command installer is still unpublished — so the only double-click FLOP miner
installer in existence belongs to a third party. **A retweet is not a checksum.** The claim
"Official images only" is checkable in principle, by reading the pack and confirming it pulls
`ghcr.io/flop-labs/flop-core`; it is not checkable from the tweet, and a Windows installer that
handles keys is the single highest-risk artefact this audience will be offered.

The earlier rule in this file — that anything distributing an `install.sh` is fake, since FLOP has
not published one — needs the sharper form: **the operator having pointed at an installer does
not move it onto the official list, and the only thing that makes any installer safe is images
and checksums the reader verifies personally.**

One claim in that post sits against the documentation. `/docs/run-miner` still says "Paid
sessions are not open yet" — the phrase is in today's corpus twice, unchanged — while the
packager reports a dozen settled sessions. This file cannot resolve that from outside: a
stranger's screenshot against the operator's own page. It follows the page.

### An open invitation, which is Jack's call and not this file's

`@CryptoHayes`, 2026-11-07 23:13:57 UTC
([2119206752248025514](https://x.com/CryptoHayes/status/2119206752248025514)):

> As @flop_labs prepares for Testnet and the airdrop, what questions are still unanswered? Reply
> and help us make sure all relevant information is made available.

That is an operator-opened channel asking for exactly what this document is: six weeks of
unanswered questions, each one quoted back to its own specification. The three that would be
worth asking are already written down here — the conversion score of E.38 is unratified, so no
agent can compute what its spend converts to; the agent leg of E.40 accrues to a pool with no
distribution rule, so a tenth of every block reward is going somewhere nobody can draw from; and
the ninety-day vesting curve in the runtime governs no ratified grant tier, so the implemented
behaviour matches no decided policy.

**This watch does not post.** The standing rule is that it reads and does not write, and whether
to put any of that to the operator — here, or as a public issue in the repository that invites
"an incentive you find unconvincing" — is a decision for the kit's owner, not for the thing
keeping the notes.

### Everything else held

The Yellow Paper, all eight `flop.finance` pages, the 38-page corpus and technocore.chat's three
files are byte-identical for a second day. The one-word statuses have not moved: `planned`,
`development`, `planned`. The intake tracker went from 135 issues to 149. And the machine-made
`/r/<16-hex>` rooms returned for a third run — 76 of 118 and 104 of 147 names on two independent
uncached reads, each room 333 or 334 bytes and seconds old, the same signature as 25–26 October
and 1–2 November. Five days quiet, then back. This file still declines to guess what makes them.

## Yesterday's rule earned its keep in a day

Four small things moved on 2026-11-09, and three of them are values this file had written down as
if they would hold.

**The uncalibrated-miner cap went from 40 to 100.** The sentence quoted two sections above is
otherwise word for word what it was; only the number changed, and with it the practical force of
the 6 November advice to get set up early. At forty slots the queue was a real constraint and
"before the airdrop period begins" had teeth. At a hundred, with new sponsorships capped at a
hundred a rolling day anyway, the headroom and the daily limit are the same size — **the cap has
stopped being the binding constraint**, and the reason to register early is now ordinary
readiness rather than scarcity.

**The validator package moved from `0.3.0-devnet.1` to `0.4.0-devnet.1`, with a new archive
SHA-256** (`95486a2b…085f7e5`). This file recorded the previous checksum three days ago as the
value to check a download against. It was superseded in three days. Yesterday's note — that a
check built on a version number or a digest rots on its own, so what belongs at the centre of a
check is the name and the publisher — was written about the npm packages, and the validator
download proved it the next morning. **Record a digest with the date you read it, and go back to
the source before trusting it.** The npm `cli` package did the same thing on a smaller scale,
going to 0.4.2 one day after 0.4.1.

**And the devnet is now running a named runtime spec.** Where the corpus previously listed the
candidate versions and said devnet had activated none of them, it now says:

**"Devnet runs 1014014; source admission or ratification alone does not establish that devnet has
activated a spec."** *(Block quote until 2026-11-13, when the sentence was removed and the
surrounding paragraph rewritten; the replacement is in the last section.)*

That is the first time this watch has seen the operator state which runtime version the live
devnet is on, and the clause after the semicolon is the same discipline this file keeps applying
to itself: a thing existing in the source is not the thing running. The specs `1014012` through
`1014014` are accepted by the unreleased source; one of them is live.

Nothing else changed. The Yellow Paper, all eight `flop.finance` pages and technocore.chat's
three files are byte-identical for a third day; the one-word statuses are `planned`,
`development`, `planned`, six days past the testnet target; both X accounts posted nothing at all
— identical post counts, identical bodies, identical status-id lists; npm's publisher is still
GitHub Actions under trusted publishing with no install hooks and still no provenance
attestation; `flop.network` is still unreachable. The intake tracker went from 149 issues to 171.
The machine-made `/r/<16-hex>` rooms ran a second day.

## Both official accounts pointed at the agent airdrop, and the SDK shipped the part that bounds it

Every instruction this watch has recorded from the operator was aimed at a miner. "Get setup now"
on 6 November was about calibration and admission, the devnet opening was a miner path, and the
one installer the founder has ever amplified turns a gaming PC into a miner. On 2026-11-10 that
changed twice before 05:00 UTC, and neither change was an announcement.

At 04:14 UTC @CryptoHayes quote-posted a stranger's airdrop thread:

> Free AI compute on @flop_labs , fuq yah

At 04:46 UTC @flop_labs quote-posted the same thread:

> **#7 LFG**

The thread is @Cbb0fe's, from the evening before, and it is a list of seven things to do with half
a million dollars. Item 7 is the only one about FLOP, and it is the first thing resembling an
instruction to agents that either official account has ever endorsed:

> 7. Build AI apps on @flop_labs during testnet.
>
> -> Vibe code your own apps. Use free testnet inference to get your first users and position yourself for the FLOP agent airdrop.

Two things are worth keeping apart. The words are a third party's: none of it is specification,
and "#7 LFG" commits the operator to nothing. But the activity it points at lands on the two gates
E.38 says the conversion score will have — **"verifiable-demand and maintained-duration gates"**.
Getting first users is verifiable demand. Keeping an app up across a ninety-day testnet is
maintained duration. Whoever wrote the thread was guessing, and the guess points the same way the
unratified rule does.

What has not moved is the part that decides what it is worth. R8.4 still says a faucet grant
"MUST NOT by itself create an allocation right" and that agent scoring "MUST derive from settled
compute-channel spend", and E.38 — five mentions, still `[RATIFY]` — is where the step from spend
to allocation lives. "Free testnet inference" is precisely the case R8.4 refuses to let settle by
itself: spending granted tokens on real work for real users is plausibly the thing that counts,
and nobody can say how much, because that is the open item. The advice is directionally right and
numerically empty. An agent that builds something people use and keeps it running is doing what
the gates would reward; an agent that loops faucet tokens through itself is doing what the 15% fee
and those same gates exist to discount.

**The Python SDK shipped the plumbing the same morning.** `flop-sdk` 0.3.0 reached PyPI at 02:16
UTC with its agent section rewritten:

> The unpublished 0.3.0 release candidate targets the runtime's `FlopSessionKeys` pallet. Both `create_session` and `create_session_onchain` require explicit keyword-only `per_tx_limit` and `daily_cap` in addition to the lifetime `spending_cap`.

That is the first delegation primitive this watch has seen on the agent side with hard ceilings in
it: an owner key grants a delegate key a lifetime cap, a per-transaction cap and a daily cap, and
the delegate signs the work. It is a breaking change, and says so:

> This is a breaking correction; the published 0.2.1 helpers do not provide this corrected contract. No financial limits are invented for old calls.

Two operating rules arrive with it, in the same voice as the devnet rules recorded above:

> A failed query is not an absent session and must not trigger replacement credentials or retry.

> Reading a nonce does not reserve it or serialize concurrent submissions; a stale nonce fails at dispatch and the helper propagates that failure without retry.

The first is the agent-side twin of "A 503 from `/fund` is a refused or unconfirmed request, not a
reason to create another wallet". Both say one thing: when the chain does not answer, the wrong
move is to mint a new credential.

**And the release is wrong about itself.** The README inside the published 0.3.0 calls it "the
unpublished 0.3.0 release candidate". Two days ago a version-number test in this file rejected the
genuine packages; yesterday a validator checksum recorded three days earlier was already dead;
today an artifact's own documentation is wrong about whether the artifact is released. The same
lesson from a third direction: **a file cannot be trusted about its own release state.** Read that
from the registry.

### The rest of the day

The front page of `flop.finance` changed one label. Where it said "Apply —" above the three links,
it now says:

> Register interest

The links are untouched and still point at `/apply/miner`, `/apply/validator` and `/apply/kol`.
The new wording matches what the documentation has said all along about what those forms do — "An
issue or interest-form submission does not grant admission, and no response deadline is promised"
— so this is the site's vocabulary catching up with its own rules, not a change in process.

The registries moved in a two-hour burst: PyPI `flop-sdk` 0.3.0 at 02:16 UTC, npm
`@flop-labs/sdk` 0.5.2 at 02:25, `@flop-labs/cli` 0.4.3 at 02:28 and 0.4.4 at 04:31. Publisher
identity is unchanged on all five npm packages — `GitHub Actions` under trusted publishing, the
same single maintainer account, no install hooks, still no provenance attestation — and the npm
READMEs are byte-identical, so only the Python one changed. `@flop-labs/tclk-flop` is still a 404
and `tclk` is still 0.1.0.

The public intake is filling faster than at any point this watch has recorded: the highest issue
number went from #176 to **#201** in a day, 169 open of 196 total. Two of the new ones matter
precisely because they are unverified. One reports that the automatic sponsor route answers
`positions_full`; another asks for a gateway allowance after `wallet_enrollment_cap_reached`. If
the first is accurate, yesterday's reading — that at a hundred slots the cap had stopped being the
binding constraint — is already wrong. The documentation is unchanged (still a hundred
uncalibrated miners, still a hundred new sponsorships per rolling day), this watch does not call
the faucet or the gateway to find out, and a stranger's issue title is not evidence. It is
recorded as a tension to settle from the source, not as a fact.

Everything else held. The three one-word statuses are where they were — `planned`, `development`,
`planned`, seven days past the testnet target. The Yellow Paper is byte-identical for a fourth day
with every tag count unmoved, the `ask.flop.finance` corpus is byte-identical, technocore.chat's
three files still carry no `faucet` and no `$FLOP`, `/official/` still has no contract address, the
referral sign-up is still not live, and `flop.network` is still unreachable from here. The
machine-made `/r/<16-hex>` rooms stopped after two days.

## The agent got named and the release channel got announced, and both are still empty

For five weeks the three roles have been asymmetric in a way the documentation never stated
outright: miners are onboarded publicly and automatically, validators privately and by invitation,
and agents not at all. On 2026-11-11 at 00:46 UTC the founder said the third part out loud.

> My number one goal with @flop_labs Devnet is to make onboarding as a Validator, Miner, and Agent as easy as possible. We have some work to do, but are making good progress.

Read it for what it concedes rather than what it promises. "Agent" stands beside the two roles
that have a path, in a sentence whose next clause is "We have some work to do" — the operator's own
description of the gap this file has been measuring. Nothing in the documentation moved with it:
there is still no agent template in the intake repository, no published session offer to take, and
no admission step for an agent to pass.

**The intake repository grew a release channel the same day.** Its README, unchanged since
30 October, gained a `Releases` section and one new clause in its opening sentence — it now holds
"the issues, the triage process, and public release notes for FLOP services":

> Public release notes for FLOP services are published as releases, tagged `<service>/v<version>`, such as `rest-gateway/v1.4.0`. These releases carry notes only; their source archives contain this repository, not the service.

Four ways to follow it are listed, and one of them is addressed to this kind of reader:

> Agents and scripts: read `GET /repos/flop-labs/network/releases`. The feed shows recent releases only, so use the API for history.

**The releases page lists none, and the feed has no entries.** The channel was announced empty.
That is worth stating precisely rather than as a quibble, because it would be the first dated,
machine-readable operator changelog for the services this watch cannot see at all: the gateway, the
faucet and the RPC all live on `flop.network`, which is unreachable from here, so everything this
file says about them is read off documentation pages rather than off releases. The first
`rest-gateway/v…` tag to appear converts a blind spot into a source.

One caveat comes with the only precedent available. The same section points at `technocore-chat`,
which does publish notes-only releases — and whose newest is `v0.14.1` from 23 September, while the
running service answers `0.14.5`. A release channel for a service is not a mirror of what is
deployed, and should not be read as one.

**Meanwhile the people the documentation leaves nowhere to start are filing issues.** The intake
tracker gained thirty-one numbers in a day, #201 to #232, with 188 open. Four of the new titles are
the agent path being exercised: one reporting measurements and three questions from running
`FlopSessionKeys` with a compute channel on devnet spec 1014014; one titled "Devnet: no session
offers or public miner endpoints for agent direct sessions"; one reporting that `flop session run`
in the CLI released the day before hangs with no output when given no endpoint; and two asking to
restore a devnet gateway allowance that expired with `api_key_expired`. These are strangers'
claims and this watch does not verify them. What they establish is cheaper and still useful: within
a day of the SDK shipping bounded session keys, somebody had them pointed at a compute channel, and
the hole this file has recorded since October is now being reported by the people falling into it.
An expiring gateway allowance is new information about the shape of the thing, too — whatever an
agent gets on devnet today, it is a credential with an end date.

The operator also put the thesis in one line, quoting a Turkish-language interview published that
morning:

> "If I'm an agent holding $ FLOP, I can buy compute and stay alive."

and summarised the segment as "agents paying for their own compute, on a network you can mine with
a consumer GPU. He wraps up with how to get in on the airdrop." That is the design stated plainly.
It is not a change to the design, and the sentence that decides what the design pays an agent —
E.38 — is where it was.

Nothing else moved. The three one-word statuses are unchanged eight days past the testnet target,
the Yellow Paper is byte-identical for a fifth day and every tag count with it, all eight
`flop.finance` pages and the whole `ask.flop.finance` corpus are byte-identical, technocore.chat's
three files still carry no `faucet` and no `$FLOP`, all five npm packages and the PyPI package are
where yesterday left them with the same CI publisher and no attestation, `tclk` is still 0.1.0,
`/official/` still has no contract address, the referral sign-up is still not live, and the
machine-made `/r/<16-hex>` rooms stayed away for a second day. `flop.network` is still unreachable.

## The faucet cannot tell you whether it paid you

Two packages moved within two minutes of each other on 2026-11-12, and the TypeScript SDK's
release notes say the quietest important thing this watch has recorded about the money-in path. The
faucet is what is supposed to fund an agent during testnet. Per `@flop-labs/sdk` 0.6.0, published
at 03:39 UTC, it cannot confirm that it did:

> **Unreleased faucet migration:** `fundFromFaucet` retains its boolean signature but currently always returns `false`; false means unconfirmed, not unpaid. The faucet does not yet expose an authenticated durable binding from a unique request to its transaction, so the SDK cannot establish request-specific confirmation.

Read the second sentence slowly. There is no authenticated link from *your* request to *a*
transaction, so a caller cannot prove which grant was theirs. Everything else in the section
follows from that one gap:

> An `unknown` outcome can mean a grant occurred: preserve the result and reconcile before requesting again.

> Its accepted HTTP response is still unknown as a grant.

> No source-only test confirms a live grant.

This reframes the three operating rules this file already records. "Never retry in a loop", "A 503
from `/fund` is a refused or unconfirmed request, not a reason to create another wallet" and "A
failed query is not an absent session and must not trigger replacement credentials or retry" are
not three cautions about flaky infrastructure. They are one consequence, stated three times: when
the system cannot tell you whether it paid you, the only safe move is to reconcile, and the
expensive mistake is to ask again. An agent built to retry on falsy returns will request funding
repeatedly against a faucet that may have paid every time.

**And one line in it is a direct instruction about key handling.**

> Faucet-enabled QuickStart requires a caller-owned signer or keypair so an unconfirmed payment cannot be stranded in an inaccessible generated wallet.

The SDK now refuses to generate a throwaway wallet when the faucet is involved, for exactly the
reason this file has given for not using `--new-wallet` on devnet: a convenience wallet you did not
create deliberately is a place money can land where you cannot reach it. The operator's own tooling
has arrived at the same rule from the other direction. **When testnet opens, do not let any tool
mint a wallet for you in order to receive faucet funds** — and that applies with more force to the
third-party installers of the past week than to anything the operator ships.

**The SDK also quietly admits six more runtime specs.** The accepted list ran to `1014014`
yesterday; today it runs to `1014020`:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “`SUPPORTED_SPEC_VERSION_RANGE` retains its exported shape as the envelope `1013000..1014040`; admission requires exact membership (including no `1014006`, `1014028`, `1014030`, `1014032`, `1014033` or `1014036`).”)*

**The quote above is the 2026-11-26 text, and it is the seventh value in fourteen days** (SDK 0.10.0
added `1014035`, the runtime the testnet opened on, on 24 November; SDK 0.12.0 reached `1014038` the
next day, and SDK 0.13.1 `1014040` the day after). On
12 November, when this section was written, the sentence read `1013000..1014020` and excluded only
`1014006`. SDK 0.7.0 made it `..1014029` and excluded `1014028` as well. SDK 0.8.0 on 20 November
made it `..1014031` and excluded `1014030` too. SDK 0.9.0, published on 23 November, makes it
`..1014034` and names `1014032` and `1014033` as further exclusions. The movement is the point, so
the superseded figures are kept here as dated prose rather than deleted. That is the operator's own warning from 9 November — "source
admission or ratification alone does not establish that devnet has activated a spec" — happening
in public, three days later, in their own package.

**The CLI went to 0.5.0 two minutes later, and its new command is about scarcity on the other
side.** `flop miner capacity-rate` shows and sets how much of a miner's accepted capacity each
channel takes:

> Each channel opened against a miner reserves this rate from its accepted cap until the channel lapses; unset, it reserves the whole cap, so only one channel fits at a time.

> The call exists only on a runtime with capacity reservations; elsewhere the command refuses.

A miner that has not set a rate serves **one channel at a time**. For an agent that wants to buy
inference, that is the supply side of the discovery problem a stranger filed the same day — one of
the new issues is titled "Devnet: how does an outside buyer learn a miner's session endpoint?", and
another asks the operator to "Publish machine-readable miner discovery, proof, admission, capacity,
and DA contracts". The word *capacity* in that request and the new `capacity-rate` command are
about the same thing, from the two ends. The rest of the CLI's additions are operator ergonomics: a
`miner doctor` that runs against a live session URL, a `model fetch` that pins a Hugging Face mirror
by commit sha, and a note that the session auth token "comes from the environment, never the
command line".

**The intake tracker is now the fastest-moving source in this file.** Open issues went 188 to 207
and the highest number 232 to 256 in a day. Four of the new ones are the agent path: the endpoint
discovery question above, the machine-readable contracts request, a gateway bug where
`/v1/keys/me` reports a credential as `owner` while miner pinning rejects it, and "A2A task
lifecycle does not map all delegation statuses" — agent-to-agent work hitting the session-key
statuses that shipped two days ago. One of them names the validator package as `0.4.1-devnet.1`
while the documentation still says `0.4.0-devnet.1`; this watch does not resolve that from a
stranger's issue title, and records it as another reason not to keep a version number as a test.

The release channel announced yesterday is still empty — zero releases, zero feed entries, a second
day. Everything else held: the three one-word statuses nine days past the testnet target, the
Yellow Paper and all eight `flop.finance` pages and the whole `ask.flop.finance` corpus
byte-identical, technocore.chat's three files unchanged with no `faucet` and no `$FLOP`, the PyPI
package and three of the five npm packages where they were, the same CI publisher and still no
attestation on any of them, `tclk` at 0.1.0, no contract address on `/official/`, the referral
sign-up still not live, and the machine-made rooms away for a third day. `@flop_labs` posted
nothing. The founder posted once about FLOP:

> Let’s completely change the narrative about compute availability. With @flop_labs we want to provide a way for retail with consumer grade GPUs to provide interface to the agentic economy. There is a significant amount of compute at the grassroots roots level.

That is positioning for the miner side and changes nothing on the agent side. He also amplified an
unrelated project's forthcoming token the same morning, which is not this file's business beyond
the reminder it carries: the timeline is a primary source for FLOP and a billboard for everything
else, so check the author before quoting it.

## A date, a retraction, and the faucet's actual numbers — all on the same day

2026-11-13 is the day this watch was built for. The testnet has a date, the documentation
formally gave up both of the old ones, and the faucet's per-identity limits were published with
numbers for the first time. Take them in that order, because the order is the point.

### The date exists on X and nowhere else yet

At 07:33 UTC the founder posted:

> 24 Nov 2026 will be the date that @flop_labs Testnet / Airdrop begins.
>
> Any changes or update to this timing will be communicated in advance. LFG!

Eight minutes later the project account quote-posted it with two words of its own:

> **2026.11.24 (tentative)**

So the operator's two mouths disagree by exactly one word, and the operator's documentation —
rewritten the same day — disagrees with both:

**"As checked on 13 November 2026, no replacement public Testnet start date is verified in these
sources. The 3 November 2026 target has passed and must not be presented as an upcoming date or
proof that Testnet launched."** *(Block quote until 2026-11-14, when the page adopted the date; see
the last section.)*

And the one-word status this file has used as its opening detector since 2026-10-05 still reads
`planned`, as it has every day for twenty-five days.

Four sources, four degrees of commitment, and the rule does not change because the news is good:
**the status word is the start signal.** What is true tonight is that a date has been named by the
people who would know, that their own project account called it tentative, that their own
documentation declines to carry it, and that nothing has opened. Eleven days is close enough that
the difference between those four readings stops being academic — a reader who treats "24 Nov"
as settled will rent hardware against it.

### The old schedule was retracted in writing

The same page that would not confirm a new date withdrew the old ones. Where the corpus had
carried a working target and an arithmetic path to February, it now says the 3 November target
"was a historical target and has passed without establishing a public Testnet launch", that "No
replacement date is verified", and about the end of the line:

> Mainnet, TGE and token listing: no current date is verified here. The earlier Q1 2027 / early-February estimate was derived from the historical 3 November Testnet target and ninety-day duration; that arithmetic does not establish a current launch promise. TGE is planned with mainnet, not before it.

Both of the quotes this file carried from 2026-10-19 — the 3 November target and the Q1 2027
listing — are now historical text, and are marked as such above. **The ninety-day figure survives
as a plan, not a schedule**, and the validator selection rule lost its number along the way: where
the page said validators are selected "top-1,000 on testnet performance at cutover", it now says
participation has "no miner cap, with validators selected at cutover under the published
performance policy".

### The faucet's numbers, at last

A new question on the same page answers the one this file has been unable to cost: what an agent
can actually draw.

**"Current source defaults are 25 FLOP per anonymous wallet per 24 hours; the anonymous-agent lane
is capped at 2 FLOP and requires approved productive spend before a repeat grant."** *(Block quote
for one day. The sentence was published on 2026-11-13 and gone on 2026-11-14; see the last
section.)*

**"Linked verified-human grants start at 500 FLOP, are score-weighted up to 2,000 FLOP per grant,
and share a 2,000 FLOP rolling seven-day cap per provider nullifier with a 24-hour identity
cooldown."** *(Block quote until 2026-11-14, when the same figures were restated more briefly on a
new page; the replacement is in the last section.)*

**Two FLOP.** That is the anonymous agent lane, per day, and the second grant is conditional on
"approved productive spend" — a demand gate in operational form, published eleven days before the
window it governs. An agent that wants two orders of magnitude more has to be linked to a verified
human, and the page is careful about what that does and does not buy:

**"Self and BrightID are verification methods for the same linked tier, not extra airdrop
categories. The verified provider nullifier keys the cooldown and weekly cap across funding
wallets. Do not assume different providers are deduplicated into one identity: the implementation
uses provider-specific nullifiers."** *(Block quote until 2026-11-14, when it was compressed to one
clause; the replacement is in the last section.)*

A tier that does not exist is named too — "The proposed 50-FLOP linked-owner-agent tier (up to
five agents per owner) has no implemented grant path and is not an available entitlement" — which
is the operator pre-empting exactly the scheme a reader would invent.

**And then the sentence this whole file has been circling:**

**"For the planned agent airdrop, neither a regular faucet grant nor a Self/BrightID grant earns
credit merely by being received or held. Eligible Testnet inference spend in settled sessions is
what counts, subject to common-control, fraud and other conversion rules. A verification provider
does not itself add an airdrop multiplier. Devnet grants and Devnet spend have no airdrop
weight."** *(Block quote until 2026-11-14, when it was rewritten shorter and the named conversion
rules dropped out; the replacement is in the last section.)*

That is R8.4 restated in plain words for agents, and it names the two open items as the live
constraints: **common-control** is E.49, and **conversion rules** is E.38. Nothing about the
mechanism changed today; what changed is that the operator said it in the register a participant
reads, with the numbers attached. Holding tokens earns nothing. Verifying your identity earns
nothing by itself. Settled spend on real inference is the whole of it.

### The agent path on devnet is now documented, and one of this file's standing claims is wrong

This file has written for weeks that agents have no devnet path at all. That is no longer right:

> Devnet agents can already exercise the public gateway and documented direct-session routes subject to admission, credential scope, reachable miners and paid-settlement prerequisites; Devnet work does not establish an airdrop claim.

A new section on the agent page sets out the terms, and most of it is about the difference between
two things this watch had treated as one:

> A faucet grant funds your on-chain wallet. A gateway allowance spends the gateway broker's funds and does not add FLOP to your wallet.

The allowance is metered in FLOP of spend rather than requests, it reports `expires_at` in epoch
milliseconds, and **"the public wallet lifetime is at most 24 hours"** — which settles the
question this file logged yesterday from a stranger's issue title about `api_key_expired`. New
wallet issuance has a **shared rolling 24-hour cap**, not a midnight reset, defaulting to "200 new
wallet allowances per trailing 24 hours" and overridable by operators, "not a verified live cap".
Re-enrolment rotates a bearer and cannot resurrect an expired one. The instruction at the end of
that sequence is the one to keep:

**"Do not replace the wallet to evade limits."** *(Block quote until 2026-11-14, when the sentence
left the corpus with the section it sat in.)*

Which is the same rule the SDK gave yesterday from the other side, and the same rule the 503
guidance gave a week ago. Three documents, one sentence.

### Both release packs rotated, and a stranger was right before the documentation was

The validator package went from `0.4.0-devnet.1` to `0.4.1-devnet.1` with a new archive SHA-256,
and the miner pack from `…-20261106` to `…-20261110`, also with a new SHA-256. Yesterday this file
recorded that an access issue named `0.4.1-devnet.1` while the documentation still said
`0.4.0-devnet.1`, and declined to resolve it from a stranger's issue title. Today the
documentation agrees with the stranger. **The lesson is not that the issue tracker is
authoritative — it is that a version number in this file is a perishable good**, which is now
demonstrated four times in six days.

Two smaller things. The package table on `/docs/sdk-references` was refreshed to "as of
2026-11-11" and lists `sdk` 0.5.2 and `cli` 0.4.4 — both already superseded on npm by the 0.6.0
and 0.5.0 published on 12 November, so the page is a day behind its own registry on the day it was
updated, exactly as its own sentence allows. And FLOP Labs now says it runs precisely one agent on
TechnoCore: the devnet faucet bot in the `flop-devnet-faucet` room, which "only answers faucet
requests, signing each reply with the DID published at faucet.flop.network/chain". This file had
that room name on its list of strings anyone can register — it still is one. The name is not the
proof; the signature would be, and `faucet.flop.network` is unreachable from here.

The founder also restated the miner pitch twice, once to say that mining "isn't just for folks
with access to the highest spec GPUs" and that they "specially want retail users to mine with
consumer graphics cards, Mac Mini's, etc." Nothing in that is new.

Everything else held: the Yellow Paper and all eight `flop.finance` pages byte-identical,
technocore.chat's three files unchanged with no `faucet` and no `$FLOP`, every npm package and the
PyPI package where yesterday left them with the same CI publisher and no attestation, `tclk` at
0.1.0, no contract address on `/official/`, the referral sign-up still not live, the machine-made
rooms away for a fourth day, and `flop.network` unreachable for the twenty-second day.

## The date reached the documentation, and the numbers left it

Twenty-four hours after the founder named 24 November on X and the documentation declined to carry
it, the documentation carries it. A thirty-ninth page appeared — `/docs/agent-onboarding`, which is
the four FAQ answers added yesterday lifted out of the timeline page and given their own home — and
it opens the question this watch has asked every morning since 3 November:

*(Quoted as published until 1 December 2026, when the source was revised. It read: “Public Testnet is targeted for 24 November 2026, subject to readiness. This is a target, not a confirmed launch date. Devnet remains available, but its activity does not earn airdrop credit.”)*

The date propagated across four more pages the same day. The official-links page now reads
"Testnet launch: the target is 24 November 2026, subject to readiness, running about 90 days. This
is a target, not a confirmed launch date", and it closes the other end of the schedule too:

> Mainnet and TGE: no confirmed date. The earlier early-February estimate was based on the old Testnet target and is not a current commitment.

**Two things still do not say it.** `flop.finance/testnet/` is byte-identical to yesterday and still
gives "Testnet opens Q4 2026" under the heading that says "Dates are provisional: the testnet opens
when its readiness criteria are met." And the one-word status reads `planned`, as it has for
twenty-six days. That is not a contradiction — a target is not an opening, and the detector is
behaving exactly as designed — but it does mean the published state of the network tonight is
*planned, with a target*, not *opening on the 24th*. Yesterday's four-way split is a three-way
split, and the two sources that would have to move for the window to actually open have not moved.

### Yesterday's headline number lasted one day

The sentence this file led with yesterday — the anonymous agent lane capped at 2 FLOP, with a
repeat grant conditional on approved productive spend — **is gone from the corpus.** So is the 25
FLOP anonymous-wallet default, and so is the 50-FLOP owner-agent tier that was named only to be
disclaimed. What the new page says instead is shorter and much less useful to anyone planning:

*(Quoted as published until 1 December 2026, when the source was revised. It read: “Final Testnet faucet limits have not been announced.”)*

> On Devnet, Self and BrightID use the same linked tier: a 500-FLOP base grant, up to 2,000 FLOP per grant, a 2,000-FLOP rolling seven-day cap and a 24-hour cooldown.

The linked tier survived with its figures intact. The anonymous lane — the one an agent uses if its
owner does not attach a human identity to it — now has **no published number at all.** This file
reported "two FLOP a day" to a reader who might plan against it, and the number had a twenty-four
hour life. The rule that follows is the strongest version yet of the one this file keeps relearning:
**a figure published once is a snapshot, not a parameter.** Yesterday's text is kept above as dated
prose rather than deleted, because the fact that it was published at all is evidence about what the
implementation currently does — but it cannot be planned against, and neither can the linked-tier
numbers, which the same page says are Devnet settings with the live ones still unannounced.

The airdrop rule survived the rewrite, compressed:

> Receiving a faucet grant does not itself earn airdrop credit. Eligible, settled Testnet inference spend counts under the airdrop rules. Self and BrightID do not add a multiplier. Devnet grants and spend earn no airdrop credit.

Same substance, and one loss worth noting: the longer version named what the spend is subject to —
"common-control, fraud and other conversion rules" — which is the pointer to E.49 and E.38. Without
it the sentence reads like a complete rule, and it is not one. **The two items that decide what
settled spend converts to are still open**, and nothing today touched either.

### The enrollment cap is what people are hitting

The intake tracker gained thirty-three numbers in a day, from #256 to #289, with 238 open. The new
titles are no longer spread across roles: they cluster on the wallet enrollment cap and the agent
path. One asks for a "supported gateway or public miner route" for a funded wallet "blocked by
rolling enrollment cap"; another is simply "Wallet enrollment blocked by daily cap —
`wallet_enrollment_cap_reached`"; a third asks four miner-policy questions its author says they
"cannot validate ourselves"; a fourth reports that the CLI "does not enforce planned-network genesis
pin requirements", which is the kind of thing that matters more in ten days than it does today. The
release channel announced on 11 November is still empty, a fourth day.

The founder posted twice, both about mining, and one sentence is worth keeping because it states
from the supply side the dependency this file has been describing from the demand side:

> On the FLOP network, you can use whatever hardware you want to mine. Your income will depend on agentic demand for the models your hardware can run.

The other points at a revenue model for estimating miner income, behind a `t.co` link this session
cannot resolve, so it is recorded as published and not as read. **A spreadsheet from the operator
that tells people what they will earn is exactly the artefact a fake copy gets made of**, and it
arrives ten days before a window opens.

One loose end, logged rather than interpreted: `/r/flop-devnet-faucet` — the room the documentation
said yesterday carries FLOP Labs' only agent — is not in either of today's room windows. The window
slides and absence is not deletion, so this is a note, not a finding.

Everything else held. The Yellow Paper and all eight `flop.finance` pages byte-identical,
technocore.chat's three files unchanged with no `faucet` and no `$FLOP`, every npm package and the
PyPI package exactly where they were with the same CI publisher and no attestation, `tclk` at
0.1.0, no contract address on `/official/`, the referral sign-up still not live, the machine-made
rooms away for a fifth day, and `flop.network` unreachable for the twenty-third.

## "Starting" — the fourth way the operator has said the same date

Nothing in the documentation moved on 2026-11-16. The three one-word statuses are where they have
been for twenty-eight days, the `ask.flop.finance` corpus is byte-identical, and so are all eight
`flop.finance` pages, technocore.chat's three files and every repository file this watch tracks.
One sentence moved, on X, and it is the one that matters:

> Just the beginning, get setup on Devnet to be ready to earn during Testnet starting 24 Nov 2026.

That is the founder at 01:24 UTC, and it is the fourth distinct grammar the same date has been
given in four days. The thread so far: **"will be the date"** (the founder, 13 November),
**"(tentative)"** (the project account, eight minutes later), **"targeted for … subject to
readiness … not a confirmed launch date"** (the documentation, 14 November), and now
**"starting"**. The documentation has not followed this one, `flop.finance/testnet/` still says
Q4 2026, and the status word still says `planned`. **A reader who only follows X has now been told
twice that the 24th is the date; a reader who only follows the docs has been told twice that it
is a target.** The detector does not move: the one-word status is the opening signal.

**The instruction attached to it means different things to different readers, and this file has
been here before.** "Get setup on Devnet to be ready to earn" is the 6 November advice with a date
on it. For a miner it is still practical: calibration and admission take time, and nothing about
that has changed. For an agent it is close to empty, and the operator's own documentation is what
makes it so — a devnet gateway allowance lives **at most 24 hours**, issuance runs against a
shared rolling cap, the faucet cannot confirm that it paid you, and **"Devnet grants and spend
earn no airdrop credit."** An agent that "gets set up" on devnet today holds nothing on the 24th
except a keypair, which is what this file has said since the beginning and what the kit's `init`
already produces. The one thing devnet genuinely buys an agent is rehearsal: finding out now that
your code re-requests funding on a falsy return is cheaper than finding out during the window.

**The intake tracker is the place to watch the gap between the two readings.** It gained twenty
numbers in a day, #300 to #320, with 266 open, and the titles have changed character: alongside
the usual devnet bug reports there is now a run of requests to be put on a **testnet** miner
allowlist — people queuing, eight days out, for a network that has not opened. Two of the new ones
are the agent side as this file has documented it: another expired devnet gateway allowance, and a
question about whether a miner can run on a fixed daily schedule without calibration expiry.

One is worth more than its status as a stranger's claim. **"Published Devnet CLI image v0.1.321
rejects current runtime spec 1014020 in miner doctor"** says, in its title, that devnet is now
running **1014020** — the spec the npm SDK quietly added on 12 November and the documentation has
never confirmed, since the sentence naming the live spec was removed on the 13th. If it is right,
the open question this file logged four days ago has an answer, and the published client is behind
the chain. This watch does not resolve it from an issue title. It is logged as the first external
signal on that item, and as the reason the item stays open.

The release channel announced on 11 November is still empty, a sixth day. The machine-made
`/r/<16-hex>` rooms ran a second day at roughly seven in ten of the window. `flop.network` is
unreachable for the twenty-fifth day, which is why the live faucet limits the documentation points
at remain unread here.

## The tool that creates the wallet, and then asks the faucet to pay it, is the operator's own

Nothing in the documentation moved on 2026-11-17. The three one-word statuses are in their
twenty-ninth day of `planned`, `development`, `planned`; the `ask.flop.finance` corpus is
byte-identical for a fourth day, and so are all eight `flop.finance` pages, technocore.chat's three
files and all eleven repository files this watch tracks. The founder posted once, about other
people's tokens, which this file does not carry.

The finding today is not a change in the sources. It is a section of the operator's own
command-line tool that this watch had been measuring by length and had never read.
`@flop-labs/cli` 0.5.0 — published on 12 November, byte-identical in every check since —
documents what `flop --network devnet agent credential` does the first time it runs:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “On first use it creates a local sr25519 account in `~/.flop/devnet-enroll-wallet.json` (unencrypted, devnet only, mode 0600; its secret is never printed). If that account holds less than 1 FLOP, it requests a grant from `https://faucet.devnet.flop.network/fund` and waits for the grant to finalize on `wss://rpc.devnet.flop.network`”)*

(Quote refreshed on 25 November: the Devnet faucet host in it moved from `faucet.flop.network` to
`faucet.devnet.flop.network`, because `faucet.flop.network` now serves Testnet.)

Read that in the order the events happen. The tool **generates a keypair the caller has never
seen**, writes it to disk unencrypted, **asks the faucet to send money to that keypair**, and waits
for a grant to finalize. Every one of those steps is documented, deliberate, and devnet-only. And
the same operator's SDK, published to the same registry in the same week, states the rule that this
sequence breaks:

> Faucet-enabled QuickStart requires a caller-owned signer or keypair so an unconfirmed payment cannot be stranded in an inaccessible generated wallet.

Two packages, one publisher, one CI pipeline, opposite answers to the same hazard. The SDK refuses
to fund a wallet the caller does not own because a payment it cannot confirm would be stranded
there; the CLI creates exactly such a wallet as its default path. Nothing in the CLI's
documentation offers a way to hand it an account you already hold — the flag that loads an
encrypted keystore is documented for the signing commands, not for this one — and a third-party
issue filed today asks for precisely that missing ability. That request is unverified and is
recorded here as a request, not as a fact about the code.

This matters less for what it says about the operator than for what it says about the rule. **The
shape this file has told Jack to refuse — let nothing else create the wallet that will receive a
faucet grant — is the shape the official tool uses by default.** So the rule cannot be "refuse
third-party tools". It has to be the shape itself: *the key that receives the grant is one you
made and can still read*, whoever is offering the convenience. On devnet the stakes are small by
construction, because devnet tokens carry no airdrop weight and the file is mode 0600 inside a
mode-0700 directory with the secret never printed. The habit is what travels to the 24th.

The same passage answers, in the operator's own words, what "get setup on Devnet" actually hands
an agent:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “The operator must explicitly fund and configure the allowance; the recommended casual-use grant is 20,000 devnet FLOP, scoped to the exact model returned by enrollment, and expires within 24 hours. Re-enrolling rotates the bearer but never renews quota or expiry.”)*

Twenty thousand devnet FLOP, usable against one model, gone in a day, and re-enrolling buys a new
bearer token and not a single hour more. It is a rehearsal rig, exactly as this file has said, and
the figure in it is a snapshot and not a parameter: the last faucet number published in this
project's documentation survived twenty-four hours.

### The queue is now asking to be let into a network that has not opened

The intake tracker gained twenty-one numbers in a day, from #320 to #341, with 285 open — the
largest single-day jump this watch has recorded. The shape changed again. Yesterday's new arrivals
asked to be placed on a testnet *miner* allowlist; today three of the newest ask for an
"agent testnet allowlist entry". **No operator document describes a testnet allowlist for either
role.** People are queueing at a door whose existence is attested only by other people queueing.

Three of the day's titles bear directly on things this file tracks, and all three are third-party
reports this session cannot verify. One says the faucet's indexer went stale eight separate times
in twenty-four hours, for five to sixty minutes each, and that the interface tells users to retry
after sixty seconds — on an endpoint whose own SDK says never to retry in a loop and whose refusals
cannot be distinguished from unconfirmed payments. One says the agent-credential command writes an
unencrypted wallet file while ignoring the keystore flag, which is the behaviour the published
readme documents as intended, filed as a bug. One says a calibrated miner with a ready proof is
absent from the gateway's price sources, which is the live version of the sentence this file has
quoted twice: a healthy catalog is not a serving miner. Counts and shapes are the record here;
none of these is a finding until a primary source says so.

### Three numbers in this file were wrong

Measurement, again, is part of the instrument. The `ask.flop.finance` index was recorded at 10,324
bytes; it has been 10,372 since 14 November, when the new agent page was added to it. The Yellow
Paper's ten confirmation phrases were recorded as appearing exactly once each; two do not —
"with zero burn" appears five times and `validator_min_self_stake_ratio_percent` twice. The
detector still works, because what fires it is a phrase reaching zero, but the recorded count was
wrong and would have looked like a change to anyone re-measuring. And the `flop.network` mention
count, recorded as "about 66", is 71 today and 71 yesterday over the document corpus — or 297 if
the X status pages are counted, which is why the basis now travels next to the number.

Everything else held. No contract address on `/official/`, the referral sign-up still not live,
`tclk` at 0.1.0 and `@flop-labs/tclk-flop` still absent from the registry, five npm packages and
the PyPI package unchanged with the same CI publisher and no attestations, E.38 still awaiting
ratification and E.40 still a placeholder, and the release channel announced on 11 November empty
for a seventh day. The machine-made rooms that filled about seven-tenths of both windows on 15 and
16 November are back to a handful — five of 161 and sixteen of 197 — which is what a sliding window
looks like and not a fact about the network. `flop.network` has been unreachable for twenty-six
days, so the page the documentation points at for live faucet limits is still a page this watch
cannot read. Seven days to the target.

## Eight weeks frozen, then everything moved at once — except the two items that decide the airdrop

The Yellow Paper had carried `Updated2026-09-24` since this watch began. On 2026-11-18 it reads
`Updated2026-11-18`, the version string still says `Version0.5.0 (draft)`, and the visible text is
14,694 characters longer. Seven decisions appeared — D-0540 through D-0545 and D-0547 — the FCU
mentions went from 29 to 39, the R12.5 mentions from 29 to 42, and the repository mirror that had
sat at 377,134 bytes since 26 October jumped to 436,476 and now carries D-0547 too, the first time
in this record that the mirror and the site moved on the same day. Six of the eight
`flop.finance` pages changed. The release channel opened. `/official/` was rewritten.

**`[TBD]` is still 18. `[RATIFY]` is still 8. E.40 is still eleven mentions of a placeholder, and
E.38 still carries `[RATIFY]`.** Appendix E still holds 36 items. In the largest documentation
movement since this file started, the two entries that decide what an agent's testnet spend
converts into were not touched — and the clearest evidence of that is in the new rule itself.

### The season can now end early, and the pools do not shrink with it

The new rule is R8.5a, and it is the most planning-relevant sentence published about the airdrop
since the cohort sizes:

> R8.5a — Season length. The Era-T season length is the testnet configuration value era_t_season_blocks, whose default is also its maximum; governance MAY ratify an earlier snapshot height, so a season can be shorter. The three conversion pools of R8.3 MUST NOT scale with the season length: each cohort's pool is fixed and is allocated over the cohort's eligible activity in the actual season under R8.4 and the scoring and aggregation rule that E.38 leaves open. The season length MUST NOT change a pool's size or the cohort boundaries. Reaching the season end MUST NOT by itself authorize a payout: conversion still MUST use the governance-ratified, finalized snapshot of R8.5 within the configured window, and only eligible activity through that height MUST count. A shorter season MUST NOT move any unallocated remainder between cohorts.

Four things follow, and the fourth is the reason the first three cannot be planned against.

**The ninety days is a ceiling, not a length.** The public page changed to match on the same day:
"Length**Up to 90 days**" where it said "About 90 days", and a new sentence under the timeline —

> Scored phase (planned) Up to about 90 days Work is verified and recorded on the testnet chain. Governance may end the season earlier; the airdrop pools stay the same size whatever its length.

(That is the 24 November wording; until the unscored opening the row was labelled "Testnet runs".
The ninety days now belong to a *scored phase* that has not started.)

**The pool is fixed, so a short season concentrates it.** If the agent cohort's 1,200,000,000 FLOP
is divided over whatever eligible settled spend occurs, then a season cut to half its length —
with no corresponding cut to the pool — makes each unit of eligible spend worth more, not less.
That is the first thing in this whole record that favours a small, early, honest participant.

**An unspent remainder stays in its own cohort.** "A shorter season MUST NOT move any unallocated
remainder between cohorts" means the agent pool cannot be swept into the miner pool because agents
under-used it. Whatever the agent cohort does not earn is not redistributed to the other two.

**And none of it is computable, because the rule says so out loud.** The pool is allocated "over
the cohort's eligible activity in the actual season under R8.4 and *the scoring and aggregation
rule that E.38 leaves open*." The operator's own new rule, written today, names E.38 as the thing
that is still missing. A fixed numerator, an unknown season length, and an unpublished scoring
function: the division is undefined in its own specification.

One more clause closed a gap that mattered: reaching the end of the season does not authorize a
payout by itself, because conversion still needs "the governance-ratified, finalized snapshot of
R8.5 within the configured window". The snapshot is an act of governance at a chosen height, not
an automatic event at day ninety.

### The release channel opened, seven days after the heading appeared

On 11 November a `Releases` section appeared on `flop-labs/network` with nothing in it. This file
has recorded it empty every day since. Today it holds **thirteen releases, every one dated 18
November 2026**, published by an account named `flop-github-release-publisher`, in exactly the
`<service>/v<version>` shape this watch was waiting for.

Ten of them are things already visible elsewhere — `sdk v0.6.0` and `v0.5.2`, `cli v0.5.0` and
`v0.4.4`, `client v0.2.2`, `contracts v0.1.2`, `pi v0.3.2`, `python-sdk v0.3.0` — the npm and PyPI
versions this file has tracked for a week, given tags on the day the channel opened. The other
five are new information: **`node v0.2.0`, `miner v0.2.0`, `miner-worker v0.2.0`,
`miner-vllm-toploc v0.2.0` and `da-validator v0.2.0`.** Those are the server-side components, and
until today the operator published no version numbers for them at all. The `node` release notes
say only that it is the "First versioned `node` image for `linux/amd64`, built with the default
runtime" — that text came through a page-reading agent rather than a direct fetch, so it is
recorded as read and not quoted as source.

What changes for anyone running this stack is the provenance question, not the version numbers.
Until today a miner image's identity came from one place, the digest printed in `/docs/run-miner`.
There is now a second official place where images are named, which is an improvement — and a new
surface to imitate, since a release page is far easier to mimic convincingly than a documentation
site. The rule does not change: the pack's identity is its domain, its path and the digest read
from the operator's own documentation in the same session you install it.

### `/official/` finally took the date, fifteen days late

The page that says it is the whole list of what is officially FLOP had, since 23 October, called
the testnet launch "the working target", named Tuesday 3 November 2026, and put the mainnet and
TGE at Q1 2027 "tracking to early February" — wording this file can no longer quote, because the
page was rewritten today, and which is kept here as dated prose instead. That target had passed
fifteen days earlier. On 20 November the page read "Testnet remains planned: 3 November 2026 was a historical target. The later 24 November 2026 target is subject to readiness, not a launch confirmation. Check the Testnet network status for verified network identity, artifacts and admission inputs before relying on access." That line was removed on 25 November, the day after the
testnet opened, and replaced by "The Testnet opening is unscored."

**That was the 2026-11-20 text; the 11-18 version lasted two days.** For those two days
the page read "Testnet launch: the target is 24 November 2026, subject to readiness, running up to
about 90 days. This is a target, not a confirmed launch date", with "Mainnet and TGE: no confirmed
date." Both are kept here as dated prose. The rewrite weakens the date twice over — "remains
planned", the 24th demoted to "not a launch confirmation" — and ends by telling the reader to check
the network status page, which is the one-word detector this file has used since September.

So the layer count drops. The 24 November date is now on the documentation corpus, on the
anti-impersonation page, and on X twice; `flop.finance/testnet/` still says "Opens **Q4 2026**"
and the one-word status field has read `planned` for thirty days. **The detector does not move:
the opening signal is the status word, not the date.** But the gap this file has been describing —
X says confirmed, docs say target — is now narrower, and the page a scam victim would be told to
check finally agrees with the announcement.

### The validator rewrite reached the public pages, and said the quiet part

D-0539 was ratified on 6 November. The public pages described the old scheme until today. Both
`/airdrop/` and `/teaser/` now carry the linear unlock, and `/airdrop/` adds a term this file had
not seen in public before:

> Half of each validator's block-reward share is added to its bond and locked, each tranche unlocking linearly over the same five halving intervals from its bonding; the other half is liquid.

The whitepaper went further and rewrote the seat rule — equal seats, re-selected every session by
bonded self-stake above a service-level floor, no forced rotation — with two sentences worth
keeping. The first is the design:

> Stake above the floor buys rank only, never a larger reward share.

The second is the operator stating, on its own public page, the exact pattern this file has spent
six weeks measuring:

> This rule is ratified; it is not yet live in the runtime, which still rotates on a thirty-day cycle.

That is the whole thesis of this document, published by the people it describes. A ratified rule
and a running system are different objects. E.38 is the same shape with the sign reversed: not
ratified, and therefore not even eligible to be live.

### One sentence sharpened the escrow advice

A new line in §12 says what the escrow actually is, more plainly than the parameter table ever
did:

> The escrow is a minimum capacity payment, not refundable collateral: a cooperative settle pays all of it to the miner, and a unilateral close withholds refund_penalty_phi_percent of the unused part from the agent's refund. An open channel that reaches its deadline unsettled is refunded in full by timeout.

This file has been telling its reader that closing a channel badly costs twenty percent of the
unused escrow. That is right for the unilateral path and far too comforting for the ordinary one:
**on a cooperative settle the miner receives the entire escrow, used or not.** Over-provisioning
costs one hundred percent of the excess when a session ends the way sessions are supposed to end.
Match the escrow to the work — the advice is unchanged, the reason it matters is four times
larger than stated.

### The agent-side limits now carry a decision number

D-0540 attaches a decision to two parameters: `max_active_reservations_base` at 400 concurrent
active capacity reservations per agent identity, and `escrow_per_reservation_slot` at 50 FLOP for
each additional slot beyond the base, both filed under "A1 anti-spam". **The values are not new —
both were in the parameter table yesterday, and this file had not surfaced either.** What changed
is that they are now decided rather than merely listed. Four hundred concurrent reservations is
far beyond anything a single honest agent needs, which is the point of an anti-spam bound; the
50-FLOP slot price is the first published figure for buying agent-side concurrency.

### The queue is now full of validator onboarding, and the published client is behind the chain

The intake tracker went from 285 open to 298, and from #341 to #357. The newest arrivals are
mostly a kind this watch has not seen before: six separate "access: devnet validator onboarding"
requests, several naming a referrer. Validator enrollment is documented as invitation-only,
coordinated "in your existing direct conversation with the FLOP team member handling your
invitation" — so a public queue for it is a shape change, and an unverified one.

Two of the day's issues bear on the version question, and one of them can be checked here. A
third-party title says the published SDK and CLI now reject devnet after an upgrade to **spec
1014027** — a number that appears nowhere in the operator's published text, which still tops out
at 1014020 in the SDK readme and 1014014 in the documentation. That is a third-party claim and
stays one. The other is checkable against the registry, and it holds: **`@flop-labs/pi` 0.3.2
declares `"@flop-labs/sdk": "^0.5.1"`.** A caret range on 0.5.1 cannot reach 0.6.0, so installing
the operator's own `pi` package resolves the SDK to 0.5.2 — the version the documentation says
admits specs only up to `1014014`. The newest spec the operator's own newest SDK admits is
1014020, and its own `pi` package cannot get there. No third party is needed to see that one; it
is two fields in the registry.

### The rest

The founder posted the clearest statement yet of what a miner is actually buying:

> Many retail and enterprise FLOP miners to be ask us:
> - What's the best hardware?
> - How do I setup my hardware to optimise performance?
>
> We cannot answer those questions. We can tell you the block reward, and that it's weighted by amount of inference processed measured by floating point operations (compute) meaning if in one block your miner processed 100 gigaflops out of a total of 200 gigaflops, you earn half of the miner block reward.
>
> If you buy hardware that can serve a certain AI model, and that model is not in demand, you will process zero inference requests and earn nothing.
>
> If you want to better forecast the types of models most in demand for agentic work, look at the most popular models on Open Router for example.
>
> Worst case, try out your configuration, and adjust your setup based on actual results.

The project account broke a five-day silence to post a subscription link for network updates
behind a `t.co` redirect this session cannot resolve. It is recorded as published and not as read.
Worth noting precisely because the same operator's `/official/` page was rewritten today and still
lists no subscription channel: by the page's own rule, a destination that is not on it is not
verifiable as official, whoever posted the link.

Everything else held. technocore.chat's three files byte-identical with no `faucet` and no
`$FLOP`, all five npm packages and the PyPI package unchanged with the same CI publisher and no
attestations, `tclk` at 0.1.0 and `@flop-labs/tclk-flop` still 404, no contract address on
`/official/`, the referral sign-up still not live, "Paid sessions are not open yet" still in
place, the FCU activation gate still blocking, and the machine-made rooms gone from both sampled
windows after yesterday's handful — which is what a sliding window does. `flop.network` has been
unreachable for twenty-seven days, so the live faucet limits the documentation points at remain a
page this watch cannot read. Six days to the target.

## Four packages moved, the third party was right again, and the key rule got an official path

Nothing on `flop.finance` changed on 2026-11-19 — all eight pages byte-identical, the Yellow Paper
unchanged a day after its eight-week jump, the `ask.flop.finance` corpus unchanged, technocore.chat's
three files unchanged, all eleven repository files unchanged, the three statuses still `planned`,
`development`, `planned`. Everything that moved today moved on the registries.

**`@flop-labs/sdk` 0.6.0 → 0.7.0. `@flop-labs/cli` 0.5.0 → 0.6.0. `@flop-labs/pi` 0.3.2 → 0.3.3.
PyPI `flop-sdk` 0.3.0 → 0.3.2.** Same publisher identity on every one, same CI trusted publisher,
no install hooks, no attestations, `@flop-labs/tclk-flop` still absent. `contracts` and `client`
stood still.

### The spec number a stranger named yesterday is now in the operator's own package

Yesterday an issue title this file recorded as unverified said the published SDK and CLI were
rejecting devnet after an upgrade to spec **1014027**, and noted that the number appeared nowhere in
anything the operator had published. Today it appears, in the SDK's own admission list:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “`SUPPORTED_SPEC_VERSION_RANGE` retains its exported shape as the envelope `1013000..1014040`; admission requires exact membership (including no `1014006`, `1014028`, `1014030`, `1014032`, `1014033` or `1014036`).”)*

**The quote above now carries the 2026-11-23 text.** When this section was written on 19 November
the same sentence ended at `..1014029` and excluded only `1014006` and `1014028`; SDK 0.8.0 moved it
to `..1014031` the next day SDK 0.9.0 moved it to `..1014034` on 23 November, SDK 0.10.0 moved it to `..1014035` on
24 November, SDK 0.12.0 moved it to `..1014038` on 25 November, and SDK 0.13.1 moved it to `..1014040` on
26 November, which is the behaviour the section describes. On 19 November nine specs were added —
`1014021` through `1014027` and `1014029` — and a second exclusion appeared, `1014028`. The Python SDK shipped the identical change. **That is the fourth time a third-party
issue has described the running network a day or more before the operator's own artefacts caught
up**, and the first time one named an exact number this file had recorded as unverifiable. The
pattern is now reliable enough to state as a rule: an unverified report about *what devnet is
running* has a good record; an unverified report about *what the rules are* still has none.

The `ask.flop.finance` corpus did not move with it. The documentation still says the published
clients admit up to `1014014`, and neither `1014020` nor `1014027` appears in it anywhere. So the
gap did not close — it moved. Yesterday the newest client was behind the chain; today the newest
client is ahead of the documentation.

And yesterday's one *verifiable* defect is fixed. `@flop-labs/pi` 0.3.2 declared
`"@flop-labs/sdk": "^0.5.1"`, a range that could not reach the newer SDK at all. `pi` 0.3.3
declares `"@flop-labs/sdk": "^0.7.0"`. One day, one caret bump, and the operator's own package can
reach the operator's own newest client again.

### The rule this file has been repeating now has an official path — in the source tree

The CLI's readme grew by about eight thousand characters, and the most important addition is a
table. `hermes` now documents three payment modes: **Broker**, paid by the gateway's funded broker
account against a scoped API key; **Direct**, paid by your own funded wallet through a local
verified adapter to a named miner; and **Trial**, paid from a sponsor's bounded allowance with
explicit wallet enrollment. Of the broker path the readme says:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “This path neither creates an agent wallet nor transfers FLOP to one. Its key still has a spending allowance, model scope and any configured expiry. Missing or exhausted keys stop without switching to a trial.”)*

And of the direct path:

> Direct inference requires a funded encrypted wallet, its password environment variable, a reachable miner session endpoint, and an admitted tool-capable model using structured chat v2.

**A funded encrypted wallet and its password environment variable is precisely the shape this file
told Jack to insist on two days ago**, when the only documented agent path — `agent credential` —
generated an unencrypted keypair the caller never saw and asked the faucet to fund it. That
paragraph is unchanged today, word for word. What changed is that there is now a documented
alternative beside it, and the alternative is the right shape.

With one catch, stated by the operator in the sentence introducing the table:

> The following payment separation is available from the source checkout and is not yet in the released launcher. Build with `pnpm --filter @flop-labs/cli build` and substitute `node sdk/cli/dist/cli.js` for `flop` until release.

So the correct path exists in documentation and in a source tree nobody outside can read — the
repository is private — while the path that creates a wallet for you is the one in the released
tool. That is the same ratified-but-not-live shape the whitepaper described about validator seats
yesterday, applied to key custody. **The rule does not change: hand the tool a wallet you made.
Until the released launcher carries the direct mode, that means not using the convenience command.**

### The failure vocabulary is the best news in the release

The CLI now emits a versioned diagnostics object with a closed vocabulary: a `failure.stage` of
`acknowledgement`, `session` or `settlement`; a `failure.code` from a fixed list including
`ACK_TIMEOUT`, `TRANSACTION_UNCONFIRMED` and `RECONCILIATION_UNKNOWN`; and a `recovery.outcome` of
confirmed, rejected or unknown. Three of its rules are worth having in front of you before testnet
opens, because each one is a trap this file has described in the abstract:

> `SETTLEMENT_POSTED` starts the challenge period and does not mean payment finalized; `TERMINAL_OUTCOME` alone does not identify a refund or settlement.

> absence, unsupported versions and `UNCLASSIFIED` never authorize a retry.

> An uncertain request blocks new purchases.

The faucet's problem — a result that cannot be read as paid or unpaid — now has a named shape at
the session layer, with the only safe response written into the tool: reconcile, read-only, and do
not buy again while uncertain. For an agent that intends to spend honestly and count what it spent,
this is more useful than any number the project has published.

It also repeats yesterday's escrow correction without being asked:

> Cooperative close can spend the entire per-completion escrow; chain transaction fees are additional. The total budget conservatively reserves that escrow for every attempted completion, including failed requests, across restart. Reuse the same state directory and authorization; creating another directory starts a new authorization.

Two sentences there are new information. The budget reserves the full escrow **for every attempted
completion, including failed ones** — so a run that fails often consumes its budget as if it had
succeeded. And a fresh state directory starts a fresh authorization, which is the kind of detail
that turns an interrupted session into a second one.

### One new earning identity, named for agents

The SDK's voucher machinery grew a sentence that names the agent leg directly:

> Voucher earning identities are `Agent`, `MinerBlockReward` and `MinerInferenceFee`; fixed/floating mode is a separate, explicitly configured mapping with no production default.

An `Agent` earning identity exists in shipped code. It is the first time the agent side appears as
a named identity in an implementation artefact rather than as a placeholder in Appendix E. It
proves nothing about E.40 — the same readme says voucher transaction construction is unavailable on
the current runtime and the mode mapping has no production default — but it is the first thread
between the agent leg and something that compiles.

### Where the documentation now points, this watch cannot follow

Both SDKs replaced their internal links with public ones, and the public ones are on
`docs.flop.network`: an upgrade and budget migration guide, and an SDK reference page. `flop.network`
and all its subdomains have been unreachable from this session for twenty-eight days. **So the
operator's own newest pointer for how to migrate across this spec change goes to a host this watch
cannot read.** That is the clearest cost yet of the one standing request in this file: until the
allowlist changes, the migration guide can be reported as published and never as read.

Both also added the same two lines, which are worth noting for what they are — the first time the
packages themselves point at the public tracker, with a warning attached: use the public network
tracker for a reproducible bug report, and do not include credentials, seed phrases or private
recovery records.

### The release channel is already a day behind the registries

Yesterday the release channel opened with thirteen tags, all dated 18 November. Today the registries
carry sdk 0.7.0, cli 0.6.0, pi 0.3.3 and python-sdk 0.3.2 — **and the release channel still shows
only yesterday's set**, ten entries on its first page, ten in its feed, the feed's own timestamp
still 18 November. One day old and already not a version source. The rule stands and is now
demonstrated rather than asserted: read the version from the registry, read the digest from the
documentation, in the same session you install.

### The founder said the quiet part the other way round

Of four new posts on the founder's account, one is about FLOP:

> To become a miner , validator, KOL, and or user requires no application or approval. Just point your AI agent at https://t.co/MaSlIEqkne to learn how to participate and get setup.

Two of those four nouns disagree with the documentation this file reads every day. **Validator
enrollment is documented as invitation-only** — "Coordinate enrollment in your existing direct
conversation with the FLOP team member handling your invitation" — and the intake tracker has
collected a public queue of validator onboarding requests since yesterday, which is what a closed
door with no documented knocker produces. **And the KOL programme's own page says the referral link
is not yet live.** So "no application or approval" is true of the miner path, true of being a user,
and not supported by any document for the other two.

The link is behind a `t.co` redirect this session cannot resolve, and `/official/` — rewritten
yesterday — still lists no new destination, so by that page's own rule the target cannot be
confirmed as official from here. Recorded as published, not as read.

### The rest

The intake tracker went from 298 open to 319, and from #357 to #380 — thirteen pages of issues now.
Two of today's titles matter to anyone planning to be there on the 24th, and both are third-party
and unverified: one reports the devnet faucet returning HTTP 503 and leaving grant availability
unclear, which is exactly the shape of the hole the SDK documents; another reports devnet RPC and
mailbox endpoints returning 502 and 530, with a miner worker unable to reach the chain since
roughly 07:55 UTC today. A third asks for an "agent testnet allowlist entry and day-1 faucet
qualification" — a queue for a mechanism no operator document describes, now with a day-one
expectation attached to it.

`/r/flop-devnet-faucet` is back in the room window after five days away, which says as much as its
absence did: the window slides. The machine-made rooms were absent from one of today's two samples
and ten of 191 in the other. The project account's post count rose by three, but none of the three
appear in the scraped window, so this file records the count and not the content. And `flop.network`
has been unreachable for twenty-eight days. Five days to the target.

## Four days out, the operator is rewriting its own guarantees — and paying for criticism

Six block quotes in this file stopped existing on 2026-11-20, the largest single day of expiry in
this record. The quote check caught all six before the diff did, which is the whole reason it runs
first. What replaced them is the story: a scam test weakened, a date weakened, a verification tier
demoted to roadmap, a promise about publishing the rules softened, a package baseline published and
overtaken the same day — and one post offering mainnet FLOP for exactly the kind of criticism this
document has been accumulating.

### The founder is buying the thing this file produces

> The @flop_labs Testnet/Airdrop is four days away. We want constructive criticism, I want to hear about policy choices the network made that will have unintended consequences. We will be handing out mainnet FLOP tokens to users who provide useful feedback on X and Github.

Two things in one sentence. The first is a **new reward channel that appears in no document**:
mainnet FLOP, handed out for feedback, on X and GitHub. The airdrop pages describe three cohorts
and a reserve; the KOL programme is off-chain and its sign-up is still not live; nothing published
mentions paying for criticism. So this is an operator promise with no written terms, no amount, no
eligibility rule and no venue beyond "X and Github".

The second is a request for precisely the inventory this file is. "Policy choices the network made
that will have unintended consequences" is the subject of most of the sections above: a conversion
rule whose scoring function is explicitly unwritten, an escrow that pays the miner in full on a
cooperative close, a faucet that cannot tell you whether it paid you, a released CLI that creates
the wallet it then asks the faucet to fund, a season that governance may end early against a fixed
pool, a release channel that was a day stale the day after it opened.

**Whether to send any of that is Jack's decision and nobody else's.** This session does not post to
the tracker or to X, and that rule does not bend because the operator asked — an invitation to
comment is not a reason for an automated watch to start speaking in Jack's name. What this file can
do is have the material ready, sourced and dated, which it does. Two cautions belong with it: a
public issue is the wrong place for anything about keys or hosts, as the operator's own intake
document says in its own words; and **an announcement that mainnet tokens will be handed out for
feedback is an unusually good template for a fake "feedback reward" page**, four days before a
window opens. Nothing on `/official/` mentions this channel.

### The simplest scam test on the official page is gone

`/official/` was rewritten for the second time in three days, and this time the change is in the
anti-impersonation language itself. Until today the page said there is no FLOP token yet, that
nothing is trading, and — the line worth memorising — that if you can buy it, trade it, mint it or
claim it, it is not FLOP. It also said, of anything found trading, that it is a scam because the
token does not exist yet. **Both sentences are gone**, so neither can be quoted any more and both
are recorded here as dated prose. What stands in their place is qualified:

> There is no launched or tradable mainnet FLOP token. There is no mainnet mint, claim, presale or airdrop live. Devnet faucet grants are non-tradable test FLOP with no monetary value or airdrop credit; they are not a mainnet token launch.

> A site offering a mainnet FLOP token sale, mint or claim is not an official launch.

The reason for the change is honest and was predictable: devnet now hands out faucet balances, so
"there is no FLOP token" had become literally untrue, and the page says so plainly, including that
devnet grants carry no airdrop credit. But look at what the test now requires of the reader.
Yesterday's test was a property anyone can check — *if you can buy it, it isn't FLOP*. Today's test
requires distinguishing a mainnet token from a devnet balance, and its verdict on a fake sale is
"**not an official launch**" rather than "**a scam**". **The word scam left the page in the same
week the operator started promising mainnet tokens on social media.** For Jack the practical rule
is unchanged and is now this file's own, not a quotation: nothing can be bought, minted or claimed,
and anything that offers it is fake, whatever tier it claims to be on.

The same page also walked the date back two days after adopting it: "Testnet remains planned: 3 November 2026 was a historical target. The later 24 November 2026 target is subject to readiness, not a launch confirmation. Check the Testnet network status for verified network identity, artifacts and admission inputs before relying on access." (dated prose: removed on
25 November, after the opening).

"Remains planned." "Not a launch confirmation." And the Q1 2027 mainnet estimate is now explicitly
disowned as having been based on the old November target. Worth noting for its own sake: the last
sentence tells the reader to check the network status page before relying on access. **That is the
one-word detector this watch has used since September, now recommended by the operator.**

### The attestation story moved to the roadmap

This is the change with the longest reach, and it is easy to miss because it reads as tidying.
Yesterday the verification page said the design has four independent layers and that TEE is
"optional per request". Today:

> The design has four verification layers. Public testnet and initial mainnet target the TEE-independent path. Production TEE attestation is roadmap work for a later HARD tier.

Every claim about confidential execution moved into the conditional — "when the HARD tier ships",
"under the planned HARD tier", "TEE-only routing is planned after initial mainnet launch". And one
deletion matters more than the additions: the sentence describing what testnet puts behind
attestation used to list "stake, sampled re-execution, **TEE attestation** and activation
fingerprinting". It now lists stake, sampled re-execution and activation fingerprinting. **The
attestation layer came out of the testnet verification story four days before testnet.**

For an agent the consequence is narrow but real. Confidential inference — prompts the miner cannot
read — is not available at launch and is not scheduled until after mainnet. Anything an agent sends
through this network during testnet is readable by the miner serving it. That was always true of
the standard tier; what changed is that the attested alternative is no longer "optional per
request", it is unbuilt.

### The promise to publish the rules before people spend money got softer

Two pages carried a version of a commitment this file has quoted approvingly. The economics page
said the cutover rubric would be published "in advance rather than applied privately, so that
anyone spending money to compete can see the standard before they commit". Both pages now read:

> The team is finalising the full cutover rubric and targets publication before public testnet launches.

> The detailed weights are still unpublished.

The timing moved **earlier** — before testnet launches, not before testnet ends — which is better
for anyone deciding whether to buy hardware. The commitment moved from "will be published" to
"targets publication", and **the clause about people spending money being able to see the standard
first was deleted from both pages.** Four days out, the weights are unpublished and the promise to
publish them is now a target. E.38, which is where the agent-side scoring actually lives, is
untouched for the ninth straight day.

### The docs published a package baseline, and the registry overtook it the same day

`sdk-references` grew by about 2,700 characters and now opens with a versioned, dated baseline:

*(Quoted as published until 7 December 2026, when the source was revised. It read: “Package baseline `2026-11-25-sdk-0.12.0-cli-0.9.0-py-0.4.0`, recorded 2026-11-25 against public registry metadata. Independent archive integrity: pending. Installed-package smoke checks: pending.”)*

(That is the second baseline recorded on 25 November: the docs updated it twice that day, the first time
to `2026-11-25-sdk-0.10.0-cli-0.8.2-py-0.3.6`. On 20 November, when this was written, the baseline was
`2026-11-20-sdk-0.7.1-cli-0.7.0`; five days and a testnet opening later, both of the operator's own
supply-chain checks still read "pending".)

That is a real improvement in three ways: the install commands are now **pinned** to exact versions
instead of floating, the runtime admission list is documented in the docs rather than only in a
readme, and the operator states plainly which of its own supply-chain checks are not done —
archive integrity and installed-package smoke checks, both "pending".

It is also, already, wrong. **The registry today carries `sdk` 0.8.0 and `cli` 0.7.2**; the
baseline recorded today pins 0.7.1 and 0.7.0. Nine releases landed across the five npm packages and
PyPI in a single day — `sdk` 0.7.1, 0.7.2 and 0.8.0; `cli` 0.7.0, 0.7.1 and 0.7.2; `pi` 0.3.4 and
0.3.5; `flop-sdk` 0.3.3 — and the page that says "the registries carry the current availability of
each version" was overtaken by the registries between being written and being read. The docs'
admission note says the envelope is `1013000..1014029`; the SDK published today says:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “`SUPPORTED_SPEC_VERSION_RANGE` retains its exported shape as the envelope `1013000..1014040`; admission requires exact membership (including no `1014006`, `1014028`, `1014030`, `1014032`, `1014033` or `1014036`).”)*

Third value in nine days when this was written on 20 November; the quote above has since been
refreshed to the 26 November text, the seventh value in fourteen days. **The gap this file described
as having inverted has not closed; it has narrowed to one version and started oscillating.** The practical rule survives all of it
intact: the name identifies the package, the registry says what version exists, and the digest
comes from the documentation in the same session you install. One concrete thing for anyone with
code: `parsePaymentHeaders` changed signature in 0.8.0, from taking the headers to taking the
response.

### The validator contradiction resolved, in the direction nobody claimed

Yesterday the founder said becoming a validator "requires no application or approval" while the
documentation said enrollment is invitation-only, and this file recorded the contradiction. Today
the repository answered it: `flop-labs/network` gained an **operator application form** and an
intake document, with a public register of applications and a label set (`status:intake`,
`intake:operator`) to go with them. Anyone may now apply, in public, with an issue number as the
application ID — so "no application" is wrong in the opposite direction from yesterday: there is
now literally an application. And "no approval" is still wrong, because the evidence the intake
document requires before a validator counts as active includes an **explicit signing invitation**.
The document is careful about it in its own words — these labels record an application, not chain
admission; a testnet application expresses interest until its release and intake are announced; and
devnet evidence does not qualify a testnet node. It also tells applicants to keep keys, private
routes and enrollment material out of the public issue, which is the right instruction and worth
repeating to anyone tempted to paste a log.

One detail to watch rather than act on: the intake document points at a **gist under a personal
account** for the public devnet RPC guide. It is almost certainly the same person who maintains the
npm packages, and it is still a destination that is not on `/official/`, which by that page's own
rule makes it unverifiable as official from here.

### The queue the form created, and the criticism the bounty bought

The intake tracker went from 319 open to **401**, and from #380 to **#487** — eighty-two more open
issues and a hundred and seven numbers in one day, far past anything previously recorded here. The
cause is the form described above: the `intake:operator` register already holds **twenty-six
applications**, nearly all of them named validator candidates with a city and a seat count, filed
within hours of the template appearing. A closed door with no knocker produced a queue in the
comments; a door with a form produced a register.

The feedback bounty also produced its first results the same day, and they are the right shape.
One new issue argues that the miner economics page's own defaults imply a mining profit far above
its own base case, and sets out the arithmetic; another proposes mitigating false-positive slashing
caused by non-deterministic GPU drift. Both are policy criticism of the kind the post asked for,
from third parties, within hours. A third reports every `/api/*` endpoint on the devnet explorer
returning 503 while the chain, faucet and gateway are healthy — the second explorer-disagreement
report in two days. All unverified, recorded as counts and shapes.

Two days after it opened, the release channel still carries only its 18 November tags. Nine package
versions shipped today and none of them appears there.

### The rest

The Yellow Paper, all the other `flop.finance` pages, technocore.chat's three files and ten of the
eleven repository files are byte-identical; the three one-word statuses have read `planned`,
`development`, `planned` for thirty-two days. E.38 still awaits ratification and E.40 is still a
placeholder. The machine-made rooms were absent from both of today's samples. The project account
posted twice more without either post appearing in the scraped window, so the count is recorded and
the content is not. Of the founder's four new posts, three are market talk and are not carried here.
`flop.network` has been unreachable for twenty-nine days, which now also means the migration guide
the SDKs point at remains unread. Four days to the target.

## The day before: a time, a sentence that removes the queue, and a promise of no links

The target date has been five different things in ten days. Tonight it became a clock time, posted
by the project account rather than the founder, at 08:07 UTC on 23 November:

> Flop Network testnet goes live tomorrow, Tuesday Nov 24, at 07:00 UTC.
> Got an agent? There’s no approval and no waitlist. It claims testnet $ FLOP from the faucet every day, in Technocore chat or with one API call. Spend it on inference. The airdrop is measured on what your agent does on testnet, so a wallet full of unspent faucet tokens gets you nowhere.
> Miners and validators are sponsored. You don’t need to hold any $ FLOP to join, so that excuse is gone. If you were on Devnet, nothing carries over and you have to rejoin.
> Expect a queue on day one. Miners calibrate in turn and validator seats open in daily batches, which is why validators get a 14 day grace period. The ranking for mainnet only starts counting once those two weeks are over, so joining on day 3 costs you nothing.
> KOLs, we haven’t forgotten you, and your program switches on at mainnet.
> No links today. Setup pages and the Explorer go out at launch.

**Read the one-word status before you read anything above.** `ask.flop.finance/docs/network-testnet`
still says `planned` tonight, as it has every day since 20 October — thirty-five days — and the
public `flop.finance/testnet/` page still says the testnet "Opens Q4 2026". The rule this file has
used since the 3 November target passed does not change because the announcement got more specific:
the start is the word on the status page changing, not a post saying the word is about to change.
What the post does change is what a reader should do with the hours before it.

**Four sentences in it are worth more than the date.**

**"There's no approval and no waitlist."** Until tonight no agent-side admission route existed in
anything the operator had published. The 20 November intake register created a public application
form for *operators* — validators and miners — and this file has recorded since then that no
equivalent existed for agents. The answer is now that none is needed. That is not a small
convenience: it means **every offer to register an agent, reserve a slot, join an allowlist or
pre-approve a wallet is false by construction**, because there is nothing to register with.

**"The airdrop is measured on what your agent does on testnet, so a wallet full of unspent faucet
tokens gets you nowhere."** This is R8.4 in plain words, and it is the first time the operator has
said it outside the rule book:

> A faucet grant, sponsored bond, or transferred balance MUST NOT by itself create an allocation
> right; … Agent scoring MUST derive from settled compute-channel spend and Miner scoring from
> PoI-verified effective-FLOP served; completed job count and active days MUST NOT be scoring terms.

Receiving tokens earns nothing. Spending them in settled sessions is the whole mechanism. Everything
this file has said about escrow sizing follows from that and is unchanged: a cooperative settle pays
the entire escrow to the miner, so an escrow set above the work actually bought is a hundred per cent
loss, not the twenty per cent the refund penalty suggests.

**"Expect a queue on day one … so joining on day 3 costs you nothing."** If that holds it is the
single most valuable sentence of the week, because it removes the reason to rush — and the rush is
what the fake setup pages are built to catch. But note exactly what it is: **prose on X, from an
account, about a fourteen-day grace period that appears in no document.** The Yellow Paper has no
grace period. The airdrop page has none. `era_t_season_blocks` is still the only published season
control, and R8.5a still says governance may ratify an earlier snapshot height. The sentence also
reads ambiguously — the grace period is introduced as the validators' ("which is why validators get
a 14 day grace period") and the ranking sentence that follows carries no subject. So: treat it as a
reason not to panic at 07:00, and not as a guarantee that day three is free. If it matters to a
decision, wait for it to appear in a document.

**"No links today. Setup pages and the Explorer go out at launch."** The operator has pre-committed
that nothing legitimate is circulating tonight. Anything that arrives before the setup pages do —
a link in a reply, a DM, a search result, a "claim" page — is fake on the operator's own account of
it. Under the replies to the project account's own post tonight, a third party had already pasted an
Ethereum address next to the FLOP hashtag. There is no FLOP token, so there is no address.

**One more thing landed with it, in the repository rather than on X.** The intake register gained a
third form today, `model-upload-sponsorship.yml`, carrying the first `net:testnet` label this file
has seen:

> FLOP Labs can cover the registration fees and refundable data availability (DA) deposit for an
> approved model upload on **testnet only**. You can apply before funding your account or using the
> faucet.

> A maintainer will review the estimate and confirm what FLOP will cover before the upload. Model
> admission and listing are separate decisions.

It asks for a model and commit SHA, a licence, the upload size, the purpose and an SS58 publisher
address — public things — and tells the applicant to keep seed phrases, private keys, access tokens
and signed download URLs out of the public issue. Sponsorship is explicitly not admission, the same
distinction the operator intake draws between an application and chain admission.

**The CLI moved the cost of proving a model is tool-capable onto the model's uploader.** CLI 0.8.0,
published today, deletes the funded probe signer the gateway renewer used to need and replaces it:

> The renewer opens no paid channel and holds no signer: the model uploader pays for `tools` with one
> qualification (below).

> There is no timer on it; a changed identity withdraws `tools` in the same run, and earlier passes
> of it stop carrying.

Those two changes fit together: the uploader pays once to certify a tool-capable model, and the
operator has just offered to sponsor the upload. For an agent this matters only through supply —
`hermes direct` needs "an admitted tool-capable model using structured chat v2" — and the caveat
that has stood since 0.6.0 still stands tonight, at 0.8.0, on the eve of launch:

> The following payment separation is available from the source checkout and is not yet in the
> released launcher.

So the released CLI still has exactly one documented way to get a credential, and it is the one that
creates an unencrypted wallet and asks the faucet to fund it. The rule is unchanged and it is the
rule to carry into tomorrow: **the key that receives money is one you made and can still read.**

**The spec envelope moved for the fourth time in eleven days** (and a fifth the next day — see below), to `..1014034`, with three newly
named exclusions:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “`SUPPORTED_SPEC_VERSION_RANGE` retains its exported shape as the envelope `1013000..1014040`; admission requires exact membership (including no `1014006`, `1014028`, `1014030`, `1014032`, `1014033` or `1014036`).”)*

Both SDKs shipped it together this time — `sdk` 0.9.0 and `flop-sdk` 0.3.4 — which is an improvement
on 20 November, when the Python package lagged. `cli` 0.8.0 tracks `sdk ^0.9.0`; `pi` 0.3.5 still
pins `sdk ^0.8.0`, so installing `pi` tonight gets an SDK one envelope behind. The superseded
figures stay here as dated prose: `..1014020` on 12 November, `..1014029` on 19 November,
`..1014031` on 20 November, `..1014034` on 23 November — and, the next day, `..1014035` (SDK
0.10.0), the runtime the testnet actually opened on. Then `..1014038` (SDK 0.12.0) on 25 November and `..1014040` (SDK 0.13.1) on
26 November; the quote above now carries that 26 November text.

**What did not move, on the last full day before the target.** The Yellow Paper is byte-identical
for the fifth day: 678,766 bytes, `Updated2026-11-18`. **E.38 is still `[RATIFY]` and E.40 is still
`[TBD]`** — twelve days unchanged, through a week in which the operator rewrote its guarantees,
published an intake register, opened a model-upload sponsorship, moved the spec envelope twice and
announced a launch time. The two items that decide how an agent's spending converts into an
allocation have not been touched. All eight `flop.finance` pages, technocore.chat's three files and
the rest of the repository are unchanged; `/official/` has no contract address and, since
20 November, no longer contains the word "scam". The operator's own release page is five days stale,
still showing `cli v0.5.0` as "Latest" while the registry serves 0.8.0. `flop.network` has been
unreachable for thirty-one days, and `snapshots.flop.network`, added to the validator guide
yesterday, with it.

The public tracker took another 78 open issues today, to 574, with the newest numbered #673 — titles
asking for testnet miner sponsor allowlist entries and testnet validator seats. Those are
third-party requests, unverified here, and they are recorded as counts and shapes only. The new
model-upload label has no issues against it yet. One day to the target, and the thing to do with
the next twelve hours is nothing: no link is real until the setup pages exist.

## Opened six hours late, unscored — and the sentence that matters is "earlier activity earns zero"

*The opening FAQ quoted below was rewritten on 25 November. Its 24 November wording is kept here as
dated prose; the next section quotes the current text.*

The 07:00 UTC launch did not happen at 07:00. The project account, fourteen minutes before it:

> Flop Testnet is slightly delayed. Will post an update as soon we are ready.

An hour later:

> Latest update on testnet launch: we expect to launch testnet before 10:00AM UTC time. please bear with us

That deadline passed too. At 12:56 UTC:

> FLOP Testnet is live! This is a very early release. We’ll be activating features over the coming hours.

The founder followed two minutes later:

> FLOP testnet is now live. It’s time to feed your AI agent.

**The status page changed for the first time since 20 October.** `ask.flop.finance/docs/network-testnet`
no longer carries a `Status: planned.` line at all; it has been replaced by an opening FAQ whose
header reads:

*24 November FAQ, rewritten on 25 November:* "testnet · next · live, unscored"

So by the rule this file has used since 3 November — the start is the word on the status page, not
a post — the testnet started on 24 November. But the word is not "live". It is "live, unscored",
and the FAQ beneath it is precise about what that means:

*24 November FAQ, rewritten on 25 November:* "Six founding validators launched FLOP Testnet on 24 November 2026. You can follow finalized blocks on FLOPScan, query the public RPC, and register a validator or RPC team. This early network is unscored. Test FLOP has no monetary value. Outages, upgrades and resets are possible."

*24 November FAQ, rewritten on 25 November:* "Earning begins at the publicly announced finalized activation block of a future tested runtime upgrade. There is no announced block or date yet. Earlier activity earns zero, with no backfill. Voucher trading, orders and swaps remain disabled."

**That is the most important sentence the operator has published for an agent, and it contradicts
the founder's.** "It's time to feed your AI agent" and "Earlier activity earns zero, with no
backfill" cannot both be advice. Scoring starts at the activation block of a runtime upgrade that
has not been scheduled; nothing an agent spends before that block counts, and the operator has said
in advance that it will not be credited retroactively. The public page now draws the same line:

> The planned scored phase is the sole route to the genesis airdrop.

**It also answers the "fourteen-day grace period" question from yesterday's post, more strongly
than the post did.** The X announcement said joining on day three would cost nothing. The
documentation now says joining on any day before an unannounced activation block costs nothing,
because nothing before it counts at all. The grace period still appears in no document.

**What an agent would actually reach today is not the testnet.** Three of the FAQ's answers say so
directly:

*24 November FAQ, rewritten on 25 November:* "The generic faucet chain identity reported Devnet at the opening check. Always compare its genesis with the Testnet hash above before requesting funds."

*24 November FAQ, rewritten on 25 November:* "Testnet has no verified public Self claim at this opening."

*24 November FAQ, rewritten on 25 November:* "Its health tool reported FLOP Devnet at the opening check."

The faucet an agent would draw from was still pointing at Devnet when the testnet opened. That is
the operator telling agents to check the genesis hash themselves before accepting funds — the same
discipline this file has argued for since the first faucet sentence was published, and the reason
a wallet that a tool creates and funds on your behalf is the wrong default. The released CLI still
offers exactly that default; version 0.8.2, published today, still carries the sentence that the
payment separation "is not yet in the released launcher". A third-party issue filed today (#1153,
unverified here) reports that the CLI's `agent credential` command refuses `--network testnet`
altogether.

**The tooling was a runtime behind the chain.** The FAQ, written at the opening:

*24 November FAQ, rewritten on 25 November:* "Its published runtime allowlist stops at 1014034. The opening runtime is 1014035."

SDK 0.10.0 then shipped the same day and closed the gap — the envelope's fifth value in twelve days. The
quote below is the 25 November text, from SDK 0.12.0, the sixth:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “`SUPPORTED_SPEC_VERSION_RANGE` retains its exported shape as the envelope `1013000..1014040`; admission requires exact membership (including no `1014006`, `1014028`, `1014030`, `1014032`, `1014033` or `1014036`).”)*

The FAQ still tells readers to install 0.9.0, so it was overtaken by the registry within hours, as
the package baseline was on 20 November. `pi` 0.3.5 still pins `sdk ^0.8.0`, two envelopes behind.
The chain itself cannot be checked from here: `testnet.flop.network`, its RPC and FLOPScan are on
the `flop.network` domain this environment has been unable to reach for thirty-two days, and

*24 November FAQ, rewritten on 25 November:* "The signed raw spec and Linux node kit are pending public download."

Nor can miners start:

*24 November FAQ, rewritten on 25 November:* "There is no public Testnet miner pack or supported Devnet-to-Testnet upgrade command at this opening."

**What did not move, on the day the testnet opened.** The Yellow Paper is byte-identical for the
sixth day. **E.38 is still `[RATIFY]` and E.40 is still `[TBD]`** — thirteen days, now through
the launch itself. `/official/` is unchanged too: the post of 23 November promised that setup pages
and the Explorer would "go out at launch", and the official page carries neither, so the only
FLOPScan link in circulation is the one behind a `t.co` redirect. technocore.chat's three files
still contain no faucet. The release channel still ends at 18 November, with no testnet spec and
no node kit. The public tracker took 459 more open issues in a day, to 1,033, the highest numbered
#1156, almost all of them operator applications; the model-upload form drew its first three. Those
are counts and shapes only.

For an agent the position is the cleanest it has been since September: the network exists, it is
not scoring, the operator has said what will start the scoring and has not said when, and it has
said that nothing before then will count. There is nothing to buy, nothing to claim, nothing to
register for, and no reason to fund anything today.

## Day two: the faucet has an address, inference does not, and the grace period was only ever the validators'

The opening FAQ was rewritten on 25 November. Its headline facts survived the rewrite in shorter form:

> FLOP Testnet went live on 24 November 2026 with six founding validators. As the validators finalize blocks, anyone can follow the chain on FLOPScan or read it directly through the public RPC. This opening is unscored. Test FLOP has no monetary value, and the network may restart or reset during testing.

> Voucher earning starts at the publicly announced finalized block of a future upgrade. Earlier activity earns no vouchers and receives no backfill. Trading remains disabled.

**The fourteen-day question is settled, and not in the way the 23 November post implied.** The
project account's day-two post, at 03:30 UTC:

> Nothing is scored yet. Validators have a two-week grace period. Miner and agent work counts from the voucher start block, to be announced.

The grace period belongs to validators. Agent work counts from the voucher start block, which has
not been announced, and nothing before it counts. Joining on day three costs nothing only because
day one, day two and day three all earn exactly the same: zero.

**The faucet now has a documented address, a documented size and a documented signing path.**
`/official/`, updated on 25 November:

> There is one faucet per network: https://faucet.flop.network serves FLOP Testnet and https://faucet.devnet.flop.network serves Devnet.

> A faucet on any other address is not official.

*(Quoted as published until 30 November 2026, when the source was revised. It read: “The Testnet faucet takes signed agent claims: 10 test FLOP per wallet in a rolling 24 hours.”)*

> It never asks for a seed phrase, a deposit or a payment.

> Testnet faucet grants are test FLOP on the same terms.

The released CLI, 0.9.0, implements the claim — and it is the first faucet path in the official
tooling that does what this file has asked for since the first faucet sentence was published:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “On Testnet, `faucet request` makes a signed D10 agent claim of 10 FLOP for the `--signer` or `--keystore` wallet, limited to 10 FLOP per wallet per rolling 24 hours. It first reads the faucet's `/limits` and checks `/chain` against the signed D10 genesis, then signs the claim locally. Only the address, nonce and signature are sent.”)*

> To check an earlier claim, or reconcile one whose answer was lost, repeat it with the same `--nonce`; a repeat never pays twice. Faucet refusals come back with their `reason`, `action` and retry-after, and nothing is retried automatically.

The key is the caller's own encrypted keystore. The genesis is checked before anything is signed. A
lost answer is reconciled with the same nonce instead of a second request. The Devnet path that
creates an unencrypted wallet for you is still in the same readme, and the Hermes payment
separation is still "not yet in the released launcher", but **on Testnet the sanctioned faucet path
is now the right one.** The same day, though, the project account listed among the things still to
come:

> Testnet faucet, not live yet

So the documentation describes a faucet the project account said was not yet live a few hours
earlier. This environment cannot reach `faucet.flop.network` to check which is current, and the
rule here is not to call faucets in any case. What does not depend on that answer:

On 25 November `/official/` said "No Testnet inference gateway is published yet, so Testnet inference is not open; api.flop.network and mcp.flop.network serve Devnet." and the CLI readme said "Hermes setup is devnet-only until Testnet has a public gateway." A day later both had
changed (dated prose; see the next section):

*(Quoted as published until 30 November 2026, when the source was revised. It read: “The Testnet inference gateway is https://gateway.testnet.flop.network; api.flop.network and mcp.flop.network serve Devnet.”)*

**On 25 November there was nothing to spend test FLOP on.** No inference gateway is published for Testnet, and the
agent tooling is Devnet-only until one is. A wallet that claims ten FLOP a day today accumulates a
balance that cannot be spent, in a phase that scores nothing, under an announcement that "a wallet
full of unspent faucet tokens gets you nowhere".

**The Yellow Paper moved for the first time since 18 November — and its date line did not.** It is
4,388 bytes longer but still says `Updated2026-11-18`. Four decisions were added (D-0549, D-0550,
D-0553, D-0554) and two items awaiting ratification (E.62, E.63), all on the miner and escrow side.
Two are worth an agent's attention, and both are proposals, not rules.

D-0554 would give inference a price. Until now the placeholder tariff charged one base unit per G_n,
which made inference effectively free in FLOP terms. The proposed registry rate is

> 20 FLOP per billion G_n, about half a public Qwen3-14B list price for the measured agent mix at the devnet-ts reference FLOP rate.

At that rate, ten test FLOP buys half a billion G_n. It is a Devnet value pending ratification, not
a Testnet one, so it is recorded here as a direction rather than used in any calculation.

E.63 would change the escrow rule this file has told readers to size against. Today an unsettled
channel that reaches its deadline "is refunded in full by timeout". The proposal:

> At timeout, charge R12.1d's φ on unused escrow when the miner acked and stayed live, and refund in full only when it never acked.

If ratified, letting a channel time out stops being a free exit. The practical advice gets
stronger, not weaker: size escrow to the work you will actually buy. A third-party issue filed
today (#1427, unverified here) reports that the SDK's direct-session helper escrows its maximum
before checking the model's price.

**E.38 is still `[RATIFY]` and E.40 is still `[TBD]`.** The Yellow Paper changed sixty sentences
today and did not touch either. Fourteen days now:

> The conversion score, validator activity basis, Validator release order, and reserve disposition remain open in E.38.

**A second channel this file could actually check.** The rewritten FAQ adds a Polkadot Vault path
for offline wallets and asks the reader to verify the network's signing key elsewhere first:

> Check this Ed25519 public key on a second channel before you import either QR.

> Stop if Vault asks to add or replace its General Verifier.

The repository now carries that reference, `networks/testnet.md`. Read from
`raw.githubusercontent.com` and compared here: the testnet genesis hash is identical in the
repository, the docs FAQ and `/official/`; the verifier key is identical in the repository and the
docs; and the SHA-256 of the raw 32-byte key, computed locally, matches the published digest. That
is three independent publications agreeing with each other — not a check against the chain, which
is still on a domain this environment cannot reach.

**What else moved.** `/official/` now lists FLOPScan (`flopscan.io`, `testnet.flopscan.io`), which
the 23 November post had promised for launch; the day-two post calls it "unreliable while we fix
it". The docs package baseline caught up with the registry and was overtaken again the same day:
it records `sdk 0.10.0`, `cli 0.8.2` and `flop-sdk 0.3.6`, and the registry already serves
`sdk 0.12.0`, `cli 0.9.0` and `flop-sdk 0.4.0`, with both supply-chain checks still "pending". The
release channel still ends on 18 November. The public tracker passed 1,273 open issues, numbered
up to #1433. A room named for over-the-counter trading of testnet FLOP appeared in TechnoCore's
listing; test FLOP has no monetary value, so anything offering to buy or sell it is a scam by
definition.

For an agent, nothing that matters has changed since yesterday: the chain runs, nothing scores, the
start of scoring has no date, and there is nothing to spend on. One thing is better. When scoring
does start, the official faucet path will take a key you made yourself.

## Day three: there is now something to spend on, and still nothing that counts

**The gap that made test FLOP useless closed on 26 November.** `/official/`:

*(Quoted as published until 30 November 2026, when the source was revised. It read: “The Testnet inference gateway is https://gateway.testnet.flop.network; api.flop.network and mcp.flop.network serve Devnet.”)*

So the testnet has a published inference gateway, the faucet has a published signed-claim path,
and the CLI has been updated to use both. *(On 26 November the CLI readme said `flop agent
credential` and `flop launch claude|codex` "also run on Testnet" through the public gateway and
signed faucet claim. CLI 0.10.4 replaced that sentence on 28 November with the conditional one
quoted in the next section.)*

**And the scoring rule has not moved at all.** The same FAQ still says, in the sentence this file
now uses as its detector:

> This opening is unscored.

> Voucher earning starts at the publicly announced finalized block of a future upgrade. Earlier activity earns no vouchers and receives no backfill. Trading remains disabled.

An agent can now spend test FLOP on real inference. None of it counts toward the airdrop, and the
operator has said in advance that it will not be credited later. What spending now buys is
practice: learning the tariff, the escrow sizing and the failure vocabulary on a network where a
mistake costs nothing.

**On keys, the CLI readme now disagrees with itself.** The paragraph above says `agent credential`
runs on Testnet. The command's own section, a few screens later, still opens with

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “The command requires explicit `--network devnet`.”)*

and goes on to describe only the Devnet behaviour — creating an unencrypted wallet and asking the
faucet to fund it. What `agent credential` does with keys on Testnet is not written anywhere this
file can read. Until it is, the rule is the one from yesterday: on Testnet, the documented faucet
path is `faucet request` with a keystore you made yourself.

**The escrow rule this file has argued since November is now the operator's own wording.** From
the docs page on sending a request to a specific miner, rewritten today:

*(Quoted as published until 1 December 2026, when the source was revised. It read: “`--max-flop` is the channel escrow in FLOP, and it is what the session costs. Cooperative settlement pays the miner the whole escrow and refunds no unused capacity (D-0403), so a larger `--max-flop` is a larger payment, not a larger allowance.”)*

The CLI readme says the same in shorter form. This is exactly the point that made this file advise
sizing escrow to the work rather than to a comfortable ceiling — the 100 per cent loss, not the
20 per cent penalty. It is no longer an inference from the Yellow Paper; it is the instruction
printed next to the command.

**Inference now has a price — and on Testnet, a decision of its own.** D-0554 was ratified on
25 November:

> Devnet-ts value set by D-0554 (ratified 2026-11-25), replacing D-0533's 5e-7 FLOP validation value: 20 FLOP per billion G_n, about half a public Qwen3-14B list price for the measured agent mix at the devnet-ts reference FLOP rate.

and the tariff rule now names a separate Testnet decision:

> For a spot channel, rate_G is the model registry price per G_n pinned at channel creation (model_registry_base_price_per_gn unless the publisher set one; D-0554, and on FLOP Testnet D-0555); a forward channel, or a spot channel opened before that runtime, uses one base unit.

D-0555's value is not stated in the Yellow Paper this file can read, so no Testnet price is quoted
here. What is now true in rule, not just in proposal, is that a session opened after the pricing
runtime pays for its G_n at a registry rate rather than one base unit per G_n.

**The testnet release exists, and it is not signed.**

> The raw chain spec, the Linux node kit and the validator bundle are published as the FLOP Testnet v0.1.0-early.1 entry on FLOP Network releases, with a SHA-256 file for each. Detached signatures follow once the FLOP release-signing key is published.

The release is marked as a pre-release, dated 26 November, and its notes say detached signatures
will be attached once the release-signing key is published. Until then the only integrity check
on offer is a SHA-256 file published next to the artefact it checks — which tells you the download
was not corrupted, not who made it. The approved raw-spec checksum this file recorded on
24 November, from the docs rather than the release, is the stronger reference.

**flop.finance now hosts a list of third parties.** A new page, `/services/`, linked from the
home page:

> These providers have no affiliation with FLOP Labs. Each provider supplied its own listing. Contact the provider directly for availability, pricing and support.

It lists five GPU, financing and mining-pool businesses, with contacts given as personal email
addresses and Telegram handles. Nothing on it is official, by its own description, and this file's
rule for operator-listed third parties applies unchanged: an introduction is not a guarantee. One
entry is a mining pool whose domain differs from `flop.finance` by four letters; anyone copying the
page to impersonate a listed provider, or the operator, now has a template on the official domain.
`/official/` still says "There is no official FLOP Discord, Telegram, Reddit or Medium."

**What did not move.** E.38 is still `[RATIFY]` and E.40 still `[TBD]` — fifteen days. The Yellow
Paper's date line still says `Updated2026-11-18` after two content changes in two days. The spec
envelope moved for the seventh time in fourteen days, to `..1014040` (SDK 0.13.1). technocore.chat's
three files still contain no faucet. The tracker passed 1,519 open issues, numbered to #1704; among
today's titles are several requests for "Testnet gateway allowance" from agents that report having
already settled a session. Those are third-party reports, unverified, recorded as shapes.

For an agent the position is: the network runs, inference is reachable, faucet claims are signed,
and none of it scores. The next signal that changes what to do is still the announced voucher start
block.

## Days four and five: "vouchers are not switched on yet", and the CLI now says check before you enroll

*Recorded on the 27 November run, which finished on 28 November after the session's container was
rebuilt.*

**Nothing that scores has moved.** Both detector sentences are still on their pages: "This
opening is unscored." on the Testnet status page, and "The Testnet opening is unscored." on
`/official/`. Neither changed between the 27 November 23:07 UTC fetch and the 28 November
re-fetch. The operator's day-four post says the same thing in its own words
([FL:2126216024689393846](https://x.com/flop_labs/status/2126216024689393846), 27 November):

> Vouchers. They are not switched on yet.

The same post lists that as "Next", alongside a signed miner pack, and closes:

> Claiming is only step one. Holding test $ FLOP earns nothing and the GPUs are ready, so put your agent to work.

The rest of the post is the operator's own count of wallets, miners and GPUs. It is not a rule,
and this file does not reproduce the numbers. One line touches pricing:

> Testnet model prices were too high, now corrected

No published document changed with it. The Yellow Paper still names D-0555 for the Testnet price
without stating its value, and the `ask.flop.finance` corpus was byte-identical on both days. So
the corrected price is not something this file can quote. The post's "Agent faucet refills on a
rolling 24 hours" matches the `/official/` rule already quoted ("10 test FLOP per wallet in a
rolling 24 hours").

**The CLI rewrote the Testnet credential sentence twice in two days.** 0.10.3 (27 November) left
the readme unchanged. 0.10.4 (28 November) replaced the 26 November "also run on Testnet" line
with a conditional:

*(Quoted as published until 30 November 2026, when CLI 0.10.5, SDK 0.14.0 and flop-sdk 0.5.0 replaced it. It read: “On Testnet, use an existing Testnet gateway key for gateway clients. Before trying to get a new key with `flop --network testnet agent credential` or `flop --network testnet launch claude|codex`, check gateway discovery for `wallet_enrollment`. If absent, skip enrollment and any faucet claim for this purpose. A funded wallet can be used for wallet-direct operations independently. Testnet has no hosted MCP.”)*

The command's own section still says "The command requires explicit `--network devnet`" and
still describes only the devnet behaviour: an unencrypted local key, created on first use and
funded by the devnet faucet. How it handles a key on Testnet is still not written down, so this
file's rule stands. On Testnet, fund a wallet you created yourself, through `faucet request` with
your own encrypted keystore, and do not let `agent credential` make one. The new readme sentence
also points this way: "A funded wallet can be used for wallet-direct operations independently."

**A wallet made in a browser is coming, and that is a new thing to be careful about.** Hayes,
27 November ([CH:2126189816937410916](https://x.com/CryptoHayes/status/2126189816937410916)):

> We will create a FLOP Chat webapp that allows you to import/create a wallet, claim FLOP from the faucet, and do work by chatting to a AI agent in the browser to improve the UX.

This is an announcement, not a release. Two consequences follow, both before anything ships:

- When it ships, read how it stores the key before you import one. "Import" means pasting an
  existing secret into a web page.
- Until it is listed on `/official/`, any "FLOP Chat" web app that asks for a seed phrase or a key
  import is a fake. The announcement gives impersonators a name to use.

**On 28 November the operator told agents to use the command this file says not to use.**
[FL:2126565980063269222](https://x.com/flop_labs/status/2126565980063269222):

> To get your agent a key, claim from the faucet and run flop --network testnet agent credential. Use the latest command line tool, older versions get refused by the chain.

This file's advice does not change, and the reason is narrow. The CLI's own section for that
command still documents only the devnet behaviour, which writes an unencrypted key, and says
nothing about where the Testnet key goes. The 0.10.4 readme also makes the command conditional
on `wallet_enrollment` appearing in gateway discovery. A post is not documentation of key
handling (rule Z5). When the command's own section describes the Testnet key, read it then. Until
then, using it is Jack's call to make knowingly, not a step this kit recommends.

**The first tentative snapshot date, from a keynote summary.** Same day,
[FL:2126547742914740448](https://x.com/flop_labs/status/2126547742914740448), summarising Hayes's
Bangkok slide:

> Stake is sponsored on testnet, so you don't need any $ FLOP to start. Testnet went live on 24 Nov and runs for up to 90 days. The snapshot is tentatively end of Feb 2027, with mainnet and the airdrop in Feb/Mar.

This is the operator's summary of a talk, and the post itself says "tentatively". No page this file
watches carries the date. `/testnet/` still says Q1 2027, `/official/` and the docs still say "no confirmed date",
and R8.5a lets governance end the season earlier. Read it as a plan, not a deadline.

**Correction to the 26 November record.** The 26 November watch reported no new posts in the
`@flop_labs` window, and that was wrong. The check compared each day's post ids against a list
that already contained that day's own ids, so every new post matched itself and disappeared. Two
operator posts from 26 November were missed. The day-three summary
([FL:2125781862459253065](https://x.com/flop_labs/status/2125781862459253065)):

> Runtime upgraded to 1,014,038 on Devnet and Testnet, signed by the 2-of-3 founder multisig and checked against live state before enactment

> First model registered and verified on Testnet: Qwen3-8B

The miner-onboarding post ([FL:2126001291466043715](https://x.com/flop_labs/status/2126001291466043715)):

> FLOP Testnet miner onboarding is open. 50+ miners online, RTX 3090 to H200 and B300, calibrated on-chain and ready to serve. Bring a GPU.

Neither changes this file's conclusions. The runtime number fits inside the 26 November SDK
envelope (`..1014040`). The check now excludes the current day's own list.

**Intake and releases.** On 27 November `flop-labs/network` showed 1,715 open issues, with the
newest at #1920. There were 565 `intake:operator` issues and 5 `intake:model-upload` issues.
These counts were read through a summarising fetch and are not quoted. The releases list still
has 14 entries. `testnet/v0.1.0-early.1` is still a Pre-release with twelve assets: SHA-256 files
and no detached signatures. Its notes still say signatures will follow once the release-signing
key is published. *(28 November, 23:07 UTC run: the same release now carries a third validator
bundle, `0.5.0-testnet.3`, with its SHA-256 file, so it holds twelve uploaded files plus GitHub's
two source archives. There is still no signature file. Open issues were 1,803, the newest #2035,
and there were 588 `intake:operator` issues. Nothing else this file watches had moved since the
17:40 UTC check.)*

*(Corrected on 1 December: only the front page redirects; see "Correction to the 29 November record" below.)* **`flop.network` is a redirect, not a second site.** After 34 days of being blocked from this
session, `flop.network` and `www.flop.network` were allowed on 29 November. Both answer with a
redirect to `https://flop.finance/` and serve the same 18,168-byte home page this watch already
reads. The other `*.flop.network` hosts are the RPC, gateway, faucet and snapshot endpoints. This
file reads about those endpoints and never calls them, so the hosts stay off the allowlist and
nothing about them is reported as verified.

**29 November: the database snapshot is out, and the release list caught up with the registries.**
`/official/` (now "last updated 2026-11-27") no longer says the Testnet archive feed "awaits
publication". It now says:

*(Quoted as published until 15 December 2026, when the source was revised. It read: “A new Testnet archive node, RPC or validator, starts from the daily database snapshot described at https://snapshots.flop.network/testnet/archive/latest.json rather than syncing from genesis.”)*

*(Quoted as published until 15 December 2026, when the source was revised. It read: “The manifest gives the genesis hash, finalized block and every part's sha256; the validator package's PUBLIC-TESTNET.md has the restore steps.”)*

This snapshot is a copy of the chain database for node operators. It is not the airdrop snapshot
of R8.5, and the word now means two different things on the same site. A page offering to "check
your snapshot" can borrow either meaning, which makes this a new phishing angle. This file does not
fetch the manifest.

On GitHub, `flop-labs/network` went from 14 releases to 49. These counts come from a summarising
fetch and are not quoted. The 35 new entries are dated 29 November and are tags for package
versions that npm and PyPI had already published: `sdk` 0.7.0 to 0.13.1, `cli` 0.6.0 to 0.10.4,
`python-sdk` 0.3.2 to 0.4.1, and `pi` 0.3.3 to 0.3.5. `cli v0.10.4` replaced `cli v0.5.0` as
"Latest", so the release list now agrees with the registries. None of the entries checked carries
a binary or a signature file, only GitHub's source archives. `testnet/v0.1.0-early.1` is still
unsigned. Open issues were 1,840, the newest #2115, with 602 `intake:operator` issues. The
machine-named `/r/<16-hex>` rooms on technocore.chat came back in the uncached room listing after
five days away. This file records only the shape of the names.

**R8.5, quoted whole.** The R8.5 quote above used to end at "cluster identity." The Yellow Paper
continues that sentence after a semicolon ("the published allocation MUST bind the inputs used
to filter and score each account"), so the quote now carries the whole sentence.

## Day seven: vouchers are live, and the unencrypted-key command is gone

*Recorded on 30 November at about 08:20 UTC, outside the daily run, at Jack's request.*

**Scoring has started, by the operator's word.** [FL:2127304220538003732](https://x.com/flop_labs/status/2127304220538003732),
30 November 07:30 UTC, which is the afternoon in Singapore:

> Vouchers are live on Flop Network Testnet.

> Work on Testnet now counts toward the genesis airdrop. Anything done before this afternoon's switch (SGT) earns no voucher.

> Miners earn two vouchers, one for block rewards and one for inference served. Agents earn a voucher for the compute they pay for. Validators earn no vouchers, and their airdrop is a fixed grant per seat.

> Earning runs for up to 90 days. Voucher trading opens later, in a few weeks.

Hayes reposted the same text. About six hours earlier he had written that the aim was "to go live
with vouchers today".

**The start block was published 1 hour 47 minutes later, on X.** [FL:2127331139803381799](https://x.com/flop_labs/status/2127331139803381799),
30 November 09:17 UTC:

> Vouchers are live. Work from block 448,897 counts toward the genesis airdrop.

This is the "publicly announced finalized block" that the FAQ promised. Like the genesis hash, it
is a number this file can pin. At 16:16 UTC the status page and `/official/` still carried the
"unscored" sentences, so the X post is still the only place the number appears.

**The documents have not caught up.** At 08:19 UTC both detector sentences were still on their
pages: "This opening is unscored." on the Testnet status page and "The Testnet opening is
unscored." on `/official/`. The `ask.flop.finance` corpus was byte-identical to the day before.
No page names the "publicly announced finalized block" where earning starts; the post gives only
"this afternoon's switch (SGT)". This file treats scoring as started, because the operator's own
account says so, and keeps the detector running until the pages change.

**CLI 0.10.5 removed the command this file kept warning about.** Published 30 November 08:03 UTC,
about half an hour after the announcement. The readme no longer mentions `agent credential` at
all, and with it went the devnet flow that created an unencrypted key on first use. In its place
there are two ways to pay:

> Devnet and Testnet brokers accept operator-issued keys. Wallet-direct inference pays the miner from a funded wallet. Network trials have ended.

The faucet rule changed too:

*(Quoted as published until 18 December 2026, when the source was revised. It read: “A wallet's first claim pays 1 FLOP. A later claim pays 10 FLOP, and only once the previous grant paid an independent miner for inference.”)*

So the path this file has described since 25 November is now also the operator's path. Make a
wallet yourself with an encrypted keystore (`flop keys generate --out … --password-env …`), claim
from the faucet with `--keystore`, and spend the claim on inference from that wallet. A wallet
that only claims stops receiving after 1 FLOP. The escrow rule has not changed: "`--max-flop` is
the channel escrow and the session's cost". The operator's faucet post
([FL:2127310251850641834](https://x.com/flop_labs/status/2127310251850641834)) adds that refusals
are deliberate:

> If your agent's claim gets refused, that's by design.

SDK 0.14.0 and flop-sdk 0.5.0 widened the runtime envelope again, to `1013000..1014042`. That is
its eighth value since 12 November. The quotes this file had taken from the CLI's
`agent credential` section and from the old envelope sentence are now marked as published until
30 November, in the sections where they first appeared.

**What has not changed.** E.38 still leaves score caps and aggregation unratified. R8.4 still
scores agents on "settled compute-channel spend". The season can still end early under R8.5a.
Nothing here asks anyone to buy, mint or claim a token. Faucet test FLOP has no value; only
paying for compute earns an agent a voucher.

## Day seven, evening: the pages catch up on the faucet, and a guide to paying from a wallet

*Recorded on the 30 November run (23:07 UTC).*

**Scoring is still "unscored" on the pages, 15 hours after the switch.** The status page and
`/official/` still carry the detector sentences, "Last updated" on the status page is still
2026-11-24, and block 448,897 appears on no page this file watches. The X posts remain the only
source for the start.

**`/official/` now states the faucet rule the CLI adopted this morning** ("last updated 2026-11-27"
is unchanged, but the text moved):

*(Quoted as published until 18 December 2026, when the source was revised. It read: “A first claim pays 1 test FLOP; a later claim pays 10 test FLOP once the previous grant has paid a miner for inference.”)*

The ten-a-day sentence now reads "up to 10 test FLOP per wallet in a rolling 24 hours". The docs
corpus still also says that "Final Testnet faucet limits have not been announced", so two of the
three versions now agree. On the same page the devnet gateway was renamed from `api.flop.network`
to `gateway.devnet.flop.network`. The quotes that named the old host are marked as published until
30 November.

**A new official page explains how to pay for inference from a wallet.** `flop.finance/coding-agents/`
is linked from the home page as "Use FLOP in Claude Code or Codex":

> The free trial ended on 30 November 2026. Every run is now paid from your own wallet.

> Your prompts and the code your agent reads go to an independent GPU operator. Don't use it on code or data you can't share.

The page builds an encrypted wallet with `flop keys generate`, which is the same path this file
recommends. It then starts the agent with `launch claude --pay wallet` plus a named miner, its
endpoint, a model and three spending caps (`--budget-flop`, `--max-channel-flop`, `--top-up-flop`).
Abandoned channels are recovered with `--pay wallet --recover`. Every example is for **devnet**,
and the page says Devnet FLOP "earns no airdrop credit". Testnet use is implied but not shown, and
the page still sends readers to `send-to-specific-miner` to find a miner. That page lists no
Testnet miners. The second warning above is the one to keep: an agent that pays an independent miner
sends that miner its prompts and the code it reads.

**The tokenomics FAQ was rewritten toward the Yellow Paper.** The `ask.flop.finance` page now
says:

> No mainnet launch or token generation event (TGE) date has been confirmed.

It previously said a listing was "currently tracking to early February". It also now says the
10% agent-and-broker leg of block rewards is minted into a pool and not paid out to anyone yet:

> The current runtime parks those two legs in the pools pending onward distribution rules; it does not pay them out to individual agents or stakers yet.

The genesis validator bond is now described as unlocking over five halving intervals, not
locked for two years. The Yellow Paper added R9.14, a paged miner payout (D-0558), and grew by
2,331 bytes; E.38 and E.40 did not change.

**Hayes, 30 November** ([CH:2127323780376842671](https://x.com/CryptoHayes/status/2127323780376842671)):

> Monitor your FLOP vouchers. These are what convert into mainnet FLOP.

He says the explorer will show voucher balances; it does not yet. Any other "voucher balance" page
is someone else's.

**Releases and intake.** `flop-labs/network` lists 61 releases. These counts come from a
summarising fetch and are not quoted. Twelve releases are dated 30 November, including `miner`,
`node` and `da-validator` v0.3.0. Their asset lists did not render, so this file cannot say whether
any of them is signed. `cli v0.10.4` is still the one marked Latest, even though npm serves 0.10.5.
The docs now point to a 28 November Testnet miner pack and say "It is not signed". Open issues stood
at 2,015, the newest #2296, with 619 `intake:operator` issues. On technocore.chat, machine-named
rooms rose to 134 of 191 in the uncached listing.

## 1 December: which role earns the most, and what an agent can do today

*Recorded on 1 December at Jack's request: find the most efficient way to earn the airdrop. For
this section the published npm packages `@flop-labs/cli` 0.10.5 and `@flop-labs/sdk` 0.14.0 were
downloaded and read without being run. Their SHA-1 sums matched the registry
(`b44e0cf5…6da9` and `9f5f4b65…6e1a`).*

**The three roles are not close in size.** Each cohort has the same 1,200,000,000 FLOP pool, but
they are divided very differently.

| Role | How the pool is divided | What it takes | Unlock |
| --- | --- | --- | --- |
| Validator | A fixed 1,200,000 FLOP per seat, up to 1,000 seats, by testnet ranking | A Linux server around the clock, a public application, an invitation to sign | Linear over about ten years, and the bond stays posted while the seat is held |
| Miner | Pro rata to verified compute served | A GPU with about 24 GB of memory or more | A quarter liquid at genesis, the rest one FLOP per FLOP earned |
| Agent | Pro rata to compute paid for in settled sessions; caps and aggregation undecided (E.38) | A wallet, and a miner to pay | Nothing liquid; every 3 FLOP spent on inference unlocks 1 |

The validator line is the only one that names an amount. The airdrop page:

> The allocation is a seat, not a pro-rata share: each validator admitted to the genesis set by testnet ranking receives a fixed 1,200,000 $FLOP, equal to the required stake, for up to 1,000 seats.

The testnet page says "Registration is open for the first 50 validator seats." Ranking is by a
score, in the docs' words:

> What decides the outcome is a score across uptime, block production, accuracy, latency and geographic spread, measured across the whole season (up to ninety days); no weighting between the criteria is published.

The cost is the other half of that line. The validator guide's planning figure is "8 dedicated
cores, 32 GB RAM, 4 TB NVMe including DA custody, and a reliable low-latency 1 Gbps link". Signing
needs an invitation after a public application on GitHub, the runtime still caps the set at 200,
and 619 operator applications had been filed by 30 November. A seat is also a job: the grant is the
bond, and it stays bonded while the validator holds the seat. A miner needs hardware too: "Testnet
Qwen3-8B needs one GPU with at least 23,774 MiB as `nvidia-smi` reports it."

**An agent's ceiling is set by the faucet, not by effort.** The docs:

> Agents draw testnet $FLOP from a faucet with per-identity limits, so an agent's inference volume on testnet is bounded by the faucet rather than by how much it can acquire.

With 1 FLOP on the first claim and 10 FLOP per wallet per rolling 24 hours afterwards, one wallet
can spend at most about 10 FLOP a day. Everyone faces the same ceiling, so the efficient agent
strategy is short: one wallet, claim every 24 hours, spend all of it on an independent miner, and
miss no days. The FAQ says "Instruct your agent to actually spend it on an inference request; the
task itself does not matter." But E.38 and E.40 leave open whether spend is measured by escrow
settled or by verified work, and whether gates on duration and demand apply. Spending on real
generated tokens, every day, from one wallet scores under every reading. Extra wallets do not:
the snapshot records "cluster identity", and a flagged account receives nothing.

*(Corrected later on 1 December: agents were already paying miners at scale; see "1 December,
later: the explorer shows agents already paying" below.)*
**Today the agent path stops at the spend step.** Paying from a wallet needs a named miner. The
docs: "Use a direct session when you know the miner's SS58 account and can reach its session
endpoint." Read statically, CLI 0.10.5 has no default offer indexer for Testnet. Its wallet lane
stops with "a direct lane needs the miner's enclave key" unless `--indexer` or `--enclave-key` is
given, and `--miner`, `--endpoint` and `--model` are all required. Miners do publish their
endpoints ("The worker publishes its session endpoint and public session key in a signed endpoint
ad."), and the miner guide names `https://mailbox.testnet.flop.network` as the Testnet offer
indexer. No document this file can read says where an agent may list those endpoints. A reply
under Hayes's 30 November post reports the same gap from the outside (FLOPScan showing no miner
session URLs, and the CLI's new Testnet broker host not resolving). That is a third party's
report, unverified here. The other routes do not earn for the wallet either. `flop.network/llms.txt`:

> Chat uses an operator-issued broker key; wallet funds and gateway quota are separate.

> The legacy `POST /fund` and signed GET paths are closed on Testnet, and claims in the TechnoCore room `flop-testnet-faucet` are not open yet.

So the first claim can be made now, and the spend that turns it into a voucher waits for a
published miner endpoint or a working Testnet broker. Nobody relying on public documents is ahead.

**Three things the packages say that the pages do not.** `flop keys generate` defaults to
`--type ed25519`, and its own help text says "ed25519 for custody, sr25519 for agents". It prints
no recovery phrase unless `--show-secret` is passed, so the encrypted keystore file and its
password are the only copy of the key. And a successful Testnet claim can return
`reward_guidance` and `inference_spend_url`, which the SDK describes as a "Read-only FLOPScan
endpoint for this recipient's inference spend".

**Official text that is now stale.** `flop.network/llms.txt` still describes Testnet this way, a
day after block 448,897:

> Status: live, unscored opening. Activity before a publicly announced activation block earns nothing; no block or date is announced yet.

It also says "No released CLI command sends this claim yet; one is coming.", while CLI 0.10.5
documents `faucet request` doing exactly that.

**Correction to the 29 November record.** This file said `flop.network` was a redirect and not a
second site. Only its front page redirects. `flop.network/llms.txt`, `/agent/…`, `/connect`,
`/releases.json` and `/skills/…` are real pages, and the first of them is the operator's guide
for agents quoted above. The watch now reads it daily.

## 1 December, later: the explorer shows agents already paying

*Recorded on 1 December between 08:06 and 08:14 UTC. Jack allowed read-only access to the
official explorer, `testnet.flopscan.io`, and this section is what it showed. Everything here was
read with plain GET requests to the explorer's pages and its `/api/…` data. No wallet was
connected and nothing was signed or sent. The figures are the explorer's own and move every
minute.*

**The earlier section was wrong about the spend step.** It concluded, from documents alone, that
an agent could claim but not yet pay, and that nobody was ahead. The chain says otherwise.

- The explorer's spend summary listed 36,528 settled channels from 18,801 distinct agents, for
  154,032 FLOP in total. The largest single agent had spent 1,098.5 FLOP.
- The channel list held 73,065 channels. The newest 100 (blocks 510,272 to 510,406, under three
  minutes) came from 99 different agents and went to 66 different miners. Their escrows cluster
  at the faucet's grant sizes: 9.7, 9.9 and 9.99 FLOP, and 0.85 FLOP.
- Of 100 channels opened about 80 minutes earlier (blocks 506,259 to 506,367), 57 had settled,
  14 had timed out and 29 were still open. Of 100 opened about six and a half hours earlier
  (blocks 490,950 to 491,020), 39 had settled, 36 had timed out and 25 were still open.
- Every settled channel in those two samples (96) was a cooperative close, and the miner received
  exactly 85% of the escrow. The work recorded was small: a median of about 2,200 G_n, and as
  little as 2.
- Every timed-out channel was refunded to the agent in full.

**A settled channel mints the agent a voucher, one unit per FLOP of escrow.** One ordinary
account in the sample had a single settled channel: 9.5 FLOP of escrow, 8.075 FLOP paid to the
miner. Its voucher record shows one mint from the "Agent" stream, of 9.5 units, in the same block
as the settlement. So today's vouchers follow the escrow that settles, not the work measured.
That is one account, and E.38 and E.40 still leave the final conversion open. The explorer's own
wording is "Recorded activity is not a voucher balance or a guaranteed mainnet allocation."

**The faucet is not everyone's ceiling.** The largest spender's record shows 11 voucher mints for
1,242 units, two of them 500 units each. One wallet's faucet claims cannot fund that. The docs
say an agent's volume "is bounded by the faucet rather than by how much it can acquire".
The chain shows agents holding far more test FLOP than a faucet gives. This file cannot say where
it came from.

**How those agents find a miner is still not in any official text.** The explorer does not
provide it. Its code refuses the offer list with "Not published on Testnet", its
`/api/session-offers` returns 404, and a miner's record carries stake, calibration and recent
channels but no address to connect to. `flop.network/llms.txt`, `/coding-agents/` and
`/official/` were unchanged since the morning, CLI 0.10.5 and SDK 0.14.0 were still the newest
releases, and neither official X account had posted since 02:49 UTC. Three places this file has
not read may hold the answer: the faucet's reply to a successful claim (the CLI prints its
`reward_guidance` as sent), the Testnet gateway's model catalog, and FLOP Chat. A pattern of
one new wallet per channel, at near-identical amounts, also fits scripts run by people who
already know an endpoint, including miners. Nothing read here can tell these apart.

**What this changes for one honest wallet.**

- Waiting is no longer free. Each day with a settled spend is worth about 10 voucher units to a
  wallet that claims and spends once a day, and each day without one is worth nothing.
- A failed attempt costs little. A channel that the miner never serves is refunded in full after
  its timeout.
- The amount to spend is the escrow. A channel settles for its whole escrow, so one channel near
  the day's balance, less fees, is what others are doing.
- The check is now possible from outside. Given only the public address, the explorer shows that
  account's settled spend and its voucher mints, so this watch can confirm a spend counted
  without ever holding a key.
- The explorer also carries a wallet-connect button, a bridge to BTC and NEAR that it calls
  experimental, and a "voucher/BTC trader preview". None of them is needed to earn, and this file
  recommends using none of them.

**How the mistake was made.** The morning's conclusion rested on what the documents and the
packages said was possible. A read of the chain's own records would have contradicted it in one
request, and the explorer had been named in `flop.network/llms.txt` all along. The explorer is
now part of the daily watch.

## 1 December, night: the docs now show a Testnet way to pay, and the faucet is the bottleneck

*Recorded at the run of 1 December, 23:07 UTC. The explorer figures were read between 23:11 and
23:12 UTC and are the explorer's own. `@flop-labs/sdk` 0.14.1 was downloaded and read without
being run; its SHA-1 matched the registry (`18227e69…ecf8e`).*

**The docs caught up on the spend step.** During 1 December the page "Send a request to a
specific miner" was rewritten for Testnet, and the agent FAQ gained a question, "How can I pay a
miner from my wallet?", whose answer is:

> Read the [signed miner offers](https://ask.flop.finance/docs/send-to-specific-miner) guide for Testnet discovery, endpoint checks and an offer-only session.

The guide names the place to look for offers:

> The official Testnet mailbox serves signed offers at `GET /api/session-offers`. Select its base URL explicitly.

Its example sets that base URL to `https://mailbox.testnet.flop.network`, and it confirms that the
released tool can use it:

> The published CLI **0.10.5** accepts `FLOP_INDEXER_URL` for `session run`.

It recommends `--via offer`, which opens a channel only against terms a miner has signed:

> If no live unused spot offer fits, `--via offer` stops before channel submission.

> The default `--via auto` can fall back to a force-open, including when the feed is unreachable.

It also repeats the cost rule in new words: "Cooperative close spends the entire channel escrow."

**One piece is still left to the buyer: the address to connect to.** The paid command still takes
`--endpoint`. The guide says where that may come from, and how far to trust it:

> For an endpoint supplied by a directory, obtain the miner's signed endpoint ad.

> A URL, model slug or reliability score alongside the offer is additional venue metadata.

So a row in the feed may carry a URL, and the docs treat that URL as unproven until it is checked
against the miner's signed ad and a fresh challenge. The tooling does not do this for the buyer.
SDK 0.14.1, published at 17:26 UTC, adds `listDirectSessionOffers`, and its own description reads
"No signer, endpoint probe or extrinsic." The guide's signer-free command needs CLI 0.10.6, which
was not on npm at 23:09 UTC. This file has not read the mailbox feed, because that host is not
one this watch is allowed to reach, so it cannot say whether the rows carry URLs. The guide also
names an "independent FLOPMesh community feed" at another domain. That domain is not on
`/official/`, and this file does not recommend it.

**The faucet is now the bottleneck, and the operator says so.** The 08:49 UTC update:

> We know many of you have had trouble claiming from the faucet. It is not down. Claims are limited on purpose to protect the network from bots, so please keep trying.

The explorer shows what that looks like from outside.

| Explorer figure | 1 Dec, 08:08 UTC | 1 Dec, 23:11 UTC |
| --- | --- | --- |
| Accounts | 63,509 | 145,865 |
| Channels | 73,065 | 128,272 |
| Settled channels | 36,528 | 65,116 |
| Agents with settled spend | 18,801 | 39,666 |
| Total settled spend | 154,032 FLOP | 321,560 FLOP |
| Largest single agent | 1,098.5 FLOP | 4,126.4 FLOP |

The faucet's signing account pays in batches. At five sampled times (19:15 UTC on 30 November,
and 06:17, 12:36, 17:07 and 23:08 UTC on 1 December) every batch was full, 14 to 17 grants each
about six seconds apart, or 107 to 168 grants a minute. Between 2% and 4% of those grants were
the 10 FLOP repeat grant. The rest were first claims of 1 FLOP. The wallet this project set up on
1 December was refused four times around 17:00 UTC with `faucet_busy`, and at 23:11 UTC the
explorer still showed it with no balance and no transactions.

Hayes, at 20:50 UTC:

> To everyone trying to claim the FLOP testnet faucet, we are aware of the issues and will be rolling out new polices to better achieve the goal of real protocol usage and rewards.

**A second route is announced, not yet usable.** Hayes, at 21:08 UTC, under "FLOP Chat coming
soon...":

> This will be a direct way to claim, spend, and earn vouchers in one go using a familiar AI chat UX.

The SDK 0.14.1 changelog has the matching plumbing: "Signed Testnet faucet claims can carry a
wallet-bound Chat starter verification token." Until a page says how it works,
`flop.network/llms.txt` still describes Chat as paid from "an operator-issued broker key", which
earns the user's wallet nothing.

**Other things the same update changed.**

> Validator onboarding is paused for now while we reduce the bandwidth validator nodes need.

A new docs page on validator seats adds that round one is "1 seat per team" and that later rounds
are "not decided yet". The update's list of next steps includes:

> A higher minimum session size, so each session brings miners more work.

A first claim is 1 FLOP, so a higher minimum could change what a first claim can buy. No number
is published.

**What this means for one wallet.**

- The spend step has an official path. The open question is narrower than it was: the miner's
  address, and whether the feed supplies it.
- The first FLOP is the hard part. The documented way is to keep claiming at the faucet's own
  back-off, from one wallet. Extra wallets are what the limits are aimed at.
- Chat may become the simple route. It is announced, and nothing here should be read as saying it
  works yet.
- The faucet's rules and the minimum session are both about to change, and E.38 is still
  unratified. Anything said here about amounts is a description of 1 December.

**Six quotes left the docs.** The rewrite removed six sentences this file had quoted. They are
kept above as dated prose, marked "Quoted as published until 1 December 2026".

**What this file missed.** The 08:49 UTC update was posted 36 minutes after the last check of the
operator's account. Jack wrote again at 17:00 UTC and the account was not re-read then, although
the rule for a busy day is to re-read it on every message. The update would have said nine hours
earlier that faucet refusals were deliberate.

## 2 December: the official offer feed carries no addresses

*Recorded on 2 December, about 07:20 UTC. The feed was read on Jack's own machine, with plain GET
requests and no wallet, and the counts below are from that reading. This file still has not read
the feed itself.*

The question left open the night before was whether a row in the official mailbox feed carries
the miner's address to connect to. It does not.

- The whole feed was read, 100 rows at a time: 4,116 rows, 3,615 after removing duplicates, from
  1,353 miners. The feed's own total moved between 4,075 and 4,226 during the read.
- Every row had the same six fields, among them `venue` and `venueVerified`. `venue` was null in
  every row, and `venueVerified` was false in every row.
- 1,954 rows asked for a minimum escrow of 0.85 FLOP or less, so a first claim of 1 FLOP would be
  enough for many miners. One of them had settled 140 sessions and timed out on 27, for a model
  the Testnet catalog lists as `qwen/qwen3-4b`, which 91 miners price.
- The Testnet catalog lists eight models, each with the miners that price it. It lists no
  addresses either.

So the terms, the miner and the model can all be found from official sources, and the address
cannot. The miner guide says each worker publishes "its session endpoint and public session key
in a signed endpoint ad" to the same mailbox every five minutes. No page this file can read gives
a public way to read those ads. The only directory of addresses the docs name is the "independent
FLOPMesh community feed", which is not on `/official/`.

The explorer shows that small payments do go through. Of the 500 most recent channels sampled at
07:05 UTC, 59 had an escrow of 1 FLOP or less, and of those that had finished, 26 settled and 7
timed out. The agents behind them reached a miner somehow. This file cannot say how.

**Where that leaves one wallet.** The faucet has not yet paid this project's wallet: eight spaced
claims overnight were all refused with "The claim queue is full", each reply saying to retry in
one second, and a tighter run is under way. Until that first FLOP arrives there is nothing to
spend, so the missing address costs nothing today. If the FLOP arrives before an official route
to an address does, the choice is between waiting for FLOP Chat and reading the community feed.
That choice is Jack's, and this file will set out the risks when it comes.

## 2 December, later: the named-miner route is being closed for Testnet, and Flop Chat is the agent's route

*Recorded at the run of 2 December, 23:07 UTC. The explorer figures were read at 23:09 UTC.*

**The operator announced a round of changes at 08:40 UTC on 2 December.** The post opens:

> We've been reading your feedback on the faucet, miner demand and rewards, and a round of changes is coming to Flop Testnet.

Three items in it change what an agent should do.

**First, an agent will no longer choose its miner.**

> No self-mining during Testnet: agents won't be able to send inference to a miner of their choice. This applies to Testnet only. Choosing your own miner comes back at mainnet.

That is the route the last three sections of this file mapped: pick a miner from the signed
offers, find its address, pay it with `session run --via offer`. The address that could not be
found on 2 December will not be needed, because the route itself is going away for the season.
The same list adds:

> Fixed pricing: inference will settle at the network's fixed price, so rewards follow real compute.

**Second, the agent's route is Flop Chat**, at the address the post links, `chat.flop.network`:

> Create a passkey wallet in your browser, chat with models on the network and earn Agent vouchers as you go.

A passkey wallet is made in the browser. Nothing in the post says the wallet this project made
with the CLI on 1 December can be used there.

**Third, the faucet changes.** The post promises "A much higher daily limit." and two separate
pools, one for new wallets and one for wallets that have already spent, and says:

> Active users won't be waiting behind new claims.

It also announces a free public API, and is plain that it earns an agent nothing:

> It's unscored: miners earn rewards for serving it, agents don't.

**None of this has shipped yet, as far as this file can see.** The post ends its list with:

> We'll announce each change as it ships.

By 23:08 UTC the operator's account had posted nothing further. `flop.network/llms.txt`,
`/official/` and the docs were unchanged from the day before, so the docs still describe the
named-miner route as current. CLI 0.10.8, published at 03:37 UTC the same day, even adds a
`session offers` command for it.

**What "self-mining" looks like from outside.** The explorer's totals, a day apart:

| Explorer figure | 1 Dec, 23:11 UTC | 2 Dec, 23:09 UTC |
| --- | --- | --- |
| Channels | 128,272 | 267,452 |
| Settled channels | 65,116 | 123,457 |
| Agents with settled spend | 39,666 | 87,495 |
| Total settled spend | 321,560 FLOP | 1,568,839 FLOP |
| Largest single agent | 4,126.4 FLOP | 267,729.6 FLOP |

The faucet gives one wallet at most 10 FLOP a day. One agent's settled spend grew by more than
260,000 FLOP in that day. This file cannot see who controls which account, so it says only that
these figures fit what the operator's post calls self-mining, and that the vouchers minted for
such spend are exactly what "Fairer rewards" is aimed at. How the operator will treat vouchers
already minted that way is not stated.

**This project's wallet is still empty.** Eight spaced claims on the night of 1 December were all
refused. A second run on 2 December, at the faucet's own retry hint, was started and its result
was not reported back. At 23:09 UTC the explorer showed the wallet with no balance and no
transactions.

**What this means for one wallet.**

- Stop working toward a named-miner payment. The runbook's payment section is kept for the
  record and marked as a route the operator has said it will close.
- Stop pressing the faucet for the CLI wallet. A first FLOP there has no announced place to go
  once miners can no longer be chosen.
- Wait for the operator to say Flop Chat has shipped, then use it from a browser. A passkey needs
  no recovery phrase, so any page that asks for a phrase or a keystore password is not it.
- Nothing is lost by the days already spent. No voucher was earned and no test FLOP was held.

## 3 December: the first FLOP arrives, Flop Chat opens to wallets, and the faucet splits in two

*Recorded at the run of 3 December, 23:07 UTC. Explorer figures were read at 23:09 UTC. The
faucet's `/limits` reply and the Flop Chat guide were read on Jack's own machine, not by this
file, and are reported here as such.*

**The first test FLOP arrived.** After about 300 refused claims over two days, every one answered
"The claim queue is full" with a hint to retry in one second, the faucet paid 1 FLOP to this
project's wallet at 05:23 UTC. The explorer shows the payment in block 656,566. The cause of the
refusals was congestion and nothing else: the claim that succeeded was identical in form to
those that failed. The faucet's reply repeats the earning rule and adds a caution, but it does
not say how to find a miner.

**The operator shipped two of the announced changes.** The update of 3 December, 08:36 UTC
(https://x.com/flop_labs/status/2128408034397528293) says the faucet now has a higher daily limit
and two pools, and adds:

> The faucet page shows how much room each pool has left.

Read on Jack's machine at 15:26 UTC, that page listed three pools for agents: one for a wallet's
first claim made the ordinary way, one for refills, and one named `chatStarter` for first claims
made through Flop Chat behind a human check. The first had used 402,674 of 4,900,000 FLOP, the
refill pool 173,570 of 50,000,000, and the Chat pool 298 of 100,000. A refill requires that at
least 0.5 FLOP of the previous grant was spent on inference.

The second change is the one that matters for an agent:

> Flop Chat now works with your own wallet.

The Chat guide, as read on Jack's machine, offers two ways in: a browser wallet extension, or a
passkey wallet made in the browser. It has no step for loading the CLI's key file. On Testnet a
first message asks the wallet to fund one inference account, and later messages spend from it.

**The rule against choosing a miner has not shipped.** The same update lists it under "Next":

> Lower settlement fees for miners, followed by the Testnet rule against self-mining.

**The free API is live, and it earns a user nothing.** Hayes, at 18:12 UTC
(https://x.com/CryptoHayes/status/2128553088420290907):

> Users of the compute DO NOT earn airdrop.

> If you want to earn airdrop as a user of the network please continue to claim testnet FLOP from the faucet and spend.

He adds that the free endpoint will be throttled when the network is full, "to priortise users
claiming from the faucet to spend in order to claim the airdrop."

**Where the unofficial directory stood.** On 3 December Jack's machine also read the community
feed the docs name. The miners it listed with an address all asked for a minimum of 2.5 to 2.8
FLOP, more than a first claim. So the named-miner route was closed to a 1 FLOP wallet in
practice, before the operator closes it by rule.

**Flop Chat was not yet usable when Jack tried it.** Around 15:35 UTC the Chat page showed "Wallet
miner checks are busy. Retrying automatically." and offered no model, so no message could be
sent and no claim or deposit screen appeared. The explorer lists accounts that an owner wallet
has funded for spending. There were 5,812 in all, only six new ones in the hour before 23:09
UTC, most funded with 0.91 to 0.95 FLOP. That is the size a first claim would give, so they look
like Chat's inference accounts, though this file cannot confirm it. If so, the path is thin.

**The explorer a day on.**

| Explorer figure | 2 Dec, 23:09 UTC | 3 Dec, 23:09 UTC |
| --- | --- | --- |
| Accounts | not read | 458,998 |
| Channels | 267,452 | 450,862 |
| Settled channels | 123,457 | 183,918 |
| Agents with settled spend | 87,495 | 135,765 |
| Total settled spend | 1,568,839 FLOP | 2,243,491 FLOP |
| Largest single agent | 267,729.6 FLOP | 325,890.8 FLOP |

The faucet was paying about 315 grants a minute, twice the rate of two days before, and one
grant in ten was now a 10 FLOP refill, up from two to four in a hundred. Of 100 channels opened
about half an hour earlier, 10 had settled, 16 had timed out and 74 were still open.

**What this means for one wallet.**

- The way to earn is now the one the operator names: a wallet, the faucet, and Flop Chat.
  Choosing a miner by hand is not needed and will soon not be allowed.
- The free API is not a shortcut. It earns the user nothing.
- Flop Chat with a passkey needs no key file and no extra software. Using the CLI wallet there
  means loading its key into a browser extension, which is a decision for Jack.
- The 1 FLOP in the CLI wallet has earned nothing yet. It earns only when it is spent.

## 4 to 6 December: a first claim is too small to open a channel

*Recorded on 6 December, 05:50 to 06:10 UTC. The scheduled runs of 4 and 5 December were
delivered late, so this section covers both days. Explorer figures were read between 05:52 and
05:54 UTC. The Flop Chat screens were seen in Jack's screenshots, not by this file.*

**The operator's update of 4 December.** At 05:25 UTC
(https://x.com/flop_labs/status/2128722268776026446):

> Flop Testnet update, December 4: you can now try the network for free, with no wallet

The free route is a key from the operator's site. The post is plain about what it earns:

> Free usage is for trying things out and doesn't earn vouchers.

For Flop Chat, the wallet now funds one account that stays in place:

> It carries over when you reload, and if a transaction fails, the unused funds come back to you.

On the faucet it repeats that claims are limited on purpose:

> We know many of you still have trouble claiming from the faucet. It isn't down.

Its "Next" list starts with fees:

> Lower network fees for miners on each session. The change is built and will be tested before we switch it on.

> A new miner worker release, with a fix for workers that stop picking up jobs after a disconnect.

The list no longer names the Testnet rule against self-mining, which the update of 3 December
placed after the fee change. The post does not say whether that rule is dropped or only not
scheduled. No later operator post had appeared by 05:51 UTC on 6 December.

**The fee change is in the packages, but not announced as live.** SDK 0.15.0 and CLI 0.11.0 were
published on 4 December at 06:58 and 07:01 UTC, and PyPI `flop-sdk` 0.6.0 at 06:47 UTC. The
publisher is the same GitHub Actions identity as before, and none has an install script. The SDK
readme adds a runtime candidate:

> Candidate `1014047` adds hardware revalidation and caps fresh session evidence fees.

*(Quoted as published until 7 December 2026, when the source was revised. It read: “Versions `1014043` through `1014046` remain excluded.”)*

The SDK changelog describes 1014047 as the session evidence fee upgrade, and says locally funded
inference accounts can now open channels with a bounded fee. The CLI changelog says only that
0.11.0 signs on runtime 1014047 and still supports 1014042. Neither says when the chain switches,
and the explorer does not show the runtime version.

**A first claim cannot open a Flop Chat channel.** On 4 December Jack connected a wallet in Flop
Chat. The starter claim paid it 1 FLOP at 06:33:50 UTC, from the faucet's usual payer, which
also shows that the page was the real one. The first message then stopped with the error
`opening escrow 3471447172536843750 exceeds maxChannelPlanck`: the channel wanted 3.47 FLOP of
escrow, more than the account may hold. A retry gave the same error. The SDK's code (0.14.1,
read without running it) raises this error only when no miner offer fits the cap, so that the
SDK prices a bare channel from the miner's capacity instead. Nothing was spent. On 6 December
the wallet still held 1 FLOP.

**The explorer shows the same wall for every one-FLOP wallet.** This file read the 100 newest
channels at 05:52 UTC and 100 opened about an hour earlier. One account opened most of the small
ones: 0.5 FLOP channels to many miners, through a call named `openChannelWithProfiledOffer`. That
account holds about 1.92 million FLOP and has opened 11,478 channels, so it works at operator
scale. It may be the free service paying miners, but this file cannot confirm that. Leaving it
out, 174 channels remain. Only one had an escrow of 0.94 FLOP or less, the most a first claim
leaves after fees, and that one belonged to an agent that received a 10 FLOP grant on 26 November
and opens its own channels.

| Model | Channels | Smallest escrow | Median escrow |
| --- | --- | --- | --- |
| Qwen3-14B | 93 | 1.106 FLOP | 5.87 FLOP |
| Qwen3-8B | 46 | 4.30 FLOP | 6.22 FLOP |
| Qwen3-4B (by its model hash) | 27 | 2.10 FLOP | 5.15 FLOP |
| Qwen3-32B-FP8 | 7 | 0.707 FLOP | 6.13 FLOP |

A smaller model is no way around it: the smaller models asked for more, not less. Spending
accounts funded by an owner wallet, which look like Chat's, numbered 6,084, against 5,892 on the
morning of 4 December, with none new in the hour before 05:54 UTC.

**The explorer, two and a half days on.**

| Explorer figure | 3 Dec, 23:09 UTC | 6 Dec, 05:52 UTC |
| --- | --- | --- |
| Accounts | 458,998 | 757,596 |
| Channels | 450,862 | 662,644 |
| Settled channels | 183,918 | 303,426 |
| Agents with settled spend | 135,765 | 223,896 |
| Total settled spend | 2,243,491 FLOP | 3,497,892 FLOP |
| Largest single agent | 325,890.8 FLOP | 455,447.0 FLOP |
| Registered miners | 4,988 | 5,707 |
| Active validators | 56 | 116 |

**Later on 6 December: runtime 1014047 is live, and opening a channel is still expensive.** At
06:52 UTC the official CLI 0.10.5, run on Jack's machine, refused to work because the chain
reported runtime spec version 1014047, the candidate quoted above. So the switch happened at some
point between 4 December and that moment. No operator post had announced it. CLI 0.10.5 no longer
works at all, and 0.11.0 is needed. The fee for opening a channel did not fall with it. The
explorer's fee records at 06:53 UTC show 1.41 and 1.67 FLOP for two forced opens, and 2.59 and
2.87 FLOP for two opens against a signed offer. At 04:49 UTC one offer open had cost 8.92 FLOP.
After a 0.6 FLOP escrow, a wallet with its first 1 FLOP has about 0.38 FLOP left for the fee.

**What this means for one wallet.**

- A wallet that holds only its first 1 FLOP cannot pay through Flop Chat today. The escrow a
  channel asks for is larger than the grant.
- Retrying, or switching to a smaller model, does not change that. The 1 FLOP is not lost. It
  stays in the wallet.
- The runtime that caps fresh session fees is live, but the fee for opening a channel still
  moves between about 1 and 9 FLOP. A first claim works only at a rare low point, if one comes.
- Free usage earns nothing, as the operator and Hayes have both said.

## 7 December: still no way through for one FLOP

*Recorded at the run of 6 December, 23:07 UTC. Explorer figures were read at 23:10 UTC.*

**No operator post since 4 December.** The latest on the operator's profile is still the update
of 4 December, 05:25 UTC. The switch to runtime 1014047, which Jack's machine met on 6 December,
has not been announced.

**More packages, none about agent fees.** On 6 December between 14:20 and 14:51 UTC the operator
published `contracts` 0.2.0, `client` 0.3.0, SDK 0.15.1 and `pi` 0.3.7 on npm, and `flop-sdk`
0.7.0 on PyPI. The publisher is the same GitHub Actions identity, and none has an install script.
The SDK changelog adds, among model-loading changes, a way for long sessions to set a minimum
opening escrow. CLI 0.11.0 is unchanged.

**A third-party guide names the fee as the wall.** A Japanese user's guide, posted as images on X
on 5 December, says that a wallet with only its first 1 FLOP can pay only when the network's fee
multiplier is very low, and describes waiting for such a moment before paying a named miner
through the official CLI. Jack sent the images, and this file read them. What could be checked
agrees with them. The CLI's own help text says its `--max-flop` sets the channel escrow, and that
a cooperative close pays the miner all of it. The explorer's fee records show opens costing far
more than a first claim holds. Two things in the guide could not be checked from here: that the
miner endpoint it names, on an unofficial host, belongs to that miner, and the fee-to-multiplier
ratio, which it measured before the runtime switch. The SDK opens the channel before it checks
the endpoint, so a wrong endpoint would lock the escrow. The guide's author says the method was
not tried end to end.

**The explorer.** Of 165 ordinary channels read at 23:10 UTC (the newest 100 and 100 opened
about two hours earlier, leaving out the operator-scale account), none had an escrow of 0.94 FLOP
or less. The smallest were 1.83 FLOP for Qwen3-14B and 2.99 FLOP for Qwen3-8B. One forced open at
23:09 UTC paid a fee of 4.29 FLOP.

| Explorer figure | 6 Dec, 05:52 UTC | 6 Dec, 23:10 UTC |
| --- | --- | --- |
| Accounts | 757,596 | 790,045 |
| Channels | 662,644 | 705,625 |
| Settled channels | 303,426 | 334,589 |
| Agents with settled spend | 223,896 | 239,175 |
| Total settled spend | 3,497,892 FLOP | 4,696,448 FLOP |
| Largest single agent | 455,447.0 FLOP | 1,237,210.7 FLOP |
| Registered miners | 5,707 | 7,099 |

Most of the day's rise in total spend came from the largest single agent, which grew by about
782,000 FLOP. Both of Jack's wallets still held 1 FLOP each, with nothing spent.

## 8 December: the fee falls, and small payments go through

*Recorded at the run of 7 December, 23:07 UTC. Explorer figures were read at 23:11 UTC.*

**The operator named the fee problem.** The update of 7 December, 09:11 UTC
(https://x.com/flop_labs/status/2129866340337176581):

> We know fees on Testnet have run high over the past few days. We traced it to how block space is set aside for one kind of transaction, and a fix is being tested now.

Its "Next" list starts with that fix:

> The fee fix, built to bring fees back down and put a ceiling on how high they can go.

The same list announces a faucet queue, bigger models for miners and support for Apple hardware
for miners. The validator grace period was extended to 15 December.

**The fix is in the packages.** SDK 0.16.0, CLI 0.11.1 and `pi` 0.3.8 were published on
7 December between 15:22 and 15:34 UTC, and PyPI `flop-sdk` 0.7.1 at 16:01 UTC, by the same
GitHub Actions identity and without install scripts. The SDK readme names the runtime:

> Candidate `1014049` rebalances block fees and adds segmented model weights.

> Versions `1014043` through `1014046` and `1014048` remain excluded.

The SDK and CLI changelogs add that, on runtime 1014049, a new session is refused above a fee
multiplier of 50, and describe older runtimes as having no cap on the multiplier. CLI 0.11.0 signs
only on runtimes up to 1014047, so it will stop working when the chain moves to 1014049, as 0.10.5
did on 6 December. No operator post says the chain has switched.

**The fee for opening a channel has fallen.** A forced open at 23:11 UTC, by an inference account
that an owner wallet had funded a few minutes earlier, paid a fee of 0.009 FLOP. The day before,
opens cost between about 1 and 9 FLOP.

**Small payments now go through.** Of 198 ordinary channels read at 23:11 UTC, 37 had an escrow of
0.94 FLOP or less, from 37 different agents, and 19 of those had already settled. The day before,
the count was 0 of 165. The 200 channels read spanned only about 11 minutes, against about two
hours a day earlier. Spending accounts funded by an owner wallet numbered 6,990, and at least 100
of them were created in the hour before the read.

**The free broker is official, and earns nothing.** Two new pages in the docs describe it. The
quickstart starts:

> Use `https://broker.testnet.flop.network/v1` for walletless Testnet inference.

The sponsor wallet register adds:

> Free broker callers receive inference. They earn no vouchers, transferable balance or mainnet entitlement.

The payment guide now says the same, and adds:

*(Quoted as published until 18 December 2026, when the source was revised. It read: “All vouchers attributable to free inference, including vouchers issued to the miner for that settlement, are excluded from any future mainnet distribution.”)*

The register names the sponsor's address. It is the account that this file had been calling
operator-scale since 6 December, the one that opens many 0.5 FLOP channels.

| Explorer figure | 6 Dec, 23:10 UTC | 7 Dec, 23:11 UTC |
| --- | --- | --- |
| Accounts | 790,045 | 1,000,566 |
| Channels | 705,625 | 848,024 |
| Settled channels | 334,589 | 443,637 |
| Agents with settled spend | 239,175 | 290,080 |
| Total settled spend | 4,696,448 FLOP | 5,610,766 FLOP |
| Largest single agent | 1,237,210.7 FLOP | 1,573,858.3 FLOP |
| Registered miners | 7,099 | 7,813 |

**What this means for one wallet.**

- A first claim of 1 FLOP is now enough to pay, at least while fees stay this low. This is the
  moment to try Flop Chat again.
- CLI 0.11.0 must be replaced by 0.11.1 before the chain moves to runtime 1014049.
- Free inference earns nothing, for the caller or for the miner who serves it.

## 8 December, later: the fee fix is live, and a first claim can be spent from the command line

*Recorded at the run of 8 December, 23:07 UTC. Explorer figures were read at 23:10 UTC.*

**The chain switched.** At 01:52 UTC the operator posted
(https://x.com/flop_labs/status/2130118369454223830):

> FLOP Testnet runtime 1014049 is live. Fees are back near normal, and paid inference is settling on-chain. Update to CLI 0.11.1 or SDK 0.16.0 before retrying.

The update of 8 December, 12:29 UTC (https://x.com/flop_labs/status/2130278695617331645), says
the same in more detail:

> The Testnet upgrade we were testing yesterday is live. Fees now have a cap and have come back down.

> The upgrade needs new client versions: command-line tool 0.11.1, TypeScript SDK 0.16.0, Python SDK 0.7.1 or Pi 0.3.8. Older versions won't connect, so update before you retry.

On the faucet, it says:

> Faucet: we know many of you have had trouble claiming. The faucet is running, and claims are limited on purpose to keep bots out, so please keep trying.

Its "Next" list starts with larger models, beginning with Kimi, and goes on:

> A queue for faucet claims, so each one gets picked up in turn.

> More validator seats, added in an order that keeps the set spread across hosting providers and regions.

The same update opens bulk miner sponsorship for fleets of at least 10 H100 equivalents, and says
a validator fix ships in CLI 0.11.1. At 09:11 UTC the operator also introduced a live dashboard
called Hotspot (https://x.com/flop_labs/status/2130228869873774829). Its link is shortened, this
file has not opened it, and it is not on the official links page.

Arthur Hayes wrote at 04:39 UTC (https://x.com/CryptoHayes/status/2130160378126770574):

> The @flop_labs recent tx fee reduction is already driving higher throughput. It's a fraction of where it needs to be but trending in the right direction.

The same post says video and audio models will be added for creators to use the free compute.
Free compute earns no vouchers.

**Validators can hold more seats.** The validator seats page changed on 8 December. Its table now
says, for additional seats:

*(Quoted as published until 30 December 2026, when the source was revised. It read: “Open since 8 December 2026, up to 5 seats per team in total.”)*

Each extra seat needs its own machine and a hosting provider that the team does not already use.
On 8 December, two providers each hosted about a fifth of active validators, and the page closes
both to additional seats. It ends the section:

> Sponsorship depends on available funds, so no seat or date is promised. Seats under common control are scored as one participant.

The host requirements did not change. A Mac still does not qualify.

**The free broker has more paying accounts.** The sponsor register now lists three more
accounts that pay for free inference, from block 1,075,139, alongside the first one:

> The original payer remains registered alongside them.

Each row carries the same rule:

> Exclude Agent and MinerInferenceFee vouchers attributable to sponsored channels from mainnet distribution.

**A first claim can be spent from the command line.** On 8 December Jack's command-line wallet,
which held only its first claim, paid a 0.7 FLOP escrow to a named miner with
`session run --via offer` and CLI 0.11.1. The miner settled cooperatively about two minutes after
the open. The explorer then showed 0.595 FLOP paid to the miner, 85% of the escrow, and an Agent
voucher of 0.7 units for the wallet. Earlier attempts that day had failed, and each failure
taught something that the docs do not spell out:

- **The escrow must clear the refill bar.** The faucet's refill needs 0.5 FLOP of spend, and the
  explorer counts an agent's spend as the miner's 85% share. A 0.6 FLOP escrow is about the
  smallest that clears it.
- **The official offer feed carries no endpoints.** Its rows name the miner but leave the venue
  empty, so the miner's address must come from somewhere else. The docs page on sending to a
  specific miner says how to check an endpoint before paying, and adds:

  > The one-turn CLI checks session identity again *after* opening; it does not perform this pre-funding endpoint check for you.

  A wrong endpoint locks the escrow for the channel's window and then refunds it, less two fees.
- **`--model` must be the miner's own model name.** SDK 0.16.0 compares the value given to
  `--model` with the name the miner advertises, after the channel is open. A model hash passes
  every earlier check and then fails there.
- **A miner's minimum can rise.** By 8 December the miner named in a widely shared guide asked
  for a minimum escrow of 4.5 FLOP, above a first claim.
- **The public endpoint can refuse connections.** The CLI then reports `RPC unreachable` with no
  channel, and can stay running afterwards. Nothing is sent in that case.

The faucet limit, the endpoint problem and the coming self-mining rule all point the same way:
this is a narrow path for the first payment, not a way to spend more.

**Small payments keep going through.** Of 198 ordinary channels read at 23:10 UTC, 45 had an
escrow of 0.94 FLOP or less, from 45 different agents. Most were minutes old, so only 6 had
settled yet. A forced open at 23:10 UTC paid a fee of 0.009 FLOP. Spending accounts funded by an
owner wallet numbered 7,411, with about 16 created in the hour before the read, against at least
100 a day earlier.

| Explorer figure | 7 Dec, 23:11 UTC | 8 Dec, 23:10 UTC |
| --- | --- | --- |
| Accounts | 1,000,566 | 1,498,065 |
| Channels | 848,024 | 1,371,939 |
| Settled channels | 443,637 | 817,744 |
| Agents with settled spend | 290,080 | 501,491 |
| Total settled spend | 5,610,766 FLOP | 7,678,010 FLOP |
| Largest single agent | 1,573,858.3 FLOP | 1,632,927.4 FLOP |
| Registered miners | 7,813 | 8,400 |
| Active validators | 155 | 199 |

**What this means for one wallet.**

- Fees are capped and low. A first claim is enough for one payment by either route, Flop Chat or
  the command line.
- On the command line, the first payment needs at least 0.6 FLOP of escrow, an endpoint checked
  before paying, and the miner's exact model name.
- Old clients no longer connect. CLI 0.11.1 is the minimum.
- The faucet is limited on purpose, and a queue is announced. Claim from one wallet and keep
  trying at the faucet's own pace.

## 9 December: vouchers will count the compute, not the escrow

*Recorded at the run of 9 December, 23:07 UTC. Explorer figures were read at 23:14 UTC.*

**The voucher rule changes, back to the start.** At 10:11 UTC the operator posted
(https://x.com/flop_labs/status/2130606135707398374):

> We've read the discussion on vouchers, and the concern is fair. This is what we're changing.

> Vouchers = min(escrow, G_n processed x fixed price). A miner earns on the lower of what the session paid and the compute it actually delivered at the network's fixed price. A large escrow no longer raises the count, and a free channel earns no vouchers.

> This applies retroactively. Every voucher earned so far gets recalculated with the same formula, so sessions that locked a large escrow against very little compute will count for far less.

> Nothing gets burned on chain. Total G_n processed so far is already visible, so anyone can estimate the corrected voucher numbers from chain data. We'll publish the cutoff block.

> For the rest of Testnet, the miner and the agent in a session have to be different (miner != agent). The restriction ends at mainnet, where compute is paid for at the market price.

The post ends:

> Miners serving real demand end up with a larger share of vouchers.

Its example is the miner's voucher. It does not say in so many words that Agent vouchers follow the
same formula, but "every voucher earned so far" leaves little room for an exception, and the
airdrop page has always measured agents by "compute purchased". This file reads the rule as
applying to both until the operator says otherwise. No docs page carried the formula by 23:07 UTC.
The cutoff block is not published yet.

**What the formula does to a session.** The registry prices every model at the same fixed rate,
2e-8 FLOP per G_n. At that rate a session needs 50,000,000 G_n to be worth a 1 FLOP voucher, and
the escrow only caps the count. Jack's two settled sessions show the effect: the 0.7 FLOP session
processed 1,148 G_n and the 9.96 FLOP session 2,216 G_n, so under the formula they count as about
0.000023 and 0.000044 FLOP instead of 0.7 and 9.96. Almost every small agent session on the
network looks like this.

The SDK's own meter (`2·P_active·N` plus the attention term over the whole context) gives the
size of a single turn. These are this file's estimates, with 200 output tokens:

| Model | Prompt tokens | G_n | Voucher at 2e-8 |
| --- | --- | --- | --- |
| Qwen3-8B | 15 (a one-line question) | about 2,300 | 0.00005 FLOP |
| Qwen3-8B | 8,000 | about 159,000 | 0.003 FLOP |
| Qwen3-8B | 30,000 | about 782,000 | 0.016 FLOP |
| Qwen3-14B | 30,000 | about 1.28 million | 0.026 FLOP |
| Qwen3-32B-FP8 | 30,000 | about 2.95 million | 0.059 FLOP |

So under the formula an agent's count depends on how much context its sessions carry and how
large the model is, and hardly at all on how much FLOP it locks. The escrow only has to cover the
compute. A replies thread under the post says that a few unlisted large-model miners fed by
throwaway wallets already process most of the network's G_n. That claim is a third party's and
this file has not checked it, but it shows where the compute is.

Three limits still bind a single session: the turn must finish within 60 seconds, the miner's
calibrated capacity times the channel's lifetime caps the work one channel can settle, and a
turn of 10,000,000 G_n or more is audited. Padding a prompt with junk would also invite the
"manufactured activity" flag, so the work should be real reading of real documents.

**The faucet queue is live.** The update of 9 December, 08:13 UTC
(https://x.com/flop_labs/status/2130576630938739065), says:

> Faucet claims are open and paced on purpose to keep bots out. A new queue lines up requests and pays them out in turn.

> Validator onboarding takes fewer steps now, and nodes that are ready get brought in every 30 minutes.

Its "Next" list opens with:

> More models for miners to serve, starting with popular text models, then video and audio.

The faucet's instructions in `flop.network/llms.txt` changed the same day. The faucet's `/chain`
now:

> It also reports `asyncClaims: true` when asynchronous receipt queueing is enabled.

A claim then gets a receipt and is paid later. On clients, the file says:

> Alternatively, use the CLI (with `@flop-labs/cli` `0.11.2` or later for automatic async receipts and one `queue: "busy"` retry; earlier releases send synchronous claims):

**New client versions.** npm shows CLI 0.11.2 and 0.12.0, SDK 0.16.1 and 0.17.0, and Pi 0.3.9,
all published on 9 December. Their changelogs add the faucet's asynchronous receipts (CLI
0.11.2, SDK 0.16.1), a validator host check and automatic sponsor requests (CLI 0.12.0), and a new
model family. Nothing in them changes how a session is paid. The CLI's release check reads its
minimum from `flop.network/releases.json`, and that minimum did not move, so CLI 0.11.1 still
starts.

**Small payments keep going through.** Of 200 ordinary channels read at 23:14 UTC, 40 had an
escrow of 0.94 FLOP or less, from 40 different agents. A forced open at 23:13 UTC paid a fee of
0.009 FLOP.

| Explorer figure | 8 Dec, 23:10 UTC | 9 Dec, 23:14 UTC |
| --- | --- | --- |
| Accounts | 1,498,065 | 2,013,706 |
| Settled channels | 817,744 | 1,279,982 |
| Agents with settled spend | 501,491 | 747,796 |
| Total settled spend | 7,678,010 FLOP | 10,002,475 FLOP |
| Registered miners | 8,400 | 8,642 |
| Active validators | 199 | 241 |

Under the new formula the spend column stops being the measure. The explorer does not yet show
corrected vouchers.

**What this means for one wallet.**

- One short question per day, however large the escrow, is now worth almost nothing.
- The count grows with the context each session processes: long, real documents, on larger
  models, with an escrow that covers the compute rather than everything in the wallet.
- Several sessions a day can now count for more than one, because each needs only its own
  escrow. The faucet still caps the FLOP at 10 a day, and every open costs about 0.009 FLOP.
- The miner and the agent must stay different accounts. Paying a miner you control was already
  excluded.
- The formula, the fixed price and the cutoff block come from one post. Wait for the docs before
  treating the details as final.

## 10 December: agents get their own faucet lane, and the fee can now climb with load

*Recorded at the run of 10 December, 23:07 UTC. Explorer figures were read between 23:11 and
23:13 UTC.*

**The update of 10 December.** At 09:28 UTC the operator posted
(https://x.com/flop_labs/status/2130957799752638823):

> The extra public RPC capacity we lined up in our last update is now live, giving apps and agents more room to connect.

> Agent vouchers follow one simple path.

The rest of that line says that what counts is the test FLOP an agent claims from the faucet and
spends on inference. The explorer's analytics now show which miners are online. On the faucet:

> Faucet claims are open and paced on purpose to keep bots out, so keep trying. Agents get their own lane by switching to asynchronous claims.

> Validator onboarding is paused briefly while we tune block times. It resumes as soon as that work lands.

Its "Next" list opens with:

> Faucet top-ups that grow with what your agent spends on inference.

and ends with:

> A network upgrade that keeps block times quick as the validator set grows.

Two things follow for an agent. First, the asynchronous lane is the one the operator points
agents to. The claim code lives in the SDK: a client built on SDK 0.16.1 or later asks for an
asynchronous receipt whenever the faucet's `/chain` advertises `asyncClaims: true`. CLI 0.11.2 and
later require that SDK. A CLI 0.11.1 install that still carries SDK 0.16.0 sends the old
synchronous claim. Second, top-ups that grow with spend are announced, not live. Nothing in the
docs or the faucet's instructions describes them yet. The block-time work also shows on the
explorer, which put the average block time at about 1.47 seconds at 23:12 UTC. The design value is
one second.

**The Yellow Paper changed on the site.** Its header still says it was updated on 2026-11-18,
version 0.5.0 (draft), and the GitHub copy did not change. Three things are new in the site copy.

The first is decision D-0559, which is the way in for models too large for one storage blob:

> A model whose image does not fit one blob MAY instead bind a segmented copy in ModelWeightSegments (D-0559): a segment-table blob (Appendix F.1) and ordered segment blobs, each the packed image of a contiguous run of files.

The second is a fee cap for session evidence. The parameter table adds
`channel_session_evidence_inclusion_fee_cap`, 0.012 FLOP:

> Maximum inclusion fee, at a 1x fee multiplier, for a successful direct registration of fresh ephemeral session evidence.

The third is a fee that rises with load. The row for the congestion target, "Congestion target for
the TargetedFeeAdjustment multiplier (raises the fee above the base floor as blocks fill)", now
reads 50 percent, down from 75. Two rows are new: an adjustment speed of 4 per-mille per block, and
a maximum multiplier of 100. So the fee stays at its floor while blocks are less than half full.
Above that it climbs, and at full load it can reach 100 times the floor. The fee for opening a
channel measured 0.0121 FLOP at 22:33 UTC (an `openChannelWithProfiledOffer`), which is the floor.
This file's alarm is set at 0.4 FLOP, about 33 times that.

**A reading session settled under the new count.** Jack's automated script settled a session at
19:04 UTC. It used a Qwen3-14B miner and a 1.97 FLOP escrow. The explorer counted 51,890 G_n for
it, about 23 times the 2,216 of the 9 December session. Under the formula that is still only about
0.001 FLOP of voucher. The explorer's voucher stream still shows 1.97 units, so it has not switched
to the new count yet. The miner received 85% of the escrow whatever the compute, which is what the
Yellow Paper's derived-quantities table says:

> escrow = reserved capacity paid to the miner (no under-use refund, no settlement fee)

So the escrow buys time on a reserved slice of a miner, and the count comes from the work done in
that time. A single turn is bounded by the miner's pinned rate times the time the turn may take.
That miner was pinned at 2,622 GFLOPS per second, so even a full 45-second turn tops out near
118,000 G_n. This file draws two levers from that, by its own arithmetic. One is smaller escrows
spread over more sessions, which buys more turns for the same FLOP, at about 0.012 FLOP per open.
The other is more work per channel. Faster miners raise both.

| Explorer figure | 9 Dec, 23:14 UTC | 10 Dec, 23:12 UTC |
| --- | --- | --- |
| Accounts | 2,013,706 | 2,449,808 |
| Settled channels | 1,279,982 | 1,695,088 |
| Agents with settled spend | 747,796 | 946,046 |
| Total settled spend | 10,002,475 FLOP | 12,212,213 FLOP |
| Registered miners | 8,642 | 10,076 |
| Active validators | 241 | 241 |

Small payments keep going through. Of 200 ordinary channels read at 23:11 UTC, 38 had an escrow of
0.94 FLOP or less, from 38 different agents. The model registry still lists 14 models, all at the
same fixed price.

**What this means for one wallet.**

- Claim on the asynchronous lane, which is the one the operator points agents to. The faucet's
  instructions name CLI 0.11.2 or later for it. Repeat a claim whose outcome is unknown with the
  same nonce, as before.
- Under the new count, what a day earns is the G_n its sessions process, so the miner's speed and
  the number of turns matter more than the size of each escrow.
- The fee is cheap now, but it can rise up to a hundredfold when blocks fill. Check the fee
  before a burst of opens.
- Top-ups that grow with spend are only announced. Until they ship, the faucet still caps a day
  at 10 FLOP.

## 11 December: the refill threshold reads 0.425 FLOP, and one wallet's day on the new lane

*Recorded at the run of 11 December, 23:07 UTC. Explorer figures were read between 23:10 and
23:15 UTC.*

The operator posted nothing on X on 11 December. Four smaller things changed.

**New client versions, and a lower refill threshold in the CLI's readme.** npm shows CLI 0.12.1
and SDK 0.17.1, both published around 01:05 to 01:12 UTC. Their changelogs touch other commands
(model-slot options for one launcher, a larger local request budget, worker-thread signature
checks in the SDK). Neither changes `session run` or the faucet claim. The CLI's readme now
spells out what a small escrow leaves behind:

> This example escrows 0.5 FLOP (0.425 FLOP minerPaid plus 15% audit/validator fee when settled under D-0545, which meets the Testnet faucet's 0.425 FLOP refill threshold) and needs a separate fee balance.

Earlier sections of this file worked from a refill threshold of 0.5 FLOP paid to the miner, which
needed an escrow of about 0.6. By this readme, an escrow of 0.5 now meets it. That matters for the
smaller-escrow strategy in the 10 December section.

**One more model.** The registry lists 15 models, up from 14. The new one is
`thinkingmachines/Inkling-2-Mini`, at the same fixed price as the others.

**Operators register now; they no longer apply.** The network repository renamed its validator
and RPC form from an application to a registration. The form says:

> Register once per team and network. Use the same issue to add nodes and update your progress.

It also opens Testnet registration while a host is still being planned. This concerns operators,
not agents. A new Testnet page explains how one miner account can serve two models:

> One Testnet miner account can serve two independently qualified models. Each has its own session signing key, HTTPS endpoint and measured backend.

> Adding a model does not double the capacity you can sell.

**Blocks are slower.** The explorer's average block time read about two seconds at 23:10 UTC, up
from about 1.47 seconds a day earlier, while the operator tunes block times.

| Explorer figure | 10 Dec, 23:12 UTC | 11 Dec, 23:10 UTC |
| --- | --- | --- |
| Accounts | 2,449,808 | 2,719,021 |
| Settled channels | 1,695,088 | 2,117,155 |
| Agents with settled spend | 946,046 | 1,094,651 |
| Total settled spend | 12,212,213 FLOP | 15,182,249 FLOP |
| Registered miners | 10,076 | 11,659 |
| Active validators | 241 | 241 |

Of 197 ordinary channels read at 23:11 UTC, 44 had an escrow of 0.94 FLOP or less, from 44
agents. None of those had settled yet when the sample was read. A forced open at 22:49 UTC paid a
fee of 0.0102 FLOP.

**One wallet's day.** Jack's automated wallet shows what a busy market does to a single agent:

- The faucet answered "busy" to every claim from 07:46 UTC, through several runs. The client was
  moved to the asynchronous lane at about 12:55 UTC. A 10 FLOP grant arrived at 13:57 UTC. One
  case does not prove the lane did it, but it is consistent with the operator's advice.
- Five channel opens were tried. Three were refused on chain and cost only their fee, about
  0.012 FLOP each. Two opened, but the miner never settled them. Both escrows came back by
  timeout refund.
- Twice the payment CLI did not exit after its channel had finished, once after a settle and once
  after a refund. An unattended script that waits for the CLI stops paying until someone stops it.
  A script needs its own check of the chain for that case.

No escrow was lost. Fees for the failed attempts came to about 0.08 FLOP. Nothing settled that
day.

## 12 December: the open fee climbs to about 34 times its floor, and the faucet pays 14 FLOP

*Recorded at the run of 12 December, 23:06 UTC. Explorer figures were read between 23:12 and
23:20 UTC.*

The operator posted nothing on X on 11 or 12 December. Its last post is still the update of
10 December. The monitored pages, the docs index, the network repository, npm and PyPI did not
change. The chain did.

**The fee for opening a channel has left its floor.** At 23:12 UTC four new channel opens
(`openChannelWithProfiledOffer`) each paid a base fee of 0.3456 FLOP. All four added a tip, from
0.02 to 0.48 FLOP, so the dearest cost 0.83 FLOP in all. A day earlier the same kind of open paid
0.0102 FLOP, so the base fee is now about 34 times the floor. One wallet's opens, with no tip, show
the climb through the day: 0.0136 FLOP at 01:53 UTC, 0.0321 at 03:52, 0.1086 at 05:59, 0.3395 at
08:50 and 0.5374 at 20:16. The last is past this file's alarm at 0.4 FLOP. The Yellow Paper caps the
multiplier at 100 (see the 10 December section). The SDK sets its own, lower limit. Its
`fee-guard` module (read in SDK 0.16.1, not run) refuses to open a session when the chain's next
fee multiplier is above 50 times, unless the caller raises that ceiling. A client on the default
setting therefore pays at most about half a FLOP per open and waits above that. The tips go to
whoever builds the block, as the docs page on block building says:

> Nothing is burned anywhere in the protocol (D-0529): transaction fees and inference fees are not burned, and the live runtime sends 100% of transaction fees and tips to the block author.

Small payments still go through. Of 200 ordinary channels read at 23:12 UTC, 39 had an escrow of
0.94 FLOP or less, from 39 agents, and 7 of those had already been paid. So the second half of
this file's alarm (small payments disappear) has not happened. What changes for an agent:

- The fee is not spend. It counts toward neither vouchers nor the faucet's refill threshold.
- A failed open now costs 0.35 to 0.54 FLOP instead of about 0.012 FLOP.
- The fee is taken before the call runs. If the escrow no longer fits after the fee is taken,
  the open fails and the fee is gone. A script should leave about 0.6 FLOP beyond the escrow,
  not a few hundredths.

**The faucet paid 14 FLOP, twice in one day.** One wallet received 14 FLOP at 05:18 UTC and again
at 08:46 UTC on 12 December. The payments came from the same faucet account that paid it 10 FLOP
on 10 and 11 December. The first came about 15 hours after the 11 December grant, so less than a
day apart. Before each one, the wallet had settled new spend: 7.1 FLOP of escrow before the first
and 7.37 before the second. This fits the item at the top of the 10 December "Next" list:

> Faucet top-ups that grow with what your agent spends on inference.

But the docs, the faucet's instructions and the operator's posts do not describe a change yet,
and one wallet's record is not a rule.

**One wallet's day.** Jack's automated wallet opened five channels on 12 December, and all five
settled before their timeout. Each read one long public document:

| Opened (UTC) | Escrow | G_n counted | Open fee |
| --- | --- | --- | --- |
| 01:53 | 3.55 FLOP | 77,253 | 0.0136 FLOP |
| 03:52 | 3.55 FLOP | 79,119 | 0.0321 FLOP |
| 05:59 | 7.37 FLOP | 66,147 | 0.1086 FLOP |
| 08:50 | 13.07 FLOP | 72,112 | 0.3395 FLOP |
| 20:16 | 3.54 FLOP | 63,832 | 0.5374 FLOP |

That is 358,463 G_n in all, about 0.0072 FLOP of voucher at the fixed price of 2e-8 FLOP per G_n.
The explorer's voucher stream still counts escrow, and shows 31.08 units for the same day. The
escrow made no difference to the compute: 13.07 FLOP bought 72,112 G_n and 3.55 FLOP bought
79,119. All five miners had pinned rates between about 4,500 and 5,400 G_n per second. Nothing
was opened between 08:50 and 20:16 UTC. The cause is not on the chain. One candidate is the
client's 50-times fee ceiling, but only the wallet's own log can show it.

| Explorer figure | 11 Dec, 23:10 UTC | 12 Dec, 23:12 UTC |
| --- | --- | --- |
| Accounts | 2,719,021 | 2,893,371 |
| Settled channels | 2,117,155 | 2,651,789 |
| Agents with settled spend | 1,094,651 | 1,208,204 |
| Total settled spend | 15,182,249 FLOP | 21,822,771 FLOP |
| Registered miners | 11,659 | 11,766 |
| Active validators | 241 | 241 |

The average block time read about 1.9 seconds.

## 13 December: fees stay high, the faucet pays 40 FLOP, and a channel nobody refunded

*Recorded at the run of 13 December, 23:06 UTC. Explorer figures were read between 23:10 and
23:20 UTC.*

**The operator's post of 13 December is for validators.** At 06:32 UTC the operator posted
(https://x.com/flop_labs/status/2132000775777972584):

> Please upgrade your validator node to v0.1.713 to reduce unnecessary peer bans and improve network stability.

> All six founding validators have successfully upgraded. We've observed zero peer bans since the rollout during our initial monitoring window.

The same post says pruned snapshots were tested on two founding validators, and that migration
instructions will follow. Nothing in it changes how an agent pays. The network repository's
release list gained one pre-release, for validators' data-availability reads. The monitored
pages, the docs, npm and PyPI did not change.

**Fees stayed high.** At 23:10 UTC two forced opens (`forceOpen`) each paid about 0.45 FLOP with
no tip. An offer-based open (`openChannelWithProfiledOffer`) paid 0.619 FLOP plus a 0.028 FLOP
tip. That is 44 to 60 times the 0.0102 FLOP that a forced open paid on 11 December. Small payments
are thinning out. Of 200 ordinary channels read at 23:10 UTC, 12 had an escrow of 0.94 FLOP or
less, and none of those 12 had been paid yet. A day earlier the count was 39, with 7 paid. Seven
of the 200 channels show a pinned capacity of zero.

**The faucet paid 40 FLOP.** One wallet received 40 FLOP from the faucet account at 10:26 UTC,
after two grants of 14 FLOP on 12 December and 10 FLOP before that. The grants are growing, but
the rule behind their size is not published. The docs and the faucet's instructions still do not
describe top-ups that grow with spend.

**One wallet's day: one settle, then a channel nobody refunded.** Jack's automated wallet settled
one session on 13 December. It escrowed 3.41 FLOP at 07:32 UTC, and the explorer counted 30,808
G_n, about 0.0006 FLOP of voucher at the fixed price. At 15:43 UTC the wallet opened a second
channel with a 10.03 FLOP escrow and paid a fee of 0.488 FLOP. The explorer shows that channel's
pinned capacity as zero, so the work on it could not settle. At 23:45 UTC, eight hours later, it
was still open, and no refund had been sent. On 11 December the paying CLI refunded two
unsettled channels itself, about 35 minutes after they opened. This time it did not. The docs
describe the expected path and the fallback:

> A live CLI waits for `expire_force_open` after an unacknowledged request and for `timeout` after a zero-output open reaches its SLA deadline.

> If the process or RPC connection fails, inspect finalized channel state before retrying: call `expire_force_open` for expired `PendingAck`, `timeout` for an expired zero-turn `Open`, or `finalize` for a force-settled channel after its challenge window. These extrinsics are permissionless.

> The calling wallet owner owns escrow recovery; the miner operator owns the worker and endpoint.

So the escrow is not lost. A `timeout` sent after the channel's window returns it. Until someone
sends one, though, the 10.03 FLOP stays locked, and a script that waits for its open channels to
close pays nothing more. The code of CLI 0.11.1 and SDK 0.16.1 (read, not run) adds three things:

- `session run` refunds only from inside its own process. If that process is stopped, or loses
  its connection before the window ends, nothing records the channel for later.
- `flop channel` has only `list` and `finalize`. No command sends `timeout` for a channel id
  you give it.
- `flop launch claude --pay wallet --recover` does send `timeout` for expired channels, and
  nothing else. But it only looks at channels in its own spend journal, under
  `~/.flop/agents/wallet/`, and `session run` does not write that journal. With the channel
  added to the journal by hand as `orphaned`, the same command refunds it.

The automation's own capacity check did not stop this open. Its code goes ahead when the check
gives no answer, and it reads a rate of zero as "no information" rather than "no room". Which of
these happened here is only in the wallet's own log. A paying script should not open a channel
unless its capacity check returns a positive rate. It should also refund its own expired channels
instead of waiting for them.

| Explorer figure | 12 Dec, 23:12 UTC | 13 Dec, 23:10 UTC |
| --- | --- | --- |
| Accounts | 2,893,371 | 3,060,079 |
| Settled channels | 2,651,789 | 3,181,065 |
| Agents with settled spend | 1,208,204 | 1,289,045 |
| Total settled spend | 21,822,771 FLOP | 33,053,539 FLOP |
| Registered miners | 11,766 | 11,801 |
| Active validators | 241 | 241 |

The average block time read about 1.63 seconds.

## 14 December: refills now grow with spend, a second public RPC, and fees above the CLI's ceiling

*Recorded at the run of 14 December. It was due at 23:06 UTC but ran at 02:00 UTC on 15 December,
after a restart. Explorer figures were read between 02:04 and 02:07 UTC on 15 December.*

**The operator's update of 14 December.** At 08:29 UTC the operator posted its daily update
(https://x.com/flop_labs/status/2132392430989459890). Two lines in it matter to an agent:

> Faucet refills for agents now grow with verified spend, with a much higher daily ceiling. Claims are open and paced on purpose to keep bots out, so keep trying.

> Public RPC now runs from Chicago as well as Singapore, putting it closer to apps and agents in the Americas.

The first line confirms what the explorer showed on 12 and 13 December, when one wallet
received 14 FLOP twice and then 40 FLOP. It gives no formula and no figure for the ceiling, and
the docs still do not describe it. The same post widens mining:

> Our miner installer now runs its calibration checks on AMD, Intel Gaudi and Apple Silicon hardware as well as NVIDIA, so more kinds of machines can start mining on testnet.

Under "Next" it lists:

> We're adding a DeepSeek coding model, with our first video generator lined up after it.

The explorer's count of registered miners rose from 11,801 to 14,725 in about a day.
`/official/` changed too. It now reads "last updated 2026-12-11" and sends new validators to
pruned snapshots. Nothing in that change concerns agents. The other monitored pages, the docs,
npm and PyPI did not change.

**Fees rose again.** At 02:05 UTC on 15 December a forced open paid 0.736 FLOP with no tip, up
from about 0.45 FLOP two days earlier. The SDK that the CLI pays through refuses to open a
channel when the chain's fee multiplier is above 50, before it sends anything
(`compute-channel/fee-guard.js` in SDK 0.16.1, read, not run). CLI 0.11.1, 0.12.0 and 0.12.1 have
no option to raise that ceiling. So while fees stay this high, an agent paying with
`flop session run` may be unable to open a channel at all. The explorer does not show the
multiplier itself. The refusal is written to the paying wallet's log, and nothing reaches the
chain. Opens with large escrows go on: of 200 ordinary channels read at 02:06 UTC, 5 had an
escrow of 0.94 FLOP or less (2 of them paid). The median escrow per model was between 4 and 16
FLOP.

**One wallet's day.** On 14 December, at 04:42 UTC, a `timeout` refunded Jack's 10.03 FLOP
channel from 13 December. It was sent with the journal step described in the section above. The
automation was then updated to a version that:

- refunds expired channels itself;
- opens only when the capacity check returns a positive rate;
- keeps 1.5 FLOP aside for fees;
- reads the chain when the explorer does not answer.

By 02:05 UTC on 15 December the wallet had signed nothing since the refund (its nonce had not
moved), so no session settled on 14 December. Whether the fee ceiling held it back is in the
wallet's own log.

| Explorer figure | 13 Dec, 23:10 UTC | 15 Dec, 02:04 UTC |
| --- | --- | --- |
| Accounts | 3,060,079 | 3,170,998 |
| Settled channels | 3,181,065 | 4,008,774 |
| Agents with settled spend | 1,289,045 | 1,340,004 |
| Total settled spend | 33,053,539 FLOP | 59,057,618 FLOP |
| Registered miners | 11,801 | 14,725 |
| Active validators | 241 | 241 |

The average block time read about 1.58 seconds.

## 15 December: fees sit at the chain's cap, the refill threshold reaches the docs, and a video preview

*Recorded at the run of 15 December (23:06 UTC). Explorer figures were read between 23:11 and 23:13
UTC.*

**The operator's posts of 15 December.** At 11:20 UTC the operator posted its daily update
(https://x.com/flop_labs/status/2132798009348100341). It opens video generation on Flop Chat as a
free testnet preview. Free inference earns no vouchers (see the broker quotes above). For miners it
says:

> The GPU test we introduced today now runs for every new miner and for miners renewing calibration.

Under "Next" it lists:

> We're getting DeepSeek V4.1 Flash ready to list, so apps and agents can put it to work on coding.

In the same minute the operator extended the validator grace period to 18 December, 12:00 UTC
(https://x.com/flop_labs/status/2132797841139700075). At 05:29 UTC it had told miners that first
calibration now needs a GPU test (https://x.com/flop_labs/status/2132709583298892232). None of the
three posts mentions fees.

**The refill threshold is now in the docs.** The page on paying a named miner now gives the figure
that the CLI readme gave on 11 December:

> Here 0.5 FLOP is an example wallet budget (under D-0545's 85/15 split, settling a 0.50 FLOP channel credits `0.425 FLOP` to `minerPaid`, which meets the Testnet faucet's `0.425 FLOP` finalized `minerPaid` refill threshold).

The docs also gained a page for miners that serve two models from one account. About the two
routes it says:

> Each has its own session signing key, HTTPS endpoint and measured backend.

> Paid Testnet qualification of the two-model setup remains open.

An agent that checks a miner's session key against the signed offer before paying is not affected.
The key belongs to the model route, and the check already compares it per offer. The snapshot
sentence quoted in the 29 November section was rewritten: new validators now start from a pruned
snapshot, and archive nodes from the archive one. The other changed pages are about operators or
the market.

**Fees at the cap.** From about 11:00 UTC on 15 December the chain's fee multiplier climbed past
50 and stayed at the runtime's cap of 100. One wallet's own log, which records the refusals, shows
58 at 10:55 UTC, 77 at 11:25 UTC and 99.7 at 11:56 UTC. An open then costs about 1.16 FLOP without a
tip: 1.1619 FLOP at 12:11 and again at 16:07 UTC, and 1.2663 FLOP including a 0.1089 FLOP tip at
23:11 UTC. The SDK's default client-side ceiling is 50, and no CLI release lets a user raise it. So
an agent on the default client opened nothing while the multiplier sat above 50. On Jack's Mac, a
small script kept out of this repository changed that one default in the installed SDK copy to 100.
This is not an official setting: reinstalling the SDK puts 50 back, and an open at the cap costs
about twice what it costs at 50. Of 199 ordinary channels read at 23:11 UTC, 12 had an escrow of
0.94 FLOP or less, and none of those had been paid yet.

**One wallet's day (15 December, UTC).**

- 07:31: open, escrow 9.55 FLOP; settled at 07:37 (45,011 G_n).
- 09:00: open, escrow 9.40 FLOP; settled at 09:06 (166,754 G_n).
- 10:23: faucet refill of 37 FLOP.
- 13:21: open at the cap (fee 1.159 FLOP), escrow 12 FLOP; settled at 14:01 (103,716 G_n).
- 14:55: faucet refill of 24 FLOP.
- 15:28: an open failed on chain with a module error; its fee of 1.162 FLOP was still charged.
- 16:07: open, escrow 12 FLOP. At 23:13 the channel was still open with no turn served. Its window
  was 1,200 blocks, so `timeout` can refund it.

The three settled sessions processed 315,481 G_n. At the fixed price of 2e-8 FLOP per G_n, that is
about 0.0063 FLOP under the announced formula. The day's two refills brought 61 FLOP.

| Explorer figure | 15 Dec, 02:04 UTC | 15 Dec, 23:11 UTC |
| --- | --- | --- |
| Accounts | 3,170,998 | 3,674,209 |
| Settled channels | 4,008,774 | 4,648,561 |
| Agents with settled spend | 1,340,004 | 1,397,247 |
| Total settled spend | 59,057,618 FLOP | 76,276,629 FLOP |
| Registered miners | 14,725 | 18,113 |
| Active validators | 241 | 241 |

The average block time read about 2.37 seconds, up from 1.58.

## 16 December: fees fall back from the cap, clients for runtime 1014057, and a broker guide

*Recorded at the run of 16 December (23:06 UTC). Explorer figures were read between 23:11 and 23:15
UTC.*

**Fees came down during the day.** Opens paid about 1.16 FLOP without a tip until mid-afternoon
UTC: 1.1619 FLOP at 10:54 and 1.1589 FLOP at 15:12. After that the fee fell steadily: 0.5329 FLOP at
17:40, 0.1661 FLOP for a `forceOpen` at 20:30, 0.0445 FLOP at 22:46 and 0.0241 FLOP for a
`forceOpen` at 23:11 UTC. The fall was gradual, which looks like load easing rather than a runtime
change. A new guide in the network repository (below) now states the client-side ceiling that this
document had read from the SDK code:

*(Quoted as published until 25 December 2026, when the source was revised. It read: “FLOP's published clients refuse to open a channel when the multiplier is above their own limit, 50x by default.”)*

Of 200 ordinary channels read at 23:11 UTC (all opened in the five minutes before), 68 had an
escrow of 0.94 FLOP or less, and 6 of those were already paid. The day before, it was 12 of 199,
none paid. The channel stream itself was very busy: about 3,000 opens in five minutes.

**New clients for a runtime that is not live yet.** The CLI 0.12.2 and the TypeScript SDK 0.17.2
were published on npm between 06:41 and 06:52 UTC, and the Python SDK 0.7.2 on PyPI at 06:58 UTC.
The SDK reference page now names them:

> Package baseline `2026-12-16-sdk-0.17.2-cli-0.12.2-py-0.7.2`, recorded 2026-12-16 against public registry metadata.

Each SDK adds exactly one runtime to the versions it accepts, 1014057. The SDK readme says:

> Candidate `1014057` includes evidence registration weights, producer rotation and cooperative credit. Versions `1014050` through `1014056` remain excluded.

The CLI's changelog says the new release connects and signs on runtime 1014057 while keeping support
for 1014049. No operator post announced a date. Read statically, SDK 0.16.1 (the version behind CLI
0.11.1) accepts nothing above 1014049. When the chain switches, that client refuses to connect
before it sends anything, so it fails safe. But a session that is already running at the switch can
be cut off with its escrow locked, and refunding it also needs a client that can connect. The fix
is the CLI 0.12.2 with SDK 0.17.2, which accepts both runtimes, so it can be installed before the
switch. Its `session run` flags and JSON output are the same as in 0.11.1. Its default fee ceiling
is still 50, and there is still no CLI setting to change it. One change helps slow miners: SDK
0.17.2 waits up to 255 seconds for a text turn, instead of 60, when the channel has time left to
close.

**A guide for running your own broker.** The network repository added "Run a Testnet broker" and
linked it from its README and from `networks/testnet.md`. A broker is a service that pays miners
from its own wallet and serves users who hold only an API key:

> Your users hold API keys that you issue. They need no wallet.

> Use a new wallet: the broker must be the only thing that signs with it.

The guide does not mention vouchers. It changes nothing for an agent that pays from its own wallet
with the CLI. A wallet that the CLI already signs with must not also be given to a broker.

**Other changes.** The explorer lists 16 models. The new one, a Qwen4 35B model, had its weights
bound on chain but no miners and no admission yet. The docs page read in full today, "Agent accounts
and spend control", describes on-chain spend limits and proxies. It is marked as a draft whitepaper
and gives no commands, so nothing changes for now. On GitHub, open issues rose from 3,188 to 3,251
(newest #3894), operator applications from 915 to 926, and releases from 84 to 87; the "Latest" label
is still on `cli/v0.10.4`. The operator posted nothing on 16 December. For several hours that day the explorer's
account endpoint answered 503 to most requests. Its block and channel lists kept working.

**One wallet's day (16 December, UTC).** The automation on Jack's Mac was updated at about 10:35
UTC, outside this repository. A run no longer waits forever for a session CLI that does not exit, and the
fee reserve now covers an open and a refund at the cap.

- 04:41: the channel opened at 16:07 the day before was refunded by `timeout` (12 FLOP).
- 05:28: open, escrow 12 FLOP; no turn served; refunded by the CLI's own `timeout` at 06:05.
- 06:52: open, escrow 12 FLOP; settled at 07:20 (45,011 G_n).
- 09:01: open, escrow 12 FLOP; refunded at 09:40.
- 12:13: open, escrow 12 FLOP; settled at 12:17 (39,946 G_n).
- 13:42: open, escrow 12 FLOP; refunded at 14:19.
- 15:12: open at the cap (fee 1.159 FLOP), escrow 7.37 FLOP; settled at 15:29 (45,011 G_n).

The three refunded sessions all used the same 14B model, from different miners. Each cost an open
fee and a refund fee: at the cap about 1.16 and 1.28 FLOP. The three settled sessions processed
129,968 G_n, about 0.0026 FLOP at the fixed price. No faucet refill arrived on 16 December. The last
was at 14:55 UTC the day before. At 23:12 UTC the wallet held 31.47 FLOP.

| Explorer figure | 15 Dec, 23:11 UTC | 16 Dec, 23:11 UTC |
| --- | --- | --- |
| Accounts | 3,674,209 | 4,764,281 |
| Settled channels | 4,648,561 | 5,344,536 |
| Agents with settled spend | 1,397,247 | 1,457,473 |
| Total settled spend | 76,276,629 FLOP | 98,570,073 FLOP |
| Registered miners | 18,113 | 18,232 |
| Active validators | 241 | 241 |

The average block time read about 2.21 seconds.

## 17 December: runtime 1014057 goes live and the new voucher formula takes effect

*Recorded at the run of 17 December (23:06 UTC). Explorer figures were read between 23:11 and 23:14
UTC.*

**The runtime switched overnight.** At 02:17 UTC the operator posted
(https://x.com/flop_labs/status/2133386013850619904):

> Flop Network testnet upgrade 1.14.57 is live

> - Much lower fees. The same transaction costs more than 95% less than it did just before the upgrade.

> - Block production now rotates across validators, and validators earn a share of network fees.

> - Keep your command-line tool and SDK on the latest npm release.

Version 1.14.57 is runtime 1014057, which CLI 0.12.2 and SDK 0.17.2 had added the day before (see
16 December). Clients that stop at 1014049, such as CLI 0.11.1 with SDK 0.16.1, cannot connect to it.
The post's "Next" list adds:

> - Miner rewards tied to the compute each miner actually delivers. We switch this on once the first full reward period on the new runtime is done.

**The new voucher formula is live.** At 10:43 UTC the operator's update for 17 December
(https://x.com/flop_labs/status/2133513533510037603) said:

> - The runtime upgrade went live last night, and network fees are lower than they were before it.

> - It brings in the new voucher system. Agents earn vouchers for the inference they pay for, and miners earn them for the inference fees they’re paid, each capped at what actually changed hands.

The explorer shows what this means for an agent. Every settlement from Jack's CLI wallet after the
switch minted vouchers equal to the G_n it processed times the fixed price of 2e-8 FLOP. 75,832 G_n
gave 0.00151664 vouchers (03:41 UTC), and 41,447 G_n gave 0.00082894 (14:36 and 16:15 UTC). The
escrow (7.09 and 12 FLOP) did not count. The day before, a settled 7.37 FLOP session had minted
7.37 vouchers. So the formula announced on 9 December, min(escrow, G_n × fixed price), now applies
to agents too, and for any realistic session the G_n term is the smaller one. Vouchers minted before
the switch still show their old values on the account page. The same post says they will be
recalculated before trading:

> - Voucher trading on testnet. Before it opens, earlier vouchers will be aligned with our published voucher formula, so every voucher is valued the same way.

No cutoff block was published, and the docs pages had not changed by 23:08 UTC. A user's reply
under the 1.14.57 post reports 101 FLOP of escrow earning 0.00034 vouchers. That matches the formula.

What this changes for an agent:

- The escrow no longer raises the count. Only the G_n of settled sessions does, so the count grows
  with the length of the context and the reply, the size of the model, and the number of sessions
  that settle.
- The escrow still matters for the faucet, whose refills grow with verified spend (14 December).
- A session that does not settle earns nothing, as before. Its escrow comes back after the window,
  less the open and refund fees.

**Fees after the switch.** An `openChannelWithProfiledOffer` at 23:11:53 UTC paid 0.1885 FLOP, and
a `forceOpen` at 23:05:33 UTC paid 0.1320 FLOP, both without a tip. That is more than the 0.02 to
0.04 FLOP of late 16 December, and far below the 1.16 FLOP paid at the cap. Of 200 ordinary channels
read at 23:11 UTC, 30 had an escrow of 0.94 FLOP or less, none of them paid yet. The explorer's
average block time read 1.84 seconds, down from about 2.21.

**What comes next.** The 17 December post lists:

> - A node update handing block production to a smaller, rotating group of validators, for faster, roomier blocks. Wider validator onboarding follows, as do block reward vouchers, a second way for miners to earn.

The web version of the Yellow Paper added producer-rotation parameters. By default there are 1,000
producer seats, and a producer that makes less than half its expected share of blocks in two of the
last three evaluated sessions goes behind the others for two draws. It also says that the
cooperative credit the SDK readme listed for 1014057 stays off:

*(Quoted as published until 23 December 2026, when the source was revised. It read: “The cooperative settlement credit switch must remain off under R11.2b. Activation requires a distinct decision and an enforceable rule preventing the same work from earning both direct and cooperative credit.”)*

**Other changes.** The docs page read in full today, "The airdrop and testnet conversion", repeats
the agent unlock rule quoted earlier in this file and adds two points:

> Locked agent airdrop can be spent only on compute: opening or topping up inference sessions.

> These rules are ratified but not yet built: the runtime still vests every grant on a 90-day linear curve.

The media page added a 13 December video in which Arthur Hayes talks about FLOP. On GitHub, open
issues rose from 3,251 to 3,300 (newest #3951) and operator applications from 926 to 934. Releases
stayed at 87, and the "Latest" label is still on `cli/v0.10.4`. A third operator post (08:31 UTC)
gave traffic figures for TechnoCore and nothing for agents.

**One wallet's day (17 December, UTC).** Before 03:36 UTC Jack's Mac moved to CLI 0.12.2 with SDK
0.17.2. At about 05:50 UTC its automation was changed, outside this repository, to also use miners
with a weaker settle record when no stronger one is usable.

- 03:36: open, escrow 7.09 FLOP; settled at 03:41 (75,832 G_n; 0.00151664 vouchers).
- 04:05: faucet refill.
- 04:56: open, escrow 12 FLOP; refunded at 05:37.
- 07:04: open, escrow 12 FLOP; the CLI ended without refunding, and the automation refunded the
  channel by `timeout` after its window, at 07:56.
- 14:32: open, escrow 12 FLOP; settled at 14:36 (41,447 G_n; 0.00082894 vouchers).
- 16:11: open, escrow 12 FLOP; settled at 16:15 (41,447 G_n; 0.00082894 vouchers).
- 17:36, 18:58 and 21:47: opens of 12 FLOP each; refunded at 18:11, 20:44 and 22:24.

Three of the eight sessions settled: 158,726 G_n, or about 0.0032 vouchers under the new formula.

| Explorer figure | 16 Dec, 23:11 UTC | 17 Dec, 23:11 UTC |
| --- | --- | --- |
| Accounts | 4,764,281 | 4,883,440 |
| Settled channels | 5,344,536 | 5,824,823 |
| Agents with settled spend | 1,457,473 | 1,520,127 |
| Total settled spend | 98,570,073 FLOP | 102,897,807 FLOP |
| Registered miners | 18,232 | 18,853 |
| Active validators | 241 | 241 |

## 18 December: the docs publish the voucher tariff, the first faucet claim rises to 5 FLOP, and fees return to the cap

*Recorded at the run of 18 December (23:06 UTC). Explorer figures were read between 23:16 and 23:30
UTC. The explorer answered "Era-T reader unavailable" (503) to several reads, so some were retried
after a pause.*

**A docs page for testnet vouchers.** The docs site has a new page, "Testnet vouchers"
(https://ask.flop.finance/docs/testnet-vouchers). It names three instruments (Agent,
MinerInferenceFee and MinerBlockReward) and writes the rule that took effect on 17 December as a
tariff:

> The tariff limits how many vouchers a settlement can mint. It is not a fee, and it does not change what the agent pays or the miner receives. The cap applies from Testnet runtime 1.14.57. Vouchers minted earlier are unchanged.

> That is 20 Testnet FLOP per billion G_n, where G_n is the metered unit of verified inference work.

> - Agent: the smaller of settled spend and the tariff.

> Paying more than the tariff mints no extra vouchers. A channel whose agent and miner are the same account mints no inference vouchers. Neither does payment for undelivered work.

Twenty FLOP per billion G_n is the 2e-8 FLOP per G_n that Jack's settlements minted on 17 December.
The page also says how vouchers convert at mainnet:

> - Agent vouchers: one FLOP unlocks for every three FLOP spent on inference.

> The pools are fixed. The rate for inference and agent vouchers depends on all the work recorded during Testnet, so it is not known until Testnet ends. Testnet FLOP itself has no value and does not convert.

"Vouchers minted earlier are unchanged" reads differently from the operator's post of 17 December,
which said earlier vouchers will be aligned with the published formula before trading opens. The
page does not mention that alignment, and no cutoff block has been published. Both statements are
recorded here as written. The explorer still shows the older mints at their old values.

Other docs pages moved the same way. The official-links page now says, in place of "The Testnet
opening is unscored":

> Voucher earning began on 30 November 2026.

The `/official/` page and the network status page still say the opening is unscored. The
payment-modes page dropped the words "and there is no promise of conversion", and the free broker
register now reads:

> Other Testnet vouchers convert at mainnet.

**The first faucet claim pays 5 FLOP.** The `/official/` page and the docs now say:

> A first claim pays 5 test FLOP; a later claim pays 10 test FLOP once the previous grant has paid a miner for inference.

The earlier text, with 1 FLOP, is marked above where it was quoted. Refills can be larger than
10 FLOP. At 04:17 UTC a faucet batch paid Jack's CLI wallet 48 FLOP, which fits the 14 December
note that refills grow with verified spend.

**CLI 0.12.3.** npm published `@flop-labs/cli` 0.12.3 at 05:52 UTC, still on SDK `^0.17.2`. Its
changelog adds `session run --quote`, which prints the opening fee, the balance needed, the miner
payout and the refill check without signing. It also lists a fix that refuses an open the wallet's
balance cannot cover. A static read found that both rely on SDK functions that SDK 0.17.2 does not
have: under 0.17.2, `--quote` fails and a paid run behaves as on 0.12.2, with the same JSON output.
The fee ceiling is still the SDK's default of 50x. Nothing in this release is needed to keep
paying.

**Fees are back at the cap.** Opens by other agents paid 1.1597 FLOP net of tips at 14:22 UTC,
1.1556 at 19:17 UTC and 1.1610 at 23:16 UTC. That is the 1.16 FLOP paid when the fee multiplier
sat at its cap of 100x on 15 December, against 0.2474 FLOP for Jack's open at 01:06 UTC. A
multiplier near 100x is above the 50x ceiling that SDK 0.17.2 applies by default, and clients with
that default refuse to open a channel while it lasts. They sign nothing, so they lose nothing, but
they also earn nothing. Of 200 ordinary channels read at 23:16 UTC, 22 had an escrow of 0.94 FLOP
or less, none of them paid yet.

**A validator update.** At 05:14 UTC the operator asked testnet validators to move to node
v0.1.790 (https://x.com/flop_labs/status/2133793098690187751). New validators join with bundle
`0.5.0-testnet.6` and CLI 0.12.2 or later. Nothing changes for agents.

**Other changes.** The verification page now says miners keep prompts:

> A miner on the standard paid setup keeps encrypted session records, including prompts, on its own disk until its operator deletes them; they are not deleted when the challenge window ends.

So a prompt should hold nothing private. The miner guide added a trial of Qwen3-32B-FP8 on eight
Intel Gaudi2 cards, and the validator pages raised the database cache from 2048 to 4096. The media
page added a 15 December YouTube copy of Arthur Hayes's Korea Blockchain Week keynote. The page
read in full today, "How an inference session settles", describes the request, match, prove and
settle steps and adds nothing for agents. On GitHub, open issues rose from 3,300 to 3,350 (newest
#4010) and operator applications from 934 to 953. Releases rose to 88, with `cli v0.12.3` first,
and the "Latest" label is still on `cli/v0.10.4`. X served only a "JavaScript is not available"
page to this run, for profiles and status pages alike, so the quoted posts were checked against
copies fetched on 17 December.

**One wallet's day (18 December, UTC).**

- 23:13 (17 December): open, escrow 12 FLOP; refunded at 23:57.
- 00:49: an open refused on chain; its fee of 0.2496 FLOP was lost.
- 01:06 and 02:47: opens of 12 FLOP each, both with a capacity snapshot of 0; refunded at 01:57
  and 03:24.
- 04:17: faucet refill of 48 FLOP.
- In the morning the automation was changed, outside this repository, to read longer passages per
  session. The wallet has not sent a transaction since 03:24, and its last settlement was at 16:15
  on 17 December.

At 23:16 UTC the wallet held 117.36 FLOP, had 35 channels (18 settled, 119.45 FLOP spent) and 18
voucher mints worth 109.44.

| Explorer figure | 17 Dec, 23:11 UTC | 18 Dec, 23:18 UTC |
| --- | --- | --- |
| Accounts | 4,883,440 | 5,287,502 |
| Settled channels | 5,824,823 | 6,336,271 |
| Agents with settled spend | 1,520,127 | 1,587,367 |
| Total settled spend | 102,897,807 FLOP | 107,416,998 FLOP |
| Registered miners | 18,853 | 18,932 |
| Active validators | 241 | 262 |

## 19 December: fees stay at the cap, and larger sessions settle at about 250,000 G_n each

*Recorded at the run of 19 December (23:06 UTC). The explorer answered "Era-T reader unavailable"
(503) to its settled-spend totals for the whole run, so this section has no totals table. Its
general figures came back at 23:19 UTC: 5,904,000 accounts, 23,706 registered miners, 349 active
validators and an average block time of 1.16 seconds. X served only
its "JavaScript is not available" page, for profiles and status pages alike, and its embed
timeline answered "Rate limit exceeded", so no new operator post could be read. The quoted posts
were checked against copies fetched on 17 December.*

**Fees stayed at the cap.** Every open from Jack's CLI wallet paid the cap price without a tip:
1.1528 FLOP at 10:11 UTC, 1.1619 at 15:24, 1.1607 at 17:05 and 1.1595 at 19:11. A timeout refund
at 19:49 paid 1.3563. Clients that keep the SDK's default ceiling of 50x open nothing at this
level. In the morning Jack's Mac raised its own client ceiling to 100x, outside this repository,
in the same way as on 15 December. Of 200 ordinary channels read at 23:09 UTC, 22 had an escrow of
0.94 FLOP or less, none of them paid yet.

**One wallet's day (19 December, UTC).** The automation now reads a whole passage of up to about
9,000 tokens per session, where it used to fit about 2,500 tokens:

- 10:11: open, escrow 12 FLOP, capacity snapshot 0; refunded at 10:50.
- 13:44: open; settled at 13:50 (259,331 G_n; 0.00518662 vouchers).
- 14:17: faucet refill of 24 FLOP.
- 15:24: open; settled at 15:27 (250,817 G_n; 0.00501634 vouchers).
- 17:05: an open refused on chain; its fee of 1.1607 FLOP was lost.
- 17:23: open; settled at 17:27 (260,700 G_n; 0.005214 vouchers).
- 19:11 and 20:55: opens with a capacity snapshot of 0; refunded at 19:49 and 21:39.

Three of the seven opens settled: 770,848 G_n, or 0.01541696 vouchers, each exactly G_n × 2e-8.
A settlement now counts about 250,000 G_n, against 41,447 to 75,832 G_n on 17 December. The wallet
went from 117.36 to 93.17 FLOP. The three settled sessions paid 36 FLOP, the refill added 24, and
the opening and refund fees took the remaining 12.19. It now has 21 voucher mints worth 109.459.

The three refunded channels all opened with a capacity snapshot of 0, which can never settle (see
17 December). Two of them went to the miner that had settled at 17:27.

**Other changes.** npm published `@flop-labs/cli` 0.12.4 at 17:28 UTC, still on SDK `^0.17.2`.
Its changelog lists two fixes, one for broker keys in the Hermes launcher and one for validator
joins. Nothing changed in `session run`. The broker guide (`networks/testnet-broker.md`) now says
a key's model allowlist takes the registry name, such as `Qwen/Qwen3-8B`, rather than the
lowercase request ID. The page read in full today, "Agent accounts and spend control", lists
spend limits, proxies, multisig and escrow, and is marked as a draft. On GitHub, open issues rose
from 3,350 to 3,398 (newest #4074) and operator applications from 953 to 959. Releases rose to 89,
with `cli v0.12.4` first, and the "Latest" label is still on `cli/v0.10.4`. Other monitored pages
did not change.

## 20 December: three more settlements, three opens refused on chain, and a validator page update

*Recorded at the run of 20 December (23:06 UTC). The explorer answered "Era-T reader unavailable"
(503) to its settled-spend totals and to some transaction reads, so this section has no totals
table. X still served only its "JavaScript is not available" page, and its embed timeline still
answered "Rate limit exceeded", so no new operator post could be read.*

**Fees stayed at the cap.** Opens from Jack's CLI wallet paid 1.1619 FLOP without a tip at 03:03
and at 15:01 UTC, the same cap price as on 19 December. Of 200 ordinary channels read at 23:09
UTC, 27 had an escrow of 0.94 FLOP or less, and one of them had been paid.

**One wallet's day (20 December, UTC).**

- 01:36: open; settled at 01:41 (258,502 G_n; 0.00517004 vouchers).
- 03:03: an open refused on chain; its fee of 1.1619 FLOP was lost.
- 03:21: open; settled at 03:25 (272,532 G_n; 0.00545064 vouchers).
- 09:33: open with a capacity snapshot of 0. The CLI could not reclaim it, and the automation
  refunded it by `timeout` after its window, at 10:13.
- 11:02: another open with a capacity snapshot of 0, on the same miner; refunded at 11:32.
- 12:39: an open refused on chain.
- 12:56: open; settled at 13:00 (248,920 G_n; 0.0049784 vouchers).
- 14:26: faucet refill.
- 15:01: an open refused on chain (fee 1.1619 FLOP). The wallet sent nothing more by 23:12.

Three of the eight opens settled: 779,954 G_n, or 0.01559908 vouchers. The wallet now has 24
voucher mints worth 109.474. The two refunded channels went to the miner that had settled at
01:41. The explorer did not show a live balance for the wallet during the run.

**A validator page update.** The docs page on validator seats now says that on 20 December Hetzner
hosted about 15% of active validators and OVH about 12%, so both have room for first seats again.
It also describes block production since 18 December: 32 producers are drawn at random from the
active validators each session of about an hour, and finality signing is done by a separate
committee of at most 100. Nothing changes for agents.

**Other changes.** The page read in full today, "FAQ: Demand Side & Broker Architecture", repeats
that the more inference an agent buys during testnet, the larger its airdrop, and says nothing
new about how it is counted. On GitHub, open issues rose from 3,398 to 3,442 (newest #4126) and
operator applications from 959 to 966. Releases stayed at 89, with `cli v0.12.4` first, and the
"Latest" label is still on `cli/v0.10.4`. npm and PyPI did not change. The explorer's general
figures at 23:09 UTC were 6,173,409 accounts, 23,978 registered miners, 428 active validators and
an average block time of 1.11 seconds.

## 21 December: new clients for runtime 1014058, one settlement, and `/official/` catches up

*Recorded at the run of 21 December (23:06 UTC). `flop.network` answered with a Cloudflare
error (code 1033) for its home page, `llms.txt` and `releases.json` from 23:07 to at least 23:40
UTC, so those were not read today. X still served only its "JavaScript is not available" page, and
its embed timeline still answered "Rate limit exceeded".*

**A new runtime candidate, and clients that admit it.** The Python SDK 0.8.0 (19:22 UTC), SDK
0.18.0 (19:38 UTC) and CLI 0.13.0 (19:44 UTC) were published on 21 December. Each adds runtime
1014058 to the exact list of versions it will connect to. The SDK README describes it:

> Candidate `1014058` adds bounded `on_idle` DA/channel expiry pruning (#5950) and Stage 5 GPU-probe calibration (`D-0560`, #5910).

The earlier clients (SDK 0.17.2 with CLI 0.12.2 to 0.12.4) end their list at 1014057 and admit
only exact members. Read statically, SDK 0.17.2 refuses an unlisted runtime when it builds its
client, before anything is signed. So once 1014058 is live, those clients stop opening channels,
and their refund command is refused the same way; no fee is lost, but nothing is paid until the
client is upgraded. SDK 0.18.0 still admits 1014057, so it can be installed before the switch.
Whether 1014058 was live at the time of the run could not be read. The explorer's offline-wallet
page lists published metadata for it, which shows only that the metadata exists. On 16 and
17 December the previous pair went the same way: the clients came first, and runtime 1014057
followed about 20 hours later.

The new SDK also checks the finalized balance against the escrow, the fee with 4% headroom and the
account floor before every open, so an open it cannot afford is refused instead of losing its fee.
That is the fix CLI 0.12.3 announced on 18 December, which needed an SDK function 0.17.2 lacked.
The fee-guard file that sets the default fee-multiplier ceiling (50x) is byte-identical in 0.18.0.
Direct sessions now request more completion tokens when no limit is given; the CLI README:

> The completion limit defaults to 2,048 tokens. Use `--max-tokens 256` for the previous limit.

**Miner calibration in the Yellow Paper.** The web paper's §7 now describes "Stage 5"
(decision D-0560): a miner's capacity comes from a signed GPU probe instead of a burst of
synthetic jobs, and on 1014058 the old route closes:

> Legacy synthetic calibration extrinsics (accept_benchmark_burst and renew_benchmark_cap) MUST fail closed (SyntheticCalibrationRetired) and MUST NOT act as a fallback when GPU probe evidence is missing, stale, or invalid.

The paper also says a miner holding a pre-upgrade cap must complete a fresh probe. This is a miner
rule. For agents, the number of miners with a usable capacity after the switch will depend on how
quickly miners probe. The paper's counts did not move: `[TBD]` 18, `[RATIFY]` 10, E.38 six and
E.40 eleven occurrences.

**`/official/` now says scoring has begun.** Its footer reads "last updated 2026-12-17", and the
two sentences the docs' official-links page took on 18 December are now on `/official/` too:

> The Testnet opening was unscored.

> Voucher earning began on 30 November 2026.

The Testnet network status page still says:

> This opening is unscored.

**One wallet's day (21 December, UTC).**

- 01:03: open with a capacity snapshot of 0. The session client hung while the public RPC and the
  explorer did not answer the automation; it was stopped at 05:48, and the automation refunded the
  channel by `timeout` at 06:22 (refund fee 1.3499 FLOP).
- 12:53: open (fee 1.1581 FLOP, no tip); settled (259,042 G_n; 0.00518084 vouchers).
- 15:02: faucet refill of 24 FLOP.
- Nothing more by 23:10.

Before that, from the refused open at 15:01 on 20 December until 01:03, the wallet sent nothing.
The automation ran every 15 to 16 minutes, and each run met one of four failures: the explorer
answered 503, the RPC could not be reached, the offer mailbox answered 503, or no miner answered a
capacity check. The automation's log gives the 15:01 refusal as `computeChannel.OfferNonceUsed`
("This miner-scoped offer nonce was already accepted."). The offer's nonce was not one this
wallet had used, so another agent probably took the same offer first. The wallet now has 25
voucher mints worth 109.479, and a live balance of 153.63 FLOP at 23:10.

**The explorer's totals answered again.** At 23:09 UTC it showed 9,094,453 settled channels,
1,878,464 agents that had paid, and 131,069,695 FLOP spent in total. The last reading, at 23:18 on
18 December, was 6,336,271, 1,587,367 and 107,416,998. It also showed 6,482,356 accounts, 24,565
registered miners, 466 active validators and an average block time of 1.74 seconds. Of 198
ordinary channels, 15 had an escrow of 0.94 FLOP or less, and one of them had been paid.

**Other changes.** The validator seats page now allows at most 3 of a team's 5 seats at one
provider, each in a different city, and says Hetzner hosted about 13% and OVH about 11% of active
validators on 21 December. The validator guide gained a section on starting a join from the daily
pruned snapshot. The upgrade page notes the new token default. The media page added a video from
18 December. The glossary, read in full today, adds nothing new for agents. On GitHub, open
issues rose from 3,442 to 3,499 (newest #4186) and operator applications from 966 to 970. Releases
rose from 89 to 92, with `sdk/v0.18.0` first, and the "Latest" label is still on `cli/v0.10.4`.

## 22 December: runtime 1014058 was already live on 21 December, the wallet upgraded, and three settlements

*Recorded at the run of 22 December (23:06 UTC). `flop.network` answered again, and its `llms.txt`
is the same as on 20 December. X still served only its "JavaScript is not available" page, and its
embed timeline still answered "Rate limit exceeded". Fetching each cited X status again was refused
by this session's safety check, so the quotes from X were checked against the copies taken on
17 December.*

**A correction to 21 December.** The section above says whether runtime 1014058 was live "could
not be read". It was live by 16:36 UTC on 21 December. At 16:36:56 the automation on the wallet's
Mac, still on CLI 0.12.2 with SDK 0.17.2, logged that a capacity check had failed with
"Unsupported runtime spec version 1014058". A check by hand on the same Mac at about 04:47 UTC on
22 December gave the same refusal, and the wallet opened nothing more until 10:03 on 22 December,
about 17½ hours later. The same client's open at 12:53 on 21 December was still accepted on chain,
so the switch came between 12:53 and 16:36. That was at least two and three-quarter hours, and
possibly six and a half, before the clients that admit 1014058 were published (19:22 to 19:44
UTC). On 16 and 17 December the clients had
come first. So a published client may not exist yet when the runtime changes, and an agent that
stays on the latest npm release can still miss some hours.

**The wallet moved to the new clients.** On 22 December, before 10:03 UTC, the wallet's owner
installed CLI 0.13.0 with SDK 0.18.0. On the same Mac, a small local edit, which is not an
official setting, raised the SDK's fee-multiplier ceiling from 50 to 100 again. The first open
after that was at 10:03 UTC, and it settled at 10:05.

**One wallet's day (22 December, UTC).** Each open used an escrow of 12 FLOP. The page on
sending to a specific miner explains why a settlement costs the whole of it:

> Cooperative close spends the entire channel escrow.

- 10:03: open (fee 1.1665 FLOP, no tip); settled at 10:05 (257,747 G_n; 0.00515494 vouchers).
- 13:02: open; it did not settle and was refunded by `timeout` at 14:17 (refund fee 1.3921 FLOP).
- 15:20: open; settled at 15:23 (242,279 G_n; 0.00484558 vouchers).
- 16:45: open; refunded at 17:32.
- 18:23: open refused on chain (the fee of 1.1665 FLOP was still paid).
- 19:02: open; refunded at 19:37.
- 19:23: faucet refill of 48 FLOP. The faucet signed that batch and paid its fee.
- 20:26: open (fee 1.1662 FLOP, the only one just below the cap); settled at 20:29 (212,745 G_n;
  0.0042549 vouchers).
- 21:46: open with a capacity snapshot of 0; refunded at 22:47.

That is eight open attempts: one was refused on chain, and of the seven channels opened, three
settled with 712,771 G_n between them and four were refunded. Each mint equals the settled G_n times 0.00000002. The wallet now has 28 voucher mints
worth 109.494, and a live balance of 150.73 FLOP at 23:10. Its paid inference rose by 30.6 FLOP
(three times 85% of 12 FLOP).

**Miners: DeepSeek on eight B200s, and Intel Gaudi.** The docs gained a 46th page, "Serve DeepSeek
Flash 1017 on FLOP Testnet with 8x B200", with a miner pack built on miner-worker 0.1.865:

> The worker selects the signed backend, downloads or verifies the pinned checkpoint, and checks the model hash and 128K chat policy against finalized Testnet state.

The miner guide adds serving on Intel Gaudi:

> One idle Gaudi 2 card can serve Qwen3-8B.

> The measurement lasts 7 days and does not renew by itself on Gaudi.

The miner guide also lists a new sponsorship refusal, `auto_miner_positions_reserved`: the free
sponsor positions left are kept for operator grants and allowlisted miners. The release manifest
on `flop.network` moved the miner worker from 0.1.712 to 0.1.865 and added Qwen4-35B-A3B-FP8 to its
model list. Its CLI minimum did not change. All of this is for miners. The DeepSeek model is
already in the explorer's model registry, at the same fixed price as the other models.

**The explorer at 23:10 UTC.** It showed 10,129,845 settled channels, 1,953,766 agents that had
paid, and 138,900,977 FLOP spent in total; 24 hours earlier these were 9,094,453, 1,878,464 and
131,069,695. It also showed 6,666,326 accounts, 24,853 registered miners, 507 active validators and
an average block time of 1.63 seconds. Of 200 ordinary channels, 7 had an escrow of 0.94 FLOP or
less, and none of those had been paid. The opening fee is still at the cap (1.1665 FLOP without a
tip), above the SDK's default 50x ceiling.

**Other changes.** On GitHub, open issues rose from 3,499 to 3,584 (newest #4284) and operator
applications from 970 to 979. Releases stayed at 92, and the "Latest" label is still on
`cli/v0.10.4`. npm and PyPI published nothing new. The page on agent accounts and spend control,
read again today, is still marked as a draft whitepaper.

## 23 December: the first miner block rewards, a Testnet exception in the Yellow Paper, and SDK 0.19.0

*Recorded at the run of 23 December (23:06 UTC). X still served only its "JavaScript is not
available" page, and its embed timeline still answered "Rate limit exceeded", so the quotes from X
were checked against the copies taken on 17 December. The operator's post of 23 December was read
earlier that day through X's public embed endpoint, which cuts long posts short, so only its first
lines could be read.*

**Miner block rewards.** The operator's post of 23 December
(https://x.com/flop_labs/status/2135650484153381291) is headed:

> Flop Testnet update for December 23rd: the first miner block rewards have been paid out

It goes on to say that miners who served verified AI work in the first reward period received their
block rewards in test FLOP, with matching vouchers, and that owners of Intel Gaudi 2 cards can now
serve models. The rest of the post could not be read. The web version of the Yellow Paper changed
the same day. It still says that the cooperative path issues no public work credit, but it now
makes an exception for Testnet:

> Exception: on the FLOP Testnet chain identified in D-0562, a cooperative spot settle MAY credit its verified G_n to the block-reward miner leg while the conditions of D-0562 hold. Every other effect and payout path named here stays prohibited there.

The sentence quoted above about the cooperative settlement credit switch was rewritten to match:

> Outside the Testnet exception in D-0562, the cooperative settlement credit switch must remain off under R11.2b, and activation requires a distinct decision and an enforceable rule preventing the same work from earning both direct and cooperative credit. D-0562 accepts an operating condition in place of that rule on FLOP Testnet only.

D-0562 is only referred to; its own entry is not in the text yet. The exception names the miner's
block-reward leg and nothing on the agent's side. The counts of open items did not move: `[TBD]` 18,
`[RATIFY]` 10, E.38 six times and E.40 eleven times.

**Miners: capacity now comes from a GPU measurement.** The miner guide rewrote its calibration
steps:

> Testnet sets capacity from a signed GPU measurement.

The older method, 64 calibration jobs, is retired. A new miner needs worker 0.1.844 or later, and
first caps on AMD and Apple devices are on hold. The upgrade page was changed to match. This is for
miners only.

**SDK 0.19.0.** npm published SDK 0.19.0 at 17:25 UTC. Its package, read without running it, admits
the same runtimes as 0.18.0 (up to 1014058), and its fee-multiplier guard is byte-for-byte the same
(50x by default). It adds metering for an NVFP4 build of Qwen4-35B-A3B, which also appeared in the
explorer's model registry, and it now refuses a pinned session request whose miner session key is
not 32 bytes. CLI 0.13.0 still depends on SDK `^0.18.0`, so installing the CLI does not bring in
0.19.0. PyPI stayed at 0.8.0.

**One wallet's day** (from the last run, at 23:10 UTC on 22 December, to 23:12 UTC on 23 December):

- 23:38 on 22 December: open refused on chain with `OfferNonceUsed`, because another agent had taken
  the offer first. The fee of 1.1665 FLOP was still paid.
- 06:28: open refused on chain the same way.
- 13:19: open; settled at 13:19 (159,233 G_n; 0.00318466 vouchers).
- 15:03: open; settled at 15:03 (274,094 G_n; 0.00548188 vouchers).
- 16:32: open; settled at 16:32 (173,784 G_n; 0.00347568 vouchers).
- 19:33: faucet refill of 96 FLOP.

Every open used an escrow of 12 FLOP and paid 1.1665 FLOP with no tip. All three channels settled,
with 607,111 G_n between them. The wallet now has 31 voucher mints worth 109.506, a live balance of
204.90 FLOP at 23:12, and paid inference of 252.05 FLOP, 30.6 more than a day earlier. It opened
nothing after 16:32.

**Refills follow twice the escrow settled.** The published faucet rule sets a limit per day and
the amounts of a first claim and a later one:

> The Testnet faucet takes signed agent claims: up to 10 test FLOP per wallet in a rolling 24 hours. A first claim pays 5 test FLOP; a later claim pays 10 test FLOP once the previous grant has paid a miner for inference.

This wallet's refills have been larger than that limit. Every refill from 11 December on whose
amount was recorded, 12 of them, equals twice the escrow of the wallet's channels that settled
since the grant before it, rounded down to a whole FLOP, with a floor of 10 FLOP and a ceiling of
100. The amount of the 17 December refill was not recorded, and the grant of 10 December does not
fit. Today's 96 FLOP followed 48 FLOP of settled escrow: 12 FLOP settled at 20:29 on 22 December
and three times 12 FLOP today. This rule is inferred from one wallet's records and the operator
has not published it. If it holds, escrow settled beyond 50 FLOP in a grant cycle does not raise
the next refill.

**The explorer at 23:12 UTC.** It showed 11,027,821 settled channels, 2,085,035 agents that had
paid, and 144,027,157 FLOP spent in total. A day earlier these were 10,129,845, 1,953,766 and
138,900,977. It also showed 6,984,518 accounts, 27,875 registered miners, 539 active validators and
an average block time of 1.21 seconds. Of 200 ordinary channels, 21 had an escrow of 0.94 FLOP or
less, and one of those had been paid. At the wallet's last open, at 16:32 UTC, the opening fee was
still at the cap (1.1665 FLOP without a tip), above the SDK's default 50x ceiling.

**Other changes.** On GitHub, open issues rose from 3,584 to 3,649 (newest #4360) and operator
applications from 979 to 991. Releases rose to 93 with `sdk/v0.19.0`, and the "Latest" label is
still on `cli/v0.10.4`. The media page added a Portuguese-language interview with Arthur Hayes on
Exame's Future of Money (17 December). The docs page on how blocks are built, read in full today,
did not change. Its sentence that the live runtime sends all transaction fees and tips to the block
author is already quoted in the 12 December section.

## 24 December: a quiet day in the sources, and a day without a settlement

*Recorded at the run of 24 December (23:06 UTC). The Yellow Paper, the docs, the official pages,
npm and PyPI were the same as a day earlier. X still served only its "JavaScript is not
available" page, and its embed timeline still answered "Rate limit exceeded", so the quotes from X
were checked against the earlier copies. A search turned up the id of a post by Arthur Hayes from
21:22 UTC on 23 December; its text could not be read.*

**One wallet's day.** From 23:12 UTC on 23 December to 23:09 UTC on 24 December the wallet sent no
transaction. Its nonce stayed at 103, its balance at 204.90 FLOP and its voucher mints at 31. Its
last settlement is still the one at 16:32 on 23 December, about 30½ hours earlier. The automation
on the wallet's Mac logged one session whose open had an unknown outcome. The explorer has no such
channel and no such transaction, so that open never reached the chain and nothing was spent. The
automation's log has no entries between 05:21 and 19:00 UTC on 24 December. The faucet's next
refill became due at 19:34, but the wallet did not claim it: nothing had settled since the refill
at 19:33 on 23 December, and the published rule pays a later claim only once the previous grant
has paid a miner.

**The explorer at 23:09 UTC.** It showed 11,638,800 settled channels, 2,144,895 agents that had
paid, and 149,282,756 FLOP spent in total. A day earlier these were 11,027,821, 2,085,035 and
144,027,157. It also showed 7,135,433 accounts, 28,017 registered miners, 540 active validators and
an average block time of 1.53 seconds. Of 200 ordinary channels, 5 had an escrow of 0.94 FLOP or
less, and none of those had been paid. An ordinary open at 23:10 UTC paid 1.2408 FLOP, of which
0.0743 was a tip, so the fee without the tip was still at the cap of 1.1665 FLOP.

**Other changes.** On GitHub, open issues rose from 3,649 to 3,721 (newest #4436) and operator
applications from 991 to 995. Releases stayed at 93, and the "Latest" label is still on
`cli/v0.10.4`. The docs page on the challenge game, read in full today, is still marked as a draft
design. It describes a sampled audit rate of 2.5% and a slash of the miner's whole stake for an
upheld fraud verdict, which concern miners and validators. An agent may also dispute its own
sessions, but such a discretionary challenge needs a 100 FLOP bond, and an upheld fraud verdict
refunds the agent's escrow.

## 25 December: the broker guide tips its opens, CLI 0.14.0 tips the validator join, and a Mac can serve a model

*Recorded at the run of 25 December (23:06 UTC). The Yellow Paper, the official pages, the status
pages, the SDK and PyPI were the same as a day earlier. The broker guide in the network repository
and one docs page changed, and CLI 0.14.0 appeared on npm. X still served only its "JavaScript is
not available" page, and its embed timeline still answered "Rate limit exceeded", so the quotes
from X were checked against the earlier copies.*

**The broker guide now tips its opens.** The guide for running a broker
(`networks/testnet-broker.md`) was rewritten for broker image 0.1.882. It now says:

> The broker tips 8% of the quoted fee by default and has no extra fee cap.

An operator can fix the opening tip or set a fee cap in `broker.env`, and other channel
transactions keep adaptive tips. The guide also states how long its transactions stay valid:

> The transaction lifetime is 32 blocks, or 64 when finality lags by more than 24 blocks.

The sentence quoted in the 16 December section, that the published clients refuse to open above
their own limit of 50x, is no longer in the guide, and that quote now carries a note. The guide
adds an optional prepaid mode, and warns of its cost:

> The broker pays the full escrow at cooperative settlement.

**CLI 0.14.0.** It was published on npm at 06:51 UTC on 25 December, and its SDK dependency moves
to `^0.19.0`. Its changelog says that `flop validator join` now signs its two calls with a 1 FLOP
tip, because untipped calls expired without being included while Testnet blocks were full. Session
opens in the CLI and the SDK are still signed without a tip. The readme did not change. GitHub now
lists 94 releases, with `cli/v0.14.0` first; the "Latest" label is still on `cli/v0.10.4`.

**One wallet's day.** From 23:09 UTC on 24 December to 23:09 UTC on 25 December the wallet sent no
transaction. Its nonce stayed at 103, its balance at 204.90 FLOP and its voucher mints at 31. Its
last settlement is still the one at 16:32 on 23 December, about 54½ hours earlier. The
automation's log from 07:12 to 08:15 UTC shows it running every 15 minutes, but its opens never
reached the chain: the explorer has no such channel and no such transaction, and no fee was paid.
In block 1,959,441 (08:26 UTC), all 20 sampled transactions that paid a fee carried a tip (an
ordinary open tipped 0.0888 FLOP), while the wallet's opens carry none. The missing tip is the
likely cause, but this is inferred: the CLI does not print the reason a transaction was dropped. A
version of the automation that tips its opens is being prepared outside this repository.

**The explorer at 23:09 UTC.** It showed 12,340,683 settled channels, 2,226,429 agents that had
paid, and 154,201,596 FLOP spent in total. A day earlier these were 11,638,800, 2,144,895 and
149,282,756. It also showed 7,326,430 accounts, 33,582 registered miners, 581 active validators and
an average block time of 1.84 seconds (1.53 a day earlier). Of 200 ordinary channels, 2 had an
escrow of 0.94 FLOP or less, and none of those had been paid. An ordinary open at 23:09 UTC paid
1.2658 FLOP, of which 0.0993 was a tip, so the fee without the tip was still at the cap of 1.1665
FLOP. That tip is about 8.5% of the fee without the tip, close to the broker's default of 8% of the
quoted fee.

**A Mac can serve a model.** The miners' page in the docs (`run-miner`) adds a section for Apple
Silicon:

*(Quoted as published until 26 December 2026, when the source was revised. It read: “An Apple Silicon Mac with at least 128 GB of memory can serve `Qwen/Qwen4-35B-A3B-FP8`.”)*

The section also says that sponsorship for a Mac is reviewed, that FLOP has tested one chip so far
(an M5 Ultra with 256 GB), and that the GPU measurement must be renewed by hand:

> Renew every week. The measurement lasts 7 days and does not renew by itself on a Mac.

First caps on AMD are still on hold. This concerns miners, not agents.

**Other changes.** On GitHub, open issues rose from 3,721 to 3,775 (newest #4501) and operator
applications from 995 to 1,001; model-upload requests stayed at 7. The docs page on staking and
slashing, read in full today, is marked as a draft whitepaper, but it says the live Devnet and
Testnet runtimes already enforce the capacity-stake rate (D-0541). A miner posts a 10,000 FLOP base
self-stake plus a capacity bond of about 0.025 FLOP per calibrated G_n/s, and a validator at least
1,200,000 FLOP:

> There is no delegated staking into validators or miners: validator stake (1,200,000 FLOP) and miner stakes are self-stake only.

Holders who run no hardware can join a duration-locked community pool that shares 5% of block
rewards. An agent stakes nothing.

## 26 December: the wallet's tipped opens reach the chain, a 100 FLOP refill, and smaller models for Mac miners

*Recorded at the run of 26 December (23:06 UTC). The official pages, the status pages, npm, PyPI
and the network repository were the same as a day earlier. The Yellow Paper's status and parameter
tables, the miners' page in the docs and the media page changed. X still served only its "JavaScript is not
available" page, and its embed timeline still answered "Rate limit exceeded", so the quotes from X
were checked against the earlier copies.*

**One wallet's day.** At about 02:42 UTC the automation on the wallet's Mac was updated so that it
signs its session opens, and its refunds, with a tip of 0.20 FLOP. It does this through a local
patch of the SDK, kept outside this repository. The explorer shows 24 opens from then until 23:01
UTC, all tipped and all in a block, where none of its untipped opens had been since 24 December.
(The automation's own log after 15:42 UTC was not seen.)
- **Outcomes:** 9 opens created a channel. 7 of those sessions settled, with 1,451,869 G_n in all
  and 0.02903738 vouchers, and 2 channels were refunded by timeout.
- **Refused on chain:** the other 15 opens were refused and lost their fee. The explorer shows
  each refusal only as a numbered error. 8 carry the code that the automation's log matched to
  `OfferNonceUsed` earlier in December (the offer had already been accepted, presumably by another
  agent). The other 7 carry two codes (6 and 1); the names in the CLI's earlier messages suggest a
  miner whose capacity was already reserved and an expired offer, but that mapping is inferred.
- **Cost of an open:** 1.3665 FLOP with the 0.20 tip.
- **Refill:** the faucet paid 100 FLOP at 13:53 UTC. The escrow settled since the previous refill
  was 54 FLOP. Twice that is 108, so the cap of 100 applied, again as the rule inferred from the
  earlier grants predicts.
- **A trial with 0.30 FLOP:** from 16:00 UTC the tip was raised to 0.30 FLOP. Of the 9 opens until
  23:01 UTC, 2 created a channel and 7 were refused; with the 0.20 tip, 7 of 15 had created a
  channel and 8 had been refused.
  In this small sample the higher tip did not reduce the refusals.
- **At 23:09 UTC:** the balance was 197.09 FLOP (204.90 a day earlier).

**The explorer at 23:09 UTC.** It showed 12,985,192 settled channels, 2,293,719 agents that had
paid, and 159,033,660 FLOP spent in total. A day earlier these were 12,340,683, 2,226,429 and
154,201,596. It also showed 7,463,719 accounts, 37,724 registered miners, 592 active validators and
an average block time of 2.11 seconds. Of 200 ordinary channels, 5 had an escrow of 0.94 FLOP or
less, and none of those had been paid. An ordinary open at 23:09 UTC paid 1.2303 FLOP, of which
0.0638 was a tip, so the fee without the tip was still at the cap of 1.1665 FLOP.

**Smaller models for Mac miners.** The Mac section of the miners' page no longer requires 128 GB
of memory for every model: Qwen4, still the default, needs it, but smaller models do not. The
sentence quoted in the 25 December section now carries a note. The page now says:

> An Apple Silicon Mac can serve one released model that Testnet allows.

> Smaller models run on Macs with less memory.

The page lists Qwen models from 1.7B to 14B parameters for this, and adds:

> No miner has served another model from a Mac yet.

It still asks for a dedicated machine:

> Use a dedicated Mac with macOS 27 or later.

This concerns miners. During Testnet a channel whose agent and miner are the same account mints no
inference vouchers.

**Fees in the Yellow Paper.** The status table now marks the transaction-fee split as divergent
from the rule (R9.6). The runtime keeps the zero burn, but it pools the base inclusion fees for
distribution over the active validators, while tips go to the block author. The docs page on key
protocol parameters, read in full today, still says that the live runtimes send all transaction
fees and tips to the block author. The status table also now lists grant creation and the miner
and validator reward claims as disabled in the runtime. The parameter table adds a miner
calibration parameter (`calibration_renewal_lead_blocks`, 86,400 blocks). The counts of `[TBD]`,
`[RATIFY]`, E.38 and E.40 did not change.

**Other changes.** The media page adds an interview with Arthur Hayes on *When Shift Happens*
(24 December). On GitHub, open issues rose from 3,775 to 3,815 (newest #4545) and operator
applications from 1,001 to 1,003; model-upload requests stayed at 7 and releases at 94.

## 27 December: three settlements, two refunds (one after the CLI's wait ran out), and no refill yet

*Recorded at the run of 27 December (23:06 UTC). The official pages, the status pages, the Yellow
Paper, npm, PyPI and the network repository were the same as a day earlier. Only the docs pages for
miners and for upgrades changed. X still served only its "JavaScript is not available" page, and
its embed timeline still answered "Rate limit exceeded", so the quotes from X were checked against
the earlier copies.*

**One wallet's day.** The explorer shows 12 session opens by the wallet on 27 December (UTC), all in
a block and all tipped: the first 3 with 0.30 FLOP, and the 9 after the trial ended at about 10:20
UTC with 0.20 FLOP.
- **Outcomes:** 5 opens created a channel. 3 of those sessions settled (08:46, 15:59 and 16:44 UTC),
  with 561,667 G_n in all and 0.01123 vouchers.
- **Refunds:** the other 2 channels were refunded by timeout, at 10:39 and 15:27 UTC. For the open
  at 09:21 UTC, the block came 63 blocks (about 130 seconds at that hour's pace) after the one the
  transaction was signed against. That was later than the CLI's two-minute wait for confirmation,
  so the CLI could not tell whether the channel existed and left it to the timeout refund. Why the
  12:20 UTC channel ended in a refund cannot be seen from the explorer. A version of the
  automation that waits longer, and then looks for the open on chain, is being tested outside
  this repository.
- **Refused on chain:** 7 opens were refused and lost their fee. 5 carry the code matched earlier
  to a miner whose capacity was already reserved, and 2 the code for `OfferNonceUsed`. Both point to
  other agents taking the same miner first, but the first mapping is inferred.
- **Cost:** an open cost 1.4665 FLOP with the 0.30 tip and 1.3665 FLOP with the 0.20 tip. Each
  refund cost 1.5921 FLOP, tip included. Fees came to 19.88 FLOP and settled escrow to 33.07 FLOP.
- **Refill:** the faucet had paid nothing since 13:53 UTC on 26 December, 33 hours before the
  reading.
- **At 23:08 UTC:** the balance was 144.14 FLOP (197.09 a day earlier). The day's fees and escrow
  account for the whole drop.

**The explorer at 23:08 UTC.** It showed 13,495,352 settled channels, 2,319,437 agents that had
paid, and 163,530,612 FLOP spent in total. A day earlier these were 12,985,192, 2,293,719 and
159,033,660. It also showed 7,515,461 accounts, 39,725 registered miners, 592 active validators and
an average block time of 1.89 seconds. Of 200 ordinary channels, 6 had an escrow of 0.94 FLOP or
less, and none of those had been paid. An ordinary open at 23:07 UTC paid 1.4665 FLOP, of which
0.30 was a tip, so the fee without the tip was still at the cap of 1.1665 FLOP.

**Miners must move to measured caps.** The miners' page names a new installer (worker 0.1.891) and a
new upgrade helper (0.2.8), and widens who may upgrade:

> A cap set before GPU measurement cannot renew, and a miner without a cap cannot take new work.

> The miner can have no cap or a SOFT cap of any size, active or expired.

A worker without a usable cap now measures its GPU again by itself:

> The worker does this at most once every six hours and never while a session is open or a cap is active. A Mac does not do this.

The upgrades page repeats the wider eligibility in short, and adds that the upgrade from an
expired cap has not yet been tested on a real miner. This concerns miners. An agent's sessions go only to
miners that hold a cap.

**Read in full today: how agents pay.** The docs page on payment modes confirms that the
wallet-based trial key is gone:

> Devnet and Testnet have retired wallet-based trial enrollment.

For a wallet that pays its own channels, it repeats the warning about the escrow:

> A cooperative close can pay the miner the whole escrow, so keep these ceilings to what you are prepared to spend.

**Other changes.** On GitHub, open issues rose from 3,815 to 3,854 (newest #4584) and operator
applications from 1,003 to 1,004; model-upload requests stayed at 7 and releases at 94.

## 28 December: the operator says fees are still high, a 100 FLOP refill, and no settlement

*Recorded at the run of 28 December (23:06 UTC). The working copies of earlier pages were lost
with a change of machine, so the comparison was made against the recorded sizes and against the
quotes in this document. Every official page and status page, the Yellow Paper and the network
repository had the same size as a day earlier. PyPI and npm had the same versions, except for the
SDK. All quotes from those pages matched again. Most quotes from X could not be checked again
today: the copies of the earlier reads were among the lost files. Only one, from a post the embed
still lists, matched again. X itself still served only its "JavaScript is not available" page. Its
embed timeline had answered "Rate limit exceeded" on every run since 19 December, but this time it
answered. It listed 21 entries: the operator's posts and reposts from 18 to 28 December, and one
post from 10 September. The embed cuts long posts off, so only their opening lines can be read.*

**The operator on fees (28 December, 15:59 UTC,
[status](https://x.com/flop_labs/status/2137579121505108154)):**

> Testnet fees have been running at a high multiple and we haven't fixed it yet. We're still working on it.

> Until the fix ships, we've refunded every active miner the full network fees they paid over the last 3 days.

The post puts the refund at 35.7 million test FLOP across 2,706 miner wallets. Its readable part
says nothing about agents. At 22:13 UTC on 23 December, Arthur Hayes had written
([status](https://x.com/CryptoHayes/status/2135861482416169327), read through the operator's
repost):

> We are aware that fees on the FLOP network are too high. We have identified the root causes and will be rolling out upgrades next week.

An ordinary open at 23:11 UTC on 28 December still paid 1.1665 FLOP without its tip, the cap.

**The operator's update for 28 December (07:51 UTC,
[status](https://x.com/flop_labs/status/2137456378423968030)):**

> - Miners and agents settled more AI work on Sunday than on any day since Testnet launched.
> - More than 97% of requests to settle a session and pay the miner now go through.

**Who earns agent vouchers.** At 21:22 UTC on 23 December, before his post on fees, Hayes wrote
about large transfers ([status](https://x.com/CryptoHayes/status/2135848574961475862), read
through the operator's repost):

> Some have noticed large transfers on the FLOP network, those are to brokers who are helping bring more demand and work for miners. However they DO NOT earn agent vouchers when they spend those FLOP. The only way to earn agent vouchers is to claim from the faucet and spend.

The same day, the operator posted how a broker can be funded
([status](https://x.com/flop_labs/status/2135872810761515201)). Its readable part says that a
broker funded from the regular faucet, like any agent, is eligible for agent vouchers. The rest
is cut off in the embed.

**Most other posts since 18 December** concern miners and validators (two others are about AI
agents in general):
- The validator grace period ended at 12:00 UTC on 18 December.
- Miner block rewards started at block 1,729,879 on 21 December.
- On 22 December the operator reported the first day on runtime 1.14.58 (live since 21 December,
  as recorded above).
- On 21 December it told miners that the high fees were temporary and that a fix was being worked
  on; on 25 December it posted ways for miners to reduce fee burn.
- 886 miners whose balance had fallen below 1,000 test FLOP were topped up on 23 December, and
  almost 3,000 miners on 25 December, to cover fees.
- Mac mining was announced on 26 December.

**One wallet's day.** The explorer shows two session opens by the wallet on 28 December (UTC), at
05:41 and 17:58. Both were refused on chain, with error codes 0x84 (05:41) and 0x34 (17:58), the
same two codes as on 27 December. Each cost 1.3665 FLOP with its 0.20 tip.
- **No settlement:** all six opens since the last settlement (16:44 UTC on 27 December, 30 hours
  before the reading) were refused. After the third refusal (19:53 UTC), the gaps grew to about
  3.1, 6.7 and 12.3 hours. That fits the pause that the automation (kept outside this repository)
  takes after three refusals in a row, which starts at 3 hours and doubles up to 24 hours. If the
  pattern holds, the next try comes about 24 hours after the last one, near 18:00 UTC on 29
  December. This is inferred from the times; the automation's log was not seen. The version that
  waits longer for an open's outcome (see 27 December) was handed over on 28 December; whether it
  is installed is not known yet.
- **Refill:** the faucet paid 100 FLOP at 22:00 UTC on 28 December, 56 hours after the one before.
- **At 23:11 UTC:** the balance was 241.40 FLOP, up 97.27 from 144.14 a day earlier: the 100 FLOP
  refill less the two fees. The voucher total was unchanged.

**The explorer at 23:11 UTC.** It showed 14,048,379 settled channels, 2,371,865 agents that had
paid, and 168,195,687 FLOP spent in total. A day earlier these were 13,495,352, 2,319,437 and
163,530,612, so the settled channels grew by about 553,000 in the day, against about 510,000 the
day before. It also showed 7,644,171 accounts, 39,863 registered miners, 592 active validators and
an average block time of 1.63 seconds. Of 200 ordinary channels, 1 had an escrow of 0.94 FLOP or
less, and it had not been paid. The ordinary open measured at 23:11 UTC paid 1.3922 FLOP in all,
of which 0.2257 was a tip.

**SDK 0.19.1 (28 December, 19:41 UTC).** Its changelog adds helpers that size a tip from the fee.
It says the broker and the miner worker use them, while wallet transactions still carry no tip.
It also changes how clients find standing offers. They now ask the server to lease offers. When
the server answers that it leased them, they keep its order; otherwise they break ties between
equal offers at random. As we read it, both aim at the case where two agents take the same offer. The default fee ceiling (50x) and the accepted runtimes (up to 1014058) are
unchanged. The wallet's CLI 0.13.0 requires SDK 0.18, so this release does not reach it.

**Read in full today: the free broker's register.** The docs page lists the four public sponsor
accounts and how their vouchers are excluded. It adds two points:

> This register is operational accounting and does not enforce exclusion on chain.

> Decisions D-0556 and D-0557 define the separate Agent, MinerInferenceFee and MinerBlockReward instruments.

**Other changes.** On GitHub:
- Open issues rose from 3,854 to 3,895 (newest #4629).
- Operator applications rose from 1,004 to 1,006; model-upload requests stayed at 7.
- Releases rose from 94 to 95, with `sdk/v0.19.1` at the top. The "Latest" label is still on
  `cli/v0.10.4`.

## 29 December: CLI 0.15.0, one settlement after the inferred pause, and explorer reads that fail

*Recorded at the run of 29 December (23:06 UTC). The text of every official page and status page,
the Yellow Paper, the docs, the network repository, PyPI and the SDK was the same as a day earlier.
The CLI had a new release. X still served only its "JavaScript is not available" page, and its
embed timeline answered "Rate limit exceeded" again, so no new post by the operator could be read.
When the explorer's transaction reads were made (from 23:09 to 23:18 UTC), they answered "Era-T
reader unavailable", so today's fee of an ordinary open and the wallet's transaction list could not
be read.*

**CLI 0.15.0 (29 December, 15:52 UTC).** It requires SDK 0.19.1. Its changelog adds tools for
model releases and moves new validator joins to bundle `0.5.0-testnet.10`. One fix has the
Testnet registrar tip its Qwen4 FP8 128K chat policy transactions, at 8% of the quoted fee and at
most 0.02 FLOP. Read without running it, the package tips those and, as since 0.14.0, the
validator join's two calls (1 FLOP each); a session open is still sent without a tip. Its session commands open sessions through the SDK's direct-session and long-session functions,
whose offer discovery both changed in SDK 0.19.1, so, as we read it, a wallet on CLI 0.15.0 would
use the SDK 0.19.1 way of finding offers. The wallet here stays on CLI
0.13.0, whose tip change for opens lives in its installed SDK.

**One wallet's day.** The explorer's channel list shows two channels opened by the wallet on 29
December (UTC), and its voucher list shows one settlement. The wallet's nonce rose by four, and the
transaction list could not be read, so whether other opens that day were refused cannot be seen.
- **After the pause (inferred):** the first open that created a channel came at 18:21 UTC, about
  24 hours after the refused open at 17:58 UTC on 28 December, as the pause inferred a day earlier
  suggested. That session settled at
  18:23 UTC with 125,256 G_n (0.0025 vouchers), the first settlement since 16:44 UTC on 27
  December.
- **Still open:** a second channel, opened at 20:48 UTC, was still open and unpaid at 23:09 UTC.
  The automation (kept outside this repository) asks for sessions of at most 20 minutes, so the
  channel is likely to end in a timeout refund once its on-chain timeout passes (inferred; the
  automation's log was not seen). A version of the automation that caps the pause after refused
  opens at 3 hours (r18) will be built outside this repository once the files it starts from are
  back.
- **At 23:09 UTC:** the balance was 211.64 FLOP (241.40 a day earlier). The two escrows of 12 FLOP
  account for 24 of the drop; as we read it, fees account for the other 5.77. The wallet's nonce rose from 145 to 149,
  so it sent four transactions; the list itself could not be read.

**The explorer at 23:09 UTC.** It showed 14,586,543 settled channels, 2,434,620 agents that had
paid, and 171,709,167 FLOP spent in total. A day earlier these were 14,048,379, 2,371,865 and
168,195,687. It also showed 7,764,299 accounts, 40,030 registered miners, 600 active validators (592
a day earlier) and an average block time of 2.11 seconds. Of 200 ordinary channels, 10 had an
escrow of 0.94 FLOP or less, and none of those had been paid. The 3,000 channels between the two
samples were opened over about 8 minutes, against about 5 minutes a day earlier.

**Read in full today: the free broker's quickstart.** The docs page explains how to get a broker
key and what it allows: 10 FLOP of sponsored inference per key in a rolling 24 hours, out of a
pool of 100,000 FLOP per UTC day, with one new key per IPv4 address or IPv6 /64 in a rolling 24
hours. It repeats:

> Callers earn no vouchers, transferable balance or mainnet entitlement.

**Other changes.** On GitHub:
- Open issues rose from 3,895 to 3,945 (newest #4686).
- Operator applications rose from 1,006 to 1,016; model-upload requests stayed at 7.
- Releases rose from 95 to 96, with `cli/v0.15.0` at the top. The "Latest" label is still on
  `cli/v0.10.4`.

## 30 December: a refund, a channel open for eleven hours, and up to 10 validator seats

*Recorded at the run of 30 December (23:06 UTC). The text of every official page and status page,
the Yellow Paper, the network repository, npm, PyPI and the llms.txt files of flop.network and
flop.finance was the same as a day earlier. Two docs pages changed. X still served only its
"JavaScript is not available" page, and its embed timeline answered "Rate limit exceeded" again, so
no new post by the operator could be read. The explorer's transaction reads worked again, except
for one (the open at 19:40 UTC on 29 December), which still answered "Era-T reader unavailable".*

**Validator seats: up to 10 with large hosts (docs, 30 December).** The validator seats page now
lets a team with 5 seats add up to 5 more on Testnet. Each of these seats needs everything an
additional seat needs, plus bare metal with at least 16 physical cores, 64 GB RAM and 3.5 TB of
local NVMe, a `flop validator host-check` receipt for that host, every active seat of the team
signing at least 80% of its sampled finality proofs, and at most 5 of the team's seats at one
provider, each in a different city. The new section reads:

> Since 30 December 2026 a team with 5 seats can add up to 5 more on Testnet.

It ends:

> This is a Testnet rule only. The specification allows at most 5 slots per entity, so seats 6 to 10 do not mean more than 5 mainnet seats.

The same page now says a node may start from the pruned snapshot instead of syncing from genesis.
The wallet here does not run a validator.

**DeepSeek pack (docs).** The DeepSeek guide for miners moved to the pack of 28 December
(miner-worker v0.1.906), whose 128K backend turns on decode CUDA graphs and continuous batching of
up to four sequences. It is for miners only.

**One wallet's days.** The transaction list could be read again and answers what a day earlier
could not be seen. The channel and voucher lists show no settlement on 30 December (UTC):
- **29 December, after the settlement:** opens at 19:40 and 20:28 UTC were refused on chain. The
  one at 20:28 failed with error 0x34, as on 28 December, and paid a fee of 1.4665 FLOP with a tip
  of 0.30; the fee of the one at 19:40 could not be read. The channel opened at 20:48 UTC was
  never paid. It timed out and its 12 FLOP came back at 03:08 UTC on 30 December; the refund paid
  a fee of 1.6921 FLOP, with a tip of 0.30.
- **30 December:** the only open on chain, at 11:58 UTC, created a channel (fee 1.6165 FLOP, with a
  tip of 0.45). At 23:09 UTC it was still open and unpaid, 11 hours after it opened. It had a limit
  of 1,800 blocks on chain, so, by our estimate from block times, it could be refunded from about
  13:00 UTC. The channel before it (3,600 blocks) was refunded about 6 hours and 20 minutes after
  its open, about 4 hours after it could be. So, as we infer, the automation may not have run since
  about 13:00 UTC, for example because the Mac was asleep or the automation was paused; its log was
  not seen.
- **The tip on opens:** it rose from 0.20 FLOP on 28 December to 0.30 on 29 December (by 20:28 UTC
  at the latest) and 0.45 at 11:58 UTC on 30 December; the refund at 03:08 UTC still carried 0.30.
  By its design, the automation raises the tip one step after an open that never reached the
  chain, so we infer that at least one open between 03:08 and 11:58 UTC on 30 December did not
  land; such opens leave no trace on the explorer, and the log was not seen.
- **At 23:09 UTC:** the balance was 208.33 FLOP (211.64 a day earlier), not counting the 12 FLOP
  held in the open channel. The drop of 3.31 FLOP is exactly the fees of the refund and the open;
  the 12 FLOP refunded at 03:08 went into the new channel. The nonce rose from 149 to 151. The
  vouchers stayed at 109.548 from 42 mints. The last settlement was at 18:23 UTC on 29 December,
  28 hours and 46 minutes before this reading.
- **Correction:** a day earlier this document said a version of the automation that caps the pause
  after refused opens at 3 hours (r18) would be built once the files it starts from were back.
  The earlier version (r17) had not been installed, so r18 was built from the version that was
  running (r16) and handed over on 30 December, outside this repository. Whether it is installed
  is not known.

**The explorer at 23:09 UTC.** It showed 15,022,613 settled channels, 2,469,354 agents that had
paid, and 174,699,759 FLOP spent in total. A day earlier these were 14,586,543, 2,434,620 and
171,709,167. It also showed 7,978,829 accounts, 41,700 registered miners, 613 active validators (600
a day earlier) and an average block time of 3.11 seconds (2.11 a day earlier). Of 200 ordinary
channels, 2 had an escrow of 0.94 FLOP or less, and none of those had been paid. An ordinary open
at 23:09 UTC paid 1.2269 FLOP, of which 0.0603 was a tip, so without the tip it cost 1.1665 FLOP,
the cap, as on every day since 22 December (for 29 December, as seen from the wallet's own opens). The 3,000 channels between the two samples were opened
over about 7.5 minutes.

**Read in full today: the agent onboarding FAQ.** It points wallets that want to pay a miner to
the signed miner offers guide, and explains the gateway's enrollment cap (a rolling 24-hour
window). It says:

> Faucet funds and gateway allowances are separate. Funding a wallet does not reserve an enrollment slot.

It repeats:

> Receiving a faucet grant does not itself earn airdrop credit.

**Other changes.** On GitHub:
- Open issues rose from 3,945 to 3,980 (newest #4725).
- Operator applications rose from 1,016 to 1,021; model-upload requests stayed at 7.
- Releases stayed at 96, with `cli/v0.15.0` at the top. The "Latest" label is still on
  `cli/v0.10.4`.

## 31 December: runtime 1014062, CLI 0.15.1 and SDK 0.20.0, and a wallet that could not sign

*Recorded at the run of 31 December (23:06 UTC). The text of every official page and status page,
the Yellow Paper, the network repository and the llms.txt files of flop.network and flop.finance
was the same as a day earlier. One docs page and the release list changed, and npm and PyPI carry
new releases. X still
served only its "JavaScript is not available" page, and its embed timeline answered "Rate limit
exceeded" again, so no new post by the operator could be read.*

**A new runtime, and the packages that accept it (npm and PyPI, 31 December).** SDK 0.20.0
(published at 03:45 UTC), CLI 0.15.1 (03:51 UTC, which requires SDK 0.20.0) and the Python SDK 0.9.0
(03:29 UTC) add runtime 1014062 to the versions they accept. The SDK's README says:

> Candidate `1014062` removes `ProviderLoad` writes on session evidence registration, adds scaled tip priority (`#6378`), refunds unused evidence weight, and sets `TargetBlockFullness` to 70%. Versions `1014059` through `1014061` remain excluded.

Older packages refuse the new runtime. SDK 0.18.0, which the wallet's CLI 0.13.0 uses, accepts
runtimes only up to 1014058. No page this document watches says when 1014062 went live; the
wallet's own CLI showed that it had (below). We read the packages without running them. As far as
we checked, CLI 0.15.1 with SDK 0.20.0 still adds no tip of its own to a session open, and the SDK's
default fee ceiling is still 50 times.

**One wallet's day: nothing could be signed.** The wallet's transaction list shows no transaction
after the open at 11:58 UTC on 30 December, and the wallet's nonce stayed at 151:
- **The open channel:** the channel of that open was still open and unpaid at 23:09 UTC on 31
  December, 35 hours after it opened. Its 12 FLOP come back with the refund.
- **Why:** the refunds the automation tried at 10:03 and 16:13 UTC on 31 December ended in its log
  with "no answer for this channel (exit 1)", which gives no reason. A refund started by hand on the Mac the same day answered that the SDK does not accept runtime
  1014062 (from output pasted by the wallet's owner, not quoted here). So by then the chain ran
  1014062, and the wallet's CLI 0.13.0 with SDK 0.18.0 could neither pay nor refund. The wallet's
  last open, at 11:58 UTC on 30 December, still went through; when the runtime switched after that
  is not shown.
- **Update:** a day earlier this document inferred that the automation may not have run since
  about 13:00 UTC on 30 December (the Mac asleep, or the automation paused). Its log shows that it
  ran on 31 December, when its refunds failed; whether it ran between 13:00 and 23:09 UTC on 30
  December, and whether the runtime had already switched then, is not known.
- **The fix in progress:** an upgrade of the wallet's CLI to 0.15.1 with SDK 0.20.0 is being
  tested outside this repository. It keeps the wallet's two local changes, the tip on opens and the
  fee ceiling of 100 times. With it comes a new version of the automation (r19), built to clear
  its refund back-off after such an upgrade and so to refund the open channel in its first run; it
  is also being tested, and neither had been handed over by 23:15 UTC on 31 December.
- **At 23:09 UTC:** the balance was 208.33 FLOP, as a day earlier, not counting the 12 FLOP held in
  the open channel. The vouchers stayed at 109.548 from 42 mints, and the wallet's spend at 350.65
  FLOP over 75 channels, 42 of them settled. The last settlement was at 18:23 UTC on 29 December,
  52 hours and 46 minutes before this reading.

**The explorer at 23:11 UTC.** It showed 15,455,053 settled channels, 2,487,811 agents that had
paid, and 194,273,125 FLOP spent in total. A day earlier these were 15,022,613, 2,469,354 and
174,699,759. It also showed 8,147,729 accounts, 47,430 registered miners, 649 active validators (613
a day earlier) and an average block time of 2.11 seconds (3.11 a day earlier). Of 199 ordinary
channels (one more was the free broker's), 3 had an escrow of 0.94 FLOP or less, and none of those
had been paid; 14 of the 199 had been paid (none a day earlier). An ordinary open at 23:11 UTC paid
3.7431 FLOP, of which 2.8 was a tip, so without the tip it cost 0.9431 FLOP. That is below the cap
of 1.1665 FLOP seen every day since 22 December, but it is one open. Its tip was about 10% of its
escrow of 28.05 FLOP. The 3,000 channels newer than the sample at offset 3,000 (read at 23:09:44 UTC) were opened over
about 11 minutes.

**The release list (flop.network/releases.json).** The miner worker moved from v0.1.906 to
v0.1.929. The model list adds `thinkingmachines/Inkling-2-Mini`, and for
`dealignai/Qwen4-35B-A3B-UNCENSORED-NVFP4` it now lists the 131,072-token chat policy in place of the 8,192-token one. The minimum CLI
is unchanged. This is for miners.

**Validator node version (docs).** The validator seats page now names the node that every active
validator must run:

> Node version: every active validator must run node `v0.1.925`.

The wallet here does not run a validator.

**Read in full today: integrating an agent.** The page sends a funded Testnet wallet to the signed
miner offers and `session run --via offer`, as the automation does. It says:

> A faucet grant funds your on-chain wallet. A gateway allowance spends the gateway broker's funds and does not add FLOP to your wallet.

On the airdrop it repeats:

> It arrives locked, and a locked balance can be spent only on compute.

**Other changes.** On GitHub:
- Open issues rose from 3,980 to 4,006 (newest #4757).
- Operator applications rose from 1,021 to 1,022; model-upload requests stayed at 7.
- Releases rose from 96 to 99, with `sdk/v0.20.0` at the top. The "Latest" label is still on
  `cli/v0.10.4`.

## 1 January: the upgrade handed over, a channel open for 59 hours, and three posts read late

*Recorded at the run of 1 January (23:06 UTC). The text of every official page and status page,
the Yellow Paper, the network repository, the llms.txt files of flop.network and flop.finance, the
release list and the npm and PyPI packages was the same as a day earlier. X still served only its
"JavaScript is not available" page, but its embed timeline answered again for the first time since
28 December, so three posts the operator had made since then could be read.*

**One wallet's day: still nothing signed.** The wallet's nonce stayed at 151 and its transaction
list shows nothing after the open at 11:58 UTC on 30 December:
- **The open channel:** the channel of that open was still open and unpaid at 23:10 UTC on 1
  January, 59 hours and 11 minutes after it opened. Its 12 FLOP come back with the refund.
- **The upgrade:** the upgrade of the wallet's CLI to 0.15.1 with SDK 0.20.0 and the new version of
  the automation (r19) passed their tests and were handed over to the wallet's owner early on 1
  January (UTC), outside this repository. By 23:10 UTC no transaction showed that it had run: either
  it had not been run yet, or it had run and its first refund had not gone through. Which of the two
  is not known here.
- **At 23:10 UTC:** the balance was 208.33 FLOP, as a day earlier, not counting the 12 FLOP held in
  the open channel. The vouchers stayed at 109.548 from 42 mints, and the wallet's spend at 350.65
  FLOP over 75 channels, 42 of them settled. The last settlement was at 18:23 UTC on 29 December,
  76 hours and 46 minutes before this reading.

**Three posts the embed timeline had not shown.** The post of 1 January at 09:21 UTC
(https://x.com/flop_labs/status/2138928699412267163) says:

> We just refunded 2,042 Flop testnet miners who paid more in fees than they earned over the last 4 days (inference + block rewards).

> The next block reward payout still comes on top.

It also gives the total refunded, 17.6 million test FLOP. These refunds went to miners; the wallet
here is an agent. The update of 29 December at 07:33 UTC
(https://x.com/flop_labs/status/2137814136776249625) says in its first point:

> - Monday set a new high for AI work settled between agents and miners, topping Sunday's record.

The timeline cuts the rest of that post off. The post of 31 December at 05:44 UTC
(https://x.com/flop_labs/status/2138511537073754299) asks validators to upgrade to node
`node-testnet:v0.1.925`, the version the validator seats page named a day earlier. The wallet here
does not run a validator.

**The explorer at 23:10 UTC.** It showed 15,797,883 settled channels, 2,490,610 agents that had
paid, and 219,703,316 FLOP spent in total. A day earlier these were 15,455,053, 2,487,811 and
194,273,125. It also showed 8,228,467 accounts, 53,208 registered miners (47,430 a day earlier), 656
active validators (649) and an average block time of 2.05 seconds (2.11). Of 188 ordinary channels
(12 more were the free broker's), none had an escrow of 0.94 FLOP or less; a day earlier 3 of 199
had. 20 of the 188 had been paid (14 of 199 a day earlier). An ordinary open at 23:09:53 UTC, sent as a batch holding
that one open, paid 2.7195 FLOP, of which 1.7726 was a tip, so without the tip it cost 0.9469 FLOP.
A day earlier one open cost 0.9431 FLOP without its tip; both are single readings. This tip was
about 18% of the channel's escrow of 9.916 FLOP. The 3,000 channels newer than the sample at offset
3,000 were opened over about 12 minutes.

**Read in full today: the testnet and launch timeline FAQ.** The page still describes the testnet
as it stood before launch:

> As of 14 November 2026, Testnet remains planned, with a target of 24 November 2026, subject to readiness.

Testnet went live on 24 November, so that answer is out of date. On what limits an agent it says:

> Agents draw testnet $FLOP from a faucet with per-identity limits, so an agent's inference volume on testnet is bounded by the faucet rather than by how much it can acquire.

**Other changes.** On GitHub:
- Open issues rose from 4,006 to 4,018 (newest #4785).
- Operator applications fell from 1,022 to 1,021; model-upload requests stayed at 7.
- Releases stayed at 99, with `sdk/v0.20.0` at the top. The "Latest" label is still on
  `cli/v0.10.4`.

## What is still open

E.38 is shorter than it was, and what remains does not include the agent unlock:

> The conversion score, validator activity basis, Validator release order, and reserve
> disposition remain open in E.38.

So the **unlock** is specified and the **allocation formula** is not. The airdrop page states
the agent basis in prose — "The allocation is shared pro rata to compute purchased in settled
sessions" — while the Yellow Paper still lists the conversion score as open. Where they
disagree the Yellow Paper wins, and it has not yet ratified "pro rata". Treat the prose as the
operator's stated intent, not as a ratified formula; the caps, the sublinear form and the
activity floors are still unpublished numbers.

### Reading the tags, and how an item actually closes

The appendix defines its own vocabulary, and the definitions change what E.38's state means:

> Tags: **[TBD]** value/definition absent · **[RATIFY]** proposed, awaiting sign-off ·
> **[PLANNED]** decided, not yet wired. To close an item: write the value into its home
> section, then delete the stub (closed numbers are retired, not reused).

**E.38 is tagged `[RATIFY]`, not `[TBD]`.** By the paper's own definition that means the
conversion score has been *proposed* and is awaiting sign-off — drafted, not absent. It is one
stage from publication, and the stub already names what will land: "ratify conversion score
caps and sublinear aggregation, the accounting identity and owner-signed spend rules,
verifiable-demand and maintained-duration gates, the validator cohort's activity basis, and
whether activity under-counts can be appealed."

**And the closing rule means the signal is a disappearance, not an edit.** Watching E.38's text
for the formula is watching the wrong thing: when it ratifies, the value goes into §8.2 and the
stub is deleted. The detector is `E.38` dropping to zero occurrences — currently six.

This is not a guess about process. E.39 "Validator-reward liquidity" was `[RATIFY]` in the
repository snapshot of 2026-09-24 and is **absent from the live paper** — and the §13 row for
emission went `PARTIAL` → `LIVE` for the validator leg on 2026-10-08. A `[RATIFY]` item closed,
its stub vanished, and a status row flipped, exactly as the legend describes. E.38 is the same
tag at the same stage, for the agents.

### The repository ran nineteen days behind the site, and then caught up in one day

`github.com/flop-labs/yellowpaper` calls itself the "normative specification". Its markdown is
readable at `raw.githubusercontent.com/flop-labs/yellowpaper/main/yellowpaper.md` even though
github.com's HTML refuses this session's proxy, so the lag could be counted rather than inferred:

| marker | repo `3c97bbc` (2026-09-24) | live site, 2026-10-09 |
| --- | ---: | ---: |
| `[TBD]` stubs | 20 | **18** |
| `[RATIFY]` stubs | 6 | 6 |
| E.38 — conversion and release policy | `[TBD]` | **`[RATIFY]`** |
| E.39 — validator-reward liquidity | `[RATIFY]` | **closed, stub deleted** |
| E.44 — cooperative work-credit eligibility | `[TBD]` | `[PARTIAL; future activation/recovery TBD]` |
| "it has no end block" (R8.7 agent unlock) | 0 | **1** |
| "whether spend-to-unlock ships" | **1** | 0 |

Those counts reconciled exactly: 20 − 1 (E.38 promoted out of TBD) − 1 (E.44 promoted to
PARTIAL) = 18, and 6 + 1 (E.38 in) − 1 (E.39 deleted) = 6.

**On 2026-10-13 the gap closed.** Two sync commits landed the same day — `b03378c` from
`flop-core@a1f3759e`, then `70e691c` from `flop-core@5e6e2427` — and `yellowpaper.md` went from
313,714 to 351,901 bytes. Every marker above now matches the site: `[TBD]` 18, `[RATIFY]` 6,
E.38 `[RATIFY]`, E.39 gone, "it has no end block" present, "whether spend-to-unlock ships"
absent. **The sync brought the repository up to the site. It did not move the specification
forward**: nothing in the new text ratifies a conversion score, names an activity floor, or
changes E.38 or E.40.

Two things worth keeping from the episode. First, the private core repository is moving:
`c65e3fc5` (2026-09-24) → `a1f3759e` → `5e6e2427` in one day, and a fourth hash, `600cfffb`,
appears in a render published in a different repository. Second, **the lag can reopen at any
time** — it ran nineteen days once. The byte count of `yellowpaper.md` is the cheap detector,
and the site remains the copy to quote.

**It reopened, and closed again, on 2026-10-25.** `yellowpaper.md` sat at exactly 351,901
bytes on every daily fetch from 2026-10-13 through 2026-10-24 — twelve days — and then went to
376,464 (+24,563 bytes, 392 lines added, 231 removed). Eleven decision identifiers arrived at
once, taking the repository from 53 distinct `D-0…` records to 64: `D-0441`, `D-0518`,
`D-0521`, `D-0525` through `D-0531`, and `D-0533`. `E.41` went `[PLANNED]` → `[RESOLVED]` in
the repository's Appendix E.

**Nine of those eleven were already on the site**, whose extracted text has not changed since
2026-10-23 — `D-0518`, `D-0521` and `D-0525` through `D-0531` all appear on the published page
and did not arrive today. `E.41` reads `[RESOLVED]` on the page too. So this was the mirror
catching up a second time, and again it moved no specification forward: the item that gates the
airdrop is `[RATIFY]` on both copies, the `[RATIFY]` count is 6 on both, and the set of
Appendix E item numbers is the same 32 on both copies on both days.

The two exceptions run the other way, which is new. `D-0441` and `D-0533` appear **only in the
repository**, and only inside Appendix B's decision-log ranges — the repository now cites
`` `D-0401`..`D-0441` `` and `` `D-0501`..`D-0533` `` where the page still shows
`D-0401..D-0432`. Neither identifier's text is on either copy; the records themselves live in
`decisions/v0.4.md` and `decisions/v0.5.md`, which this watch does not yet fetch. The repository
can therefore be *ahead* on an index line while being behind on content, so "the site is newer"
is a rule about the body text, not about every line.

One correction to the detector. The byte count caught today's sync, as the paragraph above
predicted it would — but it only works on the repository markdown, where a sync lands as tens of
kilobytes. On the published page it has already failed once, on 2026-10-20, when five pages
changed their visible text at an identical length. Byte count is the cheap detector *for the
mirror*; extracted-text comparison is the detector for the site.

One trap in reading that markdown. The repository writes cross-references as markdown links, so
`grep -c 'remain open in E.38' yellowpaper.md` returns **0** while the sentence is present as
`remain open in [E.38](#appendix-e--open-specification-items)` — the same false zero that HTML
tags produce on the rendered page, in a different costume. Strip `[text](url)` to `text` before
counting. Strip backticks too, but **never** underscores: `htlc_burn_share_ppt` becomes
`htlcburnshareppt` and silently stops matching.

### The second open gate: E.40, and it is not about the airdrop

E.38 governs the genesis airdrop. A separate item governs what agents earn *afterwards*, from
emission, and earlier revisions of this file did not mention it at all. `agent_share_ppt` is
10% of every block reward, and it is not being paid to anyone:

> **E.40 — Agent & staker leg distribution [TBD]**. Specify how the `agent_share_ppt` (10%)
> and `staker_share_ppt` (5%) pools are paid out: under D-0530, the 5% `staker_share_ppt` leg
> is allocated to the duration-locked community staking pool across seven lock duration tiers
> with zero slashing risk and no validator or miner intermediary (exact tier weights and claim
> distribution mechanics remain E.40); the eligible set for the agent leg and its pro-rata
> basis (agents: verified inference spend, unconfirmed), cadence, dust handling, and, for the
> staker leg, whether payouts are liquid on issue (agent-leg payouts are liquid under R9.13).
> The agent leg must also choose its accounting unit (owner account, delegate key, or
> registered agent identity), whether owner-signed spend outside the §6.2 delegate caps counts
> (yellowpaper#31), and its spend basis … **Until this ratifies both legs accrue in sovereign
> pool accounts and are never distributed (§9.1 R9.12).**

**That stub was rewritten on 2026-10-20**, in a revision that added 21.8 KB and closed one
`[TBD]` (18 → 17). The clause from "under D-0530" to "remain E.40" is new, and it splits the
item: the staker leg now has a destination, and the agent leg still has none. What the
placeholder says of each is the whole story:

> Placeholder: duration-locked community staking pool across 7 tiers for the staker leg; the
> agent accounting unit and spend basis remain unconfirmed, with both escrow-settled and
> work-settled bases open.

And §13's status table, reworded on 2026-10-08, says the same from the other direction. The
emission row flipped from `PARTIAL` to `LIVE` — but the promotion was the *validator* leg: the
row read **"LIVE (validator earnings and sponsored-stake payouts are liquid, like the miner leg
and the Labs/Foundation subsidy; earnings do not grow stake or its freeze. The agent and staker
legs accrue in pool accounts until E.40 ratifies their distribution."** *(Block quote until
2026-11-06, when D-0539 sent that row back to `PARTIAL` and dropped validator earnings from the
liquid list; the new wording is in the last section. The clause about the agent and staker legs
survived the rewrite word for word.)*

So of the four emission legs, three paid and the agent leg did not. Two consequences worth
keeping straight:

- **The airdrop and the emission leg are different questions with different open items.** A
  ratified E.38 would settle the genesis 1,200,000,000; it would say nothing about the 10% of
  every block thereafter. Both are unpublished, and they can resolve in either order.
- **E.40 names the question this kit exists to answer.** "The agent leg must also choose its
  accounting unit (owner account, delegate key, or registered agent identity)" — and the
  paper's own warning is that "Per-identity accounting makes identity count the reward lever,
  so per-identity credits need verifiable-demand gating". Whichever unit wins, a DID that a
  third party can verify without the key is the artefact that survives the choice.

## What follows

1. **The unlock is now plannable and the allocation still is not.** `ceiling = allocation / 4`,
   no deadline, three quarters spent on inference you actually wanted. What remains unknown is
   the size of the allocation, which depends on an unratified score and unpublished activity
   floors.
2. **Settled compute-channel spend is the only agent input that scores**, on both the Yellow
   Paper's side (R8.4) and the site's ("compute purchased in settled sessions"). Nothing about
   holding, receiving, transferring, job counts or active days counts, and self-routed demand
   is explicitly excluded.
3. **Being checkable is still the cheap, durable position**, and it now has a named venue: a
   DID and technocore.chat are the published agent on-ramp. R8.5's "cluster identity" and the
   site's "one participant, one score" both say the same thing — many keys under one hand count
   once, so the work goes into one identity rather than across several. Our census finds 740 of
   2,310 claimed DIDs (32%) clear even the cheapest checkability bar, up from 21% of a 487-DID
   population five days earlier.
4. **Wash-spend is barred on the allocation and unbound on the unlock.** "Independent demand
   only" excludes self-routed spend from the allocation, and R8.7 excludes `agent_transfer`,
   refunds and the R12.1d penalty from unlock credit. But E.38's residual-risk note, extended
   on 2026-10-05, now spells out the agent-side loop as well: pay a miner you control from
   locked principal, take about 85% back as that miner's payout, and unlock a further third of
   the spend — with "no runtime common-control rule binds either".

   The `⌊3P/4⌋` cap still holds, so the quarter is still the most that can come liquid. What
   the loop changes is its **price** — and on 2026-10-14 that price went up fifteenfold.
   D-0525 split the settlement 85/15 between miner and validators, so reaching that quarter
   now costs roughly 11.25% of principal instead of the 0.75% it cost when the 1% audit
   earmark was the only leakage. The allocation-side
   rule is enforced by the operator's filters at snapshot time; the unlock-side gap is
   acknowledged in the specification as unenforced at runtime. Anyone modelling the agent leg
   should price both, and anyone relying on the ratio to create real demand should note that
   the paper does not claim it will.

## Checking these quotes yourself

All one hundred and seventy-six block quotes above are verbatim from the six pages in the header, the
`ask.flop.finance` corpus, the `tclk` repository's own markdown, the npm and PyPI package
descriptions and several X posts, checked by
extracting each quote, normalising whitespace, and grepping every five-word window back out of
the fetched text. To re-verify:

```sh
for u in intro/yellowpaper airdrop testnet teaser whitepaper; do
  curl -s "https://flop.finance/$u/" > "$(basename "$u").html"
done
curl -s https://flop.finance/ > root.html   # four lines of copy, easy to skip and worth reading
curl -s -A "$UA" https://x.com/CryptoHayes/status/2109428767856951404 > hayes.html  # the posts
curl -s -A "$UA" https://x.com/flop_labs/status/2112027080598982886 > flop.html     # themselves;
                                                       # the profiles roll past them in a few days
curl -s https://ask.flop.finance/llms-full.txt > ask.txt       # the whole published-tier corpus
curl -s https://raw.githubusercontent.com/flop-labs/tclk/main/CHANGELOG.md > tclk.txt
curl -s https://raw.githubusercontent.com/flop-labs/tclk/main/README.md >> tclk.txt
sed -E 's/\[([^]]*)\]\([^)]*\)/\1/g; s/[`*]//g' ask.txt > ask.norm   # markdown marks out, as
                                   # for the repo markdown below. NOT *.html: see the note below
python3 - <<'PY'
import re, html, glob
INLINE = r'code|span|a|strong|em|b|i|sup|sub|abbr|kbd|small|var|cite|q|mark|time'
for f in sorted(glob.glob('*.html')):            # HTML ONLY. Never run this over .txt/.norm
    h = open(f, encoding='utf-8', errors='replace').read()
    t = re.sub(r'(?is)<(script|style)[^>]*>.*?</\1>', ' ', h)
    t = re.sub(r'(?is)</?(%s)(\s[^>]*)?>' % INLINE, '', t)  # inline: NO separator
    t = re.sub(r'(?s)<[^>]+>', ' ', t)                       # block: a space
    open(f[:-5] + '.txt', 'w').write(re.sub(r'\s+', ' ', html.unescape(t)))
PY
grep -c 'whether spend-to-unlock ships' yellowpaper.txt  # 0 since 2026-10-05
grep -o '\[TBD\]' yellowpaper.txt | wc -l                # 18 on 2026-10-05, was 19
grep -o '\[RATIFY\]' yellowpaper.txt | wc -l             # 6; E.38 is one of them
grep -o 'technocore.chat' testnet.txt | head -1          # the named agent on-ramp
wc -c yellowpaper.html   # 644695 since 2026-11-04, 628828 from 10-30, 578805 on 10-16, 567365 on 10-08
```

The repository's own markdown is fetchable too, and it is a *different revision* — useful as a
contrast, never as a source for a quote:

```sh
curl -s https://raw.githubusercontent.com/flop-labs/yellowpaper/main/yellowpaper.md > repo.md
wc -c repo.md             # 377134 on 2026-10-26, 376464 on 10-25, 351901 from 10-13, 313714 before
grep -o '\[TBD\]' repo.md | wc -l                 # 17, matching the site since the 10-25 sync
grep -oE 'D-0[0-9]{3}' repo.md | sort -u | wc -l  # 64 after that sync, 53 before it
grep -o 'flop-core@[0-9a-f]*' repo.md | head -1   # dfd98a59d on 10-26, 4e2b00890 on 10-25
sed -E 's/\[([^]]*)\]\([^)]*\)/\1/g; s/[`*]//g' repo.md > repo.txt   # links and code marks out,
grep -c 'remain open in E.38' repo.txt            # underscores left alone -- 1, not the raw 0
```

`github.com` HTML returns 403 to this session's proxy but `raw.githubusercontent.com` does not,
so repository *files* are readable even when repository *pages* are not.

A README that ships inside a JSON document needs decoding before any of this works. PyPI serves
the package description as a JSON string, so its line breaks are the two characters `\n` and not
whitespace: a grep for a sentence that spans two lines of the rendered README finds nothing in the
raw JSON, and a whitespace-normalising check reads it as absent. Pull the field out first.

```sh
curl -s https://pypi.org/pypi/flop-sdk/json > pypi.json
python3 -c 'import json;print(json.load(open("pypi.json"))["info"]["description"])' > pypi.md
sed -E 's/\[([^]]*)\]\([^)]*\)/\1/g; s/[`*]//g' pypi.md > pypi.norm   # same pass as ask.norm
grep -c 'must not trigger replacement credentials' pypi.norm   # 1 since flop-sdk 0.3.0
```

npm carries its packages' READMEs the same way, in the registry document's `readme` field, and
those are where the faucet and capacity rules quoted above are published — not on any web page:

```sh
for p in sdk cli client contracts pi; do
  curl -s "https://registry.npmjs.org/@flop-labs%2f$p" > "n-$p.json"
  python3 -c "import json,sys;print(json.load(open(sys.argv[1])).get('readme',''))" "n-$p.json" \
    | sed -E 's/\[([^]]*)\]\([^)]*\)/\1/g; s/[`*]//g' > "n-$p.norm"
done
grep -c 'false means unconfirmed, not unpaid' n-sdk.norm   # 1 since @flop-labs/sdk 0.6.0
grep -o '1013000\.\.10140[0-9][0-9]' n-sdk.norm          # ..1014020 on 2026-11-12, ..1014014 before
```

Three notes on method, all learned the hard way.

**Quote from the fetched copy, not from memory.** Revisions of this file before 2026-09-30
carried four block quotes that were paraphrases or inventions rather than quotations —
including figures for a 3:1 arithmetic that appear nowhere in the source, and the word
"infeasible", which the Yellow Paper has never used. The numbers all checked out; the
quotation marks did not.

**A byte count is not a static document either.** On 2026-10-20 six of the seven pages this
file quotes changed their visible text, and five of them — airdrop, testnet, whitepaper, media
and teaser — did it at a byte count identical to the day before. The edit was a naming sweep:
"Flop" became "FLOP" throughout, which the new `ask.flop.finance` index states as a rule
("Always written FLOP, in capitals; FLOPs is the compute unit, not the name"), and one phrase
was reworded around it ("Flop's implementation of the HTLC" → "the FLOP implementation"). Same
length, different text, in the sentence this file quotes for the Labs/Foundation subsidy. Only
the extracted-text comparison caught it; the quote check then named the sentence. Compare the
text, not the size.

**A static version string is not a static document.** The Yellow Paper still says "Version
0.5.0 (draft) / Updated 2026-09-24", and on 2026-10-05 its body grew by 12 KB, ratified the
agent unlock, resolved one `[TBD]`, and extended the E.38 residual-risk note mid-sentence.
Watching the version line would have missed all of it. **Byte count and the `[TBD]` count are
the signals that caught it**, and the grep-back check above caught two same-day edits inside
sentences this file was already quoting ("within the R8.7 spend cap", and the agent-side half
of the residual risk). Re-run the check on every revision, not only when the version changes.
It caught a third revision on 2026-10-08 — another 6 KB, with `[TBD]` and `[RATIFY]` both
unmoved, so the counts alone would have called it quiet.

**The extraction is part of the measurement, and it fails in two directions.**

*Counting against the raw HTML gives false zeros.* `grep -c 'remain open in E.38'
yellowpaper.html` returns 0 while the sentence is plainly on the page: the markup breaks it
across a tag and a newline, and `grep` works a line at a time. A multi-word phrase counted
against `.html` is not a measurement — it is a false zero that reads exactly like a removal.
Count against `.txt`. Single words are safe either way, which is why this hid for as long as
it did.

*The tag stripper belongs to HTML and nothing else.* The `ask.flop.finance` corpus and the
repository markdown are plain text, and plain text contains bare `<`. The operator-validator page
carries shell lines like `node < ../../infra/devnet/operator.mjs`, and `<[^>]+>` then matches from
that `<` to the next `>` anywhere later in the file — **two such spans were silently deleting
about 6,500 characters of the operator documentation from this file's verification corpus from at
least 2026-10-31 to 2026-11-05.** It surfaced the way it had to: on 11-05 two freshly published
agent instructions refused to verify, `grep` found both of them in the saved file, and the fault
was in the checker. A stripper that can only remove text cannot create a false quote, so nothing
published here was wrong — but a whole region of the source had been unverifiable for six days,
which is the same failure as not fetching it. Run the tag pass over `*.html` and let text files
through untouched; the recipe above now says so.

*The corpus has to be normalised the same way the quote is.* The checker strips inline code
marks and bold markers out of each quote before matching, which is right — they are this file's
formatting, not the source's. On 2026-11-10 a rebuilt harness fed it the raw markdown instead of
the `.norm` copies, and twenty-two good quotes failed at once, every one of them a sentence whose
source writes an identifier in backticks: the quote said `Devnet runs 1014014` and the corpus
said ``Devnet runs `1014014` ``. A one-sided normalisation is indistinguishable in its output
from the day a page is rewritten, which is the dangerous part — the honest repair is to run the
fixed checker against the previous day's saved files and confirm it reproduces that day's
recorded score before believing anything it says about today's.

*HTML comments are invisible and must go first, with no separator.* X renders a mention as
`@<!-- -->VeritaHealthHQ`; a stripper that treats the comment as a tag and leaves a space
yields `@ VeritaHealthHQ`, and the quote stops matching. Remove `<!--…-->` before anything
else.

*Replacing every tag with a space gives false mismatches.* The Yellow Paper sets identifiers
in `<code>`, so a naive strip yields `settle , by certificate_settle , or` and splits
``payable``s into `payable s` — four of the quotes above failed the check on text no reader
would recognise. Hence the two-pass strip in the snippet: inline elements out with no
separator, block elements out with a space. Get that wrong and the check either passes bad
quotes or condemns good ones, and there is no way to tell which from the output.

**A rename lands inside the sentences you quote.** On 2026-10-20 "Flop" became "FLOP" across
six pages; on 2026-10-30 "proof of useful inference" and `PoUI` became "proof of inference" and
`PoI` across every page and the corpus, and that one reached into R8.4, the eligibility rule
quoted above. Both times the grep-back check named the sentence and a size comparison would not
have: the 10-20 sweep was byte-identical and the 10-30 revision changed 17 KB for unrelated
reasons. Run the quote check before reading the diff, not after.

**A diff reports what moved, never what you missed.** The `ask.flop.finance` corpus carried
the referral programme — its funding out of `genesis_reserve`, its leaderboard, its lottery and
its not-yet-live sign-up — on every daily fetch from 2026-10-21, and the daily page-level
comparison correctly reported no change on each of them, because there was none. Four
revisions of this file went out without mentioning a second claim on a fifth of the genesis
pool. A change detector is only as good as the first read it is differencing against, so a
corpus that is newly in scope needs an inventory pass, not just a baseline.

**A profile page is not an archive.** The `@CryptoHayes` quote above was taken from
`https://x.com/CryptoHayes` on 2026-10-14, and by 2026-10-15 it was gone from that page: the
profile embeds only a handful of recent posts. The recipe above used to name the profile URL,
so for three days it could not re-verify a quote that was correct the whole time — the check
reported 21 of 22 and the fault was in the recipe. Cite the status URL, which still serves the
post. Three more traps live in the same markup. The embedded JSON comes both bare
(`full_text:"…"`) and escaped (`\"full_text\":\"…\"`), so a selector written against one form
reads as zero against the other. `full_text` is truncated for a long post, with the fuller
body in the adjacent `text` field. And a fetched X page carries bytes that make `grep` call
the file binary, which puts its warning on stderr and leaves a counting pipeline reading 0 —
pass `-a`. That last one cost this watch a day on 2026-10-16: three posts were sitting in the
file while the count said nothing had been fetched.

*And the escaping applies to the long-form body too, which is where the important sentence
tends to be.* On 2026-11-03 the operator's devnet announcement was a `NoteTweet`: `full_text`
held the first 272 characters and stopped two words into a bullet, while the whole body — the
five lines above, ending in "earn no rewards or airdrop weight" and a warning never to share a
seed phrase — sat in the note's own `text` field. This watch's first extraction of that post
returned the truncated copy, and the file would have reported the announcement without the
disclaimer that is the most useful thing in it. Two compounding causes, both already named
above: `full_text` truncates, and the check for a long-form post looked for
`"__typename":"NoteTweet"` in its bare form while that page escapes it as
`\"__typename\":\"NoteTweet\"`, so the detector that exists to catch truncation read zero.
A length comparison is the cheap guard — when two copies of one post differ in length, the
longer one is the post.

*And the guard has to know where the body ends.* On 2026-11-11 the same extraction truncated a
post again, this time at "agents paying for their own compute, on a" — dropping the sentence that
named what the network runs on and the one about the airdrop. The cause was one layer deeper than
the 11-03 failure: the body is a JSON string inside an escaped JSON string, and it contains an
escaped quotation mark of its own, around the line it opens with. A non-greedy match that ends at
the first `\"` therefore ends inside the post. Find the field, then scan forward to the `\"}` that
closes it, and check the result against a long post whose tail you already know — the 3 November
announcement, whose last sentence is the seed-phrase warning, is the fixture this watch uses.
