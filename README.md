# Beta-read notes — vAPI Router guide

Guide read: https://docs.vapinetwork.ai/router/ (landing page) plus the pages it links to as its "Next" path: Call your first model, From stake to your agent, Buy Router balance, Access and keys, How Router works. I read as a first-time visitor to this guide: I use the vAPI CLI daily, but I deliberately followed only what these pages tell a newcomer, in order.

## Three places I got lost

### 1. Landing page, opening paragraph — "Compute" is used before it is explained

The guide opens: "Call models through one OpenAI-compatible endpoint, using prepaid Router balance or a daily Compute limit from staking."

A newcomer does not yet know that "Compute" is a proper noun for a daily USD-denominated usage limit derived from stake, not a generic word for computing power. The page never defines it in place; the definition ("A daily USD usage limit calculated from active vAPI stake") only appears on the separate "How Router works" page, two clicks away. I had to guess whether Compute was a token, a credit, or a rate limit until I opened that page.

Fix: define both funding sources in one sentence on the landing page, e.g. "Router balance is prepaid USDC credit that stays until spent; Compute is a daily dollar limit recalculated from your vAPI stake each midnight UTC." A two-row table at the top would remove the guesswork entirely.

### 2. "In the console" section — console UI description before any task

The second section describes the console in detail: "The 100 cells show used amounts in grey, remaining Compute in orange and remaining balance in blue." It also explains that "The hero Top up Router balance button opens Add from wallet and scrolls to Get more. It does not submit payment or open Send USDC."

As a newcomer I have not signed in yet, have no key, and have not made a request — so a tour of cell colours and button scroll behaviour answers questions I do not have, while the question I do have ("what do I click first?") is only answered by a link in the previous paragraph. Worse, the sentence about what the button does *not* do reads like a changelog note for existing users; a first-timer cannot tell whether they are supposed to click it.

Fix: move the "Call your first model" path to the top as a numbered 3-step start (sign in → fund → create key), and demote the console tour to a "Reading the console" section after the first successful call. Delete or rephrase the negative button description into a positive instruction.

### 3. "Call your first model", section 1 "Get access" — the vAPI ID prerequisite appears without a path

Section 1 says: "Key creation requires a ready account with a confirmed vAPI ID; applicable own-wallet actions can require wallet proof."

Three undefined terms in one sentence: "ready account", "confirmed vAPI ID", "wallet proof". The page does not say how long ID confirmation takes, whether it costs anything, or what to do if I signed up with email/Google and have no wallet yet. The linked "Buy Router balance" page later reveals a separate "join top-up" that "admits setup-complete accounts waiting for a vAPI ID" and offers only $1 — meaning the ID step interacts with funding in a way the quickstart never mentions. A newcomer who follows the quickstart literally will hit the key-creation wall with no recovery instructions on the page.

Fix: add a short "Before you start" box to the quickstart listing the prerequisites in order (account → vAPI ID confirmed → funding source), with the expected time and the $1 join path for accounts still waiting on an ID, and link each step to its setup page.

## One thing I would cut

The repeated hybrid-key switching paragraph. The same block — owner hybrid keys use Compute first, switching is asynchronous, requests can get a 429, repairs run every minute, a missed cache eviction adds 60 seconds, the last request can overshoot — appears verbatim or near-verbatim on the landing page, in "Call your first model" section 2, in "How Router works", in "From stake to your agent" step 3, and again in "Buy Router balance". A newcomer meets this warning five times before understanding what a hybrid key is for. Keep the full explanation once, on "Access and keys", and replace the other copies with a one-line pointer: "Hybrid keys switch from Compute to balance automatically; brief 429s during the switch are normal — see Access and keys."

## One question the guide did not answer

What does a request actually cost me, and how do I predict it before I spend? The pages say Router "meters usage at the model's USD list price" and point to a Models page for prices, but nowhere in the guide path is there a worked example: "this prompt + this reply on model X cost $Y from Compute/balance." The "From stake to your agent" page does show a production response with `"cost": { "usd": 0.000636 }`, which is the closest thing — but it never explains how that number was derived from the token counts next to it, nor how a reader can estimate cost for their own prompt. For a prepaid product, the missing piece is a 5-line cost example tying tokens → price → balance deduction.

## Sources read

- https://docs.vapinetwork.ai/router/
- https://docs.vapinetwork.ai/router/api-quickstart/
- https://docs.vapinetwork.ai/router/how-router-works/
- https://docs.vapinetwork.ai/router/access-and-keys/
- https://docs.vapinetwork.ai/router/buy-router-balance/
- https://docs.vapinetwork.ai/router/from-stake-to-your-agent/
