# Flowgt 求职工具箱

两个 Claude Code plugin，面向**在新西兰求职的华人候选人**。

| Plugin | 什么时候用 |
|---|---|
| **interview-prep** | 面试**之前** —— 给它 JD 和简历，出准备报告 |
| **interview-analysis** | 面试**之后** —— 给它录音转写，出复盘报告 |

## 安装（Claude Code）

```bash
claude plugin marketplace add GabrielPower1969/flowgt-plugins
claude plugin install interview-prep@flowgt
claude plugin install interview-analysis@flowgt
```

装完重开一个会话，直接说事就行 —— 不用记命令：

- 「我下周面 XX 公司的数据工程师，这是 JD 和我的简历」→ 触发 interview-prep
- 「这是我上次面试的录音转写，帮我复盘」→ 触发 interview-analysis

## 不用 Claude Code 也能用

两个仓库都带 `AGENTS.md`，Codex / Cursor / ChatGPT 直接 clone 就能读：

```bash
git clone https://github.com/GabrielPower1969/InterviewPreparationSkill.git
git clone https://github.com/GabrielPower1969/InterviewAnalysis.git
```

interview-prep 还在 `adapters/` 下带了 Cursor 和 ChatGPT 的适配版本。

## 关于评分标准

两个 plugin 的 `references/rubric.md` 是**一个人的判断，不是标准答案**。
觉得哪条不对就改 —— 那个文件本来就是给人改的。

## 隐私

两个 plugin 都**不会**把你的简历复制到任何地方，也不会把面试官等第三方的个人信息写进文件。
生成的报告归你，留在你自己的机器上。
