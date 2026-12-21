# Ad Ops Team Roles: Account Assets vs. Campaign Chain

> Part of the **Awesome Overseas Social Media Account Security & Risk Control Wiki 2026** — a de-commercialised technical troubleshooting wiki.

- **平台 / Platform:** 通用
- **主站原文 / Source (中文):** https://facai.lol/blog/ad-team-roles-hiring-2026
- **Source (English):** https://facai.lol/blog/en/ad-team-roles-hiring-2026
- **速查卡 / Cheat sheet (中文):** https://telegra.ph/广告投放团队岗位分工与招聘画像账号资产与投放链路怎么划边界-速查手册-12-21
- **Cheat sheet (English):** https://telegra.ph/Ad-Ops-Team-Roles-Account-Assets-vs-Campaign-Chain-Quick-Guide-12-21
- **另一种语言 / Other language:** [中文](../zh/ad-team-roles-hiring-2026.md)

---

> **Key Takeaway:** Split your ad team into four lines — campaign, creative, data, and account infrastructure — and write the decision rights into each one. When account login state has a named owner, budget shifts, creative takedowns, and anomaly responses stop waiting on a group chat.

The core question is not how many people you hire. It is who is allowed to make which judgment. The more automated the ad platform becomes, the more precisely a team must answer "who decides." Start by writing the four roles as executable actions, then talk about headcount and ratios. If role boundaries are unclear, every budget change, creative takedown, and account anomaly lands in the same chat and waits for a reply.

## What do the four roles actually own?

Split the team into four roles, each accountable for one class of outcome. The benefit of this split is diagnostic speed: when something breaks, you can point to the person who owes a judgment instead of having everyone stare at the same dashboard.

- **Campaign role:** owns budget allocation, bidding strategy, account structure, and loss-cutting. Accountable for "is the money being spent correctly," and decides when to pause and when to scale.

- **Creative role:** owns scripts, shooting or design, editing, and version iteration. Accountable for "is there a steady supply of testable hypotheses," not for polishing one piece the team believes is perfect.

- **Data role:** owns tracking definitions, attribution interpretation, report automation, and experiment design. Accountable for "the whole team agrees on what counts as working."

- **Account infrastructure role:** owns account assets, login environments, 2FA and recovery email, SMS verification channels, and the handover of cookies and session files. Accountable for "the other three roles are not interrupted by login problems."

The fourth role is routinely missing from pure media-buying methodology, yet any team running Telegram, TikTok, Facebook, Instagram, and Discord at the same time depends on login state as a precondition for delivery. A failed cookie import, a changed 2FA password, or a stranger's session sitting in the device list will stop campaigns on the spot. That work needs a named owner, or it becomes "everyone should handle it, so nobody does."

## Why should ratios change by stage instead of following a fixed formula?

Ratios are grown, not calculated. The center of gravity differs across three stages:

- **Exploration:** one person covering several roles is normal. Campaign doubles on data, creative is topped up with external capacity, and the account infrastructure work sits with the lead. The goal is to prove the path from spend to order; fine-grained division of labor is meaningless here.

- **Growth:** one campaign person paired with one or two creative people is a common starting point. Pulling the data role out of a part-time arrangement often matters more than adding another media buyer, because the cost of inconsistent definitions scales with the budget. Account infrastructure should also become independent at this point — once you run accounts across several platforms, login-state maintenance eats the campaign person's day.

- **Maturity:** roles split into a judgment layer and an execution layer. Automation takes over monitoring and bid adjustment, and people stay on strategy, creative direction, and cross-team coordination.

One thread is worth remembering: execution work is shrinking and judgment work is appreciating. Generative tools have crushed the scarcity of creative output, but the ability to define a problem, read the language of data, and talk to the algorithm has not devalued. Ratios change; the value of judgment does not.

## Who has the final word on attribution — campaign or data?

The rule is simple: **data sets the definition, campaign uses the definition**. The data role owns tracking method, attribution rules, and report field definitions; the campaign role makes budget and bidding calls inside that definition. If a definition needs to change, both sides confirm in writing and keep a record, so the post-mortem does not turn into two competing narratives.

The same logic applies between creative and campaign, where the most common fight is "who decides what we test." An executable split: campaign proposes the test objective (for example, validating an audience or placement), creative proposes the test hypothesis (for example, validating the first three seconds of an opening), and data sets the pass/fail criteria (which metric, over how many days). Three questions settle the boundary — who raises the request, who issues the judgment, who executes. Answer them and most friction dissolves inside the process.

