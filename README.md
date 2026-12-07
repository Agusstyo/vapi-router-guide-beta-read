# Beta read: Router guide

Guide: https://docs.vapinetwork.ai/router/

I read this as someone who has used an OpenAI API key before but has never staked anything or bought Router balance.

## The three places I got lost

**1. "In the console" (Router landing page) — hybrid keys arrive with their internals attached.**
The paragraph reads: "Owner hybrid keys use Compute first, then Router balance, preserving the same secret. Switching is asynchronous. Requests can receive a 429 budget error until reassignment completes. Repairs run every minute; a replica that missed cache eviction can take another 60 seconds. The last admitted request can overshoot Compute."
I do not yet know what Compute is, so "overshoot Compute" reads like I might be charged extra, and "replica that missed cache eviction" is vocabulary I cannot act on. I expected one plain sentence first — "pick hybrid if unsure; when Compute runs out there may be a short 429 window" — with mechanics later. Access and keys eventually says "up to about two minutes," but the landing page never gives that number.

**2. "1. Get access" (Call your first model) — "ready account" and the stake snapshot.**
The page says: "Key creation requires a ready account with a confirmed vAPI ID; applicable own-wallet actions can require wallet proof." I misread signing in with Google or email as being ready to create a key. Nothing here says what makes an account "ready," what a confirmed vAPI ID requires, or when an email/Google user will be asked for wallet proof. The funding table compounds it: "Stake made during a day first counts at the next 00:00 UTC snapshot; the job runs at 00:10 UTC." I expected staking to credit me immediately, like the $1 top-up. I would have staked at 10:00, created a Compute key, and hit budget errors all day. The warning "A Compute key answers with a budget error until your first snapshot has run" exists only in step 3 of From stake to your agent. I expected it, in bold, in the funding table itself.

**3. "Add from wallet" / "Send USDC" (Buy Router balance) — two addresses that look interchangeable.**
Payment review "identifies 'vAPI (paid by your signature)' and warns 'Sending USDC directly to this address does not add balance.' This payment payee differs from your issued deposit address." Then Send USDC "issues your permanent per-profile address," a "forwarder, rather than a wallet you control," with a $1 minimum, "Held" transfers under $1, and a separate "Claim a detected transfer" path with different finality rules. On first read I could not tell which address I may send money to manually. I expected a diagram: payee = x402 signature only, never send manually; deposit address = send Base USDC here.

## One thing I would cut

The hybrid-switching paragraph in "In the console" on the landing page. The same near-verbatim text ("Switching is asynchronous. Requests can receive a 429 budget error until reassignment completes. Repairs run every minute…") repeats on Call your first model, Buy Router balance, From stake to your agent, How Router works, and Usage and limits. On the landing page it forces replica/cache vocabulary on a reader who has not made a first call yet. Cut it there; keep one sentence plus a link to Access and keys, where the detailed version belongs.

## One question the guide did not answer

How much Compute, in dollars per day, will staking a given amount give me — and what is the smallest stake that yields a non-zero limit? From stake to your agent gives the formula ("daily pool × your stake / total eligible stake"), but Compute entitlement says "Funding, runway, cap, allocation floor and protocol-wallet exclusions come from deployment settings… Their values can change," without stating current values. From stake also says "Your active stake must be at least 1 vAPI," yet the allocation floor can zero out a small share, so 1 vAPI may still earn $0. I checked Compute entitlement, Usage and limits, and From stake to your agent (including its calculator description); none states the current daily pool, runway, cap, or floor, so I cannot estimate my daily limit before staking.

## Pages read

- Router — https://docs.vapinetwork.ai/router/
- Call your first model — https://docs.vapinetwork.ai/router/api-quickstart/
- Access and keys — https://docs.vapinetwork.ai/router/access-and-keys/
- Buy Router balance — https://docs.vapinetwork.ai/router/buy-router-balance/
- From stake to your agent — https://docs.vapinetwork.ai/router/from-stake-to-your-agent/
- Use Router from your agents — https://docs.vapinetwork.ai/router/use-router-from-your-agents/
- How Router works — https://docs.vapinetwork.ai/router/how-router-works/
- Models — https://docs.vapinetwork.ai/router/models/
- Usage and limits — https://docs.vapinetwork.ai/router/usage-and-limits/
- Compute entitlement — https://docs.vapinetwork.ai/stake/compute-entitlement/
