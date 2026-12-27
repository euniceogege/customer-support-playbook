# AI Connect Support Demo — Case Study

**By Eunice Ogege** — remote customer support and onboarding specialist, founder of Chinice Creative.

> Honest note: I am not a software developer and I do not claim coding expertise. This is a customer-support and onboarding case study based on the public AI Connect project (https://github.com/tensorpass/aiconnect). It shows how I would help non-technical customers understand, connect, and get value from a product like AI Connect. This documentation was prepared with AI assistance and reviewed for plain-English clarity.

---

## 1. The problem

AI Connect lets a website offer AI chat, answer-style search, or an "AI mode" that runs on each visitor's own AI account (for example ChatGPT, Claude, Gemini, or OpenRouter), connected through the AI Wallet extension or the TensorPass app.

That is powerful, but for a first-time, non-technical visitor it raises immediate questions:

- "Why is this website asking me to connect my AI account?"
- "Is this safe? Will the website see my password or my private chats?"
- "Do I have to pay? Whose account is being used?"
- "What do I click, and what happens if it doesn't work?"

If those questions are not answered in the first 60 seconds, visitors abandon the feature, contact support confused or worried, or assume the website is trying to charge them. The support challenge is therefore not technical — it is **trust, clarity, and a calm first step**.

**Support goal:** turn a moment of confusion into a confident first success, and reduce avoidable tickets with clear self-service guidance.

## 2. User journey (support view)

| Stage | What the user does | What they may feel | Support opportunity |
|---|---|---|---|
| Discover | Sees AI chat / search / AI mode on a website | Curious, unsure | One-line explanation: "Runs on your own AI account" |
| Prompt | Asked to connect AI Wallet or TensorPass app | Cautious: "Why? Is it safe?" | Reassurance + link to help article before sign-in |
| Connect | Signs in to their own AI provider and approves | Nervous about passwords/permissions | Step-by-step guide; remind them they sign in with their provider, not the website |
| First use | Asks a first question | Hopeful, testing | Suggest a simple first question so success is quick |
| Stuck | Error, no response, wrong account | Frustrated | Troubleshooting decision tree (section 5) |
| Confident | Uses AI features independently | Relieved, empowered | Check-in message + tip; invite feedback |

## 3. Support workflow

1. **Acknowledge first.** Name the feeling: "I understand — being asked to connect an account can feel worrying."
2. **Classify the ticket** in one line: connection, account/provider, billing confusion, error message, feature question, or feedback.
3. **Check the basics:** which website, which device/browser, which AI provider, exact error wording or screenshot.
4. **Give one clear next step** — numbered, plain English, with what success looks like.
5. **Confirm, don't assume.** Ask the customer to try it and tell you what they see.
6. **Close the loop.** Summarise what fixed it, link the relevant help article, and log the root cause.
7. **Feed improvements back.** Repeated questions become new help-centre articles or clearer onboarding copy.

**Response standards I work to:** first reply that acknowledges and sets an update time; no jargon without explanation; one action per step; never promise a fix time I cannot keep.

## 4. Sample help-centre article

### How to connect your AI account (and why you're being asked)

**Who this is for:** anyone who sees a prompt to connect an AI account while using AI chat, search, or AI mode on a website.

**Why you're being asked:** AI Connect runs these AI features on *your own* AI account, so the website does not pay for or control your AI usage. You stay in control of your account.

**What you need:** an account with an AI provider (for example ChatGPT, Claude, Gemini, or OpenRouter), and either the AI Wallet browser extension or the TensorPass app.

**Steps:**

1. Click the AI chat, search, or AI mode option on the website.
2. When prompted, choose how to connect: AI Wallet extension or TensorPass app.
3. Sign in to your own AI provider and approve the connection.
4. Return to the website and ask a simple first question to check it works.

**What success looks like:** the AI replies to your question, and you did not have to create a new account with the website.

**If it doesn't work:** check you are signed in to the correct AI account, refresh the page, and try connecting again. If you still see an error, note the exact message and contact support — a screenshot helps us help you faster.

## 5. Troubleshooting decision tree

```text
Customer cannot use AI features
|
+-- Were they asked to connect an account?
|     +-- No  -> Is AI chat/search visible? Try refreshing;
|     |         check browser/device; escalate if feature is missing.
|     +-- Yes -> Did they complete sign-in with their AI provider?
|               +-- No  -> Walk through connection steps one at a time;
|               |         confirm correct provider/account.
|               +-- Yes -> Is there an error message?
|                         +-- Yes -> Record exact wording/screenshot;
|                         |         match to known issues; escalate with details.
|                         +-- No  -> Ask a test question together;
|                                   check connection status;
|                                   reconnect if needed.
|
+-- Billing confusion? -> Explain it runs on their own AI account;
                          direct provider billing questions to their provider.
+-- Privacy worry?     -> Reassure, explain control, link help article;
                          never ask for passwords or codes.
```

**Golden rules:** never ask a customer for their password or verification code; change one thing at a time; confirm each step before moving on.

## 6. Escalation matrix

| Situation | Handle in support | Escalate to | Include in handover |
|---|---|---|---|
| "How do I connect?" / first-time confusion | Yes — guide + article | — | — |
| Wrong AI account connected | Yes — reconnect steps | — | Provider used |
| Repeated connection failure after basic checks | Basic checks first | Technical team | Device, browser, provider, steps tried, screenshot, exact error |
| Error message not in help centre | Record it | Technical team / docs owner | Exact wording, when it appears, frequency |
| Billing dispute with AI provider | Explain + signpost | Customer's AI provider | Summary given to customer |
| Privacy/security concern | Reassure + explain | Security/privacy contact if unresolved | Customer's exact concern, no sensitive data |
| Feature request / feedback | Thank + log | Product team | Customer's words and use case |
| Angry or vulnerable customer | Slow down, empathise, senior support if needed | Team lead | Tone, impact, what outcome they want |

## 7. Metrics / KPIs I would track

| Metric | Why it matters | Healthy direction |
|---|---|---|
| First-response time | Customers feel heard quickly | Down |
| Time to first successful AI use | Onboarding is working | Down |
| Connection completion rate | Fewer people abandon at sign-in | Up |
| Tickets per 100 new users | Guidance is preventing confusion | Down |
| Repeat-contact rate | Fixes actually stick | Down |
| Help-article views vs. tickets on same topic | Self-service is deflecting tickets | Articles up, tickets down |
| Customer satisfaction (CSAT) after resolution | Quality, not just speed | Up |
| Top 5 ticket reasons (weekly) | Shows what to fix in docs/onboarding next | Reviewed weekly |

I would review these weekly and turn the top ticket reasons into clearer onboarding copy or new help articles — support data should improve the product experience, not just close tickets.

## 8. Onboarding email sequence

**Email 1 — Welcome (day 0)**
Subject: Welcome — your first AI question takes 2 minutes

Hi [Name], welcome! You can now use AI chat/search that runs on your own AI account. Your first step: open [website], choose AI mode, and connect when prompted. It takes about 2 minutes, and this short guide walks you through it: [link]. Stuck? Just reply to this email — I'm happy to help. — Eunice

**Email 2 — Gentle nudge (day 2, if not connected)**
Subject: Need a hand connecting your AI account?

Hi [Name], no pressure — lots of people pause at the connect step. Quick reassurance: you sign in with your own AI provider, and you stay in control of your account. Here's the step-by-step: [link]. Tell me where you got stuck and I'll walk you through it.

**Email 3 — First success + tip (day 5)**
Subject: One useful thing to try with AI mode

Hi [Name], now you're connected, try asking: "Summarise this page in 3 bullet points." It's a fast way to see the value. What would you like AI to help with next? Reply and tell me — I read every message.

**Email 4 — Check-in (day 10)**
Subject: How are you getting on?

Hi [Name], how has AI mode been for you so far? If anything felt confusing, I'd love to know so we can make it clearer for everyone. And if it's working well, that's great to hear too.

## 9. FAQ

**Do I need to be technical to use AI Connect?**
No. If you can sign in to your AI account and follow on-screen prompts, you can connect. Support can guide you one step at a time.

**Why does it use my AI account instead of the website's?**
So the AI features run on your account, under your control — the website does not pay for or manage your AI usage.

**Which AI accounts can I connect?**
Examples include ChatGPT, Claude, Gemini, and OpenRouter. Always check the current project documentation for the latest list.

**Will support ever ask for my password or code?**
No — never. You sign in directly with your AI provider. Anyone asking for your password or verification code should be refused and reported.

**What if I don't have an AI account?**
You can create one with a provider you choose, or use the website's normal features where available.

**It connected, but nothing happens. What now?**
Refresh the page, confirm you're signed in to the correct AI account, and ask a simple test question. If there's an error message, send support the exact wording or a screenshot.

**Who do I contact for billing questions about my AI plan?**
Your AI provider handles your plan and billing. Support can explain how AI Connect uses your account, then point you to the right provider page.

---

## About this project

This case study demonstrates my strengths: remote customer support, onboarding, help-centre writing, support macros and workflows, escalation judgement, and plain-English explanation of a technical product for non-developers. It is a support/onboarding portfolio piece — not a claim of software development experience.

**Links:** Website https://sites.google.com/view/chinice · Payhip store https://payhip.com/Chinice · LinkedIn https://www.linkedin.com/in/eunice-sommie-3a59b1190/ · AI Connect https://github.com/tensorpass/aiconnect
