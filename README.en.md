# Deep Interview

[中文](README.md) · English · [How it works in international sales](docs/design-and-trade.en.md)

**Talk through a tricky sales decision and turn it into a prompt you can give to AI.**

I work in international trade. When I write a prompt, I often struggle to explain what I need. Ask me to describe my ideal customer and I’ll be staring at a blank page. Ask me “Which of last month’s orders started with an email you nearly deleted?” and I know exactly where to start.

That’s why I built Deep Interview, a skill for Codex. Bring a rough idea, a customer email with identifying details removed, or a quote that went nowhere. Codex asks one question at a time by default. Once you’ve confirmed that Codex understood you, you get **a short brief and a standalone prompt you can paste into a new chat**.

## Try it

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

<details>
<summary>See sample form copy from a test run</summary>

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

</details>

If you’d said “Our factory can’t accept any order under 500 units,” the next question would change. At what point in the buying process does a customer need to see that limit?

## Install for Codex

If you have Node.js and Git, use the [Skills CLI](https://github.com/vercel-labs/skills) to install the skill for your user account.

```sh
npx skills add leondubayifang-cmd/deep-interview --skill deep-interview --agent codex --global
```

For a manual install, copy the entire [skills/deep-interview](skills/deep-interview) directory into `~/.agents/skills/`. Choose one installation method. The skill requires no additional skills or API keys.

Start a new conversation and type `$deep-interview` to invoke the skill directly. It defaults to Chinese. Add “Interview me in English” as in the example above to switch languages. Codex can also select the skill from a natural-language request such as “充分挖掘我的需求”. See the [Codex skills documentation](https://developers.openai.com/codex/skills/) for details.

## How three open-source skills shaped the interview

I compared the source files and guides for three skills to see when each asks a follow-up, offers advice, or decides the brief is clear enough. Each has its own listing on [skills.sh](https://skills.sh/). Grill Me and Grilling share the same interview logic.

| Skill | What I borrowed | How it plays out in the tumbler example |
| --- | --- | --- |
| [Brainstorming](https://skills.sh/obra/superpowers/brainstorming) | Start with a specific experience, then look for a counterexample. | Ask about the frustrating inquiry, then look for a 100-unit inquiry worth keeping. |
| [Grill Me](https://skills.sh/mattpocock/skills/grill-me) | Let users start the interview, push back, and change direction. | The sales rep reconsiders the 500-unit cutoff and leaves room for undecided buyers. |
| [Grilling](https://skills.sh/mattpocock/skills/grilling) | Ask first about decisions that could make later questions unnecessary. Reassess after each answer. | Once the goal is to spot retail trials, drop the questions about blocking inquiries and work out how to ask about intended use. |

**Why ask one question at a time?** If you’re still deciding whether to screen out small orders or prioritize distributors, asking for a cutoff, an error message, and exceptions all at once assumes you’ve already picked a solution. Once the direction is clear, you can ask for independent questions in batches and reply by number.

The [skill instructions](skills/deep-interview/SKILL.md) describe the interview process. The [Codex configuration](skills/deep-interview/agents/openai.yaml) sets the display name and suggested opening prompt. Deep Interview works on its own.

## Questions worth asking in international sales

| What you want AI to do | A question that might change the brief |
| --- | --- |
| Write a cold email in English | If the recipient forwards your email to a colleague, who do you hope will read it next? |
| Follow up with a buyer who’s gone quiet | What was the last thing the buyer explicitly agreed to? |
| Redesign your English website | What document does a buyer still need to share with colleagues to get you on the shortlist? |
| Send samples to a distributor | Which sample test will the distributor use to decide whether to run a retail trial? |
| Market professional services internationally | Before an overseas partner sends work your way, which responsibilities are they most anxious to clarify? |

These are examples. Your answers shape the next question. You can explain the background in Chinese and ask for a prompt that produces an English email, bilingual notes for a quote, or a document an overseas team can forward internally.

**[Read the full guide and the repeat order case study →](docs/design-and-trade.en.md)**

See how purchasing, engineering, and logistics can each read “same as last time” differently in a repeat order. The guide also shows how to check whether the final prompt preserves the conditions that matter.

## Set the pace

- “I can’t describe the tone I want. Show me two versions of the same paragraph so I can compare them.”
- “Ask in two batches. Give me one recommendation per item and I’ll reply by number.”
- “I’m leaning toward this plan. Show me a situation where it might fail.”
- “Let’s stop here. Just give me the prompt and flag anything we haven’t settled.”

By default, the interview ends with the prompt. Codex needs separate instructions to send email, change your website, or contact customers. To protect customer privacy, use job titles, relative dates, and anonymous reference numbers in your examples.

<details>
<summary>Beyond sales — do I need a new camera for my videos?</summary>

> **You** — I want to buy a camera. I’ve recorded a few videos, but I haven’t posted any.
>
> **Codex** — Think back to the last one. What stopped you from posting it?
>
> **You** — I sounded like I was reciting a textbook. Each take got stiffer.
>
> **Codex** — If the picture looked the same but you sounded like you were talking to a friend, would you post it?

If the answer is yes, try recording on your phone with a few keywords on a cue card. If the picture still makes the demonstration hard to follow, look for the exact detail viewers can’t see.

</details>

## Sources and license

[Design decisions and source versions](docs/design-and-trade.en.md) · [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Source snapshots for [Brainstorming](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming), [Grill Me](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grill-me), and [Grilling](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling).
