# Awesome Codex PPT Skills

[中文](README.zh-CN.md)

Open-source skills and tools that let **Codex, Claude Code and other coding agents make slides**: editable PPTX, image-first decks, web slides, consulting-style decks, documents to slides. 323 repos, each one read and security-graded by [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top).

Live page with filters: **[https://agentskillshub.top/best/ppt-presentation/](https://agentskillshub.top/best/ppt-presentation/)** · refreshed every 8 hours

## Which one to install

We ran 32 of these end to end (28 gave a result). This is what we would pick; the [full test](#tested) is below.

- 🥇 **For a PowerPoint file a colleague will edit: [ppt-master](https://github.com/hugohe3/ppt-master)**  
  A native, structured PPTX (editability L3) that needed only touch-ups and scored 100% on the content rubric; 11 minutes. For the same in 3 minutes with simpler structure, claude-office-skills (L2, 100%). Anthropic's own pptx skill made one in 2.4 minutes (L2, 96%).
- 🥈 **For slides you present yourself, in a browser: [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill)**  
  Web slides with native tables and animation (L5), touch-ups only, 100% on content. You edit them in code, not in PowerPoint.
- 🥉 **For visual impact: [rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt)**  
  Image-first slides that scored 100% on content, but every slide is a picture (L0), so changing a word means a round of rework. image-to-editable-ppt-skill turned such a deck back into editable text in our test.

**Not if you will need to change the text:** gpt-image2-ppt-skills (all images, needed substantial rework); codex-ppt-skill (all images, needed substantial rework).

Content was not where decks differed: 10 of 27 scored 100% on the rubric. Pick by whether you can edit the result.

*Ranked by rework before handing the deck over, then editability level (PEI), then the content rubric.*


## What these tools make

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧱 Frameworks & toolkits</b><br><sub>35 repos</sub><br><br><a href="https://github.com/marekkirejczyk/skills"><img src="assets/previews/marekkirejczyk__skills.gif" width="260" alt="marekkirejczyk/skills"></a><br><sub>Large toolkits and multi-agent systems that make many kinds of decks.</sub><br><a href="#type-general"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>📝 Editable PPTX</b><br><sub>126 repos</sub><br><br><a href="https://github.com/icip-cas/PPTAgent"><img src="assets/previews/icip-cas__PPTAgent.gif" width="260" alt="icip-cas/PPTAgent"></a><br><sub>Real .pptx files you can open and edit in PowerPoint.</sub><br><a href="#type-pptx"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🖼 Image-first decks</b><br><sub>8 repos</sub><br><br><a href="https://github.com/uuoov/ppt-image-share-builder"><img src="assets/previews/uuoov__ppt-image-share-builder.gif" width="260" alt="uuoov/ppt-image-share-builder"></a><br><sub>Each slide is a generated image: striking, but the text is fixed.</sub><br><a href="#type-image"><b>View the list →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🌐 Web slides</b><br><sub>89 repos</sub><br><br><a href="https://github.com/lewislulu/html-ppt-skill"><img src="assets/previews/lewislulu__html-ppt-skill.gif" width="260" alt="lewislulu/html-ppt-skill"></a><br><sub>Slides as a web page: reveal.js, Slidev, magazine-style decks.</sub><br><a href="#type-html"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>💼 Business & consulting</b><br><sub>24 repos</sub><br><br><a href="https://github.com/brianlee0113/hire-your-mck"><img src="assets/previews/brianlee0113__hire-your-mck.gif" width="260" alt="brianlee0113/hire-your-mck"></a><br><sub>Consulting, pitch and report decks.</sub><br><a href="#type-business"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>📄 Docs to slides</b><br><sub>41 repos</sub><br><br><a href="https://github.com/M1n-n9/academic-ppt-master"><img src="assets/previews/M1n-n9__academic-ppt-master.jpg" width="260" alt="M1n-n9/academic-ppt-master"></a><br><sub>Papers, PDFs, articles and Markdown turned into slides.</sub><br><a href="#type-convert"><b>View the list →</b></a></td>
</tr>
</table>

## Contents

- [🧪 Tested end to end](#tested)
- [🧱 Frameworks & toolkits](#type-general) (35)
- [📝 Editable PPTX](#type-pptx) (126)
- [🖼 Image-first decks](#type-image) (8)
- [🌐 Web slides](#type-html) (89)
- [💼 Business & consulting](#type-business) (24)
- [📄 Docs to slides](#type-convert) (41)

## How a repo gets on the list

1. It makes slide decks or presentations (PPT, PPTX, Keynote, HTML slides). A document or a poster generator does not count.
2. An agent operates it: a skill, a plugin, an MCP server, or a toolkit written for the agent.
3. It has a README. Without one it cannot be graded.
4. At 50 stars or more it is listed on topic alone. Under 50 it must also clear a README quality bar (shows the result, one-command start, a concrete outcome, complete docs), and have 5 stars.

The questions are answered by a decision model reading each README, not by hand. A repo near a cut-off can land on either side; open an issue if one is misfiled.

<a id="tested"></a>
## 🧪 Tested end to end

On 2026-10-07 we ran 32 of these skills and 28 ran: each built a deck from the same brief in a throwaway sandbox, driven by Claude Code (Claude Opus 5.5). Editability is a level after SlidesGen-Bench's PEI ([arXiv 2601.09487](https://arxiv.org/abs/2601.09487)), parsed from the file; the content rubric is yes/no items after PresentBench ([arXiv 2603.07244](https://arxiv.org/abs/2603.07244)), checked by gpt-6-astra three times and reviewed by hand. Ranked by rework before handing over, then editability, then the rubric.

[![The same slide from every deck: "205 PPT skills, three routes", with the same numbers in all 26. In the table's order; under each, rework, editability level and content rubric.](https://agentskillshub.top/best-runs/ppt/compare-routes.jpg)](https://agentskillshub.top/best-runs/ppt/compare-routes.jpg)

*The same slide from every deck: "205 PPT skills, three routes", with the same numbers in all 26. In the table's order; under each, rework, editability level and content rubric.*

[![The cover slide of every deck, in the same order.](https://agentskillshub.top/best-runs/ppt/compare-covers.jpg)](https://agentskillshub.top/best-runs/ppt/compare-covers.jpg)

*The cover slide of every deck, in the same order.*

| # | Skill | ★ | Before handing over | Editability (PEI) | Content rubric | Min | |
|---|---|---|---|---|---|---|---|
| 1 | [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 27,277 | touch-ups | L5 + animation | 100% | 10.3 | [evidence](https://agentskillshub.top/best-runs/ppt/op7418__guizang-ppt-skill.jpg) |
| 2 | [ppt-master](https://github.com/hugohe3/ppt-master) | 57,780 | touch-ups | L3 + structure | 100% | 11.0 | [evidence](https://agentskillshub.top/best-runs/ppt/hugohe3__ppt-master.jpg) |
| 3 | [frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) | 527 | touch-ups | L3 + structure | 100% | 4.3 | [evidence](https://agentskillshub.top/best-runs/ppt/archlizheng__frontend-slides-editable.jpg) |
| 4 | [magic-slide](https://github.com/daniel-style/magic-slide) | 172 | touch-ups | L3 + structure | 96% | 5.1 | [evidence](https://agentskillshub.top/best-runs/ppt/daniel-style__magic-slide.jpg) |
| 5 | [GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) | 3,183 | touch-ups | L3 + structure | 89% | 3.5 | [evidence](https://agentskillshub.top/best-runs/ppt/GordenSun__GordenPPTSkill.jpg) |
| 6 | [claude-office-skills](https://github.com/tfriedel/claude-office-skills) | 834 | touch-ups | L2 + shapes | 100% | 3.2 | [evidence](https://agentskillshub.top/best-runs/ppt/tfriedel__claude-office-skills.jpg) |
| 7 | [PPTAgent](https://github.com/icip-cas/PPTAgent) | 5,089 | touch-ups | L2 + shapes | 100% | 4.6 | [evidence](https://agentskillshub.top/best-runs/ppt/icip-cas__PPTAgent.jpg) |
| 8 | [ppt-agent-skills](https://github.com/sunbigfly/ppt-agent-skills) | 904 | touch-ups | L2 + shapes | 96% | 16.2 | [evidence](https://agentskillshub.top/best-runs/ppt/sunbigfly__ppt-agent-skills.jpg) |
| 9 | [skills](https://github.com/anthropics/skills) | 184,498 | touch-ups | L2 + shapes | 96% | 2.4 | [evidence](https://agentskillshub.top/best-runs/ppt/anthropics__skills.jpg) |
| 10 | [CyberPPT](https://github.com/crazyykhllc-bit/CyberPPT) | 1,760 | touch-ups | L2 + shapes | 92% | 8.3 | [evidence](https://agentskillshub.top/best-runs/ppt/crazyykhllc-bit__CyberPPT.jpg) |
| 11 | [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 30,187 | touch-ups | L1 text | 100% | 6.2 | [evidence](https://agentskillshub.top/best-runs/ppt/zarazhangrui__frontend-slides.jpg) |
| 12 | [GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) | 2,044 | touch-ups | L1 text | 97% | 14.0 | [evidence](https://agentskillshub.top/best-runs/ppt/GordenSun__GordenSuperPPTSkills.jpg) |
| 13 | [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) | 413 | touch-ups | L1 text | 93% | 4.9 | [evidence](https://agentskillshub.top/best-runs/ppt/ryanbbrown__revealjs-skill.jpg) |
| 14 | [Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) | 1,855 | touch-ups | L1 text | 93% | 6.7 | [evidence](https://agentskillshub.top/best-runs/ppt/GongRzhe__Office-PowerPoint-MCP-Server.jpg) |
| 15 | [consulting-pptx-skill](https://github.com/gozen3ji/consulting-pptx-skill) | 1,113 | touch-ups | L0 nothing editable | 100% | 4.5 | [evidence](https://agentskillshub.top/best-runs/ppt/gozen3ji__consulting-pptx-skill.jpg) |
| 16 | [marp-slides](https://github.com/robonuggets/marp-slides) | 320 | touch-ups | L0 nothing editable | 93% | 2.8 | [evidence](https://agentskillshub.top/best-runs/ppt/robonuggets__marp-slides.jpg) |
| 17 | [dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | 9,174 | one round | L3 + structure | 94% | 14.3 | [evidence](https://agentskillshub.top/best-runs/ppt/chuspeeism__dashi-ppt-skill.jpg) |
| 18 | [academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | 1,114 | one round | L2 + shapes | 100% | 2.4 | [evidence](https://agentskillshub.top/best-runs/ppt/Gabberflast__academic-pptx-skill.jpg) |
| 19 | [Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | 295 | one round | L2 + shapes | 97% | 2.6 | [evidence](https://agentskillshub.top/best-runs/ppt/likaku__Mck-ppt-design-skill.jpg) |
| 20 | [mckinsey-pptx](https://github.com/seulee26/mckinsey-pptx) | 594 | one round | L2 + shapes | 93% | 1.9 | [evidence](https://agentskillshub.top/best-runs/ppt/seulee26__mckinsey-pptx.jpg) |
| 21 | [handdrawn-ppt](https://github.com/moongiadventures-dev/handdrawn-ppt) | 8 | one round | L2 + shapes | 89% | 7.5 | [evidence](https://agentskillshub.top/best-runs/ppt/moongiadventures-dev__handdrawn-ppt.jpg) |
| 22 | [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 8,588 | one round | L1 text | 96% | 3.9 | [evidence](https://agentskillshub.top/best-runs/ppt/lewislulu__html-ppt-skill.jpg) |
| 23 | [rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt) | 467 | one round | L0 nothing editable | 100% | 8.7 | [evidence](https://agentskillshub.top/best-runs/ppt/Pikapika260214__rw-consulting-ppt.jpg) |
| 24 | [visual-style-ppt-skill](https://github.com/irenerachel/visual-style-ppt-skill) | 390 | one round | L0 nothing editable | 100% | 8.1 | [evidence](https://agentskillshub.top/best-runs/ppt/irenerachel__visual-style-ppt-skill.jpg) |
| 25 | [ppt-image-first](https://github.com/NyxTides/ppt-image-first) | 1,223 | one round | L0 nothing editable | 96% | 8.1 | [evidence](https://agentskillshub.top/best-runs/ppt/NyxTides__ppt-image-first.jpg) |
| 26 | [gpt-image2-ppt-skills](https://github.com/JuneYaooo/gpt-image2-ppt-skills) | 1,328 | substantial | L0 nothing editable | 96% | 9.6 | [evidence](https://agentskillshub.top/best-runs/ppt/JuneYaooo__gpt-image2-ppt-skills.jpg) |
| 27 | [codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | 6,354 | substantial | L0 nothing editable | 93% | 4.5 | [evidence](https://agentskillshub.top/best-runs/ppt/ningzimu__codex-ppt-skill.jpg) |
| 28 | [image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | 2,781 | touch-ups | L2 + shapes | 96% | 10.1 | [evidence](https://agentskillshub.top/best-runs/ppt/ningzimu__image-to-editable-ppt-skill.jpg) |

**Could not run:** NanoBanana-PPT-Skills (Needs a Google Gemini image key; not attempted.); open-kimi-ppt-skill (Repository emptied by its author for copyright reasons; only a README is left.); codex-ppt (Codex only: needs Codex's built-in image tool.); MultiAgentPPT (A standalone web app whose agents need their own LLM API key; not a Claude Code skill.)

[All results, prompts and scripts](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/ppt-runs/RESULTS.md) · [https://agentskillshub.top/best/ppt-presentation/#test-results](https://agentskillshub.top/best/ppt-presentation/#test-results)

<a id="type-general"></a>
## 🧱 Frameworks & toolkits

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/ppt-presentation/#type-general)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/wuyoscar/GPT-Image2-Skill"><img src="assets/previews/wuyoscar__GPT-Image2-Skill.jpg" width="260" alt="wuyoscar/GPT-Image2-Skill"></a><br><sub><a href="https://github.com/wuyoscar/GPT-Image2-Skill">wuyoscar/GPT-Image2-Skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/minorun365/minorun-marp-skill"><img src="assets/previews/minorun365__minorun-marp-skill.jpg" width="260" alt="minorun365/minorun-marp-skill"></a><br><sub><a href="https://github.com/minorun365/minorun-marp-skill">minorun365/minorun-marp-skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/StarryKit/starry-slides"><img src="assets/previews/StarryKit__starry-slides.gif" width="260" alt="StarryKit/starry-slides"></a><br><sub><a href="https://github.com/StarryKit/starry-slides">StarryKit/starry-slides</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6.5k | GPT Image 2/2.5/2.6 prompt gallery, image prompt library, agentic skill, and CLI for OpenAI image generation/editing | [SAFE](https://agentskillshub.top/skill/wuyoscar/GPT-Image2-Skill/) |
| [tfriedel/claude-office-skills](https://github.com/tfriedel/claude-office-skills) | 859 | Office document creation and editing skills for Claude Code - PPTX, DOCX, XLSX, and PDF workflows with automation support | [SAFE](https://agentskillshub.top/skill/tfriedel/claude-office-skills/) |
| [minhnv0807/ai-business-skills](https://github.com/minhnv0807/ai-business-skills) | 778 | 138 bilingual AI marketing skills (69 VN + 69 Global) for Claude Code, OpenCode, Codex, VS Code. Four role SOP packs — content, design, performance,… | [SAFE](https://agentskillshub.top/skill/minhnv0807/ai-business-skills/) |
| [mucsbr/ppt-agent-workflow-san](https://github.com/mucsbr/ppt-agent-workflow-san) | 661 | 渐进交互式ppt生成skill | [SAFE](https://agentskillshub.top/skill/mucsbr/ppt-agent-workflow-san/) |
| [minorun365/minorun-marp-skill](https://github.com/minorun365/minorun-marp-skill) | 441 | Marpで登壇スライドを作るスキル | [SAFE](https://agentskillshub.top/skill/minorun365/minorun-marp-skill/) |
| [epoko77-ai/design-diversity](https://github.com/epoko77-ai/design-diversity) | 396 | 요즘은 발표도 HTML로 — 브라우저에서 바로 여는 움직이는 HTML 발표 32종을 포함한 디자인 팩 122종. HTML 발표 32(모션그래픽 단일 파일 덱) + PPT 60(편집 가능한 네이티브 .pptx) + 웹 30(단일 HTML 원페이지). AI가 만든 발표·… | [SAFE](https://agentskillshub.top/skill/epoko77-ai/design-diversity/) |
| [thePlannerIvan/planners-board](https://github.com/thePlannerIvan/planners-board) | 251 | 把文稿排成可编辑的提案。 | [SAFE](https://agentskillshub.top/skill/thePlannerIvan/planners-board/) |
| [matteoantoci/google-slides-mcp](https://github.com/matteoantoci/google-slides-mcp) | 189 | MCP server that lets AI agents create, read, and edit Google Slides | [SAFE](https://agentskillshub.top/skill/matteoantoci/google-slides-mcp/) |
| [rsrohan99/presenter](https://github.com/rsrohan99/presenter) | 187 | A Multi-Agent AI Tool that creates beautiful presentations with voice-overs 🎦🔥 | [SAFE](https://agentskillshub.top/skill/rsrohan99/presenter/) |
| [marekkirejczyk/skills](https://github.com/marekkirejczyk/skills) | 185 | Agent skills: repo-presentation turns a codebase into an onboarding slide deck. Installable as a Claude Code plugin or with npx skills. | [SAFE](https://agentskillshub.top/skill/marekkirejczyk/skills/) |
| [Sven-LI-sankyuu/presentation-skills](https://github.com/Sven-LI-sankyuu/presentation-skills) | 183 | 面向 Codex CLI 的演示工作流 skills 集合，包括商业级可编辑 PPT 协作与网页 demo 配音视频合成等可复盘、可复用流程。A Codex CLI skill collection for reusable presentation workflows, covering edi… | [SAFE](https://agentskillshub.top/skill/Sven-LI-sankyuu/presentation-skills/) |
| [coordinate-lab/qifei-proposal-skill](https://github.com/coordinate-lab/qifei-proposal-skill) | 145 | QIFEI proposal governance and HTML-first presentation skill | [SAFE](https://agentskillshub.top/skill/coordinate-lab/qifei-proposal-skill/) |
| [TeacherXuAI/corridor-3d-lesson](https://github.com/TeacherXuAI/corridor-3d-lesson) | 132 | corridor-3d-lesson（SlideCraft 3D-PPT）· 一句话生成可交互 3D 立体 PPT（离线 HTML）与可编辑 PPTX 的通用 AI 技能。内置 12 组立体配色与 35 张精品版式参考，豆包工作打磨，兼容 WorkBuddy、Codex 等全平台，由徐老师AI维护。 | [SAFE](https://agentskillshub.top/skill/TeacherXuAI/corridor-3d-lesson/) |
| [StarryKit/starry-slides](https://github.com/StarryKit/starry-slides) | 105 | Free AI presentation maker & free AI poster maker for Codex, Claude Code, Cursor, and more—create editable slides, decks, posters, and social graphic… | [SAFE](https://agentskillshub.top/skill/StarryKit/starry-slides/) |
| [gnipbao/knowledge-cat-ppt-skill](https://github.com/gnipbao/knowledge-cat-ppt-skill) | 101 | Story-first Agent Skill for creating, routing, and QA-checking PPT, HTML, and image-first presentation decks | [SAFE](https://agentskillshub.top/skill/gnipbao/knowledge-cat-ppt-skill/) |
| [SpaceZephyr/space-multi-design-ppt](https://github.com/SpaceZephyr/space-multi-design-ppt) | 86 | Codex-ready brand design system slide deck skill | [SAFE](https://agentskillshub.top/skill/SpaceZephyr/space-multi-design-ppt/) |
| [appautomaton/presentation](https://github.com/appautomaton/presentation) | 77 | Skills that help Claude Code and Codex make slide decks, as PowerPoint files you can edit or as PDFs. | [SAFE](https://agentskillshub.top/skill/appautomaton/presentation/) |
| [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) | 64 | Open-source skills and tools that let Codex, Claude Code and other coding agents make slides. Sorted by type, each security-graded. English / 中文. | [SAFE](https://agentskillshub.top/skill/zhuyansen/awesome-codex-ppt-skills/) |
| [touying-typ/seaslides](https://github.com/touying-typ/seaslides) | 59 | AI skills for presentation slides generation with Typst and Touying | [SAFE](https://agentskillshub.top/skill/touying-typ/seaslides/) |
| [wangzan101/html-to-ppt-pdf](https://github.com/wangzan101/html-to-ppt-pdf) | 43 | Agents skill — convert guizang-ppt-skill HTML decks to PDF + PPTX for offline presentations · guizang-ppt-skill 的横向翻页 HTML deck 转成 PDF + PPTX(图片型),供线… | [SAFE](https://agentskillshub.top/skill/wangzan101/html-to-ppt-pdf/) |
| [lalalalulu2/uni-slides](https://github.com/lalalalulu2/uni-slides) | 32 | AI Agent Skill for university & workplace slides (PPTX / offline Marp HTML / LaTeX Beamer) reusing real templates across 252 universities & institute… | [SAFE](https://agentskillshub.top/skill/lalalalulu2/uni-slides/) |
| [HeiGeAi/HeiGe-PPT](https://github.com/HeiGeAi/HeiGe-PPT) | 20 | 演讲锻造系统 · 把每一页讲成一句话，把整套 deck 导成一场演出 \| Forge the talk, don't pile up slides | [SAFE](https://agentskillshub.top/skill/HeiGeAi/HeiGe-PPT/) |
| [prodigeproject/pradaslides](https://github.com/prodigeproject/pradaslides) | 17 | Capability-aware, audience-ready presentation agent skill for PPTX, HTML slides, PDF, and deck planning. | [SAFE](https://agentskillshub.top/skill/prodigeproject/pradaslides/) |
| [nugrahalabib/AgentBuff-Presentation-Skills](https://github.com/nugrahalabib/AgentBuff-Presentation-Skills) | 14 | Agent skill for slide decks: see three styles, build one HTML file, export PDF, PNG, JPG or PowerPoint from the same render. Based on Frontend Slides… | [SAFE](https://agentskillshub.top/skill/nugrahalabib/AgentBuff-Presentation-Skills/) |
| [ConnorRX56/presentation-delivery-skills](https://github.com/ConnorRX56/presentation-delivery-skills) | 12 | One sentence in. A polished, editable PPTX out. We reverse-engineered frontend patterns behind Claude Design and Fable for visual design and human-in… | [SAFE](https://agentskillshub.top/skill/ConnorRX56/presentation-delivery-skills/) |
| [att6113/ppt-design-system](https://github.com/att6113/ppt-design-system) | 11 | 从 guizang-ppt-skill + Open Design 蒸馏而来的 PPT 设计系统，5套主题 × 10种布局，支持 HTML/PPTX 双格式输出 | [SAFE](https://agentskillshub.top/skill/att6113/ppt-design-system/) |
| [kiselas/every-slide-is-code](https://github.com/kiselas/every-slide-is-code) | 11 | Every slide is code: an Agent Skill for Claude Code, Codex and ChatGPT that builds presentations as one HTML file. Animated charts and diagrams, cine… | [SAFE](https://agentskillshub.top/skill/kiselas/every-slide-is-code/) |
| [studio-yebisu/yaoyorozu-ai-toolbox-slides](https://github.com/studio-yebisu/yaoyorozu-ai-toolbox-slides) | 11 | 八百万図AIツールボックス｜AIスライド。スキルの効果・入力・出力と日本語作例から資料制作の道具を選ぶ。 | [SAFE](https://agentskillshub.top/skill/studio-yebisu/yaoyorozu-ai-toolbox-slides/) |
| [ThunderOne18/ppt-expert-team](https://github.com/ThunderOne18/ppt-expert-team) | 10 | PPT 专家团：AI 做 PPT 不是生成问题，是工作流问题。八步流程 Claude/Codex skill——从文章、口播稿到可编辑 HTML PPT / 图片版 / PPTX，六套原创风格+风格选择器+12套免费商用字体。 | [SAFE](https://agentskillshub.top/skill/ThunderOne18/ppt-expert-team/) |
| [xukp20/build-beamer-slides](https://github.com/xukp20/build-beamer-slides) | 9 | A Codex skill for designing, rendering, and visually reviewing Beamer slides. | [SAFE](https://agentskillshub.top/skill/xukp20/build-beamer-slides/) |
| [techwithtk/nopurple](https://github.com/techwithtk/nopurple) | 8 | Slides and charts that look designed by a person, not generated by AI. Agent skills for Claude Code, Codex and Cursor. | [SAFE](https://agentskillshub.top/skill/techwithtk/nopurple/) |
| [josezuma/yc-pitch-deck-max](https://github.com/josezuma/yc-pitch-deck-max) | 7 | The super-skill for startup pitch decks. Combines YC content frameworks, 30+ design styles, PPTX/HTML/Marp output, investor intelligence, and deck an… | [SAFE](https://agentskillshub.top/skill/josezuma/yc-pitch-deck-max/) |
| [chunyifish/soil-teaching-slides](https://github.com/chunyifish/soil-teaching-slides) | 6 | SOIL-style teaching slide skill for PPTX, NotebookLM, and offline HTML decks | [SAFE](https://agentskillshub.top/skill/chunyifish/soil-teaching-slides/) |
| [dingjq1216/PPT-Knowledge-Skill](https://github.com/dingjq1216/PPT-Knowledge-Skill) | 6 |  | [SAFE](https://agentskillshub.top/skill/dingjq1216/PPT-Knowledge-Skill/) |
| [isatimur/presentation-md](https://github.com/isatimur/presentation-md) | 6 | Turn rough notes into a polished, schema-validated slide deck in any AI agent — export editable PowerPoint/Keynote/Google Slides. npx @presentation-m… | [SAFE](https://agentskillshub.top/skill/isatimur/presentation-md/) |

<a id="type-pptx"></a>
## 📝 Editable PPTX

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/ppt-presentation/#type-pptx)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/GongRzhe/Office-PowerPoint-MCP-Server"><img src="assets/previews/GongRzhe__Office-PowerPoint-MCP-Server.jpg" width="260" alt="GongRzhe/Office-PowerPoint-MCP-Server"></a><br><sub><a href="https://github.com/GongRzhe/Office-PowerPoint-MCP-Server">GongRzhe/Office-PowerPoint-MCP-Server</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/johnson7788/MultiAgentPPT"><img src="assets/previews/johnson7788__MultiAgentPPT.jpg" width="260" alt="johnson7788/MultiAgentPPT"></a><br><sub><a href="https://github.com/johnson7788/MultiAgentPPT">johnson7788/MultiAgentPPT</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/JuneYaooo/gpt-image2-ppt-skills"><img src="assets/previews/JuneYaooo__gpt-image2-ppt-skills.jpg" width="260" alt="JuneYaooo/gpt-image2-ppt-skills"></a><br><sub><a href="https://github.com/JuneYaooo/gpt-image2-ppt-skills">JuneYaooo/gpt-image2-ppt-skills</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) | 5.4k | An Agentic Framework for Reflective PowerPoint Generation | [SAFE](https://agentskillshub.top/skill/icip-cas/PPTAgent/) |
| [GordenSun/GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) | 4.7k | AI-friendly PPT builder skill: 17 hand-polished Chinese PPTX templates + non-destructive text-only editing tools (python-pptx based). Pick a template… | [SAFE](https://agentskillshub.top/skill/GordenSun/GordenPPTSkill/) |
| [ningzimu/image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | 3.8k | Codex skill for converting slide images, PDFs, and image-based PPTX files into editable PowerPoint decks. | [SAFE](https://agentskillshub.top/skill/ningzimu/image-to-editable-ppt-skill/) |
| [GordenSun/GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) | 2.4k | AI PPT赛道终结者，史上最最最强 PPT Skill！！！ 使用GPT生成豪华的图片格式PPT，然后转换为完全可编辑的PPTX文件。 | [SAFE](https://agentskillshub.top/skill/GordenSun/GordenSuperPPTSkills/) |
| [GongRzhe/Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) | 1.9k | A MCP (Model Context Protocol) server for PowerPoint manipulation using python-pptx. This server provides tools for creating, editing, and manipulati… | [SAFE](https://agentskillshub.top/skill/GongRzhe/Office-PowerPoint-MCP-Server/) |
| [johnson7788/MultiAgentPPT](https://github.com/johnson7788/MultiAgentPPT) | 1.6k | MultiAgentPPT 是一个集成了 A2A（Agent2Agent）+ MCP（Model Context Protocol）+ ADK（Agent Development Kit） 架构的智能化演示文稿生成系统，支持通过多智能体协作和流式并发机制 | [SAFE](https://agentskillshub.top/skill/johnson7788/MultiAgentPPT/) |
| [JuneYaooo/gpt-image2-ppt-skills](https://github.com/JuneYaooo/gpt-image2-ppt-skills) | 1.6k | Clone any .pptx into your own deck — OpenAI gpt-image-2 mimics the layout, you supply the content. 10 bundled styles. \| 把任何 .pptx 模板"抄"成你的 PPT：gpt-i… | [SAFE](https://agentskillshub.top/skill/JuneYaooo/gpt-image2-ppt-skills/) |
| [nexu-io/codex-slides](https://github.com/nexu-io/codex-slides) | 1.0k | 🎨 Open-source AI slide studio inside Codex: image-native decks, every slide a full visual canvas. ⚡ 10+ high-quality slides in ~4–5 minutes — Fast mo… | [SAFE](https://agentskillshub.top/skill/nexu-io/codex-slides/) |
| [sunbigfly/ppt-agent-skills](https://github.com/sunbigfly/ppt-agent-skills) | 938 | A code-driven presentation generation framework. 像构建软件工程一样生成演示文稿。 | [SAFE](https://agentskillshub.top/skill/sunbigfly/ppt-agent-skills/) |
| [addsumtech/slides_maker](https://github.com/addsumtech/slides_maker) | 779 | Turn papers, code, and docs into presentation-ready, natively editable PPTX in Codex / Claude Code. Native charts and equations, speaker notes, click… | [SAFE](https://agentskillshub.top/skill/addsumtech/slides_maker/) |
| [zhouwei713/luobo-ppt](https://github.com/zhouwei713/luobo-ppt) | 572 | 生成和美化可编辑原生 PPT 的 Agent Skill | [SAFE](https://agentskillshub.top/skill/zhouwei713/luobo-ppt/) |
| [sunchaokun/PPT-Design-Skill](https://github.com/sunchaokun/PPT-Design-Skill) | 570 | Precision PPT design skill for OpenCode/Claude Code/Codex, with 40,000+ styles, pixel-perfect Build Mode control, AI image generation, and fully edit… | [SAFE](https://agentskillshub.top/skill/sunchaokun/PPT-Design-Skill/) |
| [AI272/speaker](https://github.com/AI272/speaker) | 484 | Speaker is a Codex skill project for academic presentations: read real.pptx, combine text extraction, PPTX structure parsing, page-by-page rendering,… | [SAFE](https://agentskillshub.top/skill/AI272/speaker/) |
| [barun-saha/slide-deck-ai](https://github.com/barun-saha/slide-deck-ai) | 382 | Co-create PowerPoint slide decks with AI | [SAFE](https://agentskillshub.top/skill/barun-saha/slide-deck-ai/) |
| [hustcer/pptx-nova](https://github.com/hustcer/pptx-nova) | 382 | PowerPoint, rebuilt for agents. Not another slide generator. Create, edit, translate, and refurbish truly editable decks with DeckKit design systems,… | [SAFE](https://agentskillshub.top/skill/hustcer/pptx-nova/) |
| [oil-oil/oil-slide](https://github.com/oil-oil/oil-slide) | 362 | AI presentation generator for agents: designs the whole deck as images first, then rebuilds every slide as editable HTML and native PPTX. Also 3:4 Xi… | [SAFE](https://agentskillshub.top/skill/oil-oil/oil-slide/) |
| [dminghao12-dotcom/bluewhite-ppt-skills](https://github.com/dminghao12-dotcom/bluewhite-ppt-skills) | 324 |  | [SAFE](https://agentskillshub.top/skill/dminghao12-dotcom/bluewhite-ppt-skills/) |
| [zouchenzhen/thesis-defense-pptx-skill](https://github.com/zouchenzhen/thesis-defense-pptx-skill) | 296 | Codex / Claude Skill for editable thesis-defense PPTX from PDF or LaTeX while preserving a PowerPoint template. 从论文 PDF / LaTeX 生成可编辑答辩 PPTX，并保留指定 PP… | [SAFE](https://agentskillshub.top/skill/zouchenzhen/thesis-defense-pptx-skill/) |
| [Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill) | 283 | 🎨 World-class AI presentation generator · 26 styles · 18 charts · benchmarked against Linear/Anthropic/Stripe/Apple/NYT — a Claude Code Skill that tu… | [SAFE](https://agentskillshub.top/skill/Akxan/ppt-agent-skill/) |
| [EveryInc/hands-on-deck](https://github.com/EveryInc/hands-on-deck) | 227 | Agent-native PowerPoint manipulation — one CLI lets AI agents inspect, edit, create, and verify .pptx files through atomic JSON patches. Packaged as… | [SAFE](https://agentskillshub.top/skill/EveryInc/hands-on-deck/) |
| [wwe-dog/ppt-image2-editable-rebuild](https://github.com/wwe-dog/ppt-image2-editable-rebuild) | 210 | 一个基于截图/参考图重建可编辑 PPT 的 Codex skill。先用 image2/imagegen 生成单页视觉参考图，再以局部截图保留复杂插图、图标、地图等视觉资产，同时用 PPT 文本框和形状重建标题、正文、卡片、箭头、标签、结论条等可编辑元素。 | [SAFE](https://agentskillshub.top/skill/wwe-dog/ppt-image2-editable-rebuild/) |
| [w1163222589-coder/slide-image-to-editable-pptx](https://github.com/w1163222589-coder/slide-image-to-editable-pptx) | 200 | A Codex skill for converting slide screenshots into editable PowerPoint decks. | [SAFE](https://agentskillshub.top/skill/w1163222589-coder/slide-image-to-editable-pptx/) |
| [jinwyp/open-ppt-skill](https://github.com/jinwyp/open-ppt-skill) | 194 | Slides Skill：让 AI Agent 生成可编辑 PPTD + PPTX，并附带本地浏览器编辑器 Slides skill for AI agents — generate editable PPTD + PPTX with a local browser editor | [SAFE](https://agentskillshub.top/skill/jinwyp/open-ppt-skill/) |
| [Arinin77/image2editable-ppt](https://github.com/Arinin77/image2editable-ppt) | 192 | A Codex skill that rebuilds images, diagrams and paper figures into element-level editable PowerPoint, with attributed examples and visual checks. | [SAFE](https://agentskillshub.top/skill/Arinin77/image2editable-ppt/) |
| [xdmlxdml/beamer2pptx](https://github.com/xdmlxdml/beamer2pptx) | 161 | A Codex Skill for converting Beamer PDFs into editable PowerPoint decks with native equations. | [SAFE](https://agentskillshub.top/skill/xdmlxdml/beamer2pptx/) |
| [knight6669/knight-imagetopptx-skill](https://github.com/knight6669/knight-imagetopptx-skill) | 142 | Semantic slide image to editable PPTX Codex skill | [SAFE](https://agentskillshub.top/skill/knight6669/knight-imagetopptx-skill/) |
| [Noi1r/powerpoint-skill](https://github.com/Noi1r/powerpoint-skill) | 138 | AI coding assistant skill for creating visually rich PowerPoint (.pptx) presentations with native OMML math, LaTeX formulas, and Graphviz/Mermaid/Tik… | [SAFE](https://agentskillshub.top/skill/Noi1r/powerpoint-skill/) |
| [Ayushmaniar/powerpoint-mcp](https://github.com/Ayushmaniar/powerpoint-mcp) | 134 | Open Source Model Context Protocol server for PowerPoint automation on Windows via pywin32 | [SAFE](https://agentskillshub.top/skill/Ayushmaniar/powerpoint-mcp/) |
| [gnuhpc/ppt-master-plus](https://github.com/gnuhpc/ppt-master-plus) | 130 | PPT Master Plus skill: editable PPTX generation, beautification, speaker notes, live preview, and templates | [SAFE](https://agentskillshub.top/skill/gnuhpc/ppt-master-plus/) |
| [siril9/presentation-skill](https://github.com/siril9/presentation-skill) | 120 | MIT-licensed agent skill and Codex plugin for content-led, editable PowerPoint decks. Rebuild from JSON; native charts, tables, and rendered visual Q… | [SAFE](https://agentskillshub.top/skill/siril9/presentation-skill/) |
| [Hasasasa/html-to-editable-pptx](https://github.com/Hasasasa/html-to-editable-pptx) | 105 | Convert HTML slide decks to truly editable PPT / .pptx - text stays native PowerPoint textboxes, not screenshots. Agent Skill (Claude Code / Cursor /… | [SAFE](https://agentskillshub.top/skill/Hasasasa/html-to-editable-pptx/) |
| [123zhaozheng/SlideForge](https://github.com/123zhaozheng/SlideForge) | 101 | Turn documents, ideas, or flat AI slides into 100% native editable PowerPoint (.pptx) decks via multi-batch AI component sheets + OOXML layered recon… | [SAFE](https://agentskillshub.top/skill/123zhaozheng/SlideForge/) |
| [ACTAshui/sjtu-ppt-template-skill](https://github.com/ACTAshui/sjtu-ppt-template-skill) | 92 | Codex skill for creating editable Shanghai Jiao Tong University style PowerPoint decks | [SAFE](https://agentskillshub.top/skill/ACTAshui/sjtu-ppt-template-skill/) |
| [henryhyw/slidepoise](https://github.com/henryhyw/slidepoise) | 88 | Open-source agentic slide generation with free-form visual design and editable PowerPoint output. | [SAFE](https://agentskillshub.top/skill/henryhyw/slidepoise/) |
| [wiltonesten-web/codeximage-to-editable-ppt-v2-1](https://github.com/wiltonesten-web/codeximage-to-editable-ppt-v2-1) | 84 | 能将基于图片的 PPT/PPTX 幻灯片，精准还原为忠于原版的可编辑演示文稿。该技能支持语义化元素分离，生成可编辑的文本与原生形状，具备裁切与背景审查、渲染幻灯片质检，以及‘遇错即止’的交付验证功能。属于v2高精度版，搭配GPT6 Astra 轻度，效果足以。 | [CAUTION](https://agentskillshub.top/skill/wiltonesten-web/codeximage-to-editable-ppt-v2-1/) |
| [CodingFeng101/slide-alchemy](https://github.com/CodingFeng101/slide-alchemy) | 79 | A Claude Code / Codex skill that converts image-based PPTX, slide screenshots and scanned decks into truly editable PowerPoint: real text boxes, nati… | [SAFE](https://agentskillshub.top/skill/CodingFeng101/slide-alchemy/) |
| [DSY-Xueai/image2editable](https://github.com/DSY-Xueai/image2editable) | 68 | A skill tool for Codex and Claude Code that converts images, PDFs, and image-based PPTX files into editable PowerPoint presentations. | [SAFE](https://agentskillshub.top/skill/DSY-Xueai/image2editable/) |
| [NeekChaw/mcp-server-okppt](https://github.com/NeekChaw/mcp-server-okppt) | 68 | 这个项目是一个基于MCP (Model Context Protocol) 的服务器工具，名为 "MCP OKPPT Server"。它的核心功能是允许大型语言模型（如Claude、GPT等）通过生成SVG图像来间接设计和创建PowerPoint演示文稿。工具负责将这些SVG图像高质量地插入到PP… | [SAFE](https://agentskillshub.top/skill/NeekChaw/mcp-server-okppt/) |
| [huashu996/PPT-Framework-Skill](https://github.com/huashu996/PPT-Framework-Skill) | 68 | 将参考图或研究内容制作成原生可编辑 PowerPoint 学术框图的 Codex 技能。 \| A Codex skill for creating editable academic diagrams in PowerPoint from reference images or research… | [SAFE](https://agentskillshub.top/skill/huashu996/PPT-Framework-Skill/) |
| [AIPMAndy/PPTskill](https://github.com/AIPMAndy/PPTskill) | 65 | AI 生成原生可编辑 PPTX 的 Skill：Claude Code/Codex/Cursor 一句话出 PPT，形状文字都能直接改｜AI PowerPoint generator (editable .pptx) ｜ 微信 AIPMAndy · 官网 https://metaver.vip/ | [CAUTION](https://agentskillshub.top/skill/AIPMAndy/PPTskill/) |
| [qybaihe/codex-ppt](https://github.com/qybaihe/codex-ppt) | 61 | Producer-style AI slide deck skill for Codex & AI agents — turn briefs into 16:9 poster-grade PDF decks or multi-layer editable PPTX presentations. | [SAFE](https://agentskillshub.top/skill/qybaihe/codex-ppt/) |
| [wiltonesten-web/codeximage-to-editable-ppt-v1](https://github.com/wiltonesten-web/codeximage-to-editable-ppt-v1) | 57 | 将基于图片的 PPT/PPTX 幻灯片重建为可编辑的 PPT演示文稿，分v1节省token版和v2高精度版。本skill属于v1节省token版 | [CAUTION](https://agentskillshub.top/skill/wiltonesten-web/codeximage-to-editable-ppt-v1/) |
| [riteouschris-max/journal-club-ppt](https://github.com/riteouschris-max/journal-club-ppt) | 54 | Reusable skill for creating clear, evidence-based journal club presentations from research papers. | [SAFE](https://agentskillshub.top/skill/riteouschris-max/journal-club-ppt/) |
| [opitaru-sys/deck-dna](https://github.com/opitaru-sys/deck-dna) | 51 | A Claude skill that builds PPTX decks matching your real designer decks: extracted design DNA, measured word budget, render-QA loop. | [SAFE](https://agentskillshub.top/skill/opitaru-sys/deck-dna/) |
| [TianLin0509/img2ppt-lite](https://github.com/TianLin0509/img2ppt-lite) | 50 | Turn a slide mockup image into an editable PPTX: native text + semantic draggable sprites + inpainted background. Agent-as-VLM skill for Claude Code… | [SAFE](https://agentskillshub.top/skill/TianLin0509/img2ppt-lite/) |
| [ewkzcz/bili-2-ppt](https://github.com/ewkzcz/bili-2-ppt) | 47 | bili-2-ppt：这是一个可以把一条 B 站视频做成 PPT 等文档的 Skill。你只需提供一条 B 站视频链接，AI 可以帮你通过 PPT 还原出视频内容和原始画面 | [SAFE](https://agentskillshub.top/skill/ewkzcz/bili-2-ppt/) |
| [HututuWorks/sci-diagram-pptx](https://github.com/HututuWorks/sci-diagram-pptx) | 46 | Reconstruct scientific frameworks, mechanisms, and flow diagrams as native editable PowerPoint—with provenance-bound, fail-closed QA for Codex. | [CAUTION](https://agentskillshub.top/skill/HututuWorks/sci-diagram-pptx/) |
| [Nigmat-future/sci-vector](https://github.com/Nigmat-future/sci-vector) | 41 | Drag an antibody out of a painting. Make editable scientific illustrations in PowerPoint from images, papers or a sentence. Python CLI + Codex skill. | [SAFE](https://agentskillshub.top/skill/Nigmat-future/sci-vector/) |
| [zairuilab/consulting-deck](https://github.com/zairuilab/consulting-deck) | 41 | Turn complex sources into evidence-traceable, layout-safe, natively editable McKinsey-style PowerPoint — 45 semantic page contracts and verified char… | [SAFE](https://agentskillshub.top/skill/zairuilab/consulting-deck/) |
| [kongzhecn/image-svg-pptx-pro-skill](https://github.com/kongzhecn/image-svg-pptx-pro-skill) | 40 |  | [SAFE](https://agentskillshub.top/skill/kongzhecn/image-svg-pptx-pro-skill/) |
| [2slides/mcp-2slides](https://github.com/2slides/mcp-2slides) | 36 | The MCP Server for 2slides. AI agent for PPT/Presentation/Slides generation. | [SAFE](https://agentskillshub.top/skill/2slides/mcp-2slides/) |
| [CoraEJones/research_ppt_skill](https://github.com/CoraEJones/research_ppt_skill) | 36 |  | [SAFE](https://agentskillshub.top/skill/CoraEJones/research_ppt_skill/) |
| [bvb6417/ppt-studio](https://github.com/bvb6417/ppt-studio) | 35 | 科研风AI-PPT，固化了claude的审美，参照了公开的美观科研风PPT排版 | [SAFE](https://agentskillshub.top/skill/bvb6417/ppt-studio/) |
| [liustack/pptwise](https://github.com/liustack/pptwise) | 33 | A real PowerPoint, not HTML. Tell your AI what to cover and pptwise builds an editable deck on your own machine. Agent skill + DSH plugin, no account… | [SAFE](https://agentskillshub.top/skill/liustack/pptwise/) |
| [LameGz/MemoPPT](https://github.com/LameGz/MemoPPT) | 32 | 跑在 Hermes 上的自学习 PPT 助手套件：学别人的好 PPT 攒自己的模板库、可信复用本地图库与知识库、网页混合画图转原生可编辑 PPTX。\| Self-learning Hermes-native Agent-to-PPT kit: reusable HTML+SVG template… | [SAFE](https://agentskillshub.top/skill/LameGz/MemoPPT/) |
| [zsc58/ustc-ppt-template](https://github.com/zsc58/ustc-ppt-template) | 32 | USTC 中国科学技术大学 蓝色学术 PPT 模版 \| 15页骨架 · 全套跳转导航 · LaTeX公式管线 · Claude Code skills | [UNSAFE](https://agentskillshub.top/skill/zsc58/ustc-ppt-template/) |
| [jiadizhunine/deepPPT](https://github.com/jiadizhunine/deepPPT) | 29 | Lightweight agent framework for research PowerPoint generation, editable PPTX delivery, and rendered QA | [CAUTION](https://agentskillshub.top/skill/jiadizhunine/deepPPT/) |
| [gonta223/japanese-corporate-pptx-skill](https://github.com/gonta223/japanese-corporate-pptx-skill) | 28 |  | [SAFE](https://agentskillshub.top/skill/gonta223/japanese-corporate-pptx-skill/) |
| [LearnAIHubC/LearnDeck](https://github.com/LearnAIHubC/LearnDeck) | 26 | LearnDeck: AI PPT generator for Codex that turns topics, notes, course material, and outlines into polished, editable PowerPoint decks. | [SAFE](https://agentskillshub.top/skill/LearnAIHubC/LearnDeck/) |
| [ziqihe10-droid/shuike-pptskill](https://github.com/ziqihe10-droid/shuike-pptskill) | 26 | 水课PPT——大学生的救命稻草。给个课题，直接出双稿。明天要上台？忘了准备？小组甩锅？打开Claude Code说一句"帮我做个XX的PPT"，分分钟后桌面躺着presentation.pptx和speech.docx。图表自动生成，每页排版不重样，五种风格自动匹配，水课可以水 PPT不能水。 | [SAFE](https://agentskillshub.top/skill/ziqihe10-droid/shuike-pptskill/) |
| [Mr-Q526/PPTMaker-skill](https://github.com/Mr-Q526/PPTMaker-skill) | 25 | 根据一句话主题、Markdown 或已有文稿生成结构化 PPT，并支持自然语言修改页面与组件后导出为可编辑 PPT。适用于需要生成大纲、创建逐页布局、维护 deck.json、渲染 HTML 预览和导出 .pptx 的场景。 | [SAFE](https://agentskillshub.top/skill/Mr-Q526/PPTMaker-skill/) |
| [mathruffian-dot/soil-motion-deck](https://github.com/mathruffian-dot/soil-motion-deck) | 23 | SOIL 教學簡報 × 解說動畫：一次製作，產出關鍵頁嵌入動畫的 .pptx 與同內容的配音字幕解說影片（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/mathruffian-dot/soil-motion-deck/) |
| [mpuig/agent-slides](https://github.com/mpuig/agent-slides) | 22 | Agent skill for generating professional PowerPoint decks. 7 composable skills and a purpose-built CLI. | [SAFE](https://agentskillshub.top/skill/mpuig/agent-slides/) |
| [ABYR1206/claude-skill-hand-drawn-slides](https://github.com/ABYR1206/claude-skill-hand-drawn-slides) | 19 | Claude Skill: generate hand-drawn doodle-style PowerPoint chapter divider slides — muted backgrounds, serif titles, 40-illustration SVG library | [SAFE](https://agentskillshub.top/skill/ABYR1206/claude-skill-hand-drawn-slides/) |
| [LY2260879/routegraph-skill](https://github.com/LY2260879/routegraph-skill) | 15 | Agent skill for creating editable PowerPoint technical route diagrams, flowcharts, and scientific instrument illustrations from images or text, featu… | [SAFE](https://agentskillshub.top/skill/LY2260879/routegraph-skill/) |
| [vedraut/slidesage](https://github.com/vedraut/slidesage) | 15 | Agent-agnostic skill that generates beautiful, static .pptx decks driven by storytelling + instructional design. Works with any LLM. | [SAFE](https://agentskillshub.top/skill/vedraut/slidesage/) |
| [GX-Alex/html2pptx](https://github.com/GX-Alex/html2pptx) | 14 | a skill that can convert browser-rendered HTML/WebDeck slide decks to editable PowerPoint PPTX | [SAFE](https://agentskillshub.top/skill/GX-Alex/html2pptx/) |
| [dacnay816y62-hub/FANTASY-ppt-1](https://github.com/dacnay816y62-hub/FANTASY-ppt-1) | 14 | 0628-这是一个能做概念方案预演的ppt skill | [SAFE](https://agentskillshub.top/skill/dacnay816y62-hub/FANTASY-ppt-1/) |
| [fengting124/paper-figure-pptx-skill](https://github.com/fengting124/paper-figure-pptx-skill) | 14 | Codex skill for reconstructing academic paper figures into editable, LibreOffice-validated PPTX slides | [SAFE](https://agentskillshub.top/skill/fengting124/paper-figure-pptx-skill/) |
| [popokole/powerpoint-ai-pptx-skill](https://github.com/popokole/powerpoint-ai-pptx-skill) | 13 | Build editable PowerPoint (PPTX) decks from a visual reference with Claude Code, Codex or a DeepSeek agent. English and Russian examples included. | [SAFE](https://agentskillshub.top/skill/popokole/powerpoint-ai-pptx-skill/) |
| [Changhooo/ppt-image-redraw-skill](https://github.com/Changhooo/ppt-image-redraw-skill) | 12 | Codex skill for fidelity-checked editable PowerPoint redraws from research figures | [SAFE](https://agentskillshub.top/skill/Changhooo/ppt-image-redraw-skill/) |
| [PeterKalmstrom/claude-powerpoint-skill](https://github.com/PeterKalmstrom/claude-powerpoint-skill) | 12 | Claude Code skill for building production-quality PowerPoint decks on Windows via MCP + COM automation | [SAFE](https://agentskillshub.top/skill/PeterKalmstrom/claude-powerpoint-skill/) |
| [algerchen2024/image-to-editable-pptx](https://github.com/algerchen2024/image-to-editable-pptx) | 12 | ChatGPT Skill + portable PageIR/PptxGenJS workflow for rebuilding flattened slide images into source-faithful editable PowerPoint files. | [SAFE](https://agentskillshub.top/skill/algerchen2024/image-to-editable-pptx/) |
| [artifact-kit/html-to-pptx-skill](https://github.com/artifact-kit/html-to-pptx-skill) | 12 | Teach an agent to turn HTML pages into downloadable, editable PowerPoint decks with @artifact-kit/pptxgenjs-jsx | [SAFE](https://agentskillshub.top/skill/artifact-kit/html-to-pptx-skill/) |
| [tangonho/iml-pptx](https://github.com/tangonho/iml-pptx) | 12 | Claude Code 复刻 Codex 的『可编辑 PPTX』skill：把文案/整页PPT图重建成对象级可编辑的 PowerPoint（原生文本框+形状，非整页截图）。出图需自备 OpenAI gpt-image-2 (Image 2) API key。Ported from ningzimu… | [SAFE](https://agentskillshub.top/skill/tangonho/iml-pptx/) |
| [Cennyk-learner/ppt-cinematic-animation](https://github.com/Cennyk-learner/ppt-cinematic-animation) | 11 | An agent skill that turns static PowerPoint slides into cinematic, still-editable animated slides: photo-real plates, loop GIFs, native animation & M… | [SAFE](https://agentskillshub.top/skill/Cennyk-learner/ppt-cinematic-animation/) |
| [bruc3van/bruce-pptx-generator](https://github.com/bruc3van/bruce-pptx-generator) | 11 | 一个专为 AI 编程 Agent 设计的 PPT 生成 Skill，让 openclaw 能够根据你的需求，从零开始用代码生成专业级 PowerPoint 演示文稿。 | [SAFE](https://agentskillshub.top/skill/bruc3van/bruce-pptx-generator/) |
| [marcozhou26/one-slide](https://github.com/marcozhou26/one-slide) | 11 | One-page PowerPoint Skill that turns sparse or complete input into source-traceable, editable professional slides. | [SAFE](https://agentskillshub.top/skill/marcozhou26/one-slide/) |
| [Aham-AIAPP/aham-ppt](https://github.com/Aham-AIAPP/aham-ppt) | 10 | 克制的 AI PPT 制作技能——参数化版式库，让 AI 产出规范、可编辑的 .pptx | [SAFE](https://agentskillshub.top/skill/Aham-AIAPP/aham-ppt/) |
| [YingYveltal/bento-ppt-skill](https://github.com/YingYveltal/bento-ppt-skill) | 10 | Claude Code skill that turns a topic into a 16:9 SVG slide deck in Bento Grid style — HTML preview + editable PowerPoint export | [SAFE](https://agentskillshub.top/skill/YingYveltal/bento-ppt-skill/) |
| [fredliu168/html_to_editable_ppt_skill](https://github.com/fredliu168/html_to_editable_ppt_skill) | 10 | 把html页面转成可编辑ppt格式的skill | [SAFE](https://agentskillshub.top/skill/fredliu168/html_to_editable_ppt_skill/) |
| [lzypython/paper-framework-ppt-skill](https://github.com/lzypython/paper-framework-ppt-skill) | 10 |  | [SAFE](https://agentskillshub.top/skill/lzypython/paper-framework-ppt-skill/) |
| [INK-Q/paper-seminar-deck](https://github.com/INK-Q/paper-seminar-deck) | 9 | Agent Skill for building publication-grade academic paper seminar slide decks (.pptx + .pdf) locally with Claude Code (Opus), custom templates, unive… | [CAUTION](https://agentskillshub.top/skill/INK-Q/paper-seminar-deck/) |
| [LiGonghao3/jnu-academic-skills](https://github.com/LiGonghao3/jnu-academic-skills) | 9 | 暨南大学学术技能与模板：支持组会/答辩可编辑 PPT（附 5 套官方模板）与本科毕业论文/课程论文 LaTeX 排版。兼容 Claude Code 与 Codex，也可不用 AI 直接下载模板。 | [SAFE](https://agentskillshub.top/skill/LiGonghao3/jnu-academic-skills/) |
| [luohui1/PDDPPT](https://github.com/luohui1/PDDPPT) | 9 | Dual-mode 3D Flagship and Scientific native editable PPTX engine plus AI Agent Skill | [SAFE](https://agentskillshub.top/skill/luohui1/PDDPPT/) |
| [Angel-Gril/Kimi-PPT-Skills](https://github.com/Angel-Gril/Kimi-PPT-Skills) | 8 | 非官方 Kimi Slides 演示文稿 AI Agent Skill：一键创建、编辑、复刻并导出 PPTD + PPTX 成品，内置本地在线编辑器 | [SAFE](https://agentskillshub.top/skill/Angel-Gril/Kimi-PPT-Skills/) |
| [JunfengRan/PPTWork](https://github.com/JunfengRan/PPTWork) | 8 | PPTWork has two portable Anthropic-style Skills for AI agents to plan, author, and export PowerPoint decks. Both work in OpenCode, Claude Code, Curso… | [SAFE](https://agentskillshub.top/skill/JunfengRan/PPTWork/) |
| [SoberAming/presentation-director](https://github.com/SoberAming/presentation-director) | 8 | PPT视觉总监 · An agent skill for editable PowerPoint presentations. | [SAFE](https://agentskillshub.top/skill/SoberAming/presentation-director/) |
| [billLiao/PPT-Design-Skill](https://github.com/billLiao/PPT-Design-Skill) | 8 | 融合多种PPT设计风格，直接生成PPT文件而不是HTML | [SAFE](https://agentskillshub.top/skill/billLiao/PPT-Design-Skill/) |
| [eluckydog/ppt-scene-graph](https://github.com/eluckydog/ppt-scene-graph) | 8 | Visual Scene Graph for PowerPoint. Extracts structured layout data from PPTX files, enabling AI agents to parse element positions, understand spatial… | [SAFE](https://agentskillshub.top/skill/eluckydog/ppt-scene-graph/) |
| [siddharthrath1999/pptx-native](https://github.com/siddharthrath1999/pptx-native) | 8 | PPTX Native: a skill for Gemini and Google Antigravity that turns a one-line request into a real, editable PowerPoint deck. | [SAFE](https://agentskillshub.top/skill/siddharthrath1999/pptx-native/) |
| [Brusdeylins/ppt-skill](https://github.com/Brusdeylins/ppt-skill) | 7 | Deterministic PowerPoint (PPTX) tooling for LLM agents — pptc CLI: template-aware creation and editing with atomic, schema-validated operations | [SAFE](https://agentskillshub.top/skill/Brusdeylins/ppt-skill/) |
| [Categorytyy/ppt-master](https://github.com/Categorytyy/ppt-master) | 7 | ppt skill | [SAFE](https://agentskillshub.top/skill/Categorytyy/ppt-master/) |
| [HututuWorks/journal-club-ppt](https://github.com/HututuWorks/journal-club-ppt) | 7 | A Codex skill for editable journal-club presentations from research PDFs, with evidence checks, four themes, and one PPTX deliverable. | [SAFE](https://agentskillshub.top/skill/HututuWorks/journal-club-ppt/) |
| [JamieJustTang/svg2pptx-skill](https://github.com/JamieJustTang/svg2pptx-skill) | 7 | Turn a flat AI-generated SVG into a fully-editable, native PowerPoint (DrawingML) — then export to PDF/Keynote/Slides. One command; agent-friendly sk… | [SAFE](https://agentskillshub.top/skill/JamieJustTang/svg2pptx-skill/) |
| [MiiKiyoshi/html-mcp-web](https://github.com/MiiKiyoshi/html-mcp-web) | 7 | Review agent-made slides in the browser and export them to PowerPoint. | [SAFE](https://agentskillshub.top/skill/MiiKiyoshi/html-mcp-web/) |
| [Rich627/slides-skill](https://github.com/Rich627/slides-skill) | 7 | Agent skill (Claude Code / Codex / Cursor) that generates editable .pptx decks from a JSON spec — 15 slide types, 7 themes, visual QA loop | [SAFE](https://agentskillshub.top/skill/Rich627/slides-skill/) |
| [astro-koko/ppt-lai](https://github.com/astro-koko/ppt-lai) | 7 | 让传统 PPT 制作技艺在 AI 时代继续发光：一个生成与翻新千禧年风格演示稿的 AI Skill。 | [SAFE](https://agentskillshub.top/skill/astro-koko/ppt-lai/) |
| [lirunjie0510/ppt-visual-reconstruction](https://github.com/lirunjie0510/ppt-visual-reconstruction) | 7 | The strongest practical Codex skill workflow for high-fidelity image-to-editable-PPTX reconstruction. | [SAFE](https://agentskillshub.top/skill/lirunjie0510/ppt-visual-reconstruction/) |
| [shiquda/open-pptd-skill](https://github.com/shiquda/open-pptd-skill) | 7 | Offline agent skill + Rust compiler for editable PowerPoint: write slides as PPTD YAML, compile to native .pptx and back in milliseconds. LaTeX math,… | [SAFE](https://agentskillshub.top/skill/shiquda/open-pptd-skill/) |
| [xiongwenhao112/ppt-template-fill](https://github.com/xiongwenhao112/ppt-template-fill) | 7 | Agent skill: 基于你自己的 PPTX 模板生成演示文稿 \| Fill YOUR PowerPoint template with AI — layout-preserving, placeholder-free templates supported | [SAFE](https://agentskillshub.top/skill/xiongwenhao112/ppt-template-fill/) |
| [Delicious-Cao/Delicious-PPT](https://github.com/Delicious-Cao/Delicious-PPT) | 6 | 可配置的 PPT 制作与改稿 Skill：先询问用途、时长与风格，支持授课、汇报、答辩和阅读场景；提供 ChatGPT 与 DeepSeek 两版。 | [SAFE](https://agentskillshub.top/skill/Delicious-Cao/Delicious-PPT/) |
| [Enei7/ppt-rebuild-skills](https://github.com/Enei7/ppt-rebuild-skills) | 6 | PDF slides to editable PPTX with native Office Math, calibrated formula/text alignment, and exact source-figure crops. A self-contained Codex skill. | [SAFE](https://agentskillshub.top/skill/Enei7/ppt-rebuild-skills/) |
| [IpinZhu/es-ppt-skill](https://github.com/IpinZhu/es-ppt-skill) | 6 | 哈工程风的ppt skill | [SAFE](https://agentskillshub.top/skill/IpinZhu/es-ppt-skill/) |
| [Meyt1n/web-to-editable-slides](https://github.com/Meyt1n/web-to-editable-slides) | 6 | 从网页版大纲与逐页参考图重建可编辑PPT的中文Skill，包含imagegen素材流程、交接规范、检查脚本与虚构示例。 | [SAFE](https://agentskillshub.top/skill/Meyt1n/web-to-editable-slides/) |
| [chenyu896235554-boop/lapian-storyboard](https://github.com/chenyu896235554-boop/lapian-storyboard) | 6 | Codex skill：视频拉片、分镜抽帧和横版故事板 PPT 生成 | [SAFE](https://agentskillshub.top/skill/chenyu896235554-boop/lapian-storyboard/) |
| [gzimmerdev/consulting-slide-skill](https://github.com/gzimmerdev/consulting-slide-skill) | 6 | Claude skill that builds finished, editable consulting-style PowerPoint slides from your data (Claude Code and Claude Desktop) | [SAFE](https://agentskillshub.top/skill/gzimmerdev/consulting-slide-skill/) |
| [huhuhu301/ppt-image-rebuilder](https://github.com/huhuhu301/ppt-image-rebuilder) | 6 | Codex plugin for rebuilding reference images as editable native PowerPoint slides, developed by the BDSmart Artificial Intelligence Group. | [SAFE](https://agentskillshub.top/skill/huhuhu301/ppt-image-rebuilder/) |
| [qianmo-qp/zjlab-academic-pptx-sklls](https://github.com/qianmo-qp/zjlab-academic-pptx-sklls) | 6 | 用于生成实验室技术或学术汇报PPTX的SKILLS | [SAFE](https://agentskillshub.top/skill/qianmo-qp/zjlab-academic-pptx-sklls/) |
| [AshenSeeker/lit-report-ppt](https://github.com/AshenSeeker/lit-report-ppt) | 5 | 一篇论文 PDF → 默认三份产物：中文组会文献汇报 PPT（.pptx）+ 逐页讲解稿（.docx）+ 双色答辩预测问答（.html)。抽文本、裁图、排版、自检全自动；前两份同源于 content.json，第三份用 qa.json，材料都出自同一篇论文。版式量自真实汇报稿。 | [SAFE](https://agentskillshub.top/skill/AshenSeeker/lit-report-ppt/) |
| [ChenxiZeng930/editable-ppt-master-skill](https://github.com/ChenxiZeng930/editable-ppt-master-skill) | 5 | Standalone Codex skill for authoring and rebuilding high-fidelity editable PowerPoint decks. | [SAFE](https://agentskillshub.top/skill/ChenxiZeng930/editable-ppt-master-skill/) |
| [Julien339/pptx-builder-skill](https://github.com/Julien339/pptx-builder-skill) | 5 | Claude Code skill: design decks in HTML, compile to real editable PowerPoint (python-pptx + Playwright). | [SAFE](https://agentskillshub.top/skill/Julien339/pptx-builder-skill/) |
| [Kevinyyy1/image-to-editable-pptx-v2](https://github.com/Kevinyyy1/image-to-editable-pptx-v2) | 5 | A Codex skill for reconstructing slide images as high-fidelity, native-editable PowerPoint files with scene decomposition and script-first QA. | [SAFE](https://agentskillshub.top/skill/Kevinyyy1/image-to-editable-pptx-v2/) |
| [Liuguanyi2125/editable-pptx-skill](https://github.com/Liuguanyi2125/editable-pptx-skill) | 5 | 生成分层可编辑 PowerPoint 的 Codex/Claude skill 和 Node.js 工具集 | [SAFE](https://agentskillshub.top/skill/Liuguanyi2125/editable-pptx-skill/) |
| [concertoy/glissando](https://github.com/concertoy/glissando) | 5 | Slide decks as code, built for AI agents. | [SAFE](https://agentskillshub.top/skill/concertoy/glissando/) |
| [erdou9968/ai-report-ppt](https://github.com/erdou9968/ai-report-ppt) | 5 | 让 AI 做出看不出是 AI 做的汇报 PPT。全流程细节 + 开源 skill，来自研究生自己做汇报的经验。 | [SAFE](https://agentskillshub.top/skill/erdou9968/ai-report-ppt/) |
| [gtoxlili/deckforge](https://github.com/gtoxlili/deckforge) | 5 | deckforge — agent 可自行安装调用的 PPT 生成 CLI | [UNSAFE](https://agentskillshub.top/skill/gtoxlili/deckforge/) |
| [islide-team/skills](https://github.com/islide-team/skills) | 5 | Agent Skill for creating editable PowerPoint presentations with iSlide template design guidelines. | [SAFE](https://agentskillshub.top/skill/islide-team/skills/) |
| [jeonghun-app/pptx-deck-skill](https://github.com/jeonghun-app/pptx-deck-skill) | 5 | Agent skills that build native, editable PowerPoint decks in your organization's own design (brand profile + company template), with planning, render… | [SAFE](https://agentskillshub.top/skill/jeonghun-app/pptx-deck-skill/) |
| [johnnyknocke/pptx-from-layouts-skill](https://github.com/johnnyknocke/pptx-from-layouts-skill) | 5 | Claude Code skill for generating PowerPoint decks from markdown using template slide master layouts | [SAFE](https://agentskillshub.top/skill/johnnyknocke/pptx-from-layouts-skill/) |
| [khalil-wu/academic-image-to-editable-ppt](https://github.com/khalil-wu/academic-image-to-editable-ppt) | 5 | A skill named academic-image-to-editable-ppt | [SAFE](https://agentskillshub.top/skill/khalil-wu/academic-image-to-editable-ppt/) |
| [przntperfect/prznt-deck](https://github.com/przntperfect/prznt-deck) | 5 | Agent skill that builds fully editable PowerPoint decks in the Prznt Perfect design system. Works in Claude Code, claude.ai, Codex and Cursor. Native… | [SAFE](https://agentskillshub.top/skill/przntperfect/prznt-deck/) |
| [xuboboo/apple-keynote-ppt](https://github.com/xuboboo/apple-keynote-ppt) | 5 | 🍎 苹果发布会风格 PPT 生成 Skill — 把任意主题变成 Keynote 级演示文稿。标准 Agent Skills 格式，兼容 WorkBuddy / ZCode / Claude Code。14 种版式 · 四色渐变标题 · 内容样式分离 · 双道 QA | [SAFE](https://agentskillshub.top/skill/xuboboo/apple-keynote-ppt/) |
| [yinzige/pptx-motion-lite](https://github.com/yinzige/pptx-motion-lite) | 5 | A lightweight Codex skill that adds native PowerPoint motion to existing PPTX files. | [SAFE](https://agentskillshub.top/skill/yinzige/pptx-motion-lite/) |
| [zhengnaichuan2022/image-to-editable-ppt](https://github.com/zhengnaichuan2022/image-to-editable-ppt) | 5 | Agent skill that re-draws paper figures as fully editable native PowerPoint (heatmaps, colour bars, curves, equations; zero embedded images) | [SAFE](https://agentskillshub.top/skill/zhengnaichuan2022/image-to-editable-ppt/) |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | in anthropics/skills: 214.0k | Anthropic's own PowerPoint skill, from anthropics/skills: creates, reads and edits .pptx and .potx files, including templates, layouts, speaker notes… | [SAFE](https://agentskillshub.top/skill/anthropics/skills/) |

<a id="type-image"></a>
## 🖼 Image-first decks

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/ppt-presentation/#type-image)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/ningzimu/codex-ppt-skill"><img src="assets/previews/ningzimu__codex-ppt-skill.jpg" width="260" alt="ningzimu/codex-ppt-skill"></a><br><sub><a href="https://github.com/ningzimu/codex-ppt-skill">ningzimu/codex-ppt-skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/NyxTides/ppt-image-first"><img src="assets/previews/NyxTides__ppt-image-first.jpg" width="260" alt="NyxTides/ppt-image-first"></a><br><sub><a href="https://github.com/NyxTides/ppt-image-first">NyxTides/ppt-image-first</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/moongiadventures-dev/handdrawn-ppt"><img src="assets/previews/moongiadventures-dev__handdrawn-ppt.jpg" width="260" alt="moongiadventures-dev/handdrawn-ppt"></a><br><sub><a href="https://github.com/moongiadventures-dev/handdrawn-ppt">moongiadventures-dev/handdrawn-ppt</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [ningzimu/codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | 8.8k | GPT-Image-2 PPT Generator Skill for Creating Image-Based PowerPoint Presentations in Codex and Other Skill-Compatible Agents | [SAFE](https://agentskillshub.top/skill/ningzimu/codex-ppt-skill/) |
| [NyxTides/ppt-image-first](https://github.com/NyxTides/ppt-image-first) | 1.3k | PPT image-first skill for Codex/Claude Code/Opencode CLI | [SAFE](https://agentskillshub.top/skill/NyxTides/ppt-image-first/) |
| [stevenjinlong/awesome-ppt-skills](https://github.com/stevenjinlong/awesome-ppt-skills) | 76 | Turn a prompt into polished, full-slide PPT decks with gpt-image-2. 把一句提示词转换成由 gpt-image-2 生成的、精美完整的整页式 PPT 演示文稿。 | [SAFE](https://agentskillshub.top/skill/stevenjinlong/awesome-ppt-skills/) |
| [jackylk/huawei-ppt-skills](https://github.com/jackylk/huawei-ppt-skills) | 9 |  | [SAFE](https://agentskillshub.top/skill/jackylk/huawei-ppt-skills/) |
| [moongiadventures-dev/handdrawn-ppt](https://github.com/moongiadventures-dev/handdrawn-ppt) | 9 | 내 캐릭터 이미지 한 장으로 손그림 발표자료를 만들어주는 Claude 스킬 — 자료조사 + 검증된 출처 + 차트/표/흐름도까지. 한국어·영어 지원. | [SAFE](https://agentskillshub.top/skill/moongiadventures-dev/handdrawn-ppt/) |
| [Scott-Du/codex-ppt](https://github.com/Scott-Du/codex-ppt) | 7 |  | [SAFE](https://agentskillshub.top/skill/Scott-Du/codex-ppt/) |
| [rocsgh/ppt-zen](https://github.com/rocsgh/ppt-zen) | 3 | A judgment layer for AI-made slides — not another PPT generator. | [SAFE](https://agentskillshub.top/skill/rocsgh/ppt-zen/) |
| [uuoov/ppt-image-share-builder](https://github.com/uuoov/ppt-image-share-builder) | 1 | Image2-first Codex skill for generating PPT page images, QA contact sheets, PPTX wrappers, and timed scripts. | [SAFE](https://agentskillshub.top/skill/uuoov/ppt-image-share-builder/) |

<a id="type-html"></a>
## 🌐 Web slides

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/ppt-presentation/#type-html)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/zarazhangrui/frontend-slides"><img src="assets/previews/zarazhangrui__frontend-slides.jpg" width="260" alt="zarazhangrui/frontend-slides"></a><br><sub><a href="https://github.com/zarazhangrui/frontend-slides">zarazhangrui/frontend-slides</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/archlizheng/frontend-slides-editable"><img src="assets/previews/archlizheng__frontend-slides-editable.jpg" width="260" alt="archlizheng/frontend-slides-editable"></a><br><sub><a href="https://github.com/archlizheng/frontend-slides-editable">archlizheng/frontend-slides-editable</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/daniel-style/magic-slide"><img src="assets/previews/daniel-style__magic-slide.jpg" width="260" alt="daniel-style/magic-slide"></a><br><sub><a href="https://github.com/daniel-style/magic-slide">daniel-style/magic-slide</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35.4k | Create beautiful slides on the web using a coding agent's frontend skills | [SAFE](https://agentskillshub.top/skill/zarazhangrui/frontend-slides/) |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 31.9k | AI-agent Skill for generating polished HTML slide decks: editorial magazine and Swiss layouts, image prompts, social covers, and a WebGL/low-power pr… | [SAFE](https://agentskillshub.top/skill/op7418/guizang-ppt-skill/) |
| [chuspeeism/dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | 12.2k | An AI-agent skill that generates browser-editable presentations from multiple visual themes, exportable to HTML, PDF, and PPTX. | [SAFE](https://agentskillshub.top/skill/chuspeeism/dashi-ppt-skill/) |
| [lewislulu/html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 9.6k | HTML PPT Studio — AgentSkill with 24 themes, 31 layouts, 20+ animations for building professional HTML presentations | [SAFE](https://agentskillshub.top/skill/lewislulu/html-ppt-skill/) |
| [archlizheng/frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) | 591 | Editable HTML presentation skill for Codex/Claude Code with drag-resize editing, slide reordering, local save/export, and PPTX-to-web conversion. Sho… | [SAFE](https://agentskillshub.top/skill/archlizheng/frontend-slides-editable/) |
| [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) | 432 | Coding agent skill for making reveal.js presentations | [SAFE](https://agentskillshub.top/skill/ryanbbrown/revealjs-skill/) |
| [robonuggets/marp-slides](https://github.com/robonuggets/marp-slides) | 337 | MARP presentation skill for Claude Code — 22 curated example decks, SVG charts, dark/light themes, dashboard components | [SAFE](https://agentskillshub.top/skill/robonuggets/marp-slides/) |
| [borjaperfra/beatdeck](https://github.com/borjaperfra/beatdeck) | 270 | Talks as beats, not slides: a fixed 1920×1080 React stage where one click is one beat. Offline, deterministic, presenter view, and a Claude Code skil… | [SAFE](https://agentskillshub.top/skill/borjaperfra/beatdeck/) |
| [cclank/lanshu-html-ppt-templates](https://github.com/cclank/lanshu-html-ppt-templates) | 231 | 20 self-contained HTML presentation templates · 226 slides · one reusable AI skill by Lanshu. | [SAFE](https://agentskillshub.top/skill/cclank/lanshu-html-ppt-templates/) |
| [mujingquan835/Dawang-ppt](https://github.com/mujingquan835/Dawang-ppt) | 195 | 极速纯 Node 中文演示组版引擎 · Sparkline/占比/漏斗/架构等现代 Web UI 组件一键直出 · 每页 4 套零丢内容版式与 11 套配色一键切换 · 离线 Studio 工作台与原生可编辑 PPTX | [SAFE](https://agentskillshub.top/skill/mujingquan835/Dawang-ppt/) |
| [daniel-style/magic-slide](https://github.com/daniel-style/magic-slide) | 170 | A skill that generates polished self-contained HTML presentations with smooth Magic Move-style slide transitions. | [SAFE](https://agentskillshub.top/skill/daniel-style/magic-slide/) |
| [hassaanua01-cpu/build-html-ppt-skill](https://github.com/hassaanua01-cpu/build-html-ppt-skill) | 163 | Build HTML PPT Skill: Audience-Aware Slides and Speaker Notes Template | [SAFE](https://agentskillshub.top/skill/hassaanua01-cpu/build-html-ppt-skill/) |
| [code-on-sunday/slide-deck-generator](https://github.com/code-on-sunday/slide-deck-generator) | 153 | AI skill for coding agents that creates production-ready, browser-based presentation slide decks using React + Vite + Framer Motion | [SAFE](https://agentskillshub.top/skill/code-on-sunday/slide-deck-generator/) |
| [Kuneosu/make-slide](https://github.com/Kuneosu/make-slide) | 149 | Universal AI skill for generating standalone HTML slide decks | [SAFE](https://agentskillshub.top/skill/Kuneosu/make-slide/) |
| [gongnyang/awesome-html-scrolline-deck](https://github.com/gongnyang/awesome-html-scrolline-deck) | 131 | Scroll-driven presentation decks: one continuous timeline, beats that turn into the next, six concept packs and 80 moves. | [SAFE](https://agentskillshub.top/skill/gongnyang/awesome-html-scrolline-deck/) |
| [joeseesun/qiaomu-bento-ppt](https://github.com/joeseesun/qiaomu-bento-ppt) | 126 | Use the standalone qiaomu-bento-ppt skill to create or edit qiaomu-style bento presentations as self-contained .bento.html files from briefs, notes, r | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-bento-ppt/) |
| [romanticamaj/cinematic-deck](https://github.com/romanticamaj/cinematic-deck) | 125 | Claude Code & Codex skill + engine: turn any talk, lesson or slide outline into a cinematic, story-driven 3D film deck — one offline HTML file. Showc… | [SAFE](https://agentskillshub.top/skill/romanticamaj/cinematic-deck/) |
| [UniUni2000/slideblocks-skill](https://github.com/UniUni2000/slideblocks-skill) | 98 | SlideBlocks agent skill for creating and improving Slidev presentations | [SAFE](https://agentskillshub.top/skill/UniUni2000/slideblocks-skill/) |
| [AIPMAndy/LivePPT](https://github.com/AIPMAndy/LivePPT) | 83 | 把 Markdown / README 一键变成可翻页、可分享的 HTML 演示页（Claude Code Skill）｜Markdown to web slides ｜ 微信 AIPMAndy · 官网 https://metaver.vip/ | [SAFE](https://agentskillshub.top/skill/AIPMAndy/LivePPT/) |
| [eduardo-de-bastiani/slideshow-skill](https://github.com/eduardo-de-bastiani/slideshow-skill) | 76 | An agent skill for building and revising self-contained HTML slide decks for offline presentation. | [SAFE](https://agentskillshub.top/skill/eduardo-de-bastiani/slideshow-skill/) |
| [pakco77/pakco-html](https://github.com/pakco77/pakco-html) | 76 | 60+ 风格 · 演示 & 纵向页面 · taste / 图文 · 一键复制 Prompt | [SAFE](https://agentskillshub.top/skill/pakco77/pakco-html/) |
| [arifszn/slide-wright](https://github.com/arifszn/slide-wright) | 75 | Make presentations with your coding agent. Compare design directions in short previews, pick one, then build and export to PowerPoint or PDF. | [SAFE](https://agentskillshub.top/skill/arifszn/slide-wright/) |
| [ZhouXing-AI/zhouxing-ppt-skill](https://github.com/ZhouXing-AI/zhouxing-ppt-skill) | 72 | Six presentation themes for AI agents: editable, offline HTML decks in English and Chinese, with artwork swapping and PDF download. | [SAFE](https://agentskillshub.top/skill/ZhouXing-AI/zhouxing-ppt-skill/) |
| [kaisersong/slide-creator](https://github.com/kaisersong/slide-creator) | 65 | A Claude Code skill for generating stunning HTML presentations with AI-powered planning, style discovery, and PPTX export | [SAFE](https://agentskillshub.top/skill/kaisersong/slide-creator/) |
| [SlideSpeak/slide-design-skill](https://github.com/SlideSpeak/slide-design-skill) | 53 | AI presentation engine. Describe your deck and the look, it derives a bespoke style and renders polished 1920x1080 HTML slides with real charts, tabl… | [SAFE](https://agentskillshub.top/skill/SlideSpeak/slide-design-skill/) |
| [glukicov/slideops](https://github.com/glukicov/slideops) | 53 | Turn a repository into a slide deck that tells you when it stops matching the code | [SAFE](https://agentskillshub.top/skill/glukicov/slideops/) |
| [whiteg2030-alt/BWC-XIXI-PPT-HTML](https://github.com/whiteg2030-alt/BWC-XIXI-PPT-HTML) | 49 | 细瘦风格的ppt ，html形式，内置了白无常原创字体，是一个免费字体 可以免费商用。 调用这个skill 会做两份ppt，一份html形式，一份ppt形式，ppt里面可以修改文字 方便后期修改。 This slim-style PPT skill integrates the original… | [SAFE](https://agentskillshub.top/skill/whiteg2030-alt/BWC-XIXI-PPT-HTML/) |
| [FeeiCN/slide-writer](https://github.com/FeeiCN/slide-writer) | 47 | A slide-writing skill for generating enterprise HTML presentations from ideas, outlines, documents, and speech drafts. | [SAFE](https://agentskillshub.top/skill/FeeiCN/slide-writer/) |
| [sharptoolbox/consulting-html-ppt](https://github.com/sharptoolbox/consulting-html-ppt) | 42 | 咨询公司风格 HTML + SVG 演示页生成技能（Agent Skill）· McKinsey/BCG 风格 PPT · 三形态判定 + 双模板库 + ECharts | [SAFE](https://agentskillshub.top/skill/sharptoolbox/consulting-html-ppt/) |
| [OrangeViolin/presentation-skill](https://github.com/OrangeViolin/presentation-skill) | 41 | 演讲脚本 + PPT 一键生成器。支持62种品牌级设计风格，基于 awesome-design-md。输入主题即可生成可播放的HTML幻灯片。 | [SAFE](https://agentskillshub.top/skill/OrangeViolin/presentation-skill/) |
| [nghiahsgs/skills-slides](https://github.com/nghiahsgs/skills-slides) | 39 | 50,000+ unique HTML presentation designs. Zero dependencies. Anti-AI-slop. A Claude Code skill. | [SAFE](https://agentskillshub.top/skill/nghiahsgs/skills-slides/) |
| [keanu77/htmlpptskill](https://github.com/keanu77/htmlpptskill) | 37 | 一句話讓 AI 做出 reveal.js 簡報：可離線播放、自動驗 QR，附講義 PPTX／PDF。Claude Code、Codex CLI、Gemini CLI、Grok Build 皆可安裝的 Agent Skill | [SAFE](https://agentskillshub.top/skill/keanu77/htmlpptskill/) |
| [zhenwusw/orca-ppt-skill](https://github.com/zhenwusw/orca-ppt-skill) | 36 | Orca PPT — agent-native 演示稿工作台:做同款 + 电影级转场。桌面应用，提供 MCP 和 PPT Skill | [SAFE](https://agentskillshub.top/skill/zhenwusw/orca-ppt-skill/) |
| [FluidForm-ai/fluiddocs-deck-builder](https://github.com/FluidForm-ai/fluiddocs-deck-builder) | 34 | Type-correct, brand-aware HTML deck builder for Claude Code. Pitch, sales, launch, keynote, all-hands. PDF and PPTX import. | [SAFE](https://agentskillshub.top/skill/FluidForm-ai/fluiddocs-deck-builder/) |
| [dososo/blcaptain-ppt-skill](https://github.com/dososo/blcaptain-ppt-skill) | 33 | AI 原生·单文件 HTML 演示 Skill：7 套锚定公认设计体系的视觉人格，好看（WCAG/间距/32 维审计）与诚实（反伪造）都由机器强制，零依赖。 \| AI-native single-file HTML presentation skill — 7 design-system-anc… | [SAFE](https://agentskillshub.top/skill/dososo/blcaptain-ppt-skill/) |
| [dakjdakd/PPT-Design-DNA](https://github.com/dakjdakd/PPT-Design-DNA) | 31 | PPT-Design-DNA is a Design-DNA-driven HTML presentation skill that turns reference images into reusable visual systems, saves them as Design Profiles… | [SAFE](https://agentskillshub.top/skill/dakjdakd/PPT-Design-DNA/) |
| [alchaincyf/huashu-slide-codex](https://github.com/alchaincyf/huashu-slide-codex) | 25 | Codex-only AI visual material production skill — slides + WeChat covers + Bilibili/YouTube thumbnails, powered by built-in image_gen (no API fees) | [SAFE](https://agentskillshub.top/skill/alchaincyf/huashu-slide-codex/) |
| [jxshow/Jingge-PPT-skill](https://github.com/jxshow/Jingge-PPT-skill) | 25 | 鲸格PPT：17种视觉风格，可编辑HTML演示文稿、汇报、讲堂与发布模板。 | [SAFE](https://agentskillshub.top/skill/jxshow/Jingge-PPT-skill/) |
| [xiaoli1999/li-talk-skills](https://github.com/xiaoli1999/li-talk-skills) | 25 | 支持在线编辑 · 16 种风格 · 一句话生成的 AI 演讲课件 Skill，支持 Claude Code、Codex、Cursor、DeepSeek、WorkBuddy 等 | [SAFE](https://agentskillshub.top/skill/xiaoli1999/li-talk-skills/) |
| [andyqiu847-ai/high-quality-slides](https://github.com/andyqiu847-ai/high-quality-slides) | 23 | A Claude Code skill that produces presentations worth sending — research-first, narrative-driven 5-phase workflow inspired by Genspark AI Slides. | [SAFE](https://agentskillshub.top/skill/andyqiu847-ai/high-quality-slides/) |
| [lqshow/neon-slides](https://github.com/lqshow/neon-slides) | 20 | Turn any outline into a neon-dark HTML slide deck. A Claude Skill for technical livestreams and landing pages. | [SAFE](https://agentskillshub.top/skill/lqshow/neon-slides/) |
| [KeyboardMaestro/cinematic-presentation-skill](https://github.com/KeyboardMaestro/cinematic-presentation-skill) | 19 | Turn a topic, paper, research files or URL into cinematic web slides with sources, speaker notes and a photorealistic cover film. For Codex and Claud… | [SAFE](https://agentskillshub.top/skill/KeyboardMaestro/cinematic-presentation-skill/) |
| [tjxj/dsh-wanghong-handwritten-ppt](https://github.com/tjxj/dsh-wanghong-handwritten-ppt) | 19 | 王虹学术手写风 PPT Skill for DeepSeek Harness · Notability-style HTML slides and PNG export | [SAFE](https://agentskillshub.top/skill/tjxj/dsh-wanghong-handwritten-ppt/) |
| [young920/gz-ppt-skill](https://github.com/young920/gz-ppt-skill) | 19 | 归藏 PPT Skill - 研究学习用 | [SAFE](https://agentskillshub.top/skill/young920/gz-ppt-skill/) |
| [masaki39/marp-mcp](https://github.com/masaki39/marp-mcp) | 18 | MCP server that lets AI agents build and edit Marp slide decks via structured tools. | [SAFE](https://agentskillshub.top/skill/masaki39/marp-mcp/) |
| [icytra/fudan-html-ppt-template](https://github.com/icytra/fudan-html-ppt-template) | 16 | 复旦大学PPT模版skill | [SAFE](https://agentskillshub.top/skill/icytra/fudan-html-ppt-template/) |
| [yevvonlim/kai-presentation](https://github.com/yevvonlim/kai-presentation) | 16 | Claude Code skill for KAI presentation design in HTML | [SAFE](https://agentskillshub.top/skill/yevvonlim/kai-presentation/) |
| [BigSweetPotatoStudio/ai-ppt-tutorial](https://github.com/BigSweetPotatoStudio/ai-ppt-tutorial) | 15 | claude code ai-ppt-tutorial | [SAFE](https://agentskillshub.top/skill/BigSweetPotatoStudio/ai-ppt-tutorial/) |
| [andyluu98/slidemotion](https://github.com/andyluu98/slidemotion) | 15 | Skill cho Claude Code: gõ chủ đề, AI làm đạo diễn, ra deck HTML có chuyển động GSAP. 86 style, không khung dựng sẵn. | [SAFE](https://agentskillshub.top/skill/andyluu98/slidemotion/) |
| [caikankan/cyberbin-ppt-skill](https://github.com/caikankan/cyberbin-ppt-skill) | 15 | CyberBin PPT Skill for generating local HTML slide decks | [SAFE](https://agentskillshub.top/skill/caikankan/cyberbin-ppt-skill/) |
| [shawnzam/keynot](https://github.com/shawnzam/keynot) | 15 | A Claude Code skill that turns any prompt into a polished, self-contained HTML slide deck — no Keynote or PowerPoint required. | [SAFE](https://agentskillshub.top/skill/shawnzam/keynot/) |
| [w1ndys/html-ppt-academic-skill](https://github.com/w1ndys/html-ppt-academic-skill) | 14 | 一个面向大学生、研究生和高校教师的 HTML PPT Skill，用于生成论文答辩、开题报告、中期答辩、预答辩、组会汇报和学术演讲风格的静态 HTML 幻灯片。 | [SAFE](https://agentskillshub.top/skill/w1ndys/html-ppt-academic-skill/) |
| [cogine-ai/ai-slide-templates](https://github.com/cogine-ai/ai-slide-templates) | 13 | Self-contained HTML slide templates with metadata and AGENTS.md instructions for AI agents to create finished presentation decks. | [SAFE](https://agentskillshub.top/skill/cogine-ai/ai-slide-templates/) |
| [lainshao/modern-ppt](https://github.com/lainshao/modern-ppt) | 13 | Agent Skill for polished single-file HTML presentations / 现代投屏网页 PPT：12 layouts, 3 themes, interactive charts and motion; works with Claude Code, Cod… | [SAFE](https://agentskillshub.top/skill/lainshao/modern-ppt/) |
| [lanceli93/aws-html-slides](https://github.com/lanceli93/aws-html-slides) | 13 | An agent skill for creating animation-rich HTML presentations from scratch or by converting PowerPoint files | [SAFE](https://agentskillshub.top/skill/lanceli93/aws-html-slides/) |
| [shariefabdelmonem/interactive-html-presentation](https://github.com/shariefabdelmonem/interactive-html-presentation) | 13 | Claude skill: build animated, interactive HTML presentations for workshops and classrooms | [SAFE](https://agentskillshub.top/skill/shariefabdelmonem/interactive-html-presentation/) |
| [Chris-yoo80/ppt-to-html-agent](https://github.com/Chris-yoo80/ppt-to-html-agent) | 12 | Excel & PPT to interactive HTML: presentations, analysis, charts, slicers and video-like motion. Agent skill for Claude Code and Codex. | [SAFE](https://agentskillshub.top/skill/Chris-yoo80/ppt-to-html-agent/) |
| [Watermelon4000/sketch-note-ppt](https://github.com/Watermelon4000/sketch-note-ppt) | 12 | AI skill that turns 'make a PPT about X' into a Sketch Notes–style deck: one self-contained HTML file, no build step. | [SAFE](https://agentskillshub.top/skill/Watermelon4000/sketch-note-ppt/) |
| [xintu1314/pptbench](https://github.com/xintu1314/pptbench) | 12 | The PPT workbench for the AI era — HTML PPT design system library, visual editor, editable animated PPTX export & MCP server for Claude Code, Cursor,… | [SAFE](https://agentskillshub.top/skill/xintu1314/pptbench/) |
| [alfredo-hs/quarto-talks](https://github.com/alfredo-hs/quarto-talks) | 11 | An agentic skill for making RevealJS slides with Quarto | [SAFE](https://agentskillshub.top/skill/alfredo-hs/quarto-talks/) |
| [alingowangxr/guizang-ppt-skill](https://github.com/alingowangxr/guizang-ppt-skill) | 11 | 歸藏 PPT Skill：網頁 PPT / 配圖 / 常用社群平台封面生成（支援繁簡中文） | [SAFE](https://agentskillshub.top/skill/alingowangxr/guizang-ppt-skill/) |
| [RDDcat/maro-ppt](https://github.com/RDDcat/maro-ppt) | 10 | 몸값 올리는 PPT 제작 스킬 — 인터뷰로 받아 설득 구조로 펼치는 단일 HTML 발표 덱 (Claude Code skill) | [SAFE](https://agentskillshub.top/skill/RDDcat/maro-ppt/) |
| [thmsgo18/presentation-forge](https://github.com/thmsgo18/presentation-forge) | 10 | Portable Claude skill to build beautiful, self-contained HTML presentations: author slides and import brand themes (PowerPoint, image, or description… | [SAFE](https://agentskillshub.top/skill/thmsgo18/presentation-forge/) |
| [embabel/decker](https://github.com/embabel/decker) | 9 | Agent to create slide decks | [SAFE](https://agentskillshub.top/skill/embabel/decker/) |
| [karem505/karem-arabic-presentation](https://github.com/karem505/karem-arabic-presentation) | 9 | Claude Code skill for generating stunning Arabic/English bilingual HTML presentations with RTL support, animations, and professional dark theme | [SAFE](https://agentskillshub.top/skill/karem505/karem-arabic-presentation/) |
| [theolundqvist/justshowme](https://github.com/theolundqvist/justshowme) | 9 | Make your AI agent answer with interactive diagrams and slide decks instead of markdown — and attach them to your PRs | [SAFE](https://agentskillshub.top/skill/theolundqvist/justshowme/) |
| [Ihor-Zakharov/deck-workflow](https://github.com/Ihor-Zakharov/deck-workflow) | 8 | End-to-end Claude Code skill for reference-quality HTML presentations: two standard decks, 3–4 image loop, Apple-grade motion, screenshot-verified | [SAFE](https://agentskillshub.top/skill/Ihor-Zakharov/deck-workflow/) |
| [ahmed-sysy/interactive-presentation-director](https://github.com/ahmed-sysy/interactive-presentation-director) | 8 | AI Agent Skill & Playwright CLI for single-file interactive 16:9 HTML presentations — Click-to-Reveal, animated Bar/Line/Donut charts, Presenter Mode… | [SAFE](https://agentskillshub.top/skill/ahmed-sysy/interactive-presentation-director/) |
| [bjoern2000/deckpipe](https://github.com/bjoern2000/deckpipe) | 8 | Agent-first slide deck rendering engine. Author slides as HTML/CSS/JS, get a shareable viewer URL. | [SAFE](https://agentskillshub.top/skill/bjoern2000/deckpipe/) |
| [calumhrmurray/lectern](https://github.com/calumhrmurray/lectern) | 8 | Visual drag-and-drop editor for AI-generated slide decks. Ask Claude, ChatGPT or any coding agent for a presentation, then fix the layout yourself —… | [SAFE](https://agentskillshub.top/skill/calumhrmurray/lectern/) |
| [chenyangji666/html-ppt-skill](https://github.com/chenyangji666/html-ppt-skill) | 8 | 纯 HTML/CSS/JS 演示文稿引擎 + AI 生成协议 | [SAFE](https://agentskillshub.top/skill/chenyangji666/html-ppt-skill/) |
| [grunion-ai/decklet](https://github.com/grunion-ai/decklet) | 8 | AI slide generator for coding agents: a Claude Code and Codex skill plus CLI that turns any content into one self-contained, editable HTML slide deck… | [SAFE](https://agentskillshub.top/skill/grunion-ai/decklet/) |
| [joelbarmettlerUZH/slidev-mcp](https://github.com/joelbarmettlerUZH/slidev-mcp) | 8 | MCP server for generating, rendering, and hosting Slidev presentations | [SAFE](https://agentskillshub.top/skill/joelbarmettlerUZH/slidev-mcp/) |
| [sharptoolbox/code-walkthrough-ppt-video](https://github.com/sharptoolbox/code-walkthrough-ppt-video) | 8 | 基于源代码生成产品讲解 HTML PPT 或中文讲解视频的 Agent Skill | [SAFE](https://agentskillshub.top/skill/sharptoolbox/code-walkthrough-ppt-video/) |
| [voidful/Slider](https://github.com/voidful/Slider) | 8 | Agent skill that turns a research paper into an evidence-traceable talk: one HTML file, with speaker notes, timer, and next slide on your phone. | [SAFE](https://agentskillshub.top/skill/voidful/Slider/) |
| [VangelisHaha/deck-stage](https://github.com/VangelisHaha/deck-stage) | 7 | 让 Agent 写演示稿，让放映像发布会：HTML 演示稿的 macOS 放映壳（双屏、演讲者视图、手机遥控、投屏友好） | [SAFE](https://agentskillshub.top/skill/VangelisHaha/deck-stage/) |
| [severli93/moonland-deck](https://github.com/severli93/moonland-deck) | 7 | Dopamine-Swiss HTML presentation deck design system — a Claude skill | [SAFE](https://agentskillshub.top/skill/severli93/moonland-deck/) |
| [tomacco/deckadence](https://github.com/tomacco/deckadence) | 7 | Indulgently animated HTML presentations - a Claude Code skill. One file, no framework, a camera over a world. | [SAFE](https://agentskillshub.top/skill/tomacco/deckadence/) |
| [CBRR38/learningskill-ppt-html](https://github.com/CBRR38/learningskill-ppt-html) | 6 | 零依赖纯静态数学交互课件 Agent Skill：一句指令生成带 KaTeX 公式与 Plotly 2D/3D 可视化的 HTML 幻灯片。 | [SAFE](https://agentskillshub.top/skill/CBRR38/learningskill-ppt-html/) |
| [Codagent-AI/and-scene](https://github.com/Codagent-AI/and-scene) | 6 | An Agent Skill that builds animated, morphing slide presentations | [SAFE](https://agentskillshub.top/skill/Codagent-AI/and-scene/) |
| [alohays/paper2pr](https://github.com/alohays/paper2pr) | 6 | AI/ML Paper → Presentation-ready Beamer + Quarto slides via Claude Code multi-agent workflow | [SAFE](https://agentskillshub.top/skill/alohays/paper2pr/) |
| [ancarmona/keystone](https://github.com/ancarmona/keystone) | 6 | Local HTML deck tool for technical talks: presenter, editor, style library, feedback sessions with Claude Code, publishing | [SAFE](https://agentskillshub.top/skill/ancarmona/keystone/) |
| [chengzi2333/html-report-skill](https://github.com/chengzi2333/html-report-skill) | 6 | Agent Skill for turning Markdown and PowerPoint into polished, interactive, browser-ready HTML reports.将 Markdown 与 PPT 转为精美、可交互、浏览器即开的 HTML 汇报的 Agen… | [SAFE](https://agentskillshub.top/skill/chengzi2333/html-report-skill/) |
| [jernejk/talk-deck-template](https://github.com/jernejk/talk-deck-template) | 6 | AI-first talk decks in plain HTML: your coding agent builds the slides, QA checks every one, and it all runs offline. | [SAFE](https://agentskillshub.top/skill/jernejk/talk-deck-template/) |
| [tanglele110-hash/zhongguose-ppt-skill](https://github.com/tanglele110-hash/zhongguose-ppt-skill) | 6 | 中国色汇报演示 Agent Skill | [SAFE](https://agentskillshub.top/skill/tanglele110-hash/zhongguose-ppt-skill/) |
| [cskwork/pptx-to-html-updated](https://github.com/cskwork/pptx-to-html-updated) | 5 | Convert PowerPoint .pptx into faithful HTML bundles - live Chart.js charts, SVG shapes, embedded fonts, animations. Python agent skill. | [SAFE](https://agentskillshub.top/skill/cskwork/pptx-to-html-updated/) |
| [open-deck-org/opendeck](https://github.com/open-deck-org/opendeck) | 5 | OpenDeck — build animated, narrated HTML presentation decks with any coding agent. A portable SKILL.md skill + Claude Code plugin marketplace. | [SAFE](https://agentskillshub.top/skill/open-deck-org/opendeck/) |
| [syv-ai/prezzi](https://github.com/syv-ai/prezzi) | 5 | Beautiful, interactive slide decks for the agentic era: Slidev with a visual editor, audience participation and one-click export. | [SAFE](https://agentskillshub.top/skill/syv-ai/prezzi/) |
| [tokuhn/confidential-html-deck](https://github.com/tokuhn/confidential-html-deck) | 5 | Claude skill that builds 16:9 slide decks from confidential data without Claude seeing it. Real values are entered locally in the browser and never l… | [UNSAFE](https://agentskillshub.top/skill/tokuhn/confidential-html-deck/) |

<a id="type-business"></a>
## 💼 Business & consulting

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/ppt-presentation/#type-business)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Pikapika260214/rw-consulting-ppt"><img src="assets/previews/Pikapika260214__rw-consulting-ppt.jpg" width="260" alt="Pikapika260214/rw-consulting-ppt"></a><br><sub><a href="https://github.com/Pikapika260214/rw-consulting-ppt">Pikapika260214/rw-consulting-ppt</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/likaku/Mck-ppt-design-skill"><img src="assets/previews/likaku__Mck-ppt-design-skill.jpg" width="260" alt="likaku/Mck-ppt-design-skill"></a><br><sub><a href="https://github.com/likaku/Mck-ppt-design-skill">likaku/Mck-ppt-design-skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Ronnie2025/codex-ppt-skill"><img src="assets/previews/Ronnie2025__codex-ppt-skill.jpg" width="260" alt="Ronnie2025/codex-ppt-skill"></a><br><sub><a href="https://github.com/Ronnie2025/codex-ppt-skill">Ronnie2025/codex-ppt-skill</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [brianlee0113/hire-your-mck](https://github.com/brianlee0113/hire-your-mck) | 2.6k | Brief it like a partner. Get the deck in minutes. McKinsey-style decks with editable charts and a source for every number — built by an ex-McKinsey c… | [SAFE](https://agentskillshub.top/skill/brianlee0113/hire-your-mck/) |
| [carnot-tech/jinba-consulting-pptx-skill](https://github.com/carnot-tech/jinba-consulting-pptx-skill) | 1.7k | AIにまじなPPTXを作らせる Claude Code / Codex スキル | [SAFE](https://agentskillshub.top/skill/carnot-tech/jinba-consulting-pptx-skill/) |
| [Pikapika260214/rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt) | 590 | Consulting deck skill with editable options for Codex | [SAFE](https://agentskillshub.top/skill/Pikapika260214/rw-consulting-ppt/) |
| [likaku/Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | 385 | Consulting firm-style PowerPoint design system for AI agents. 70 layout patterns, flat design, python-pptx. 麦麸风格PPT设计系统。 | [SAFE](https://agentskillshub.top/skill/likaku/Mck-ppt-design-skill/) |
| [Ronnie2025/codex-ppt-skill](https://github.com/Ronnie2025/codex-ppt-skill) | 228 | 面向中文 toB 商业汇报的 Codex PPT 生图、元素重组与 SVG 拆解工作流 | [SAFE](https://agentskillshub.top/skill/Ronnie2025/codex-ppt-skill/) |
| [Krocean/PPHTML-BD](https://github.com/Krocean/PPHTML-BD) | 225 | HTML-in-PPT AI agent skill: live web pages inside PowerPoint slide shows · PPT 슬라이드 쇼 안에서 웹 페이지가 그대로 움직이는 AI 스킬 (Claude Code · Codex · Gemini CLI) | [SAFE](https://agentskillshub.top/skill/Krocean/PPHTML-BD/) |
| [kgraph57/mckinsey-style-visualization-skill](https://github.com/kgraph57/mckinsey-style-visualization-skill) | 214 | Agent Skill that turns messy notes into rendered strategy-consulting visuals, with SVG examples and validation. | [SAFE](https://agentskillshub.top/skill/kgraph57/mckinsey-style-visualization-skill/) |
| [SenseTime-Copilot/raccoon-ppt-skill](https://github.com/SenseTime-Copilot/raccoon-ppt-skill) | 147 |  | [SAFE](https://agentskillshub.top/skill/SenseTime-Copilot/raccoon-ppt-skill/) |
| [kimsh-1/deck-factory](https://github.com/kimsh-1/deck-factory) | 88 | One line of intent → a presentation-grade, dark-editorial HTML deck. A Claude Code skill. | [SAFE](https://agentskillshub.top/skill/kimsh-1/deck-factory/) |
| [wilingna/ai-ppt-toolkit](https://github.com/wilingna/ai-ppt-toolkit) | 58 | Three tools, one job each. A slide workflow with NotebookLM, Gemini and Gamma. | [SAFE](https://agentskillshub.top/skill/wilingna/ai-ppt-toolkit/) |
| [abxxvrv/spacex-ppt-skill](https://github.com/abxxvrv/spacex-ppt-skill) | 33 |  | [SAFE](https://agentskillshub.top/skill/abxxvrv/spacex-ppt-skill/) |
| [shenxiaofeng-pro/jiarui-svg-skills](https://github.com/shenxiaofeng-pro/jiarui-svg-skills) | 32 | 伽睿风格的PPT图片制作技能包，可以生成带有公司logo，主体颜色及逻辑结构完善的svg图片，并可通过取消组合变成PPT图片 | [SAFE](https://agentskillshub.top/skill/shenxiaofeng-pro/jiarui-svg-skills/) |
| [FW1201/visual-presentation-production](https://github.com/FW1201/visual-presentation-production) | 31 | Portable 16:9 image presentation production skill for Codex and ChatGPT Work | [SAFE](https://agentskillshub.top/skill/FW1201/visual-presentation-production/) |
| [floflo11/mbb-decks](https://github.com/floflo11/mbb-decks) | 23 | MBB-style consulting deck skill for Claude. Action-title storylines, MECE bullets, company logos as bullet markers, real .pptx output. | [SAFE](https://agentskillshub.top/skill/floflo11/mbb-decks/) |
| [airoasting/slide](https://github.com/airoasting/slide) | 22 | 50 HTML slide templates and 50 charts for AI agents. Build business presentations with Claude Code, Codex, and reusable design systems. | [SAFE](https://agentskillshub.top/skill/airoasting/slide/) |
| [NomiciAI/mbb-page-maker](https://github.com/NomiciAI/mbb-page-maker) | 11 | AgentSkill for creating consulting-style HTML presentation decks with static HTML/CSS/JS. | [SAFE](https://agentskillshub.top/skill/NomiciAI/mbb-page-maker/) |
| [GZPengyuyan/PengyuyanPPT](https://github.com/GZPengyuyan/PengyuyanPPT) | 9 | 一个用于生成高密度、可编辑、咨询风格 PowerPoint 的 Codex Skill，支持 SCR 叙事、风格确认和 PPTX 质量检查。 | [SAFE](https://agentskillshub.top/skill/GZPengyuyan/PengyuyanPPT/) |
| [a1271981054/human-craft-ppt](https://github.com/a1271981054/human-craft-ppt) | 9 | Principal Human Presentation Designer & Art Director Agent Skill (v3.1) — editable .pptx, anti-left-right monoculture (N1-N8), 10 visual styles + 26… | [SAFE](https://agentskillshub.top/skill/a1271981054/human-craft-ppt/) |
| [YuanMouJun/yuanmou-ppt-skill](https://github.com/YuanMouJun/yuanmou-ppt-skill) | 8 | All-in-One AI PPT Generator & Image/Screenshot/PDF to Editable PPTX Skill — 一句话从零策划整套商业PPT / 1.6W+免登录版式库 / 图片截图PDF转可编辑PPT / 支持Trae、Qoder、OpenClaw、Cla… | [SAFE](https://agentskillshub.top/skill/YuanMouJun/yuanmou-ppt-skill/) |
| [hunkim/slide-skill](https://github.com/hunkim/slide-skill) | 7 | Agent Skill that makes Claude/Codex build slides people can actually read — one point per slide, Death by PowerPoint principles, pre-ship checklist.… | [SAFE](https://agentskillshub.top/skill/hunkim/slide-skill/) |
| [marcusnelson/presentation-writing-claude-skill](https://github.com/marcusnelson/presentation-writing-claude-skill) | 7 | Claude skill for writing persuasive presentations — turns raw notes, docs, and data into slide-by-slide narrative outlines for pitches, board decks,… | [SAFE](https://agentskillshub.top/skill/marcusnelson/presentation-writing-claude-skill/) |
| [aboutai-lab/guoqi-report-ppt-skill](https://github.com/aboutai-lab/guoqi-report-ppt-skill) | 6 | 面向国央企、政企和数字化项目汇报材料的 image-first PPT 生产 Skill。 | [SAFE](https://agentskillshub.top/skill/aboutai-lab/guoqi-report-ppt-skill/) |
| [knorq-ai/pptx-mcp-server](https://github.com/knorq-ai/pptx-mcp-server) | 5 | MCP server for generating professional PowerPoint presentations with McKinsey/Deloitte/Neutral themes | [SAFE](https://agentskillshub.top/skill/knorq-ai/pptx-mcp-server/) |
| [xxxd666/special-achievement-report](https://github.com/xxxd666/special-achievement-report) | 5 | 让任何人都能做出咨询公司级的成果汇报 · 9 大方法论 · 一个 Claude 技能 Empower anyone to deliver consulting-grade presentation results · 9 methodologies · One Claude skill | [SAFE](https://agentskillshub.top/skill/xxxd666/special-achievement-report/) |

<a id="type-convert"></a>
## 📄 Docs to slides

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/ppt-presentation/#type-convert)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/crazyykhllc-bit/CyberPPT"><img src="assets/previews/crazyykhllc-bit__CyberPPT.jpg" width="260" alt="crazyykhllc-bit/CyberPPT"></a><br><sub><a href="https://github.com/crazyykhllc-bit/CyberPPT">crazyykhllc-bit/CyberPPT</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Faust-Donf/beamer-academic"><img src="assets/previews/Faust-Donf__beamer-academic.jpg" width="260" alt="Faust-Donf/beamer-academic"></a><br><sub><a href="https://github.com/Faust-Donf/beamer-academic">Faust-Donf/beamer-academic</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/helloo1568/slidemuse"><img src="assets/previews/helloo1568__slidemuse.jpg" width="260" alt="helloo1568/slidemuse"></a><br><sub><a href="https://github.com/helloo1568/slidemuse">helloo1568/slidemuse</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 87.9k | AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on dema… | [SAFE](https://agentskillshub.top/skill/hugohe3/ppt-master/) |
| [op7418/NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | 3.5k | NanoBanana PPT Skills 基于 AI 自动生成高质量 PPT 图片和视频的强大工具，支持智能转场和交互式播放 | [CAUTION](https://agentskillshub.top/skill/op7418/NanoBanana-PPT-Skills/) |
| [crazyykhllc-bit/CyberPPT](https://github.com/crazyykhllc-bit/CyberPPT) | 2.0k | 一个用于生成高密度、可编辑、咨询风格 PowerPoint 的 Codex Skill，支持 SCR 叙事、风格确认和 PPTX 质量检查。 | [SAFE](https://agentskillshub.top/skill/crazyykhllc-bit/CyberPPT/) |
| [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | 2.0k | A Claude Skill for creating academic presentations (conference talks, seminar slides, thesis defenses, grant briefings). Enforces action titles, stru… | [SAFE](https://agentskillshub.top/skill/Gabberflast/academic-pptx-skill/) |
| [irenerachel/visual-style-ppt-skill](https://github.com/irenerachel/visual-style-ppt-skill) | 407 | 【Skill】视觉风格 PPT 生成工作流 | [SAFE](https://agentskillshub.top/skill/irenerachel/visual-style-ppt-skill/) |
| [Noi1r/beamer-skill](https://github.com/Noi1r/beamer-skill) | 398 | A Claude Code skill for creating, compiling, reviewing, and polishing academic Beamer LaTeX presentations. Full lifecycle workflow with quality scori… | [SAFE](https://agentskillshub.top/skill/Noi1r/beamer-skill/) |
| [M1n-n9/academic-ppt-master](https://github.com/M1n-n9/academic-ppt-master) | 389 | Turn papers into editable academic PPTX decks | [SAFE](https://agentskillshub.top/skill/M1n-n9/academic-ppt-master/) |
| [Faust-Donf/beamer-academic](https://github.com/Faust-Donf/beamer-academic) | 365 | 一键从论文生成高质量学术答辩PPT \| AI-powered thesis defense slides generator \| Claude Code & Codex Skill | [SAFE](https://agentskillshub.top/skill/Faust-Donf/beamer-academic/) |
| [helloo1568/slidemuse](https://github.com/helloo1568/slidemuse) | 347 | 将 PDF、论文、报告与笔记制作成风格统一的图片 PPT，按需还原为可编辑 PPTX。用于工作汇报、教学培训、学术分享、竞赛答辩、产品路演与创意展示。 | [SAFE](https://agentskillshub.top/skill/helloo1568/slidemuse/) |
| [Rimagination/easyslides](https://github.com/Rimagination/easyslides) | 267 | 把论文 PDF 转成可编辑的组会 PPT、文献汇报或答辩幻灯片，保留论文原图和出处。Agent skill to turn a research paper into editable PowerPoint slides (PPTX) with original figures and citat… | [SAFE](https://agentskillshub.top/skill/Rimagination/easyslides/) |
| [vigorX777/ppt-svg-generator](https://github.com/vigorX777/ppt-svg-generator) | 264 | ppt-svg-generator 是一个 Skill，帮助你将 Markdown 文稿快速转化PPT 或 PDF，并支持多种预设风格选择，效果美观且可控。 使用流程参考公众号：懂点儿 AI 👇 | [SAFE](https://agentskillshub.top/skill/vigorX777/ppt-svg-generator/) |
| [fangyuanopus/literature-report-ppt-builder](https://github.com/fangyuanopus/literature-report-ppt-builder) | 129 | Open-source Codex skill for academic literature-report PPT generation | [SAFE](https://agentskillshub.top/skill/fangyuanopus/literature-report-ppt-builder/) |
| [deathcats4/scholar-ppt-cn](https://github.com/deathcats4/scholar-ppt-cn) | 75 | AI academic PPT workflow skill for Codex / ChatGPT: paper-to-editable PowerPoint, planning table, mockup family, and PPTX generation. | [SAFE](https://agentskillshub.top/skill/deathcats4/scholar-ppt-cn/) |
| [hanlulong/econ-slides-skill](https://github.com/hanlulong/econ-slides-skill) | 41 | Turn an economics paper into a seminar-ready Beamer talk with a timed speaker script — conference, job-market and discussant slides. Agent Skill for… | [SAFE](https://agentskillshub.top/skill/hanlulong/econ-slides-skill/) |
| [joeseesun/qiaomu-ppt](https://github.com/joeseesun/qiaomu-ppt) | 38 | 中文优先的 PPT 生成工作流：URL/PDF/NotebookLM/HTML Deck 到可编辑、可验证演示文稿 \| Chinese-first source-to-slide workflow. | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-ppt/) |
| [wendaokeliu-sys/ppt-builder](https://github.com/wendaokeliu-sys/ppt-builder) | 28 | 把方案、报告、手册一键生成可编辑 PPT 的 Skill，全程 DeepSeek，国内直接可用 | [SAFE](https://agentskillshub.top/skill/wendaokeliu-sys/ppt-builder/) |
| [smallSheep123/paper-skills](https://github.com/smallSheep123/paper-skills) | 26 | 学术组会汇报 PPT 的 agent skills \| Agent Skills for Creating Academic Research Group Meeting Presentations | [SAFE](https://agentskillshub.top/skill/smallSheep123/paper-skills/) |
| [codezzzsleep/research-ppt-skill](https://github.com/codezzzsleep/research-ppt-skill) | 22 | 研究组风格中文学术汇报 PPT Skill（Agent Skill）：论文精读 / 文献汇报 / 组会汇报 / 综述，生成 .pptx，含排版库与渲染检查 | [SAFE](https://agentskillshub.top/skill/codezzzsleep/research-ppt-skill/) |
| [icgma/slide-skill](https://github.com/icgma/slide-skill) | 21 | SVG-first slide generation toolkit with intelligent content planning and domain-specific layouts | [SAFE](https://agentskillshub.top/skill/icgma/slide-skill/) |
| [realihang/academic-ppt-skill](https://github.com/realihang/academic-ppt-skill) | 16 | Academic PPT: native PowerPoint templates, editable layout library, evidence-led academic presentations and speaker notes for Codex. | [SAFE](https://agentskillshub.top/skill/realihang/academic-ppt-skill/) |
| [SHALINS428/Academic-PPT-Skill](https://github.com/SHALINS428/Academic-PPT-Skill) | 14 | Open-source skill for turning thesis materials into rigorous, editable academic defense PPTs with planning, validation, and source-aware slide genera… | [SAFE](https://agentskillshub.top/skill/SHALINS428/Academic-PPT-Skill/) |
| [luqiyuan630/campus-ppt-skills](https://github.com/luqiyuan630/campus-ppt-skills) | 14 | 适配大学各场景的PPT-skills ｜ 四个独立的 Codex 技能，覆盖科研组会、国际会议英文报告、科研成果与竞赛答辩、个人评优与奖学金答辩。含中文使用指南和四种版式预览。 | [SAFE](https://agentskillshub.top/skill/luqiyuan630/campus-ppt-skills/) |
| [wp-a/paper2ppt](https://github.com/wp-a/paper2ppt) | 14 | 将学术论文转为可编辑、可溯源的中文 PPTX，兼容 Codex 与 Claude Code。 | [SAFE](https://agentskillshub.top/skill/wp-a/paper2ppt/) |
| [SkillMelody/PPT-Smith](https://github.com/SkillMelody/PPT-Smith) | 13 | MeowClaw PPT Smith — model-agnostic presentation compiler skill | [SAFE](https://agentskillshub.top/skill/SkillMelody/PPT-Smith/) |
| [andre5wwwww/scientific-research-ppt](https://github.com/andre5wwwww/scientific-research-ppt) | 13 | A Codex skill for creating dense, editable research presentations from papers, with Chinese and English PowerPoint examples. | [SAFE](https://agentskillshub.top/skill/andre5wwwww/scientific-research-ppt/) |
| [DAIBird-0/pdf2ppt_skill](https://github.com/DAIBird-0/pdf2ppt_skill) | 12 |  | [SAFE](https://agentskillshub.top/skill/DAIBird-0/pdf2ppt_skill/) |
| [moyoo0/paper-to-latex-ppt](https://github.com/moyoo0/paper-to-latex-ppt) | 12 | 输入一个paper，输出带讲稿的PPT | [CAUTION](https://agentskillshub.top/skill/moyoo0/paper-to-latex-ppt/) |
| [doudou1337/deckset-claude-skill](https://github.com/doudou1337/deckset-claude-skill) | 11 | Claude Code skill for creating Deckset presentations with markdown. Includes 29 documentation files, 3 example presentations, and auto-scraper. | [SAFE](https://agentskillshub.top/skill/doudou1337/deckset-claude-skill/) |
| [zl190/md-slides](https://github.com/zl190/md-slides) | 11 | Claude Code skill for MD → Slides; AI makes Markdown great again! | [CAUTION](https://agentskillshub.top/skill/zl190/md-slides/) |
| [FA-T-T/codex-skill-academic-slides](https://github.com/FA-T-T/codex-skill-academic-slides) | 10 | Codex skill for academic slides, posters, proofsheets, and architecture diagrams via GPT Image 2 | [SAFE](https://agentskillshub.top/skill/FA-T-T/codex-skill-academic-slides/) |
| [Kianzzz/zhouxing-ip-ppt](https://github.com/Kianzzz/zhouxing-ip-ppt) | 9 | 角色参与内容表达的可编辑飞书 PPT Skill：默认插画、自定义 IP、样机截图与关联排版，附实际样页。 | [SAFE](https://agentskillshub.top/skill/Kianzzz/zhouxing-ip-ppt/) |
| [ficooooo/Paper2ScholarSlides](https://github.com/ficooooo/Paper2ScholarSlides) | 9 | 面向学术综述的高质量 PPT 生成 Skill，可将综述初稿、论文资料与模板转化为结构严谨、引用清晰、图表公式可解释、并经过导出校验的学术汇报稿。 | [SAFE](https://agentskillshub.top/skill/ficooooo/Paper2ScholarSlides/) |
| [yigengjiang/paper-to-slides](https://github.com/yigengjiang/paper-to-slides) | 9 | An agent skill for turning research papers into editable Beamer slides, preserving original figures and adding timed speaker scripts. | [SAFE](https://agentskillshub.top/skill/yigengjiang/paper-to-slides/) |
| [sujunmin/agy-ppt](https://github.com/sujunmin/agy-ppt) | 7 | Turn reports into PowerPoint decks without the AI-slop look. An agent skill purpose-built for the Antigravity + Kiro + Codex pipeline — GPT-image ren… | [SAFE](https://agentskillshub.top/skill/sujunmin/agy-ppt/) |
| [MaximeRumpler/Make_PPTX](https://github.com/MaximeRumpler/Make_PPTX) | 6 | Make PPTX: agent skills that turn your notes into a finished PowerPoint deck. Make Clean PPTX for the form; Make Style PPTX for the look and Make Col… | [SAFE](https://agentskillshub.top/skill/MaximeRumpler/Make_PPTX/) |
| [Skywalkerjieee/paper-sharing-ppt](https://github.com/Skywalkerjieee/paper-sharing-ppt) | 6 | 用于制作组会论文分享ppt的skill | [SAFE](https://agentskillshub.top/skill/Skywalkerjieee/paper-sharing-ppt/) |
| [demoolight/academic-image-ppt](https://github.com/demoolight/academic-image-ppt) | 6 | Codex Skill for generating academic image-based PPT decks. | [SAFE](https://agentskillshub.top/skill/demoolight/academic-image-ppt/) |
| [2654400439/Paper2Seminar](https://github.com/2654400439/Paper2Seminar) | 5 | An Agent Skill for turning research papers into complete, editable, seminar-ready PPTX decks. | [SAFE](https://agentskillshub.top/skill/2654400439/Paper2Seminar/) |
| [2hbeta/PPT-skill-for-academia](https://github.com/2hbeta/PPT-skill-for-academia) | 5 | PPT skill | [SAFE](https://agentskillshub.top/skill/2hbeta/PPT-skill-for-academia/) |
| [MURMURE11118586/codex-xkppt-skill](https://github.com/MURMURE11118586/codex-xkppt-skill) | 5 | codex-ppt-skill 是一个面向 Codex 的 PPT 制作 Skill，支持从主题、文档、PDF、Markdown 或已有 PPT 生成可编辑演示文稿，并提供参考风格、单页修改、模板套用、PDF/PNG 导出和 QA 检查流程。 | [SAFE](https://agentskillshub.top/skill/MURMURE11118586/codex-xkppt-skill/) |
| [jialiruo-png/economics-empirical-ppt-skill](https://github.com/jialiruo-png/economics-empirical-ppt-skill) | 5 | 经管/金融/实证论文 PPT 生成 Claude Code Skill：基于 PptxGenJS，支持有讲稿/无讲稿两种路径，交互式选页数 / 字数 / 风格 | [SAFE](https://agentskillshub.top/skill/jialiruo-png/economics-empirical-ppt-skill/) |

**Security** is the grade of the repo's README and install steps on AgentSkillsHub. *pending* means the catalog has not graded it yet.

Preview images are reduced copies of pictures from each project's own README, included only for projects under a permissive license. Sources and licenses: [assets/previews/NOTICE.md](assets/previews/NOTICE.md). Open an issue to have one removed.

## Related collections

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) — the same kind of list for skills that make video.

## Add a repo

Open an issue with the GitHub URL. It goes through the same review as every entry; the rules above decide, stars do not.

---

Machine-readable copy: [`data/skills.json`](data/skills.json). Generated 2026-12-31.
