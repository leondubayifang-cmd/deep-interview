# Deep Interview

[中文](README.md) · English

A Chinese-first Codex skill that helps you turn a rough idea into a prompt someone else can use. It asks one question at a time, follows up on your answers, and checks that it understood your priorities before drafting the prompt.

## An example

> **You** — I want a new camera for my videos. I’ve filmed a few, but I haven’t posted any.
>
> **Agent** — Think back to the last one. What stopped you from posting it?
>
> **You** — I sounded like I was reading a textbook. Each take got stiffer.
>
> **Agent** — If the picture looked the same but you sounded like you were talking to a friend, would you post it?
>
> **You** — Yes. I’ll try my phone first. I have half an hour to prep and want to post this week. The video is for people who just got their first houseplant.

After you confirm the brief, the resulting prompt might read like this.

```text
Help me prepare a phone video for first-time plant owners about when to water
a plant. I want to publish this week and have 30 minutes to prepare. Make a
cue card I can glance at while filming, with keywords and actions to show on
camera. Skip the full script. I want to sound like I'm talking to a friend.
Use my current phone and leave out gear recommendations.
```

## Install for Codex

With Node.js and Git available, use the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add leondubayifang-cmd/deep-interview --skill deep-interview --agent codex --global
```

For a manual install, copy the entire [skills/deep-interview](skills/deep-interview) directory into `~/.agents/skills/`. Choose one installation method. The skill contains [instructions](skills/deep-interview/SKILL.md) and [Codex UI metadata](skills/deep-interview/agents/openai.yaml). It needs no additional skills or API keys.

Start a new conversation and type the following to invoke it explicitly.

```text
$deep-interview Interview me in English about a team meeting I want to shorten.
```

The default language is Chinese. Codex can also select the skill from a natural-language request such as “充分挖掘我的需求”. See [Codex skills](https://developers.openai.com/codex/skills/) for details.

## Steering the interview

| What you need | What to say |
| --- | --- |
| Concrete examples | Show me two versions of the same paragraph with different tones. |
| A challenge | Give me a situation where my current plan would fail. |
| Faster decisions | Ask in two batches. Give me one recommendation per item so I can reply by number. |
| An early draft | Wrap up now. Give me only the prompt and mark unresolved details. |

The interview starts with a specific experience and follows decisions in the order they matter. If you switch from a live event to a recording, questions about the live time slot drop out. The agent can check facts within its existing permissions and suggest a small test for questions that require hands-on experience.

By default you get a short brief and a standalone prompt. Confirming the brief does not authorize implementation. You can correct, skip, or stop at any time.

## Credits and license

The interview draws on [Brainstorming](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming), [Grill Me](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grill-me), and [Grilling](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling).

[MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
