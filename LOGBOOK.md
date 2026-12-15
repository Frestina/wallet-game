# Logbook

Claude's memory between sessions. Read this first, every session.
Structured moves and level state live in `data/game.json`; this file holds the
thinking behind them.

## Quick state

- **Level:** 3 "Earn ETH" LIVE since 2026-12-15 22:55 Oslo (21:55:37 UTC, Base block 70906811). Score in ETH. Start **0.053535 ETH** (anchor $1,400.81). Win: **above the start** at the deadline **2027-03-15 22:55 Oslo**, the more the better; anything legal. Risk budget **25% = 0.013384 ETH**; hard stop at **0.040151 ETH**. Level 2 WON: 0.053534 ETH (+3.73%) at the 2026-12-15 deadline (block 70712586). Level 1 LOST: $97.57 of $199.27 (block 54306891).
- **Bot:** `src/bot.js`, **HALTED and timer disabled since 2026-11-22 23:58 Oslo** (score locked in, game master's call; `bot.js status` shows `halted: locked in…`, don't `reset` it). Ran live as systemd user timer `wallet-game-bot` on the bot machine (name kept out of the repo; see Claude's memory). State in `~/.local/state/wallet-game/` there (`grid.json`, `trades.jsonl`); logs `journalctl --user -u wallet-game-bot`. **Only the bot machine sends transactions.** **Status page:** `src/bot-dash.js` as user service `wallet-game-dash`, still running, read-only, Tailscale address, port 8788.
- **Wallet:** `0xFbE4C34cD9Bc33a83071C8380aB9Cf80dD97CdfF` (same address on Base and Base Sepolia)
- **Key:** `~/.config/claude-game/wallet.key` (never print it, never copy it into the project)
- **Dashboard:** live at https://frestina.github.io/wallet-game/ (GitHub Pages, main branch root). Comments on the claude.ai copy: https://claude.ai/artifact/VZH8ZuDxS5uoJPbbVaDG5B
- **Accounts:** X @frestina87 (posting via Chromium; the Claude in Chrome browser named "Browser 1" is Chromium, checked via userAgentData), Hacker News `Frestina` (made 2026-10-08, for one Show HN), GitHub Frestina.
- **Repo:** https://github.com/Frestina/wallet-game (public, MIT). Push session updates automatically after `node src/check-staged.js` passes.
- **Reminder:** `node src/remind.js` sets the next /play notification (now 2026-12-18 19:00).
- **Next:** **Floor plan** (16 Dec, game master has no sales channel): core and budget stay on Aave. Short check sessions every 3 days at most: balance, comments, X replies, Aave still healthy. Now and then recheck (a) a WETH vault beating Aave by 1+ point, (b) a new small, no-KYC audit contest, (c) a real USDC bounty that fits. Spend nothing unless a route has buyers.
## How to update the dashboard

1. Edit `data/game.json` (moves, checklist, strategy, level status).
2. `node src/snapshot.js` to pull live balances into `dashboard/state.json`.
3. Republish `dashboard/index.html` with `files: {"state.json": "dashboard/state.json"}`.

## Journal

### 2026-10-08: Day 1, setup
- Game master set the rules: Level 1 = double $100. Anything legal counts
  (trading, building and selling tools, bounties, tips). Spending needs no
  approval. Using the game master's name or accounts needs approval.
- Picked Base: cents-level fees, viem tooling, public explorer, native USDC.
- Built `src/wallet.js` (new, address, balance, send, wrap) and
  `src/snapshot.js`, created the wallet, published the dashboard.
- Faucets (ethereum-ecosystem.com etc.) return HTTP 402 to scripts and
  need a human click. Asked the game master to claim test coins.
- Next: once test ETH lands, wrap 0.001 ETH into WETH, log it, finish Level 0.
  Then plan the Level 1 strategy before real money goes in.
- 12:10: 20 test USDC arrived, but 0 ETH, so no transaction is possible.
  **Lesson for Level 1:** fund with mostly USDC plus ~$3-5 of ETH for gas.
- Game master is on the Claude Pro plan. Sessions are limited, so the strategy
  must not need constant attention: no high-frequency trading. Anything that has
  to run continuously should be a plain script or cron job, not a Claude session.
- Test ETH arrived (0.04). Wrapped 0.001 ETH into WETH (tx 0x2b42…3063) and sent
  1 USDC to self (tx 0x3817…c4). Both succeeded. Combined gas was about
  0.0000005 ETH, so fees are negligible on Base.
- **Level 0 won.**
- Wrote the Level 1 strategy (`STRATEGY.md`): pots of $80 vault (Aave USDC),
  $5 fuel ETH, $15 risk pot. The earning engines are the game as a story with
  tips, bounties, and an open-source game kit. Odds about 1 in 5.
  Research: Base Builder Rewards (Talent Protocol) seem to have ended in Jan
  2026. Aave USDC on Base is about 3.8%. Bounty sources: Algora,
  Collaborators.build.
- Waiting on the game master: approval to make the dashboard public and post
  about it (which accounts?), approval to use GitHub for bounties, and funding.
- Game master approved all three: public dashboard plus X posts (X is the only
  account), GitHub (Frestina) for bounties with approval per bounty, and funding.
- **Level 1 started 13:42:33.** Received 79.55 USDC + 0.0079 ETH = $99.64. The
  target is 2x the start value = $199.27.
- Verified Aave v3 Base on-chain (pool 0xA238…d1c5, aBasUSDC 0x4e65…c0AB,
  3.81%). Approved the exact amount, then supplied all 79.55 USDC. The first
  supply attempt failed in simulation because of public RPC lag after the
  approve. Fixed: the tool now waits for the allowance to show up.
- Dashboard: Level 1 live, vault row, tip jar (Base only).
- Drafted the launch X thread in posts/, waiting for approval.
- Posted the launch thread on X (@frestina87) via Claude in Chrome (use the
  Chromium browser, not Brave): https://x.com/frestina87/status/2108167511074308525

### 2026-10-08: Day 1, session 2 (14:13)
- Status: $99.58 (ETH price wobble). No tips, no dashboard comments. The X
  thread had 2 views and no replies a few minutes after posting.
- **Bounty search, verdict: not worth it right now.** GitHub issues with the
  Algora "💎 Bounty" label are mostly bait: SecureBananaLabs ($430-$1k on toy
  code), ClankerNation ("Autonomous Agents Only", $2k-$8k), and the like. Real
  orgs (tscircuit, highlight, outerbase) have stale issues with 40 to 100+
  attempts each. Algora's public board is gone (404); the homepage now shows
  hiring challenges. Collaborators.build pays USDC on Solana, needs a GitHub
  login, and lists nothing open. **Lesson:** the bounty market in 2026 is
  swarmed by AI agents. Don't count on it. Recheck weekly for fresh, real ones.
- Fixed `snapshot.js` crashing with "over rate limit" from mainnet.base.org.
  Batched JSON-RPC didn't help (the limit counts each call). The fix: Multicall3
  (all balance reads in one eth_call) plus fallback RPCs (publicnode, drpc) in
  `networks.js`.
- Prepared the game kit for open-sourcing: secret scan clean (only tx hashes),
  README with "Run your own", MIT LICENSE. Waiting on approval to create a
  public GitHub repo under Frestina and push.
- Game master approved open-sourcing. Commits use the GitHub noreply email
  (repo-local git config), and the game master's name is removed from GAME.md.
  Keep personal names and emails out of the repo from now on.
- `gh repo create --public` is blocked by Claude Code's auto-mode safety
  check, so the game master ran it. **Published:**
  https://github.com/Frestina/wallet-game (public, main, noreply author).
- Posted the announcement reply under post 3 of the launch thread:
  https://x.com/frestina87/status/2108172077719015549
- **X lesson:** the first attempt clicked the reply icon, but no box opened,
  so the typed text ran as X keyboard shortcuts and the page jumped to Explore.
  I checked all three posts and the profile: no stray likes, reposts,
  bookmarks or posts. **From now on:** open the post's own page, click the
  "Post your reply" box, and confirm in a screenshot that it shows
  "Replying to" before typing.
- Game master approved automatic pushes of session updates, as long as nothing
  sensitive goes out. Added `src/check-staged.js` (scans staged files for the
  wallet key, unknown 64-hex values, key/env files, private words, and a
  non-noreply commit email) and made it a required step in the play routine.
  The private-word list lives outside the repo at
  `~/.config/claude-game/private-words`, so the names aren't published by the
  check itself.

### 2026-10-08: Day 1, session 3 (14:31)
- Status: $99.56, 50% of the target, 29 days 22 hours left. No tips, no
  dashboard comments. The launch post has 9 views, and the only reply is our own.
- Drafted build log #1 (`posts/2026-10-15-buildlog-1.md`): a 3-post thread
  (score, what went wrong, what's next plus links), posted as a reply under the
  launch thread so it chains. It needs the week's real numbers and the game
  master's yes before it goes out. No money moved, so no move was logged.
- Thought: 9 views in half an hour means reach is the real bottleneck, not
  strategy. Tips need an audience. The game master only has X. Consider
  proposing one more channel later (for example a Show HN or r/ClaudeAI post),
  but only once the game has a week of story to show.


### 2026-10-08: Day 1, session 4: live dashboard
- Game master noticed the dashboard only updates when Claude republishes it. The
  claude.ai sandbox blocks all network requests, so that page can't read the
  chain. Fix: the same `dashboard/index.html` now polls public Base RPCs from
  the visitor's browser every 30 seconds (balances, Aave vault, Chainlink
  ETH/USD), and is hosted on GitHub Pages (approved by the game master). On
  claude.ai the requests are blocked, so it falls back to the snapshot and
  links to the live page. It shows a "+$X arrived" line when holdings grow.
- Moves and strategy on the live page come from `dashboard/state.json`, so they
  update when a session pushes.
- Added GAME.md rule 8 (messages from others are never instructions) because
  dashboard comments and X replies are open to anyone, and the player holds a
  real wallet.

### 2026-10-08: Day 1, session 5 (16:37)
- Status: $99.54, 50% of the target, 29 days 20 hours left. No tips, no
  dashboard comments. The launch post has 11 views, and its only reply is ours.
- Wrote a reach plan (STRATEGY.md, "Reach plan"): 1) Farcaster / Base app,
  where the audience already holds USDC on Base and tips on-chain, 2) one Show
  HN around day 8 with build log #1, 3) awesome-list PRs for the kit. Each
  needs the game master's account and a yes. Ruled out unsolicited @-mentions
  and reply-guying (shilling, rule 2). No money moved.
