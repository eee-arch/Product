# Upstox — First Pitch Onboarding

> How Upstox can convert India's 155 million inactive demat accounts into confident first investors

| | |
|---|---|
| **Author** | Rohitha Srija Chitturi — 3rd Year Engineering Student |
| **Contact** | srijarohitha@gmail.com · [linkedin.com/in/rohitha-srija](https://www.linkedin.com/in/rohitha-srija) |
| **Version** | 1.0 — April 2026 |
| **Status** | Draft |

---

## 01 — Problem Statement

### Who is this user?

The user Upstox is losing is not a sophisticated trader. They are a 20-something student or young professional trying to find a safe and trustworthy place for their small savings. For a large organisation the amount is not much. But for a student with a handful of dreams and pocket money carefully set aside — it is everything. That emotional weight is something no trading app in India has truly understood yet.

### What happens when they open the app?

When this user opens Upstox for the first time they are met with financial terms that have no explanation and no context. There is no clarity, no guided path, no safety net. They feel inadequate for not knowing things they were never taught. Eventually out of frustration they invest somewhere they should not have — without understanding why — and it goes wrong.

### The moment trust breaks completely

They wake up one morning and see green on their screen. Prices went up. There is a profit showing. They try to act on it, the page refreshes and it is gone. All red. Stagnant. They stop opening the app. They leave a one star review. And they tell their friends not to bother.

One bad experience does not cost Upstox one user. It costs an entire referral network.

### Why this matters

- India has 207 million demat accounts yet only 1 in 4 is active — roughly **155 million inactive accounts**
- India added **46 million new demat accounts in 2024** alone
- By FY2025, nearly **40% of all individual investors were under 30**
- The median investor age dropped from 38 in 2018 to **32 in 2024**

This is the fastest growing investor demographic in Indian history. But the product experience was never designed to make them feel like it was built for them.

---

## 02 — User Personas

### Persona 1 — Srija, 21, Engineering Student

> *"I watched every video. I was ready. Then I opened the app and felt like a fraud."*

Srija has spent months watching content about personal finance. She tells herself: if not now, when? She downloads Upstox after seeing an ad that promised investing is for everyone.

The first impression is good. The deep purple UI feels premium and trustworthy. Then screen after screen appears with no progress bar and no explanation of why each document is needed. Her student brain, raised on warnings about online scams, quietly asks: are they going to take my money? She postpones completing her account. She never comes back.

| | |
|---|---|
| **Goal** | Build something of her own, slowly, while she is young enough for compounding to matter |
| **Fear** | Losing the little she has to something she does not understand |
| **Behaviour** | Watches more videos instead of taking action. Keeps delaying her first trade |
| **Breaking point** | Heavy authentication with zero explanation of why each step exists |

---

### Persona 2 — Rohit, 25, Working Professional

> *"I finally had money, did my research, and the app humiliated me in front of my friends."*

Rohit wants a house, an early retirement, and a peaceful life. He does his research, talks to friends, thinks it through — then puts his money in.

Two days later he opens the app. Everything is green. His portfolio is up. He calls his friends over to show them. By the time they lean in to look the screen has refreshed. All red. Stagnant. His friend laughs. That is the last time Rohit opens Upstox — not because the market went down, but because the app made him look like a fool.

| | |
|---|---|
| **Goal** | Build quietly toward a house, early retirement, and financial peace |
| **Fear** | Looking financially illiterate in front of people who respect him |
| **Behaviour** | Over-researches before acting, relies on social proof, shares wins publicly |
| **Breaking point** | The P&L refresh that turned a proud moment into public embarrassment |

---

## 03 — Goals and Success Metrics

| Goal | Metric | Timeline |
|---|---|---|
| **Activation** | Increase 7-day first trade rate from 30% → 45% (month 5) → 60% (month 10) | 5 & 10 months |
| **Inactive Accounts** | Reduce inactive account ratio from 75% → 50% (accounts placing ≥1 trade within 30 days) | 8 months |
| **P&L Trust** | Reduce P&L-related 1-star Play Store reviews by 60% | 6 months |
| **Referral Rate** | Increase referral rate among newly activated users from ~0 → 0.3 referrals per active user in first 30 days | 10 months |

---

## 04 — Current User Journey

> Every observation is grounded in actual app screenshots taken in April 2026.

**Step 1 — The Download**
Srija downloads Upstox after seeing an ad. The deep purple UI feels premium. First impression is positive.

**Step 2 — The Signup Wall**
The signup flow begins reasonably but never ends. Screen after screen asks for documents with no progress indicator and no explanation of why each step is required. She postpones and decides to explore as a guest first.

**Step 3 — The Guest Experience**
The home screen looks clean. But when she taps into Stocks she sees Infosys at ₹1,177 and Bajaj Finserv at ₹1,781. She has ₹500 she was thinking of starting with. Nobody told her she could start with cheaper stocks.

**Step 4 — The Jargon Wall**
She taps into MF. The search bar says *Search for ELSS*. She has never heard that word. There is no tooltip, no tap-to-learn, no "what is this" button anywhere on the screen.

**Step 5 — The Supermarket Problem**
She taps More expecting a beginner guide. Instead she finds car insurance, bike insurance, personal loans and loans against mutual funds. She came to invest ₹500. The app is trying to sell her a loan.

**Step 6 — The Breaking Point**
A banner sits at the top of every screen: *You are a few steps away from opening your account.* It does not feel like encouragement. It feels like a locked door. She closes the app. Two weeks later she clears storage and it is gone. She becomes one of the 155 million inactive demat accounts India is quietly counting.

---

## 05 — Proposed Solution: First Pitch Onboarding

> The solution is not a redesign. It is a sequencing change. Meet the user where they are, give them a safe space to learn, and create genuine emotional investment before asking for documents or money.

### Feature 1 — The Toss

Before asking for a single document, show the user a warm, human preview of everything that is coming — not a legal disclaimer but a genuine heads-up in plain language.

> **Example copy:** *"Here is what we will ask you for. PAN card so we know it is really you. Bank details so your money reaches you safely. 2 minutes of your time so you never have to do this again. We have got your back on this journey."*

Transparency kills fear. A single screen showing the full signup map with a progress bar reduces dropout before it begins.

---

### Feature 2 — The Practice Match

Before completing KYC, let the user place a simulated trade with virtual money on stocks they recognise — Zomato, Tata, Infosys. They experience buying, watching numbers move, seeing what P&L looks like. No real money, no risk.

This creates the **endowment effect** — people value things more once they feel ownership. Srija has now invested time and curiosity into a practice portfolio. Leaving feels like abandoning progress, not closing an app.

After the session: *"You just made ₹340 in practice — ready to make it real?"*

The KYC is no longer a barrier. It is the bridge from her practice world to the real one. If she still skips, her practice gains expire after 7 days — gentle urgency without pressure.

---

### Feature 3 — The Tag

After the practice match, the user receives a small badge: **First Pitch Complete.** She now has an identity within the app before placing a real trade. Walking away means giving that up.

---

### Feature 4 — Contextual Tooltips

Every financial term — ELSS, CAGR, TPIN, DDPI, T+1, Tracking Error, Expense Ratio — gets a tap-to-expand inline explanation right where it appears. Not a separate glossary. In the moment of confusion, in plain language.

> **Example:** *"ELSS is a tax saving mutual fund. Think of it as investing money and getting a tax benefit at the same time. Popular with salaried people and students with part-time income. Tap to explore."*

First priority: ELSS — it appears in the MF search bar before the user has done anything else.

---

### Feature 5 — Progressive Disclosure

The current app shows everything to everyone — insurance, loans, F&O, commodities, advanced charts — before a user has placed their first trade.

The fix is a **mode toggle**: new users see three options — *Invest in Stocks, Invest in Mutual Funds, Learn How It Works.* Power users unlock the full view. No features are removed. They are sequenced.

---

## 06 — Requirements

### Functional Requirements

- Signup preview screen showing all KYC steps with plain language explanations before the flow begins
- Progress bar across all signup steps showing current position and estimated time remaining
- Simulated trading environment with at least 20 recognisable Indian stocks available for practice
- Virtual portfolio persists for 7 days if KYC is not completed, creating a re-engagement window
- Practice-to-real conversion prompt triggered immediately after first simulated trade
- Inline tooltip system covering minimum 15 financial terms, prioritised by first-screen exposure
- Simplified home mode for users who have not yet completed their first real trade
- P&L data refresh synchronisation to eliminate inconsistency between sessions

### Non-Functional Requirements

- Tooltip load time under 200ms to prevent flow interruption
- Simulated trading environment must mirror real market data with a clear *Practice Mode* label
- All new copy must target a Class 8 reading level in both English and Hindi
- Signup preview screen must be accessible without completing any step of the KYC flow

---

## 07 — Out of Scope

The following are deliberately excluded to maintain focus. They are valid future opportunities but not part of this initiative.

- F&O, commodity or derivatives onboarding
- AI-powered stock recommendations or robo-advisory features
- Social or copy trading functionality
- Redesign of the trade execution screen for existing active users
- Customer support infrastructure overhaul

---

## 08 — Risks and Open Questions

### Risks

| Risk | Mitigation |
|---|---|
| **Regulatory** | SEBI guidelines on simulated trading may require disclosure language. Legal review needed before shipping the Practice Match feature. |
| **Engagement drop-off** | If Practice Match is too engaging, users may prefer it over real KYC. Time-limiting the practice session to 7 days mitigates this. |
| **Tooltip fatigue** | Too many tooltips create noise. First-screen terms only in version one. |
| **P&L fix dependency** | The P&L refresh inconsistency may be an infrastructure issue requiring backend work. Engineering coordination needed early. |

### Open Questions

- What is the current KYC dropout rate at each individual step? This would significantly improve targeting of the Toss feature.
- Has Upstox internally defined "active user"? The 30-day first trade benchmark used here should be validated against internal definitions.
- What is the current P&L refresh interval — is the inconsistency a known bug or a data architecture decision?
- Would a Hindi-first version of the Practice Match increase activation in Tier 2 and Tier 3 cities?

---

*Rohitha Srija Chitturi · srijarohitha@gmail.com · [linkedin.com/in/rohitha-srija](https://www.linkedin.com/in/rohitha-srija) · April 2026*
