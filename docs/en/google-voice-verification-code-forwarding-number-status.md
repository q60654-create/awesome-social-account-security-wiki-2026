# Google Voice SMS Missing: Forwarding, Binding, Number State

> Part of the **Awesome Overseas Social Media Account Security & Risk Control Wiki 2026** — a de-commercialised technical troubleshooting wiki.

- **平台 / Platform:** GV
- **主站原文 / Source (中文):** https://facai.lol/blog/google-voice-verification-code-forwarding-number-status
- **Source (English):** https://facai.lol/blog/en/google-voice-verification-code-forwarding-number-status
- **速查卡 / Cheat sheet (中文):** https://telegra.ph/Google-Voice-收不到验证码的转发绑定与号码状态排查-速查手册-12-10
- **Cheat sheet (English):** https://telegra.ph/Google-Voice-SMS-Missing-Forwarding-Binding-Number-State-Quick-Guide-12-10
- **另一种语言 / Other language:** [中文](../zh/google-voice-verification-code-forwarding-number-status.md)

---

Author: Facai Research 编辑部 | Reviewed by: Facai Research 编辑部 | Last updated: 2026-12-10

> **Key Takeaway:** When Google Voice stops delivering verification codes, the cause is usually one of three things: forwarding points to a dead number, the number was reclaimed or is inactive, or the target platform still has an old number bound. Check them in that order before you retry anything.

Google Voice SMS missing is rarely a broken number. In most cases the code was sent, but it landed somewhere you are not looking, or the platform never sent it because the number on file is not the one you think. Work through number state first, then forwarding, then binding conflicts. Retrying the send button before you finish those three checks only burns your retry allowance and closes the window you need for diagnosis.

## Step 1: Classify the failure before you touch settings

Three symptoms look identical from the outside and have completely different fixes. Sort your case first so you do not spend an hour on the wrong layer.

- **No trace at all:** the platform says the code was sent, but Voice shows neither an SMS nor a voicemail. Suspect number state or platform-side rejection first.

- **A thread exists but will not open:** you can see the conversation entry, but tapping it shows a blank screen or an error. Suspect client cache and login state.

- **The code arrived at a different number:** the platform recorded an old number. This is a binding conflict, not a delivery problem.

Once you have classified the symptom, run the checklist below from top to bottom. It is ordered by cost: do not jump ahead to password changes or number replacement until the earlier rows are cleared.

## Information block: Google Voice code-receipt checklist

| Order | Check | How to judge | Action if it fails |

| --- | --- | --- | --- |

| 1 | Is the number still on this account? | Open Google Voice on the web and confirm the number is listed under your account | If the number is gone, it was reclaimed; obtain a new number |

| 2 | Is the number active? | Place an outbound call from the number and confirm it connects | Fix number usability before you troubleshoot receipt |

| 3 | Does forwarding point to a live device? | Check linked numbers and the forwarding toggle in Voice settings | If forwarding points to a retired number, switch it to a current one |

| 4 | Which number does the target platform hold? | Open the platform's account security page and read the last digits on file | Mismatch means a binding conflict; unbind, then rebind |

| 5 | Does the platform accept virtual numbers? | Run a control test on a similar platform | If only one platform fails, it is platform policy; follow the official page |

| 6 | Have you hit a retry limit? | Count how many times you pressed resend in a short window | Stop retrying and wait for the cooldown before the next attempt |

The order is the point. **Confirm the number still exists, then confirm forwarding works, and only then suspect the platform.** Operators who start by hammering resend exhaust the retry allowance and lose the ability to test anything for the rest of the window.

## Step 2: Forwarding decides where the code lands

Google Voice can forward SMS to linked numbers or keep messages inside the Voice app only. A misconfigured forward is the most common false alarm: the code did arrive, but it was pushed to a number you stopped using months ago.

1. Open Google Voice on the web and go to **Settings**. Find the list of linked numbers under the account section.

2. Review each linked number. **Delete or disable forwarding for any number that is deactivated, cancelled, or no longer in your hands.**

3. Confirm the state of the forward-to-linked-numbers toggle matches how you actually use the account.

4. Check the message list inside the Voice app separately, to rule out the case where the message is visible in-app but was never forwarded.

5. After saving, send a test SMS from another platform and confirm it appears where you expect.

One detail that gets missed: **forwarding is an account-level setting, not a device-level one.** Signing in on a new phone does not rewrite the forwarding rules that were set on the old device. Every device change requires a fresh review of the linked-number list.

## Step 3: Number state, because Voice numbers are not kept forever

A Google Voice number has to stay active. Long periods without use or without signing in can lead to the number being reclaimed, and once it is gone, no SMS will ever arrive again. The test is direct: **sign in to Voice on the web and check whether the number is still attached to your account.** If the number list is empty, or you are prompted to choose a number again, it is no longer yours.