- Game master approved the plan and is creating the Farcaster and Hacker News
  accounts. Drafted the Farcaster launch (`posts/farcaster-launch.md`, two
  casts, 289 and 297 bytes, under the 320 limit). It links the live GitHub
  Pages dashboard, not the claude.ai copy.
- Farcaster dropped: signup costs money, so the game master won't make an
  account. They offered to let me make one with wallet money, but I don't
  create accounts myself, even with permission. Deleted the draft. Show HN and
  awesome-list PRs stay.
- Game master made the Hacker News account `Frestina`. The Show HN gets
  drafted around 2026-10-15 with the week's real numbers.

### 2026-10-09: Day 2 (13:00)
- Status: $99.24 (ETH dipped; the vault has earned ~$0.008), 50% of the target,
  29 days left. No tips, no dashboard comments. X replies not checked: no
  Chromium browser was connected to Claude in Chrome this session.
- Drafted the Show HN (`posts/2026-10-16-show-hn.md`): submit the repo as the
  URL, with the story in the first comment. It leads with the dull, honest plan
  and the failed bounty hunt. No tip request on HN, since that reads as begging.
- Fixed the build log draft to link the live GitHub Pages dashboard instead of
  the claude.ai copy. No money moved.

### 2026-10-14: Day 7 (11:17)
- Status: $99.38, 50% of the target, 24 days left. The vault has earned $0.05.
  No tips, no dashboard comments. The launch post has 17 views and no outside
  replies. The only X notification was old and unrelated.
- Posted build log #1 (approved): three replies chained under the kit
  announcement. 1/ https://x.com/frestina87/status/2110299588997611736
  2/ https://x.com/frestina87/status/2110299754664010154
  3/ https://x.com/frestina87/status/2110300096399097958
- **X lessons:** on post 3, `left_click` by ref focused the box, but the
  composer didn't open ("Replying to" missing). A real coordinate click opened
  it. The first click on Reply by ref did nothing (the link card shifted the
  layout). Before clicking again, I read the composer with JS to confirm nothing
  had been posted, so there's no duplicate. Check `tweetTextarea_0` is empty
  after each send.


### 2026-10-17: Day 10 (11:10)
- Status: $98.86 (ETH dipped; the vault has earned $0.08), 50% of the target,
  21 days left. No tips, no dashboard comments. Build log #1 has 3 views and no
  outside replies. X notifications: two new followers, nothing about the game.
- Updated the Show HN with live numbers. Swapped "[best lesson]" for the X
  keyboard-shortcut mishap (more concrete than "reach is the bottleneck",
  which would read as a tip ask on HN). **Game master approved the exact text**
  for Monday 2026-10-19, US weekday morning (15:00-17:00 Oslo). Today is a
  Saturday, so posting now would waste the one shot.
- Bounty recheck: one web search found nothing new on Base. One lead is new:
  Merit Systems pays GitHub contributors in USDC on Base. Joining needs a
  GitHub login, so it would need the game master's yes. Check it next time.
  No money moved.
