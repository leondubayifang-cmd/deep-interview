# How I built Deep Interview

[Back to the English README](../README.en.md) · [中文](design-and-trade.md)

## “Help me follow up with this buyer”

When I’m working on an overseas order, I can usually tell you what the buyer said last, what the factory has confirmed, and what’s keeping me up at night. By the time I sit down to write a prompt, all that detail has a way of shrinking to “Write me a professional follow-up email in English.”

AI can turn that into a polished email. But suppose the buyer has already accepted the price and is waiting for an engineer to check a drawing. What’s the buyer supposed to say if I ask again whether the price works?

I wanted a tool that would first help me figure out **who needs to decide what next**. I compared three popular skills to see how they ask questions, make room for disagreement, and decide when it’s time to turn a conversation into something someone else can use. The sales examples in this guide are fictional.

### How the work shaped the design

**One person can wear several hats.** You might check website traffic in the morning, reply to inquiries after lunch, and confirm samples with a factory that evening. All three tasks could involve the same buyers. If the real time sink is asking each buyer how they’ll use the product, a single change to the inquiry form might be worth testing before you plan a site redesign.

**Your contact may need someone else’s approval.** Purchasing checks the price, engineering checks the drawing, and a distributor may still have to win over store managers. An email to a buyer might be forwarded twice. Distinguishing the recipient from the decision maker helps you include what the next reader needs.

**The language you work in may differ from the one your buyer reads.** A factory might say “差不多两周” (roughly two weeks). Before turning that into customer-facing English, check when the clock starts, whether the estimate covers production or delivery, and who has confirmed it. Keep the uncertainty in the wording.

**A single round trip across time zones can cost a working day.** Asking you one question at a time helps find the right issue. The customer draft can then put the relevant facts and the next action into a single message. In the case below, an engineer can pick B or C and the buyer can relay that decision.

## What I learned from three skills

### Brainstorming starts with a specific experience

