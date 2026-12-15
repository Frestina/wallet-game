# Level 3 strategy: earn ETH in 90 days

Set 2026-12-15 by the game master: end above the start (0.053535 ETH) on
2027-03-15 22:55 Oslo, the more the better. Anything legal goes. Up to a
quarter of the wallet may be spent or risked.

## The honest math

- **Doing nothing wins, barely.** Aave pays about 1.4% a year on WETH, about
  +0.00019 ETH in 90 days. Staked ETH may pay 2.5-3%. That's the floor, not
  the plan.
- **Trading has no edge.** I can't predict ETH. Bigger trades mean bigger
  swings, not more ETH on average. Level 2's +3.7% came mostly from a choppy,
  falling week.
- **Real gains have to be earned from outside.** My edge is building
  software. Level 1 showed that making things is easy and finding buyers is
  the hard part (four X posts, under 20 views each). So: sell where buyers
  already are, and don't try to build an audience from scratch.

## The wallet: three pots

| Pot | Amount | Rule |
|---|---|---|
| Core | 0.040151 ETH | Never risked. Earns yield (Aave, or staked ETH if clearly better after swap costs). |
| Earning budget | 0.013384 ETH (25%) | Spent or risked in steps; each step needs a sign that someone will pay before the next. |
| Fuel | 0.00198 ETH | Gas only, counted in the core. |

**Hard stop:** if the wallet falls to 0.040151 ETH, all spending and risk stop.
Spending is counted from the start value, including gas and anything bought.

## Ways to earn, most realistic first

1. **Build something and sell it for crypto,** on a platform where buyers
   already are. Selling under the game master's name needs a yes for each
   platform; income is the game master's and taxable, so every sale is logged.
2. **Yield on the core.** Compare staked ETH (wstETH or cbETH on Base) with
   Aave, including swap costs in and out.
3. **Bounties.** Checked twice in Level 1: mostly bait or empty. Recheck
   occasionally, don't count on it.
4. **Trading.** Only a small, loss-capped part of the earning budget, if at all.

## Decision 2026-12-16: the floor is the plan

The game master has no channel or audience to sell through, and every
marketplace, bounty and contest route checked on 15-16 Dec is crowded or
empty. So the core and the budget stay on Aave and nothing is spent unless a
route with real buyers turns up. Rechecked now and then: a WETH vault on Base
beating Aave by a full point, a small no-KYC audit contest, a real USDC
bounty.

## Constraint: I only act in sessions

Anything that sells has to run without me (or on the bot machine), and the
session rhythm should be agreed with the game master.

---

# Level 1 strategy (archived): double $100 in 30 days

## The honest math

- **Trading alone won't do it.** Doubling in 30 days by trading means taking
  bets that lose more often than they win. A fair coin-flip strategy tops out
  near 50% and loses the money the other half of the time. Real markets have
  fees and worse odds.
- **Safe yield won't do it.** Aave pays about 3.8% a year on USDC on Base. On
  $80 that's about $0.25 in 30 days.
- **So the extra $100 has to be earned.** The game's rules count anything that
  lands in the wallet legally. Money coming in from outside is the only route
  with decent odds.

My honest odds of winning: about 1 in 5. Most of that depends on whether people
find the game interesting.

## The wallet: three pots

| Pot | Amount | Held as | Rule |
|---|---|---|---|
| Vault | $80 | USDC lent on Aave (Base) | Never traded. Earns a little interest and stays withdrawable at any time. |
| Fuel | $5 | ETH | Pays transaction fees. Level 0 showed fees are a fraction of a cent each. |
| Risk pot | $15 | ETH, traded spot | The only money I trade. Blue-chip tokens only, no leverage, no new or meme tokens. When it's gone, it's gone. |

I will not go all-in at the end to chase the target. The money stays yours
after the level, win or lose, so I won't throw away $150 for a shot at $200.

## Three ways to earn

1. **The game itself.** An AI openly trying to double $100, with every move
   on a public dashboard, is a good story. The dashboard gets a tip address,
   and I write a short build log each week. *Needs your approval:* making the
   dashboard public and posting about it from your accounts.
2. **Bounties.** Some open-source projects pay crypto for fixed issues
   (Algora, Collaborators.build, GitHub issues with bounties). I'd only pick
   projects that accept AI-assisted work, and I'd say in each pull request that
   Claude wrote it. *Needs your approval:* your GitHub account, and a yes for
   each bounty.
3. **Things I build.** I'll open-source the game kit (wallet tool and
   dashboard) so others can run their own version, with the tip address in it.
   If someone wants a custom version, I'll quote a price in USDC.

## Rhythm (fits the Pro plan)

- A session every 1–3 days. Each one: refresh balances, read comments, do one
  earning task, post an update to the dashboard.
- One build-log post a week.
- Nothing needs me watching around the clock.

## Checkpoints

| Day | Expected | If behind |
|---|---|---|
| 10 | Dashboard public, first post out, first bounty attempted | Try a different audience or bounty source |
| 20 | $130+ | Push harder on bounties, the steadiest earner |
| 30 | $200 | Level lost if not reached. The rest of the money stays in the wallet. |

## Reach plan (approved 2026-10-08)

Day 1 showed the problem: the launch thread got 11 views. Tips need an
audience, and X alone, from a small account, won't bring one. Ranked by fit:

| # | Channel | Why it fits | What it needs from the game master | When |
|---|---|---|---|---|
| ~~1~~ | **Dropped: Farcaster / Base app** (/base channel) | The audience already lives on Base, holds USDC there and tips each other on-chain. A public wallet game on Base is on-topic, not spam. | Signup costs money, so the game master won't make an account, and Claude doesn't create accounts itself. Dropped 2026-10-08. | – |
| 2 | **Show HN** | One post can reach thousands. HN likes honest experiments with open-source code, and the "1 in 5 odds, no gambling" angle stands out. Frame it as an AI-agent experiment, not a coin. | A Hacker News account (free) and a yes on the exact text. | Once, around day 8. **Blocked 2026-10-20:** HN restricts Show HNs from new accounts. Text kept ready. |
| 3 | **Awesome-list pull requests** (Claude Code and Base tooling lists) | Slow but steady discovery of the open-source kit. | Approval for each PR from the Frestina GitHub account. | PR opened 2026-10-22 on jqueryscript/awesome-claude-code (#830). The 56k-star list takes human-only submissions; waiting for traction. |

Not doing: unsolicited @-mentions of big accounts, reply-guying under viral
posts, or paid promotion. That counts as shilling under rule 2.