## What should the account infrastructure role do every day?

The value of this role is not "knows how to log in" but "makes login state reproducible." Write the daily actions as a checklist the team can follow directly:

1. Create a separate browser profile for each platform account. Before logging in, confirm the profile is in a logged-out state, then import the cookie.

2. When importing with Cookie-Editor, confirm the JSON is in array format. Refresh the page to verify login state. If it still fails, first check whether the **domain** matches the current site and whether **expirationDate** has passed; if needed, run **Delete All** before importing again.

3. Enable two-step verification on Telegram accounts via Settings → Privacy and Security → Two-Step Verification → Set Password. Bind a recovery email and complete the email verification.

4. After delivery or handover, immediately change the password, enable 2FA, clear unknown devices and active sessions, and check whether any unknown bot or unknown API is bound to the account.

5. For the first 7 days on a new account, do not mass-message, do not add large numbers of friends, and do not switch IPs frequently. Never reuse the same cookie across multiple devices for one account.

6. Review the device list once a week and terminate unknown sessions. Check again after a full 24 hours and terminate any unknown device still online.

These actions look trivial, but they determine whether a campaign can start on schedule. Account assets are a resource like budget: someone must own the outcome. The category structure on the [Telegram zone](https://facai.lol/tg-zone) and the [social accounts directory](https://facai.lol/social-accounts) can serve directly as field references for your asset ledger.

## What should you test in interviews, and what should you skip?

Ask fewer tool-name questions. Platform interfaces change every quarter and tool fluency depreciates within three months. Design interviews around situations close to real work and watch where the candidate's first reaction points.

- Give a redacted account case and observe the order of diagnosis: account structure first or creative first, which metrics get questioned first.

- Ask for a full account of a failure: did they discover creative fatigue only after the budget burned out, or did monitoring cut losses early? Quality of review predicts performance better than a success story.

- For creative, do not stop at the portfolio. Look at the iteration record: the version differences from first draft to a scaling asset reveal whether the testing method is systematic.

- For data, hand over a report with messy definitions and see whether the candidate questions the definitions first or rushes to produce charts.

- For account infrastructure, present a "cookie imported but functions are restricted" scenario and see whether the candidate checks expiry and environment consistency before swapping the account.

One extra question — "how do you make your colleagues' decisions faster?" — often predicts performance better than "how large a budget have you managed?" Team structure is itself a media strategy.

## Outsource or build in-house?

There is one test: is this capability part of the decision foundation? If yes, build it.

- **Good candidates for external capacity:** stages with volatile creative demand, rapid market testing in a new region, non-core report maintenance.

- **Build in-house:** attribution and data definitions, core creative style and brand voice, account assets and login environment management. The first two are the decision foundation; the third is the precondition for delivery.

- **Common middle ground:** keep campaign, data, and account infrastructure as three in-house "brain" roles, and run creative as a hybrid — core members set direction, external capacity executes.

Whichever you choose, write the acceptance criteria first: what counts as on target, what counts as an anomaly, who responds to anomalies, and how fast. A partnership without clear definitions turns even its guarantee clauses into arguments.

## How do you choose between the three collaboration models?

The table below compares process and risk structure only. It contains no pricing; terms follow the live page and contract.

| Dimension | Fully in-house | Hybrid | Fully external |

| --- | --- | --- | --- |

| Decision speed | Fast, short chain | Medium, needs a fixed handover rhythm | Slow, depends on external scheduling |

| Definition consistency | High | Medium, needs a written definitions doc | Low, easy to talk past each other |

| Control of account login state | High, you own the environment | Medium, needs clear handover and password rules | Low, anomaly response is reactive |

| Best-fit stage | Growth and maturity | Growth transition | Exploration |

| Main risk | Insufficient staffing elasticity | Handover gaps | Loss of control over attribution and assets |

Before choosing, ask three questions: who maintains account login state, who signs off on definition changes, and how fast anomalies get a response. If you cannot answer all three, any model will drift. To review service categories and what is currently listed, start from the [services directory](https://facai.lol/services) and the [product overview](https://facai.lol/products); specifics follow the live page.

## How should a team hand off an account anomaly without losing information?

The most common break point in an ad team: an account fails, campaign assumes it is a creative problem, creative assumes it is an account problem, and by the time anyone confirms the cause, the guarantee window has passed. Write the anomaly handover as a fixed template that anyone can submit in the same format:

1. Order number and delivery time.

2. First login time and a failure screenshot; the screenshot must show system time.

3. The original error text, including error code and message.

4. A statement of whether the password was changed, whether the email or phone number was rebound, and whether any third-party tool was used.

Only complete information lets you determine whether this is a delivery problem or a usage problem. If within 24 hours of first login the account cannot log in, the password was changed, it was banned on delivery, or it clearly does not match the description, it is handled under the replacement guarantee. Beyond that window, or after a password change, rebinding, resale, or prohibited use, the guarantee does not apply. Facebook durable accounts carry a separate 90-day quality guarantee covering non-human login failures and passive bans; password changes, rebinding, prohibited content, and automation tools fall outside it. Write these boundaries into the team document in advance instead of digging them up after an incident.

Common errors also need a single response standard. On **PEER_FLOOD**, stop proactive private messaging and mass messaging for 24 to 48 hours immediately. On **Too Many Attempts**, stop retrying, wait 24 hours, and change IP and device. On **Checkpoint**, complete verification through the in-app prompt and use the official appeal channel; do not keep logging in repeatedly. If functions are restricted after a cookie import, re-export the cookie and align user agent, timezone, and language before judging whether the account is in a rate-limited period. More troubleshooting paths are collected in the account-security series on the [blog list](https://facai.lol/blog), including practical write-ups such as [2FA and login-state management](https://facai.lol/blog/2fa-login-security-session-management-2026).

## How do you speed up information flow between roles?

Competitiveness is not headcount; it is the speed of information flow. The practical move is to make the decision chain explicit: for every key decision, mark who raises the request, who issues the judgment, who executes, and how often it is reviewed. Once the chain is written down, redundant steps and break points surface on their own.

1. List every high-frequency decision: budget adjustment, creative takedown, attribution definition change, account anomaly escalation.

2. For each decision, mark the requester, the judge, and the executor.

3. Check for decisions with multiple judges or with no judge at all.

4. Set a review cadence and trigger condition for each decision.

5. Re-audit the chain once a quarter and adjust role ownership as the stage changes.

Draw the lines clearly and automation serves people instead of people orbiting the tools. When account assets, campaign budget, and creative capacity each have an owner, the team stops re-arguing every decision from scratch.

## FAQ

### Does an ad team need all four roles?

Not necessarily. In exploration, one person covering several roles is common: campaign can double on data, creative can start with external capacity, and the lead covers account infrastructure. Prove the path from spend to order first, then split out the data and account infrastructure roles as scale grows, so you do not carry the headcount burden too early.

### Who has the final word on attribution?

Data sets the definition, campaign uses it. Definition changes need confirmation from both sides and a written record. Creative testing follows the same pattern: campaign raises the objective, creative raises the hypothesis, data sets the pass/fail criteria.

### Is a portfolio enough when interviewing creative candidates?

No. A portfolio shows outcomes only. Look at the iteration record: the version differences from first draft to a scaling asset reveal whether the testing method is systematic. Ask the candidate to explain the hypothesis and verification behind each change.

### Why does account infrastructure deserve its own role?

Because login state is the precondition for delivery. An expired cookie, a changed 2FA password, or an unknown device online will each stop campaigns. That work needs a named owner, or it becomes everyone's job and no one's.

### Which functions suit external capacity, and which must be built in-house?

Volatile creative demand, rapid testing in new markets, and non-core report maintenance suit external capacity. Attribution and data definitions, core creative style and brand voice, and account assets and login environment management should be built in-house, because they are the decision foundation and long-term assets.

## References

- [Telegram FAQ (two-step verification and device management)](https://telegram.org/faq), accessed 2026-10-04

- [Telegram official support and appeal entry](https://telegram.org/support), accessed 2026-10-04

- [Google Account Help (sign-in and security)](https://support.google.com/accounts), accessed 2026-10-04

- [Instagram Help Center](https://help.instagram.com/), accessed 2026-10-04

- [TikTok Help Center](https://support.tiktok.com/), accessed 2026-10-04

---

**主站原文：** https://facai.lol/blog/ad-team-roles-hiring-2026

**完整速查卡：** https://telegra.ph/广告投放团队岗位分工与招聘画像账号资产与投放链路怎么划边界-速查手册-12-21

**English mirror:** https://facai.lol/blog/en/ad-team-roles-hiring-2026

**English cheat sheet:** https://telegra.ph/Ad-Ops-Team-Roles-Account-Assets-vs-Campaign-Chain-Quick-Guide-12-21

_Released under CC BY 4.0. Reuse with attribution._