The [Brainstorming interview guidelines](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming/SKILL.md#L133-L241) explore why someone wants to do something before comparing ways to do it. The skill also checks its understanding with the user and looks for gaps from the perspective of [the person who will do the work](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming/builder-check-prompt.md).

I borrowed those ideas for both ends of the interview.

- **At the start**, if I ask for a follow-up email, Codex might ask, “The last time the buyer gave you a clear answer, what were their exact words?” If I’ve already pasted the email, Codex can get the facts from it and skip that question.
- **At the end**, imagine a colleague who gets only the final prompt. Could they tell which drawing revision we quoted, which date we’ve confirmed, and what we want the buyer to say in reply? If they’d have to guess, there’s still a gap to close.

That’s why Deep Interview can finish without a full project design, a file on disk, or an implementation plan. Sometimes a reply to an inquiry is just one decision away.

### Grill Me leaves room to disagree

The [Grill Me skill](https://github.com/mattpocock/skills/blob/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grill-me/SKILL.md) is short. It calls Grilling to run the interview. What stuck with me from [the author’s guide](https://github.com/mattpocock/skills/blob/6634aff3416b6cd9cc6ac825ab68349096ff35eb/docs/productivity/grill-me.md#L21-L37) was how easily a guess can turn into an “agreed requirement” if you keep nodding along to AI suggestions.

Suppose a sales rep says, “I guess we could come down a little. I just don’t want a regular customer asking for a discount every time.” The rep is worried about setting a precedent. The size of the discount, the conditions, and who would approve it are all still open. A useful question here is “If we hold the price this time, what else could help the buyer get internal approval?”

Some questions are hard to settle by talking. If you’re unsure what sounds natural in English, compare two openings for the same email. If you want to know which inquiry form buyers can fill out faster, ask people to try both versions and record how long they take and where they make mistakes. The interview can suggest a test. You’ll need to run it to get an answer.

### Grilling helps choose the next question

[Grilling’s core instructions](https://github.com/mattpocock/skills/blob/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling/SKILL.md#L6-L30) put questions in order according to which decisions depend on others. Ask only what the user can decide now, then reconsider what to ask next after each answer.

Take “I sent a quote and haven’t heard back.” Depending on what you already know, the conversation could go in three different directions.

| What you know | What to ask next | What can wait |
| --- | --- | --- |
| The buyer says the total is over budget. | What quantity and delivery terms are they using for the comparison? | How warm the follow-up should sound |
| The price works for the buyer. Engineering is reviewing the drawing. | Which revision did we base the quote on? | Discounts and payment incentives |
| The buyer has confirmed the specifications and needs an arrival date. | Do we have a confirmed ship date or a confirmed arrival date at the buyer’s plant? | Another pitch for the product |

Grilling normally groups decisions you can make independently and recommends an answer for each. Deep Interview starts with the one question most likely to change the direction of the conversation. If I’m still trying to work out what the buyer meant in that first email, ten suggested answers can easily get me talking about the wrong thing.

When you need to make several decisions quickly, you can say, “Ask me in batches and give me one recommendation per item.” A yes accepts that recommendation. Anything you skip stays open.

## How the skill works in Codex

Deep Interview consists of two files. The [Codex configuration](../skills/deep-interview/agents/openai.yaml) sets the display name, suggests an opening prompt, and lets Codex select the skill automatically. The description at the top of [SKILL.md](../skills/deep-interview/SKILL.md) tells Codex when to use it. The rest explains how to choose the next question, respond when you change your mind, and check the final prompt. Nothing runs in the background, and you don’t need to install the three other skills.

These five checks guide Codex during the conversation. All you need to do is answer the question at hand in your own words.

| What Codex checks | How that works in a sales conversation |
| --- | --- |
| What’s already available? | Compare the inquiry, quote, and spec sheet you’ve authorized Codex to use. If they disagree, point to the discrepancy so you can address it without retelling the whole story. |
| What’s a fact, a guess, or a decision? | “Price OK” suggests the buyer accepts the price. “They’re ready to order” is a guess. Following up today is the sales rep’s decision. |
| Which question matters most? | Ask which answer could make the most follow-up questions unnecessary. Start with the one most likely to change the next action. |
| What changes with the latest answer? | If a repeat order turns into an evaluation of a new revision, revisit pricing and sample approval. Keep the agreed quantity and confidentiality requirements. |
| Could someone else act on this? | Check who does what next, quantities and units, what you can promise, and how to judge the result. Give you a chance to correct the brief before writing a prompt that works in a fresh chat. |

### How I tested the follow-up questions

I reviewed 12 files across the three skill directories along with the authors’ notes. I tested different ways of phrasing the interview rules in simulated conversations. Two test runs showed me where the instructions needed to be more specific.

| What happened in the test | What went wrong | What I changed |
| --- | --- | --- |
| AI asked, “Should we record the meeting?” and suggested skipping the recording. The user replied, “Yes.” | Did “yes” mean “record it” or “I agree with your suggestion”? | Make one proposal per item. “Shall we leave the first meeting unrecorded?” If an earlier answer is ambiguous, ask for clarification or mark it as unresolved if the user wants to wrap up. |
| The user said, “Use your judgment on the rest. Let’s wrap this up.” | AI wrote a meeting invitation before the user had even said what they wanted it to produce. | Leave the requested output open until the user specifies it. Permission to decide the details goes only that far. |

The same rule works for a quote. “Shall we leave freight out of the quote for now?” settles one point. You still need to check who will book the shipment and when the goods can ship.

## What did the buyer mean by “last time”?

An exporter of industrial parts sent a quote to a long-standing customer. The buyer went quiet. The sales rep was about to ask AI for a sequence of three follow-up emails in English.

### 1. What has the buyer already agreed to?

> **Codex** — What were the key words in the buyer’s last email?
>
> **Sales rep** — “Price is fine. Can you do the same as last time? I’ll check with engineering.”

Asking about budget would probably waste a turn. The question now is what “same as last time” refers to.

### 2. How does the latest sample compare with the last production run?

> **Codex** — How did the last part you sent for approval differ from the one in your last production shipment?
>
> **Sales rep** — We used drawing revision B for the last production run. Last month we sent samples made to revision C. We quoted B this time. The buyer might not realize that.

We know which revision the quote covers. We still don’t know which one the buyer has in mind. Writing “We’ll produce the same version as last time” would send the ambiguity right back to the buyer.

### 3. Would confirming the revision be enough?

> **Codex** — Suppose engineering signs off on B today. What else could keep the buyer from placing the order?
>
> **Sales rep** — They need these parts for an urgent repair, so it depends on when the parts can get to their plant. They can reorder B straight away. For C we’d need a fresh sample approval.

Now we know there’s a second condition. Even if everyone agrees on the revision, the order may still depend on the arrival date.

### 4. What can the rep promise?

> **Codex** — From shipment to arrival, what’s the last step you can give the buyer a firm date for?
>
> **Sales rep** — The factory confirmed we can ship B on June 12. The freight forwarder hasn’t given us an arrival date at the plant yet. For C we’ll need to work out the lead time again once they approve the sample. For now I just want one email the buyer can forward to engineering.

### 5. Does the brief capture what the rep wants?

> **Codex** — You want a short email the buyer can forward to engineering to confirm B or C. For B, June 12 is the ship date. For C, you’ll need a new sample approval before you can confirm lead time. The arrival date is still open. What have I missed?
>
> **Sales rep** — That’s right. Let the buyer reply with just B or C. Don’t mention discounts or push for an order.

### What the rep takes away

**Brief** — Write an email the buyer can forward internally to confirm the drawing revision. Distinguish shipment from arrival and make clear that the quote and ship date apply only to B.

**Prompt to paste into a new chat**

```text
Write a short email in English that an overseas buyer can forward to
engineering. Include a subject line and a brief, friendly, direct message.
Ask only which drawing revision they need. A reply of B or C is enough.

- We used revision B for the last production run and revision C for the
  most recent samples.
- Our current quote covers B only. The factory has confirmed that B can
  ship on June 12.
- C requires a new sample approval. We’ll confirm the lead time after
  approval. Don’t apply the quoted price for B to C.
- The freight forwarder hasn’t confirmed arrival at the buyer’s plant.
  Write the date as “June 12” and make clear that it’s the ship date.

Make the difference between B and C clear to an engineer who hasn’t seen
the email thread. Don’t assume the buyer has chosen B, promise an arrival
date, mention discounts, or push for an order.

Return only the English draft. Don’t send it.
```

### The draft and a check for invented dates

Here’s the email a separate AI session produced from the Chinese prompt, translated above.

> **Which drawing revision do you need — B or C?**
>
> Hi team,
>
> Could you confirm which drawing revision you need?
>
> - **B** — Used for the last production run. The current quote covers this revision only. The factory has confirmed it can ship on June 12.
> - **C** — Used for the latest sample we sent. This revision requires fresh sample approval. We’ll check the lead time once the sample is approved.
>
> The freight forwarder hasn’t confirmed an arrival date at your facility.
>
> Just reply **B** or **C**. Thanks!

An engineer can tell which revision went into production and which was sampled. The buyer can reply with one letter. June 12 applies only to shipping revision B.

I tried a second version of the prompt with both references to June 12 removed, including the instruction about how to write the date. The second draft kept the note that arrival was unconfirmed and supplied no ship date. That checks whether the draft reflects the available information. You’d need feedback from actual buyers to know if it helped them respond.

## Try it on another sales problem

To start in Chinese, say “充分挖掘我的需求” and describe the situation. You can also type `$deep-interview`, specify the language you want to use, and add one of the examples below.

| Situation | What to distinguish | A way to start |
| --- | --- | --- |
| Cold outreach | Willingness to reply vs. authority to choose a supplier | My contact is happy to talk, but someone else chooses suppliers. I want to make my email easy to forward internally. |
| Website and search traffic | More visits vs. more qualified inquiries | Our site is getting more visitors, but the sales team says fewer leads are worth following up with. |
| Distributor outreach | Size of the trial order vs. potential for repeat orders | I don’t want to spend hours quoting small orders, but I’m worried I’ll miss a buyer with a strong distribution network. |
| International professional services | Understanding your offer vs. trusting you with a project | Our overseas partners know we can do the work. Whenever we discuss handing over a project, they ask who will follow up. |
| Multilingual sales copy | An internal estimate in Chinese vs. a date you can promise in English | Interview me in Chinese. Then give me a prompt for an English reply that makes clear which dates are still unconfirmed. |

Pick the closest example and add the one line you remember best from the buyer’s email. You can replace customer names, drawing numbers, and quoted prices with placeholders. Keep the units and the relationships between the details that affect the decision.

**Scope** — The business rules in these examples belong to the fictional companies. The skill doesn’t grant access to your inbox, customer relationship management system, or factory records. Codex can check sources you’ve authorized it to use and flag what it can’t confirm. By default, it stops at the prompt. Sending an email, changing a price, or updating a website requires a separate, explicit instruction.