After reclamation, waiting longer or switching browsers accomplishes nothing. The correct action is to obtain a new number and then update every account that depends on the old one. Update in this order: **security email first, then the bound phone number, then two-step verification.** Reversing the order can leave you without a recovery path halfway through.

Keep two things separate in your head: **number state and account state are different.** A Google account that signs in normally does not prove the Voice number is still attached. Verify each one on its own.

## Step 4: Binding conflicts, when the platform remembers an old number

A binding conflict looks like this: the number is visible in Voice, outbound calls work, but one specific platform never sends a code. The usual cause is that the platform's security settings still list an old number, or multiple verification methods exist and the system prefers a different channel.

1. Open the target platform's account security settings and read the last digits of the phone number on file.

2. If those digits do not match your current Voice number, **unbind the old number first**, then bind the new one.

3. Check whether email verification or an authenticator app is also enabled, and confirm which channel the code is actually using.

4. Do not chain unbind and rebind back to back. Leave an interval between them so you do not trip the platform's retry limit.

5. After rebinding, run one login test immediately and confirm the code arrives.

Another conflict source is **one number bound to too many accounts.** Some platforms cap how many accounts a single number can be attached to. Past that cap, a new binding appears to succeed but no code is ever delivered. Clear out bindings you no longer use before you try again.

## Step 5: Environment factors, so you do not blame the number for a network problem

If the number exists, forwarding is correct, and there is no binding conflict, look at the environment. Frequent changes of egress IP, jumping between datacenter and residential IPs, and signing into several accounts from one device in a short window can all cause requests to be downgraded. The actions are concrete:

- Pin one egress environment and do not switch it repeatedly during troubleshooting.

- Work in a clean browser profile so stale cookies do not distort your read of the login state.

- If you sign in by importing cookies, clear old cookies before importing, and do not change the password immediately afterward.

- Stop consecutive retries and give the system a cooldown period.

For the exact import sequence and the common failure modes, see [Cookie-Editor JSON import and login-state verification](https://facai.lol/blog/cookie-editor-json-import-guide). For the two-step verification path and recovery email setup, see [Telegram two-step verification and recovery email](https://facai.lol/blog/telegram-two-step-verification-setup).

## Anonymized case: three faults stacked on one account

An operator reported that Google Voice was not receiving codes from a social platform. Walking the checklist surfaced three problems at once:

1. The Voice number was still attached to the account, but **forwarding pointed to a retired number**, so codes were being routed away.

2. The target platform's security page still listed **a number from six months earlier**, a binding conflict.

3. During troubleshooting the operator pressed resend more than ten times, **tripping the retry limit** and blocking further requests for a while.

The fix order was: disable the wrong forward and delete the dead linked number; unbind the old number on the target platform and rebind the current Voice number; then stop all retries and wait out the cooldown before a single login test. After those three steps, codes arrived normally again. The lesson is that **single-point checks miss stacked faults**; walking the list in order is faster than guessing.

## When to stop and switch channels

If any of the following is true, further local tinkering has low return. Move to official channels or change your approach:

- Voice on the web no longer shows the number, confirming reclamation.

- The number can place calls, forwarding is correct, but several different platforms all fail to deliver codes.

- The target platform explicitly states that this number type is not accepted.

- The retry limit has been triggered and the attempt still fails after the cooldown.

For first-login security checks, device cleanup, and password-change order after account delivery, follow the [account first-login security checklist](https://facai.lol/blog/telegram-account-first-login-security-checklist). To browse deliverable account types and availability by platform, start from the [social accounts directory](https://facai.lol/social-accounts); for SMS verification and code-receipt support, see the [services directory](https://facai.lol/services). Telegram-specific device termination combined with 2FA is collected in the [Telegram zone](https://facai.lol/tg-zone).

One closing note: any claim that a number is guaranteed to stay available forever does not hold. Number state, platform policy, and account environment all change. What you can control is a fixed check order, so that when something breaks you eliminate causes in sequence instead of gambling on repeated retries.

## References

- [Google Voice Help: about numbers and accounts](https://support.google.com/voice/answer/115061), accessed 2026-05-12

- [Google Account Help: two-step verification and verification methods](https://support.google.com/accounts/answer/185839), accessed 2026-05-12

- [Telegram official FAQ: two-step verification and login](https://telegram.org/faq), accessed 2026-05-12

---

**主站原文：** https://facai.lol/blog/google-voice-verification-code-forwarding-number-status

**完整速查卡：** https://telegra.ph/Google-Voice-收不到验证码的转发绑定与号码状态排查-速查手册-12-10

**English mirror:** https://facai.lol/blog/en/google-voice-verification-code-forwarding-number-status

**English cheat sheet:** https://telegra.ph/Google-Voice-SMS-Missing-Forwarding-Binding-Number-State-Quick-Guide-12-10

_Released under CC BY 4.0. Reuse with attribution._
