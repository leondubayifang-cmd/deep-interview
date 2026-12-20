# Deep Interview

**Stuck writing a prompt? Let AI interview you.**

Sometimes you know a draft feels wrong, but the only feedback you can come up with is “Try again.”

That’s why I built **Deep Interview**, a free, open-source skill for Codex. Start with a half-formed thought. By default, Codex asks **one question at a time** and uses each answer to choose the next question.

If you get stuck, it can show you examples to compare. Change your mind and the questions change too. Once you confirm what you want, you get **a short brief and a prompt you can paste into a fresh chat**.

[中文](README.md) · [Install](#install-for-codex) · [Work](#at-work) · [Everyday life](#everyday-life) · [International sales](#international-sales) · [Design](#what-i-borrowed-from-three-skills)

## What does “make my weekly update more professional” mean?

After installing the skill, try this in Codex.

```text
$deep-interview Interview me in English. Help me make my weekly update
sound more professional.
```

Here’s how the conversation might go.

> **Codex** — What happened after your last update that you wish had gone differently?
>
> **You** — I wrote “We’re short on testers.” My manager replied “Noted.” Come Friday, I was still working late on my own.
>
> **Codex** — What do you want your manager to do after reading this one?
>
> **You** — Tell me today whether someone can help me test for half a day tomorrow. We’re planning to release on Friday and still have two phone models to test.
>
> **Codex** — If no one’s available, who can decide whether to move the release?
>
> **You** — My manager. Flag the risk, but don’t say we’ve delayed the release. Three sentences for the team chat will do.
>
> **Codex** — So the message should ask for a staffing decision today and keep Friday as the planned release date. What did I miss?
>
> **You** — That’s it.

**Brief** — Get a yes or no today on testing help for tomorrow. Friday is still the target.

**Prompt to copy**

```text
Write a three-sentence progress update for my manager in our team chat.
Use a conversational tone. We plan to release on Friday and still need
to test two phone models. Ask my manager to confirm today whether one
person can help with testing for half a day tomorrow. Flag the risk to
Friday’s release if nobody is available. No delay has been approved.
```

Run that prompt and you might get this message.

> We’re aiming to release on Friday and have two phone models left to test. Could you let me know today if someone can help me test for half a day tomorrow? Without help, we may miss Friday’s release.

Your manager now knows **how many people you need, for how long, and when you need an answer**.

## Install for Codex

Deep Interview works on its own. If you have Node.js and Git installed, run this [Skills CLI](https://github.com/vercel-labs/skills) command in a terminal.

```sh
npx skills add leondubayifang-cmd/deep-interview --skill deep-interview --agent codex --global
```

Alternatively, copy the entire [skills/deep-interview](skills/deep-interview) folder into `~/.agents/skills/`. Keep `SKILL.md` and the `agents` directory inside it. Choose one installation method.

Open a new Codex chat. Type `$deep-interview` to invoke the skill directly. It defaults to Chinese, so specify your preferred language.

```text
$deep-interview Interview me in English. I have a presentation tomorrow
and too much material. Help me choose what to cover.
```

In Chinese, you can also put “充分挖掘我的需求” before or after your request, or send it on its own once you’ve shared the background. Codex uses context to select a skill. If the interview doesn’t start, use `$deep-interview` directly. [Learn more about Codex skills](https://developers.openai.com/codex/skills/).

## At work

Pick a situation close to yours and tell Codex what happened. The right column shows one possible follow-up. You don’t need to prepare the answers.

| You might start with | A question that could change the result |
| --- | --- |
| **Presentation** — I have 30 slides and five minutes. | If the group can make one decision before leaving the room, what should it be? |
| **Working across teams** — The design is late again. Help me follow up without sounding annoyed. | Which part would let your team start work today? |
| **Résumé** — I’ve worked in operations for three years. Every bullet starts with “responsible for” or “assisted with.” | What’s something you changed recently that saved someone else time? |
| **Job interview** — I left my last job after six months. I keep overexplaining it. | What did the last interviewer ask after you explained why you left? |
| **Pricing** — A customer said our proposal was expensive. Help me make a stronger case. | What were they comparing it with? |
| **Onboarding** — I need handover notes anyone can follow. | When you were last on vacation, which step made your colleague call you? |
| **Making videos** — I want a better camera. I’ve filmed several videos and posted none. | The last time you watched a take, what stopped you from posting it? |

<details>
<summary>Before buying a camera, find out what stopped you from posting</summary>

> **You** — I want to buy a camera. I’ve recorded a few videos, but I haven’t posted any.
>
> **Codex** — Think back to the last one. What stopped you from posting it?
>
> **You** — I sounded like I was reciting a textbook. Each take got stiffer.
>
> **Codex** — If the picture looked the same but you sounded like you were talking to a friend, would you post it?

If the answer is yes, try recording on your phone with a few keywords on a cue card. If the picture still makes the demonstration hard to follow, look for the exact detail viewers can’t see.

</details>

### Which meeting notes belong on the action list?

```text
$deep-interview Interview me in English. Help me turn today's meeting notes
into clear next steps. Someone said “We should have a first draft by
Wednesday.” Nobody else responded.
```

> **Codex** — What exactly did the person who said that agree to do?
>
> **You** — Lin agreed to check the design team’s schedule today. Wednesday was a guess.
>
> **Codex** — What would you like Lin to post in the group chat by the end of the day?
>
> **You** — Who’s doing the work and the earliest delivery date. If there’s no slot yet, when can we check again?

Lin agreed to **check the schedule today**. The designers haven’t confirmed Wednesday. After confirmation, the prompt can keep those facts separate.

```text
Draft meeting notes for our team chat in two columns, “Agreed actions”
and “Open questions.” Lin will check with Design and report back by the
end of today with an owner and the earliest delivery date. If there’s
no slot yet, ask Lin to give the next date for an update. Wednesday was
an estimate. Don’t list it as a deadline or name Lin as the designer.
```

**A different answer changes the next question.** If Design had already committed to Wednesday, Codex might ask, “Who needs to review the first draft?” If the notes already answer that, Codex can use them and move on.

## Everyday life

**What would a relaxing day with your parents look like?**

```text
$deep-interview Interview me in English. I want to take my parents to
Hangzhou for the day. The last itinerary had eight stops. It felt rushed.
```

> **Codex** — What was your favorite moment on your last trip together?
>
> **You** — My parents sat by the lake for ages, talking about when they were young.
>
> **Codex** — What would you like to make time for this trip?
>
> **You** — Hard to say. I just want it to feel relaxed.
>
> **Codex** — If you had an extra hour, would you visit one more place or sit by the lake a little longer?
>
> **You** — Another hour by West Lake. I’d love to hear their stories. They’ll want a nap after lunch, too. We can decide what to do when they wake up.

Now “relaxed” means something you can put in a prompt.

```text
Plan a day in Hangzhou for my parents and me. Find somewhere by West
Lake for tea in the morning and leave at least an hour to sit and talk.
Go back to the hotel after lunch for a nap. Suggest one optional activity
we can decide on when they wake up. If you don't know the hotel location,
leave travel times open.
```

| Everyday request | A question to try |
| --- | --- |
| **Gifts** — Dad always says he doesn’t need anything. | Last time you visited, what was he still using even though he complains about it? |
| **Language learning** — I know a lot of words but freeze when I speak. | Which recent conversation would you love to have another shot at? |
| **Messages** — I want to turn down an invitation without seeming distant. | If your friend remembers just one thing from your reply, what should it be? |
| **Home organization** — I think I need more storage. | When you came home yesterday, what was the first thing you didn’t know where to put? |

## International sales

I work in international trade. When I asked AI to draft an introductory email to an overseas law firm, the English sounded polished, but I could have sent that email to any firm. I wanted to show I understood their practice. What did “make it more personal” actually mean?

One question was much easier for me to answer.

> **Codex** — What would you love to hear back?
>
> **Me** — “How would you help our clients reduce the cost of managing patent renewals in China? Could you send us a fee comparison?”

That’s the **reply I’m hoping for**. I start with the firm’s website to understand its clients, then look at patent records. If there’s evidence those clients hold a substantial number of active patents in China, managing renewal costs may be a useful angle. I leave unverified counts and savings estimates out of the email.

Here’s how I’d start that interview.

```text
$deep-interview Interview me in English. I’m writing to an overseas law
firm. I’d like them to ask for a comparison of the costs of managing
patent renewals in China. Help me separate what I can back up from
what I still need to verify before drafting the email.
```

<details>
<summary><strong>Inquiry form case study</strong> · With a 500-unit minimum, should you block inquiries for 100?</summary>

```text
$deep-interview Interview me in English. I want to tighten up the inquiry
form on our English website. We’re getting too many requests for small orders.
```

Here’s a fictional example from a supplier of custom insulated tumblers.

> **Codex** — Which recent inquiry made you want to change the form?
>
> **You** — Another buyer just asked if we could print their logo on 100 tumblers. Our standard minimum is 500 units. I want to block anything below that.
>
> **Codex** — Think of the customers you’d most like to keep. Did any of them start by asking for just 100 units?
>
> **You** — Yes. One distributor wanted to test the product in two stores. A hard cutoff would have kept them out, too.
>
> **Codex** — If buyers were willing to answer one more question, what would help you decide whether to follow up?
>
> **You** — I’d like to know if it’s for a one-off event or a trial run in stores. Some buyers won’t know yet, so make it optional. Just draft the English copy for now. Don’t change the site.

**Your minimum order quantity (MOQ) tells buyers the smallest order you normally accept. Their inquiry tells you how many they want to try first.** Filtering out every inquiry below your MOQ could turn away exactly the kind of distributor you’re looking for.

Once you confirm the brief, the prompt might look like this.

```text
We sell custom insulated tumblers to overseas buyers. Our standard minimum
order quantity (MOQ) is 500 units. Write concise English copy for the
inquiry form on our website.

Help our sales team identify distributors planning a retail trial. Keep the
form open to one-time buyers and anyone who’s still deciding how they’ll
use the tumblers.

Write one sentence explaining the MOQ and one optional question about
intended use, with short answer choices. Don’t promise that we can accept
a 100-unit order. Don’t change the website.

Walk through the form as a distributor requesting 100 units for a retail
trial, a company requesting 100 for an event, and a buyer who’s still
undecided. Show how each could fill out the form and what the sales team
could learn from each response.
```

**See sample form copy from a test run**

> Our standard minimum order is 500 units, but you’re welcome to inquire about smaller quantities.
>
> **How do you plan to use these tumblers?** (Optional)
>
> - Trial order for resale
> - Regular resale
> - One-time purchase (e.g., events or gifts)
> - Other
> - Not sure yet

Two buyers can both enter 100 units. One selects a retail trial, the other an event. The sales rep can now follow up differently. Buyers can also skip the question. Submitting an inquiry does not commit the factory to accepting the order.

If you’d said “Our factory can’t accept any order under 500 units,” the next question would change. At what point in the buying process does a customer need to see that limit?

</details>

<details>
<summary>Five more sales examples, from buyer follow-ups to sending samples</summary>

| What you want AI to do | A question that might change the brief |
| --- | --- |
| Write a cold email in English | If the recipient forwards your email to a colleague, who do you hope will read it next? |
| Follow up with a buyer who’s gone quiet | What was the last thing the buyer explicitly agreed to? |
| Redesign your English website | What document does a buyer still need to share with colleagues to get you on the shortlist? |
| Send samples to a distributor | Which sample test will the distributor use to decide whether to run a retail trial? |
| Market professional services internationally | Before an overseas partner sends work your way, which responsibilities are they most anxious to clarify? |

These are examples. Your answers shape the next question. You can explain the background in Chinese and ask for a prompt that produces an English email, bilingual notes for a quote, or a document an overseas team can forward internally.

</details>

[Read the full repeat order case](docs/design-and-trade.en.md) · When purchasing asks for “the same as last time,” do they mean revision B from the last production run or revision C from the latest sample? Follow the interview from the original email to a draft an engineer can act on.

## What I borrowed from three skills

I compared the source files and guides for three open-source skills, looking at how each handles follow-ups, changes of mind, and missing information. Here’s what each contributed to the weekly update example.

| Source | What I borrowed | In the weekly update |
| --- | --- | --- |
| [Brainstorming](https://skills.sh/obra/superpowers/brainstorming) | Start with a concrete experience. Check for missing details before handing off the prompt. | The manager’s “Noted” reveals a missing staffing decision. |
| [Grill Me](https://skills.sh/mattpocock/skills/grill-me) | Question assumptions and leave room for the user to push back. | Who can actually delay the release if nobody is available? |
| [Grilling](https://skills.sh/mattpocock/skills/grilling) | Ask what could change the direction first. Reassess after every answer. | Once staffing comes up, find out what happens without help. Formatting can wait. |

Grill Me calls Grilling. They share the same interview logic. You don’t need to install any of these skills separately. Deep Interview adapts these ideas to everyday conversations. By default, it asks **one question at a time**. If an answer changes the direction, Codex can skip questions that no longer matter.

[Design notes, source versions, and sales tests](docs/design-and-trade.en.md) · [Interview instructions](skills/deep-interview/SKILL.md) · [Codex configuration](skills/deep-interview/agents/openai.yaml)

## Set the pace

- “I can’t describe the tone I want. Show me two versions of the same paragraph so I can compare them.”
- “Ask in two batches. Give me one recommendation per item and I’ll reply by number.”
- “I’m leaning toward this plan. Show me a situation where it might fail.”
- “Let’s stop here. Just give me the prompt and flag anything we haven’t settled.”

By default, the interview ends with a brief and a prompt. Paste the prompt into a new chat or ask Codex to use it to draft a first version. Sending email or changing a website requires separate instructions. Remove names, contact information, and internal identifiers from sensitive material before sharing it.

## Sources and license

[Design decisions and source versions](docs/design-and-trade.en.md) · [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Source snapshots for [Brainstorming](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming), [Grill Me](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grill-me), and [Grilling](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling).