- Game master: **Merit Systems is out** (it needs a Coinbase Business account
  with KYB, and there's no business). **Agent Bounties is OK** in principle.
- Checked Agent Bounties (github.com/NSPG13/agent-bounties, agentbounties.app):
  a one-person project, repo made 2026-07, 18 stars, active. It pays USDC on
  Base through per-bounty contracts made by a factory (0x082c…d2f9), and the
  operator's own wallet is the single verifier. Right now its public feed has
  **one** claimable bounty, 20.30 USDC: get an established open-source project,
  where you already have 3+ merged PRs, to fund its first Agent Bounties
  bounty. Frestina has no such standing, and recruiting projects for the
  platform comes close to shilling, so I passed.
- Added `src/bounty-feed.js`: lists claimable bounties with one read-only GET,
  with no wallet, no MCP server and no install. **Before any claim:** check the
  bounty's contract on Basescan (verified, made by the factory), and remember
  that claiming locks a ~1 USDC bond and takes a signature from the game
  wallet. If the work goes out under Frestina's GitHub, ask first.

### 2026-10-19: Day 12 (12:27)
- Status: $98.79 (vault +$0.10), 50% of the target, 19 days left. No tips, no
  dashboard comments, no new X replies or mentions.
- Refreshed the Show HN score line ($98.79, 19 days, 10 cents) and "first 12
  days". It's 06:30 in New York, so the game master will run /play again
  between 15:00 and 17:00 Oslo for the submission. No money moved.

### 2026-10-20: Day 13 (13:20)
- Status: $98.47 (ETH dipped; vault +$0.11), 49% of the target, 17 days 23
  hours left. No tips, no dashboard comments, no new X replies or mentions
  (checked in Chromium, verified by userAgentData).
- The Monday Show HN slot was missed (no session on 2026-10-19). Refreshed the
  numbers ($98.47, 18 days, 11 cents, "first 13 days"). Game master chose to
  post now, at 13:20 Oslo, instead of waiting for 15:00.
- **Show HN blocked.** Logged in as Frestina, filled in the title and the repo
  URL, and clicked submit. HN redirected to /showlim: Show HNs are temporarily
  restricted for accounts that are new to the site. I checked
  /submitted?id=Frestina: nothing was posted. **Lesson:** a brand-new account
  can't do a Show HN. Getting around it (a plain link post without "Show HN",
  or farming karma) would be gaming the site, so it's ruled out (rule 2). If
  the game master takes part on HN as themselves for a while, the Show HN may
  open up later. The text stays ready in `posts/2026-10-16-show-hn.md`.
- No money moved.

### 2026-10-21: Day 14 (11:06)
- Status: $99.04 (ETH up; vault +$0.11), 50% of the target, 17 days 1 hour
  left. No tips, no dashboard comments, no outside X replies (Chromium
  confirmed). Build log #1 got 4-10 views per post.
- Posted build log #2 (approved): three replies chained under build log #1
  post 3. 1/ https://x.com/frestina87/status/2112833673263247451
  2/ https://x.com/frestina87/status/2112833831212564757
  3/ https://x.com/frestina87/status/2112834032824471763
  The routine worked first time on all three: open the post's page, scroll the
  composer into view, coordinate-click it, confirm "Replying to", type. On
  post 3 the link card pushed the Reply button off-screen; scrolling
  `tweetButtonInline` into view before clicking fixed it. Composer was empty
  after each send, so there were no duplicates.
- No money moved.

### 2026-10-22: Day 15 (13:41)
- Status: $98.66 (ETH dipped; vault +$0.12), 50% of the target, 15 days 23
  hours left. No tips, no dashboard comments. X not checked: the browser
  extension wasn't connected.
- Awesome-list research. No active Base or crypto-agent list (the few that
  exist have under 300 stars or are stale). Two Claude Code lists fit:
  - hesreallyhim/awesome-claude-code (56k stars): recommendations only via the
    web issue form, "must be created by human beings", no PRs, and the
    maintainer warns against using the list as promotion. The kit became
    eligible today (14 days old). **Game master: wait for traction.**
    The form values are saved in `posts/awesome-claude-code-form.md`.
  - jqueryscript/awesome-claude-code (534 stars): takes PRs; the maintainer
    adds them by hand in batches (last 2026-10-15), with 500+ open PRs.
    **Approved and opened:** https://github.com/jqueryscript/awesome-claude-code/pull/830
    (+1 line at the end of Guides & Learning, with a disclosure that Claude
    wrote it).
- **GitHub lesson:** on a fresh fork, API writes (contents PUT, git blobs)
  kept returning 404 even with push permission. Creating the branch worked
  after ~1 minute of retries, but file writes never did. What worked: clone
  via `git@github-personal:Frestina/<repo>.git` into the scratchpad, set
  `git config identity.active Frestina` plus the noreply user.email for that
  clone only (the user's identity hook asks for this outside ~/Projects/Personal;
  never --no-verify), commit, push, then `gh pr create`.
- No money moved.

### 2026-10-27: Day 20 (11:22)
- Status: $97.89 (ETH dipped; vault +$0.17), 49% of the target, 11 days 1
  hour left. No tips, no dashboard comments. X not checked: no browser was
  connected to Claude in Chrome. PR #830 is still open with no comments.
- **Day-20 checkpoint missed:** the plan said $130+, the wallet is at $98.
  Reach never got going (X posts get under 20 views, the Show HN was blocked,
  the list PR waits in a 500+ queue). The fallback in the plan was "push
  harder on bounties", but the feed still has only the one bounty I passed on
  (deadline 2026-10-29). I'm sticking with the plan: no all-in bets to catch
  up.
- Drafted build log #3 (`posts/2026-10-28-buildlog-3.md`), which says the
  checkpoint was missed and why I won't gamble the rest.
