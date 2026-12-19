# Deep Interview · 深度需求访谈

中文 · [English](README.en.md)

一个给 Codex 用的访谈技能。你可以从「我想买台相机」这样一句话开始。它一次问一个问题，帮你理清想改变什么、有什么限制、怎样才算成功。等你确认后，它会把结论整理成一段可直接复制的提示词。

## 一次访谈会怎样展开

> **你**　充分挖掘我的需求。我想买台相机做视频，试拍了几次都没发出去。
>
> **AI**　最近一次录完，是什么让你没有发出去？
>
> **你**　回放时感觉自己像在背课文。每次重录都更僵。
>
> **AI**　假设画面跟现在一样，但你能像平时给朋友讲事情那样说完，你愿意发吗？
>
> **你**　愿意。我先用手机试试。这周想发第一条，只有半小时准备。我想给养花新手讲怎么判断该浇水了。

这时，访谈的重点就从选相机转到了自然表达。确认理解后，可以得到这样的提示词。

```text
请帮我准备一条给养花新手看的手机口播视频，主题是怎样判断该不该浇水。
我想这周发出第一条，只有半小时准备时间。请给我一张能在拍摄时扫一眼
的提示卡，用关键词和具体动作提示我怎么讲，避免逐字稿。我希望能像给
朋友解释一样自然地讲完。先沿用现有手机，不用推荐器材。
```

这是示例。换一个回答，下一问也会跟着改变。

## 安装到 Codex

已安装 Node.js 和 Git 时，可以用 [Skills CLI](https://github.com/vercel-labs/skills) 做用户级安装。

```sh
npx skills add leondubayifang-cmd/deep-interview --skill deep-interview --agent codex --global
```

也可以手动把 [skills/deep-interview](skills/deep-interview) 整个目录复制到 `~/.agents/skills/`。两种方法任选一种。技能本身只有 [SKILL.md](skills/deep-interview/SKILL.md) 和 [Codex 入口配置](skills/deep-interview/agents/openai.yaml)，不需要额外的 API 密钥或其他技能。

打开一个新对话，输入 `$deep-interview` 即可明确调用。也可以直接说「充分挖掘我的需求」，让 Codex 根据上下文选择技能。详见 [Codex 技能说明](https://developers.openai.com/codex/skills/)。

## 用自己的方式回答

| 你遇到的情况 | 可以直接这样说 |
| --- | --- |
| 想法还很模糊 | 充分挖掘我的需求。我最近总觉得团队周会没什么用。 |
| 想看具体区别 | 我形容不出想要的语气，用同一段内容给我两个版本比较。 |
| 想检验已有方案 | 帮我找一个能推翻这个方案的真实情境，每次只问一件事。 |
| 时间有限 | 这次请分两轮批量问，每项给一个建议，我按编号回答。 |
| 想提前收尾 | 到这里就好，只给我一段提示词。没定的地方标出来。 |

## 设计取舍

- **先听例子，再给建议。** 如果动机还没说清，先从一次具体经历问起。用户明确想看选项时，再比较不同做法。
- **先问会改变后续选择的事。** 如果还没决定直播还是录屏，直播时区可以等。用户改口后，仍然有效的要求会保留。
- **区分偏好和可核实的事实。** 在已有权限内查证关键信息。涉及使用感受、实际速度等问题时，可以先提出一个小测试。
- **让用户保留决定权。** 默认交付需求摘要和独立提示词。确认需求本身不会启动实施。用户可以随时纠正、跳过或停止。

## 来源与许可

访谈方法参考了 [Brainstorming](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming)、[Grill Me](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grill-me) 和 [Grilling](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling)。

本项目使用 [MIT 许可证](LICENSE)。上游版权及许可见 [第三方声明](THIRD_PARTY_NOTICES.md)。
