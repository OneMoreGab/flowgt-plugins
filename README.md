<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img alt="FlowGT Job-Hunt Toolkit: two plugins for job seekers in New Zealand. One gets you ready before the interview; one tells you what happened after it." src="docs/readme/banner-light.svg" width="100%"></picture>

<p align="center">
  <img alt="Claude Code plugin marketplace" src="https://img.shields.io/badge/Claude%20Code-plugin%20marketplace-2563eb">
  <img alt="2 plugins" src="https://img.shields.io/badge/plugins-2-D97757">
  <img alt="Reports in 中文 and English" src="https://img.shields.io/badge/reports-中文%20·%20English-2563eb">
</p>

## 1 · What it is

**Two Claude Code plugins for people looking for work in New Zealand, especially Chinese-speaking candidates: one prepares you before an interview, the other debriefs you after it.**

Before: you read the job ad, guess the questions, and afterwards replay the call in your head. After: you give the job description and your CV to **interview-prep** and get a study report. When the interview is over, you give the transcript to **interview-analysis** and get a scored debrief. Both reports are one HTML file on your own computer. This repository is only the catalogue that lets Claude Code install both with one command.

<img alt="Left: the prep report with match score, this-interview battle card and contents. Right: the debrief report with an overall score of 3.3 out of 5 and four headline numbers." src="docs/readme/shot-main.png" width="100%">

<sub>Demo data. “Alex Morgan” and “Example Ltd” are made up. Open the full pages: [`docs/demo/sample-prep-report.html`](docs/demo/sample-prep-report.html) · [`docs/demo/sample-analysis-report.html`](docs/demo/sample-analysis-report.html).</sub>

## 2 · Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img alt="Architecture: marketplace.json in this repository points to two plugin repositories, interview-prep and interview-analysis, which write a prep report before the interview and a debrief after it." src="docs/readme/architecture-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img alt="From install to first report: add the catalogue, install, ask before the interview, ask after the interview, open the report." src="docs/readme/flow-light.svg" width="100%"></picture>

## 3 · Screenshots

| Before: your 60-second intro and the fit table | After: every answer replayed, with a better one |
|---|---|
| <img alt="Prep report: a 60-second self-intro script with a timing bar and a Chinese logic outline, then a table of JD requirements marked strong, partial or gap" src="docs/readme/shot-prep-b.png"> | <img alt="Debrief report: the question, your answer, what went wrong, how to improve and a 60-second model answer" src="docs/readme/analysis-shot-a.png"> |
| **After: eight scores at a glance** | **After: the debrief on a phone** |
| <img alt="Eight-dimension scorecard with coloured bars" src="docs/readme/analysis-shot-c.png"> | <p align="center"><img alt="The debrief report on a phone" src="docs/readme/analysis-shot-b.png" width="260"></p> |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg"><img alt="2 plugins, 9 required sections in a prep report, 18 sections in a debrief, 8 scored dimensions. Lines per skill folder: interview-analysis 1,230, interview-prep 577." src="docs/readme/stats-light.svg" width="100%"></picture>

## 4 · Install

In a terminal, with Claude Code installed:

```bash
claude plugin marketplace add GabrielPower1969/flowgt-plugins
claude plugin install interview-prep@flowgt
claude plugin install interview-analysis@flowgt
```

Start a new Claude Code session and just say what you need. No commands to remember:

- “I have an interview next week for a data engineer role at X. Here is the JD and my CV.” → **interview-prep**
- “Here is the transcript of my last interview. Help me review it.” → **interview-analysis**

<img alt="Terminal: claude plugin validate passes on this catalogue, and the flowgt marketplace is listed with its GitHub source" src="docs/readme/terminal.svg" width="100%">

| You need | Version | Why |
|---|---|---|
| Claude Code | a version with `claude plugin` | Reads the catalogue and installs the plugins |
| Your files | JD, CV (PDF is fine), transcript `.srt` `.vtt` `.txt` | What the reports are built from |
| Python | 3.8+ | interview-analysis runs two small helper scripts. No packages to install |
| Internet | for interview-prep | It searches the web for company and team research |

**No Claude Code?** Both plugin repositories include an `AGENTS.md`, so Codex, Cursor or ChatGPT can read them after a plain clone. interview-prep also ships Cursor and ChatGPT versions in `adapters/`.

```bash
git clone https://github.com/GabrielPower1969/flowgt-interview-prep.git
git clone https://github.com/GabrielPower1969/flowgt-interview-analysis.git
```

## 5 · The architecture in plain words

Think of it as **a shop's shelf label.** The label (this repository) says what is on the shelf and which warehouse each item ships from. The goods themselves (the two plugins) live in their own warehouses (their own repositories), and are updated there.

| Part | In plain words | Where in the code |
|---|---|---|
| The shelf label | One JSON file: the catalogue name `flowgt`, the two plugin names, a one-line description each, and the GitHub repo each one comes from | [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) |
| Before the interview | Reads the JD and your CV, researches the company, writes a bilingual prep report: likely questions, a fit table, a 60-second self-intro | [InterviewPreparationSkill](https://github.com/GabrielPower1969/flowgt-interview-prep) |
| After the interview | Reads your transcript and CV, counts filler words with code, scores eight dimensions, writes a debrief with timestamps | [InterviewAnalysis](https://github.com/GabrielPower1969/flowgt-interview-analysis) |
| The demo pages | Two finished reports filled with made-up data, so you can see the output before installing | [`docs/demo/`](docs/demo/) |

**Follow one install:** `claude plugin marketplace add` downloads the **shelf label** and remembers it as `flowgt`. `claude plugin install interview-prep@flowgt` looks up `interview-prep` on that label, finds the repo it points to, and installs the skill from there. In your next session, Claude Code sees the skill's description and starts it when you mention a JD and a CV. The report is written as one HTML file in your folder.

**Why it is built this way:** each plugin keeps its own repository, history and issues, so it can be cloned and used on its own, even without Claude Code. The catalogue stays tiny: adding a third plugin is one more entry in one file.

**About the scoring:** each plugin's `references/rubric.md` is one person's judgement, not an official standard. If a line looks wrong to you, change it. That file is meant to be edited.

**Privacy:** neither plugin copies your CV anywhere, and neither writes the interviewer's or anyone else's personal details into a file. The reports are yours and stay on your machine.

---

<details><summary><b>中文速览</b></summary>

**一句话：** 两个 Claude Code plugin，面向在新西兰求职的华人候选人：interview-prep 在面试**之前**用（给 JD 和简历，出准备报告），interview-analysis 在面试**之后**用（给录音转写，出带评分的复盘报告）。

**怎么装：**

```bash
claude plugin marketplace add GabrielPower1969/flowgt-plugins
claude plugin install interview-prep@flowgt
claude plugin install interview-analysis@flowgt
```

装完重开一个会话，直接说事就行：「我下周面 XX 公司的数据工程师，这是 JD 和我的简历」，或者「这是我上次面试的录音转写，帮我复盘」。不用 Claude Code 的话，两个仓库都带 `AGENTS.md`，Codex / Cursor / ChatGPT 直接 clone 就能读。

**架构一句话：** 这个仓库只是一张货架标签（`marketplace.json`），告诉 Claude Code 两个 plugin 各自在哪个仓库；真正的 skill 代码在 InterviewPreparationSkill 和 InterviewAnalysis 里。评分标准 `rubric.md` 是一个人的判断，不对就改。报告只留在你自己的电脑上。

</details>

<sub>© 2026 Gabriel Chen · Christchurch, New Zealand</sub>