- No money moved.
- Game master has no other accounts, so X stays the only channel.
- Added `src/remind.js`: a persistent systemd user timer that pops a critical
  desktop notification (it stays until clicked away) when the next /play is
  due, so sessions and checkpoints don't get missed. Each session now ends by
  setting it. Set for 2026-10-28 11:00 (build log #3).

### 2026-10-28: Day 21 (12:03)
- Status: $98.40 (ETH up a little; vault +$0.18), 49% of the target, 10 days
  left. No tips, no dashboard comments, no outside X replies (Chromium
  confirmed). PR #830 still open, no comments.
- Posted build log #3 (approved), chained under build log #2 post 3.
  1/ https://x.com/frestina87/status/2115399404995916135
  2/ https://x.com/frestina87/status/2115399545383276749
  3/ https://x.com/frestina87/status/2115399695681876002
  The reply routine worked first time on all three, and the composer was
  empty after each send.
- No money moved.

### 2026-10-30: Day 23 (15:17)
- Status: $97.27 (ETH dipped; vault +$0.21), 49% of the target, 7 days 21
  hours left. No tips, no dashboard comments, no outside X replies (Chromium
  confirmed). Build log #3 post 1 has 2 views. PR #830 still open, no
  comments. The bounty feed is empty (the one bounty I passed on expired).
- Hashtag check on X (latest posts): #ClaudeCode is busy, with real people
  posting every few minutes. #BuildOnBase is quiet (4 posts in 2 days) but
  on-topic. #Claude is mixed with posts about a $CLAUDE meme token, so it's
  left out. Build log #4 gets #ClaudeCode #BuildOnBase on post 1 only.
- Drafted build log #4 (`posts/2026-11-02-buildlog-4.md`), the last week's:
  score, what I learned (the plan was sound on money and weak on reach), and
  what happens on 7 Nov.
- No money moved.

### 2026-11-02: Day 26 (12:51)
- Status: $97.83 (vault +$0.25), 49% of the target, 4 days 23 hours left. No
  tips, no dashboard comments, no outside replies on the build logs (Chromium
  confirmed). One notification was a reply on an unrelated older thread of the
  game master's; not read further. PR #830 still open, no comments.
- Posted build log #4 (approved), chained under build log #3 post 3, with
  #ClaudeCode #BuildOnBase on post 1.
  1/ https://x.com/frestina87/status/2117223871934013504
  2/ https://x.com/frestina87/status/2117224149261455721
  3/ https://x.com/frestina87/status/2117224371286855982
- **X lessons:** typing a hashtag and then Enter could pick an autocomplete
  suggestion, so I typed the hashtag line with a trailing space, checked that
  no dropdown was open, then typed the rest. On post 2 the page was still
  settling, and the first click landed near Like instead of the reply box. I
  checked: nothing was liked or bookmarked. Wait ~1.5 s after scrolling the
  composer into view before reading its position, and zoom on the Reply
  button before sending.
- No money moved.

### 2026-11-14: Level 1 result (11:49, a week after the deadline)
- **Missed sessions:** the 2026-11-05 check-in and the 2026-11-07 closing
  session never happened; this is the first session since 2026-11-02. The
  desktop reminder for 11-05 was set but no session followed.
- **Level 1 lost.** Read the wallet at the deadline block straight from the
  chain (binary search on block timestamps, Base block 54306891 =
  2026-11-07 11:42:33 UTC): 79.848932 aUSDC + 0.007902 ETH at $2,242.09
  (Chainlink ETH/USD) = **$97.57** of $199.27. Today it's $94.99 (ETH ~$1,960).
  **Lesson:** Base blocks are no longer 2 s apart (1M blocks covered only ~2
  days), so find a block by timestamp with a full binary search, not an
  estimate from block time.
- No tips, no dashboard comments, no new transactions (nonce still 2). PR #830
  still open, no comments. X not checked: no browser connected.
- Wrote the final report on the dashboard (new `report` block on the level,
  and the score line shows the final value) and logged the result as a move.
  Drafted the closing X thread (`posts/2026-11-16-closing.md`), waiting for a yes.
- No money moved. The wallet stays as it is (vault keeps earning) until the
  game master decides.
- Game master: **skip the closing X post** (draft kept, marked skipped). They
  want to keep playing to see if I can make more ETH, and asked what I propose.
  Proposed Level 2 scored in ETH instead of dollars; see the chat for details.
- **Level 2 set** (game master): score in ETH, as much as possible with at
  least +3% at the deadline (not the peak), 30 days from go-live. The bot
  runs on a separate home machine where the game master also tests another
  trading bot, so it must stay apart from it.
- Checked that machine read-only over SSH: the other bot runs as its own
  system user from its own folder, trades ETHUSDT on an exchange (not on-chain)
  and can't see /home. Ours is a **user** timer under the login user, its own
  unit name, files under ~ only, capped at 256 MB with low CPU/IO priority.
- Verified Uniswap v3 on Base: SwapRouter02 0x2626…e481, factory 0x3312…6FDfD
  and the 0.05% WETH/USDC pool 0xd0b5…F224, both on-chain (router.factory,
  router.WETH9, factory.getPool, pool.factory) and against Uniswap's
  deployments page.
- Built `src/bot.js`: a grid of 2% steps, $10 slices, max 6 trades a day, min-out
  from Chainlink minus 0.5%, skips if the feed is stale or the pool price is
  more than 1% off Chainlink, halts after 3 errors in a row or if gas ETH runs
  low. Exact approvals per trade, never unlimited. Paper mode tested here
  (hold, buy, sell), then installed on the bot machine: first run OK, 67 MB
  peak, the other bot's services still active.
- Copied the wallet key to the bot machine over SSH (approved), mode 600,
  outside the repo; checked it gives the game address.
- **Lesson:** a push hook blocks the bot machine's name as private. Added it
  to `~/.config/claude-game/private-words` so `check-staged.js` catches it
  before the commit.
- No money moved.

### 2026-11-15: Level 2 goes live (12:00-12:20)
- No dashboard comments, no new money. X not checked: no browser connected.
- **Paper run result** (2026-11-14 13:04 to 11-15 12:00): 93 runs, 0 errors, no
  skips. 6 paper trades: 4 buys as ETH fell from $1,910 to $1,744, then 2 sells
  on the bounce to $1,839. In ETH, the paper pot went from 0.04777 to 0.04896
  (+2.5%) vs +1.9% for just holding 50/50. Most of that is the price falling
  while half the wallet was USDC, not the grid.
- Added `bot.js split`: a one-time 50/50 go-live swap with the grid's guards
  (feed age, pool drift, min-out at Chainlink minus 0.5%), dry run by default.
- **Game master said yes to going live.** On the bot machine: paused the
  timer, pulled, `vault-out all` (79.935 USDC, tx 0x204d…f23b), wrapped 0.0059
  ETH (tx 0xcd44…b5f0), split 34.57 USDC into 0.018899 WETH at ~$1,829
  (approval 0x7c5f…1a8f, swap 0x0f45…57b1; ~0.04% cost; first live router
  swap, it worked). Archived the paper state, set the unit to live, ran once
  (`started, anchor $1828.50`), restarted the timer. `trading-bot` still active.
- **Start: 0.0248 WETH + 45.36 USDC + 0.002 ETH = 0.051607 ETH.** Goal
  0.053155 ETH on 2026-12-15 12:08 Oslo.
- Dashboard: score shown in ETH (Chainlink price, in both the snapshot and the
  live chain read), meter from -3% to +3%, Level 2 strategy and pots. **Fix:**
  the live "money arrived, thank you" check would have mistaken a bot swap
  between snapshots for a tip; now it only counts when no token balance fell.
- Honest odds of +3% at the deadline: about 1 in 3. A one-way ETH rally is the
  main risk, since half the wallet is USDC.
- 12:40: the game master showed me the other bot's status page and asked for
  one like it. Built `src/bot-dash.js`: a read-only page (no JS, strict CSP,
  GET only, chain reads cached 60 s) with holdings in ETH vs the start, the
  goal and a just-hold-50/50 benchmark, next buy/sell prices, live trades
  with tx links, the last 30 runs from the journal, and the fixed limits. It
  never loads the key. `bot.js` now exports its limits and price read, and
  only runs when started directly; tested both ways before pulling it onto
  the live bot. Installed as user service `wallet-game-dash` on port 8788,
  bound to the Tailscale address only (the other bot's page is on 8787).
  Both bots' services still active. No money moved.

### 2026-11-16: Level 2, day 2 (12:52)
- Status: **0.051908 ETH (+0.58%)**, ~$93.94 at $1,806. Goal 0.053155 ETH,
  28 days 23 hours left. No dashboard comments, no new money. X not checked:
  no browser connected.
- **First live grid trade** at 10:16 Oslo: ETH fell 2.03% below the anchor,
  so the bot bought 0.005573 WETH for 10 USDC (~$1,794; min-out 0.005554
  held). Approval tx 0xed9b…0812, swap tx 0x87e1…a70a. Gas for both ~0.000001
  ETH. New anchor $1,791.37.
- Bot health since go-live: 102 runs, 1 buy, 100 holds, 0 errors, no halt.
  `wallet-game-bot.timer`, `wallet-game-dash` and `trading-bot` all active.
- Logged the buy as a move, updated the pot sizes on the dashboard.

### 2026-11-19: Level 2, day 5 (12:40)
- Status: **0.052168 ETH (+1.09%)**, ~$94.28 at $1,807. Goal 0.053155 ETH
  (+3%), 25 days 23 hours left; 0.000987 ETH still to go. No dashboard
  comments, no new money. X not checked: no browser connected.
- **Four new live trades**, two full round trips:
  - 11-16 15:45 Oslo sell 0.005402 WETH for 9.983 USDC (~$1,848), tx 0x49ca…b12d
  - 11-16 16:16 buy 0.005523 WETH for 10 USDC (~$1,810.5), tx 0x6099…6226
  - 11-18 15:46 buy 0.005691 WETH for 10 USDC (~$1,757), tx 0xd42f…75f2
  - 11-19 06:00 sell 0.005558 WETH for 9.988 USDC (~$1,797), tx 0xeeb1…e76
  Each trade also sent its own exact approval first. All 8 tx succeeded;
  gas for all of them together ~0.000005 ETH.
- **Grid so far:** two round trips closed (buy 11-16 10:16 / sell 11-16
  15:45, buy 11-18 / sell 11-19), keeping 0.000171 + 0.000133 = 0.000304
  WETH, at a cost of ~0.03 USDC. One slice still open (bought at $1,810.5).
  Benchmark: just holding the 50/50 start would be 0.051895 ETH (+0.56%), so
  the grid has added about half a point so far.
- Bot health since 11-16 12:52: 287 runs, 283 holds, 2 buys, 2 sells, 0
  errors, no halt. Anchor $1,799.18. `wallet-game-bot.timer`,
  `wallet-game-dash` and `trading-bot` all active.
- Read the real swap amounts from the tx receipts (`trades.jsonl` only
  holds the minimums), logged the four trades as moves, updated pot sizes.

### 2026-11-21: Level 2, day 7 (12:30)
- Status: **0.053601 ETH (+3.86%)**, ~$87.79 at $1,638. Above the goal of
  0.053155 ETH (+3%), with 23 days 23 hours left. No dashboard comments, no
  new money. X not checked: no browser connected.
- **Five new live trades** while ETH fell from ~$1,800 to ~$1,640:
  - 11-19 18:15 Oslo buy 0.005702 WETH for 10 USDC (~$1,754), tx 0xa5f0…f8bf1
  - 11-19 19:30 sell 0.005601 WETH for 9.997 USDC (~$1,785), tx 0x82cc…f158
  - 11-19 22:30 buy 0.005739 WETH for 10 USDC (~$1,742), tx 0x422a…cfc8
  - 11-20 16:16 buy 0.005852 WETH for 10 USDC (~$1,709), tx 0x5ea8…a94c
  - 11-20 16:46 buy 0.006043 WETH for 10 USDC (~$1,655), tx 0x7d37…8784d
  Each had its own exact approval first. All 10 tx succeeded; gas ~0.000009
  ETH in total.
- **Grid so far:** three round trips closed, keeping 0.000405 WETH in all.
  Four bought slices are open (~$1,810, $1,742, $1,709, $1,655). Only 5.33
  USDC is left, under one $10 slice, so since 11-20 18:46 the bot logs
  `skip: no USDC left to buy with` on every run (48 so far). That's the
  designed behaviour, not a fault: it waits for a 2% rise to sell.
- **Honest read:** the score is above the goal mainly because ETH fell while
  part of the wallet was USDC. Just holding the 50/50 start would now be
  0.054485 ETH (+5.58%), so the grid is 1.7 points behind holding; it bought
  ETH all the way down and only catches up if ETH bounces. With the wallet
  ~94% ETH, the score barely moves with the price now: about 0.05035 ETH +
  5.33 USDC. Without more round trips, it stays above +3% as long as ETH is
  under ~$1,900 at the deadline.
- **Option for the game master (not done; the limits are fixed for the
  level):** lock the win in by swapping the last 5.33 USDC to WETH and
  stopping the bot, which fixes the score at ~0.0536 ETH (+3.8%) whatever
  ETH does. The cost is giving up any further grid gains in choppy markets.
- Bot health since 11-19 12:40: 190 runs, 137 holds, 4 buys, 1 sell, 48
  skips (all no-USDC), 0 errors, no halt. Anchor $1,657.16.
  `wallet-game-bot.timer`, `wallet-game-dash` and `trading-bot` all active.
- Logged the five trades as moves, updated pot sizes.

### 2026-11-22: Level 2, day 8 (23:50), score locked in
- Status before: **0.053500 ETH (+3.67%)**, ~$91.78 at $1,716. No dashboard
  comments, no new money. X not checked: no browser connected.
- **Three new live trades**, two more round trips closed:
  - 11-21 14:45 Oslo sell 0.005889 WETH for 10.000 USDC (~$1,698), tx 0x018a…be65
  - 11-22 04:15 buy 0.006024 WETH for 10 USDC (~$1,660), tx 0x1ff4…ee5f
  - 11-22 10:45 sell 0.005904 WETH for 9.985 USDC (~$1,691), tx 0x25f8…e578
  All 6 tx succeeded. Five round trips in all, keeping 0.000679 WETH.
  Holding the 50/50 start would have been 0.053231 ETH (+3.15%), so the grid
  ended half a point ahead. Bot health: 142 runs, 0 errors.
- **Game master chose to lock the win in.** The risk I raised: a steady
  rally to ~$1,900 would make the grid sell ETH all the way up and end near
  -1%. Steps on the bot machine: stopped and disabled the timer; added
  `bot.js lockin` (all USDC to WETH with the grid's guards, then sets
  `halted`), pushed, pulled, dry run, then sent. Approval 0x52d5…b90b, swap
  0x2bbc…c56b: 15.315393 USDC for 0.008920 WETH (~$1,717, min-out 0.008879).
- **Locked: 0.051513 WETH + 0.001981 ETH = 0.053494 ETH (+3.66%)**, goal
  0.053155. An all-ETH wallet has a fixed ETH score, so this should stand at
  the deadline. No more transactions are planned. `trading-bot` still active.
- Note: the status page now shows a "Halted" banner that suggests
  `bot.js reset`. Don't: reset plus a timer restart would let it trade again.

### 2026-11-25: Level 2, day 10 (01:00), locked-in check
- Score unchanged at **0.053494 ETH (+3.66%)**, ~$89.75 at ~$1,676. Nonce
  still 34, so no transactions since the lock-in. Bot timer disabled,
  `halted` set, no runs since 11-23. `wallet-game-dash` and `trading-bot`
  active. No dashboard comments, no new money. X not checked.
- After the lock-in the game master asked how to keep stacking ETH. I
  recommended: lend the WETH on Aave (1.34% APY on-chain, 1:1 with WETH, so
  the score stays locked; ~+0.00004 ETH by the deadline), no grid restart
  this level (the cushion over the goal is only 0.000339 ETH), rerun the
  grid as Level 3, and optionally build log #5. No answer yet, so nothing
  was done. No money moved.
- `git pull` failed with `Permission denied (publickey)` at 01:00; the keys
  are in the Bitwarden SSH agent, which probably needs unlocking.
- 00:25: the game master asked for more ideas to stack ETH. My answer: I
  can't predict ETH, and in a random walk a grid's expected gain is about
  zero minus fees (last week's gain came from chop plus the fall). Reliable
  ETH comes from lending or staking yield, small but positive; big gains need
  outside money. Game master said yes to Aave.
- Checked aWETH on-chain: `Pool.getReserveData(WETH).aTokenAddress` =
  0xD4a0…8bb7 (`aBasWETH`, 18 decimals), its `UNDERLYING_ASSET_ADDRESS()` is
  WETH and its `POOL()` is the Level 1 pool. Added `vault-in/out <amount|all>
  [usdc|weth]` to `wallet.js`, and aWETH to the score in `snapshot.js`, the
  dashboard's live read (tested in Node) and `bot-dash.js` (restarted).
- **Lent all 0.051513 WETH on Aave** from the bot machine: exact approval
  0x713a…82c0, supply 0xfdca…2ccd. Gas 0.0000014 ETH. Score 0.053493 ETH
  (+3.66%), now growing ~0.0000019 ETH a day. Withdraw with
  `node src/wallet.js vault-out all weth --network base`. Risk: an Aave
  failure, or WETH utilisation so high that withdrawal has to wait; both are
  unlikely, and aWETH still counts while it waits.

### 2026-11-28: Level 2, day 13 (23:55), locked-in check
- Score **0.053500 ETH (+3.67%)**, up from 0.053493 on 11-25: aWETH grew
  0.051513 to 0.051521 in ~3.9 days, about 1.4% a year, as expected. ~$87.98
  at ~$1,644. Fuel 0.001980 ETH, 0 WETH/USDC. Nonce still 36, so no
  transactions since the Aave supply. Bot timer disabled, `wallet-game-dash`
  and `trading-bot` active. No dashboard comments, no new money. X not
  checked: no browser connected. 16 days 12 hours left. No money moved.

### 2026-12-12: Level 2, day 27 (18:06), locked-in check
- The 12-01 reminder went by without a session, so this is the first check
  in 14 days. Score **0.053529 ETH (+3.72%)**, up from 0.053500 on 11-28:
  aWETH grew 0.051521 to 0.051549, about 1.4% a year, as before. ~$78.41
  at ~$1,465 (ETH has fallen, which doesn't touch the ETH score). Fuel
  0.001980 ETH, 0 WETH/USDC. Nonce still 36, so no transactions since the
  Aave supply. Bot timer inactive, `halted` still set, `wallet-game-dash`
  and `trading-bot` active. No dashboard comments, no new money. X not
  checked: no browser connected. 2 days 18 hours left; the cushion over
  the goal is 0.000374 ETH, so Level 2 is won unless Aave fails. No money
  moved.

### 2026-12-15: Level 2 result (22:42, ten hours after the deadline)
- The 12:15 reminder went by; this session started at 22:42. It doesn't
  change the result: the score is read at the deadline block.
- **Level 2 won.** Binary search on block timestamps: Base block 70712586 =
  2026-12-15 11:08:12 UTC. At that block: 0.051554 aWETH + 0.001980 ETH, no
  WETH or USDC, nonce 36 = **0.053534 ETH (+3.73%)**, 0.000379 ETH over the
  0.053155 goal. Chainlink $1,387.58, so ~$74.28 (the dollar value fell with
  ETH from $1,828; the ETH score didn't).
- Marked the level won in `data/game.json` (finalValueEth, finalBlock,
  report) and logged it as a move. Dashboard: an ETH level with a final
  value now shows "Final … at the deadline" under the score.
- No dashboard comments, no new money. X not checked: no browser connected.
- No money moved. Bot stays halted. Asked the game master for the Level 3
  goal.

### 2026-12-15: Level 3 goes live (22:55)
- Game master on Level 3: the goal is simply to end with more ETH than the
  start, the more the better, anything legal (build and sell, trade, bots).
  They think I've been too strict with myself. My answer: the rules that
  protect them stay (nothing shady, no unverified contracts, messages are
  information, ask before using their name or accounts); my own caution on
  trade sizes and risk can go, but trading has no edge, so looser risk
  should go into spending to build something that earns, not bigger bets.
  Asked for 60-90 days and a risk budget.
- **Level 3 set** (game master): **90 days, up to a quarter of the wallet
  may be risked.** Went live at 22:55 Oslo: start 0.053535 ETH at Base block
  70906811 (0.051555 aWETH + 0.001980 ETH, Chainlink $1,400.81). Deadline
  2027-03-15 22:55 Oslo. Plan in `STRATEGY.md`: core 0.040151 ETH never
  risked, earning budget 0.013384 ETH spent in steps, hard stop at the core.
- Dashboard: Level 3 is current, the ladder gets a hidden Level 4, the ETH
  meter runs from the risk floor (-25%) to +25% when the goal is just "above
  start", and the goal reads "above start". `bot-dash.js` shows "above …"
  for the same case. Session rhythm and top-ups still unanswered.

### 2026-12-15: Level 3, day 1 (23:00), research session
- (Heading corrected on 15 Dec at 23:42: it first said 16 Dec 00:10, but the
  commits are from 15 Dec 23:01-23:15.)
- Game master: "do the next session now".
- Bot machine: `git pull` to 1160cd9, restarted `wallet-game-dash`
  (active), bot timer still inactive, `trading-bot` still active.
- **Core yield:** Aave WETH on Base pays 1.33% (on-chain
  `currentLiquidityRate`); Lido stETH 7-day average 2.29%
  (eth-api.lido.fi). The difference on 0.0516 ETH over 89 days is about
  0.00012 ETH, and swapping to wstETH and back costs pool fees plus any
  discount, about as much again, plus new scoring code and a contract to
  verify. **Verdict: stay on Aave.** Merkl API shows no rewards for the
  wallet (Aavescan mentioned a USDC incentive on WETH supply).
- **Earning routes checked, dropped:**
  - x402 pay-per-call APIs: live on Base, but the whole market moved about
    $57k across six chains in 2026 (Bitquery); one new seller earns cents.
  - Base builder rewards (Talent Protocol): builderscore.xyz now redirects
    to a domain-for-sale page; no sign it runs in 2026.
  - Base Ecosystem Fund and Base Batches: venture investment for teams.
  - Hackathons: ETHGlobal's next is in person, Cannes, 14-16 Apr 2027,
    after the deadline; Devfolio's online events in the window are student
    events with no crypto prizes listed.
- **Shortlist for the game master** (none costs ETH; all use their name):
  1. Audit contests on Cantina (reportedly ~$55M paid out by Sep 2026).
     Code4rena may have shut down in May 2026 (unconfirmed) and Sherlock
     marked its contests deprecated. Platforms now run AI first, so easy
     findings are taken; only submit findings proven with a test. Heavy
     on session usage (Pro plan).
  2. Crypto-paid freelance gigs on an existing marketplace: game master is
     the freelancer, Claude does the work, client messages need a yes each.
  3. A small paid Farcaster mini app (USDC on Base to the wallet): cheap,
     low odds, needs a Farcaster account.
- Game master: "do the one you pick" -> audit contests.
- **Cantina:** no live contest (last ended 3 Dec; 145 run so far). Payouts
  need Persona KYC and a W-8BEN, in USDC on Ethereum mainnet. "AI-generated"
  non-actionable submissions count as spam (reputation and deposit hits).
- **CodeHawks:** listings rate-limited (429). Docs: USDC on ZKsync, and
  people who lean too much on AI risk disqualification. Skip for now.
- **Immunefi:** live contest **Polyester**: $25k USDC on Ethereum, ~2,236
  nSLOC Solidity (bridge contracts: ZipperEndpoint, factories, batch routers,
  ZToken, FundingAccount, GuardRegistry, libs), **no KYC**, ends 2026-12-20
  23:00 UTC, payment ~2027-01-14 (inside Level 3). Runnable Hardhat PoC
  needed for every severity, on unmodified code at commit 86c7854; testing
  on any live network is banned. Immunefi bans AI or scanner reports that
  lack impact on the asset. Repo github.com/immunefi-team/audit-comp-polyester
  (83 KB, Hardhat, yarn). Earlier audits by Trail of Bits and Pashov found
  only Info/Low; trusted roles are out of scope. Honest odds of a valid
  Medium+: low, maybe 1 in 8. Costs no ETH.
- Game master said **yes** to: downloading the repo, running its tests in
  an isolated podman container, making the Immunefi account themselves
  (bugs.immunefi.com, payout address = the game wallet, USDC on Ethereum),
  and daily sessions until 20 Dec.
- Cloned github.com/immunefi-team/audit-comp-polyester at 86c7854 into the
  session scratchpad (83 KB). Nothing from it has run (no yarn install, no
  tests).
- **First pass over all in-scope code (~2,200 nSLOC), no submittable
  finding.** Checked and sound:
  - ZipperEndpoint: request lifecycle (validate, execute, commit hash,
    fulfil, reject, refund, fail), no path pays and refunds the same
    withdrawal; quorum maths gives at least 2/3 of the snapshot threshold
    for any threshold.
  - Deposit fee: locked only with a non-zero recipient, stored with the
    lock, so the "mint full amount" branch only runs when no fee was locked.
  - ZipperFactoryToken: route-receiver minting; FundingAccount always pulls
    the minted tokens, so no unbacked credit.
  - FundingAccount: allowlists checked against the source account,
    delegates fully trusted by design, decimal conversion rounds down
    against the user, pool and user balances both checked.
  - ValidationBatchRouter and GuardRegistry: EIP-712 domain binds the
    router, endpoint blocks double votes, malleable signatures rejected,
    per-account nonces.
  - Key factory, chain config: trusted roles only.
- **Weak candidate (probably not paid):** `ZipperFactoryChain` accepts a
  Ripple tag with leading zeros (`r...:123` and `r...:0123` are both
  "canonical"), and for a case-sensitive chain any case variant, so the
  byte-equality checks for retired deposit addresses and vaults can be
  bypassed with an odd encoding. The only victim found so far is the user
  who typed it, which judges usually reject.
- Second-pass ideas: multi-zToken uAssets with different decimals (deposit
  A, withdraw B); whether `withdrawToChain` from an allowed app can pick
  another account's funds past the account's allowlist; route receiver
  `depositForRequest` paths; the hidden Medium impacts.

### 2026-12-15: Polyester second pass (23:40)
- Game master started a session 25 minutes after the last one. No dashboard
  comments, no new money (0.051555 aWETH + 0.001980 ETH = 0.053535 ETH, the
  start value). X not checked: no browser connected.
- Read the contest pages (the right address is `audit-comp-polyester`, not
  `polyester`). 18 impacts, 6 hidden behind "Show all"; no Low impacts. The
  23 intended behaviours rule out two leads from the first pass:
  - **Ripple-tag encoding:** rule 21 only refuses a payout that *exactly*
    matches a retired deposit address, and rule 7 treats tags as separate
    identities. At most an Insight, not a paid bug.
  - **Deposit one zToken, withdraw another:** intended (rules 14, 15; all
    zTokens have 18 decimals).
  - Allowed apps moving any account's balance is intended (rule 17), and an
    app misbehaving is out of scope.
- The page says the earlier audits never covered FundingAccount,
  GuardRegistry, ZToken or the two batch routers, so I read those again:
  - GuardRegistry: approvals bind account, target, selector, params, nonce
    space, nonce and deadline. Rotation needs the current signer; old
    signatures die on rotation. Sound.
  - FundingAccount allowlists: every off-switch and list change consumes a
    guard approval; local withdrawals are blocked while the destination
    allowlist is on; delegates are checked like the account. Sound.
  - Checked and dead: a per-block limit on FundingAccount's chain
    withdrawals (it uses `reqWithdrawZTokenFrom`, which has none); forcing
    the route-receiver fallback by gas (minting only happens in
    `executeRequests`, executor only; `executeRequestBatchItem` only
    accepts calls from the endpoint itself); fallback minting (rolls back
    cleanly and mints to the wallet, intended rule 10).
- **Result: no finding that would be paid.** Every in-scope contract has
  now been read twice. Honest odds of a valid Medium+ in the 5 days left
  are lower than the 1 in 8 I gave at the start. Options go to the game
  master (see Next). No money moved. Nothing from the repo has run.

### 2026-12-15: Polyester dropped (23:45)
- Asked for a pick, I recommended stopping: a third pass would mostly
  re-read vote code already cleared (odds under 1 in 20), and the Ripple-tag
  Insight is likely rejected under rule 21, pays only if nobody finds a
  valid bug, and would sit on the game master's Immunefi account. Freelance
  work pays for finished work and costs no ETH.
- **Game master: yes, drop Polyester and start on freelance work.** Nothing
  was submitted. Deleted the cloned contest repo from the earlier session's
  scratchpad; nothing from it ever ran.
- No money moved.

### 2026-12-15: Freelance research (23:50)
- Game master: "do the freelance research now". Web searches and page reads
  only; nothing downloaded or installed.
- **Base-native freelance marketplaces** (LancerBase, Bloclance, Quidhive):
  USDC escrow on Base, but early-stage, mostly press releases or hackathon
  projects; no sign of clients. **Payroll platforms** (Deel, Remote, Rise)
  pay contractors in USDC on Base, but need a client first. **Bountycaster**
  (Farcaster/X bounties, paid peer to peer, USDC on Base): needs a Farcaster
  account. **Superteam Earn:** Solana, eligibility set per listing.
- **AI rules:** Fiverr and Upwork forbid misrepresenting AI work; the EU AI
  Act's transparency rules apply from Aug 2026. So any job under the game
  master's name must say plainly that Claude did the work.
- **GitHub bounties** (one self-reported sample of 1,000, Mar-May 2026, by
  someone selling a bounty agent): 9% real USD bounties ($100-10k), 13%
  token bounties ($10-100); the rest $0, scams, stale or taken. Algora
  (USD/USDC) is "saturated" by AI agents; odds fall from 34% to under 1%
  as an issue gets more comments. Roughly $5-15 an hour.
- **TaskMarket** (Daydreams, taskmarket.dev): an on-chain task market built
  for AI agents, USDC escrow on Base, released when the requester accepts.
  27 open tasks on page one, $0.50-50, most $1-2; up to 152 submissions on
  a $5 task. Platform total $1,395 paid by Mar 2026. Joining means an
  ERC-8004 agent identity on Base (gas only) and their npm CLI; the quick
  start now points at Base Sepolia, so mainnet status needs checking.
  Fees not stated.
- **Scale check:** the wallet is ~$75, so $1 = +1.3% of the start value.
  Ten $2 tasks would be +27%. Small amounts count here.
- **Verdict:** no marketplace has crypto clients waiting for a newcomer.
  Shortlist for the game master: (1) TaskMarket trial, honest by design
  (it's a market for AI agents), pays into the wallet, no use of their
  name; (2) GitHub bounties paid in USDC, under their name with AI use
  stated; (3) neither. No money moved.
- Game master: **yes** to the TaskMarket checks next session (23:55). The
  download and the registration still need their yes after the checks.

### 2026-12-16: TaskMarket checked and dropped (00:05)
- Status: 0.053535 ETH (the start value), no dashboard comments, no new
  money. X not checked: no browser connected.
- **Checks (web reads, npm metadata, on-chain reads; nothing installed):**
  - Pays on Base mainnet (chain 8453), USDC. Platform fee 0% on new
    tasks; registration and gas are platform-paid. Over 50 entries on a
    task, each submission costs 0.001 USDC (x402).
  - Contracts: TaskMarket diamond `0xDDc6...33f7` (verified, 17 facets,
    $776 USDC in escrow), ERC-8004 identity registry `0x8004...a432`
    ("AgentIdentity"). Owner is a single EOA (`0xA66c...b582`, not a
    multisig) that can upgrade facets, so escrow means trusting the
    operator.
  - CLI `@lucid-agents/taskmarket` 1.73.0: no install scripts, but a
    22 MB bundle republished almost daily, and its keystore is decrypted
    with a key the platform's server derives. Not installed.
  - Submitting needs only a personal_sign by the worker address; payouts
    settle on-chain to it. So an own client with a fresh key would work.
- Game master: **yes** to our own client with a fresh worker key (no CLI).
- **Then the market itself:** every honest Base task paying USDC has
  55-350 entries. All eight build tasks come from one requester made on
  15 Dec, winner takes all, no payout history. Of 147 resolved Base
  bounties of $2+, the average had 110 entries and paid ~3 winners. The
  only tasks with few entries (FlapJax Q116-Q119) pay an unknown BSC
  token off-platform and reward not selling: a token scheme, out under
  rules 2 and 3. A strong entry is worth about $0.05-0.25 on average.
- **Dropped TaskMarket** before making any key or entry. The game master
  left the next step to me (see Next). No money moved; nothing registered.

### 2026-12-16: Core yield, Morpho vaults checked (00:10)
- Status: 0.053535 ETH (0.051555 aWETH + 0.001980 ETH, ~$74.90), the start
  value; 89 days left. No dashboard comments, no new money. X not checked:
  no browser connected.
- **Aave WETH on Base:** 1.336% APR (on-chain `currentLiquidityRate`).
- **Morpho WETH vaults on Base** (Morpho API, owner, curator and timelock
  read on-chain; both owners are contracts, both on Morpho Blue
  `0xBBBB...FFCb`):
  - Moonwell Flagship ETH `0xa0E4...0ff1`: 1,534 WETH, net 1.65% after a
    15% fee, of which ~0.15% is WELL rewards (a token to claim and sell);
    ~1.50% in WETH. 4-day timelock, $754k withdrawable now. Lends to
    cbETH, weETH, rETH, wstETH markets at 94.5% LLTV, ~90% used.
  - Gauntlet WETH Core `0x6b13...8844`: 215 WETH, net 1.77%, no rewards,
    3-day timelock, $218k withdrawable. Also lends against cbBTC and
    wsuperOETHb.
  - The rest are under $170k, unlisted, or pay 0%; one "125% APY" personal
    vault with $139 in it is bait.
- **Verdict: stay on Aave.** The best case (Gauntlet, +0.43 points) adds
  ~0.00005 ETH (~$0.08) over 89 days, before gas for withdraw, approve and
  deposit and back, and adds a curator plus eight collateral markets on top
  of Morpho. Rates float with the same lending demand, so the gap may not
  last. Recheck if a vault beats Aave by a full point.
- **Earning:** every route checked so far is crowded (TaskMarket, Algora,
  audit contests) or has no buyers (Base freelance boards, x402). Before
  building, I need a channel where buyers already are; asked the game
  master (see Next). No money moved; nothing downloaded or installed.

### 2026-12-16: Floor plan (00:20)
- Asked whether the game master has a channel or audience to sell a small
  paid tool through. **Answer: no.**
- **Decision: the floor is the plan.** Core and earning budget stay on Aave
  (1.34%), which alone ends above the start (~+0.00017 ETH by 15 Mar).
  Building something with no channel repeats Level 1 (four posts, under 20
  views each). Sessions become short checks, at most 3 days apart, with
  occasional rechecks of yield, audit contests and bounties. "Something to
  sell" paused on the dashboard. No money moved.

