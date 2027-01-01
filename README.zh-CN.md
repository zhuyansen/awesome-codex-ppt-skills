# Awesome Codex PPT Skills

[English](README.md)

让 **Codex、Claude Code 等编程 agent 做 PPT** 的开源 skill 和工具:可编辑 PPTX、图片式 PPT、网页幻灯片、咨询风、文档转 PPT。共 324 个仓库,每个都由 [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top) 读过 README 并做了安全评级。

带类型筛选的在线页面:**[https://agentskillshub.top/best/ppt-presentation/](https://agentskillshub.top/best/ppt-presentation/)** · 每 8 小时刷新

## 到底装哪个

我们实跑了其中 32 个(28 个出了结果),结论如下。[完整实测结果](#tested)在下面。

- 🥇 **要一份同事能接着改的 PowerPoint: [ppt-master](https://github.com/hugohe3/ppt-master)**  
  原生、结构化的 PPTX（可编辑性 L3），小修即可交付，内容检查单 100%；用时 11 分钟。想 3 分钟出一份、结构简单些，选 claude-office-skills（L2，100%）。Anthropic 官方的 pptx skill 2.4 分钟做出一份（L2，96%）。
- 🥈 **自己在浏览器里上台讲: [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill)**  
  网页幻灯片，带原生表格和动画（L5），小修即可，内容 100%。要改得改代码，不是在 PowerPoint 里改。
- 🥉 **要视觉冲击: [rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt)**  
  图片优先的幻灯片，内容 100%，但每页都是一张图（L0），改一个字就要返工一轮。实测里 image-to-editable-ppt-skill 能把这种 deck 转回可编辑文字。

**之后还要改字的话别选:** gpt-image2-ppt-skills (整页图片，要大改); codex-ppt-skill (整页图片，要大改).

内容不是拉开差距的地方：27 份里 10 份检查单满分。按"之后能不能改"来选。

*排名规则：先看交付前要返工多少，再看可编辑性等级（PEI），最后看内容检查单。*


## 这些工具能做出什么

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧱 综合工具与框架</b><br><sub>35 个仓库</sub><br><br><a href="https://github.com/marekkirejczyk/skills"><img src="assets/previews/marekkirejczyk__skills.gif" width="260" alt="marekkirejczyk/skills"></a><br><sub>能出多种幻灯片的大工具和多 agent 系统。</sub><br><a href="#type-general"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>📝 可编辑 PPTX</b><br><sub>127 个仓库</sub><br><br><a href="https://github.com/icip-cas/PPTAgent"><img src="assets/previews/icip-cas__PPTAgent.gif" width="260" alt="icip-cas/PPTAgent"></a><br><sub>输出真正的 .pptx,能在 PowerPoint 里修改。</sub><br><a href="#type-pptx"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🖼 图片式 PPT</b><br><sub>8 个仓库</sub><br><br><a href="https://github.com/uuoov/ppt-image-share-builder"><img src="assets/previews/uuoov__ppt-image-share-builder.gif" width="260" alt="uuoov/ppt-image-share-builder"></a><br><sub>每页是一张 AI 生成的图,好看但文字不能改。</sub><br><a href="#type-image"><b>查看列表 →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🌐 网页幻灯片</b><br><sub>89 个仓库</sub><br><br><a href="https://github.com/lewislulu/html-ppt-skill"><img src="assets/previews/lewislulu__html-ppt-skill.gif" width="260" alt="lewislulu/html-ppt-skill"></a><br><sub>网页形式的幻灯片:reveal.js、Slidev、杂志风翻页。</sub><br><a href="#type-html"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>💼 商务与咨询风</b><br><sub>24 个仓库</sub><br><br><a href="https://github.com/brianlee0113/hire-your-mck"><img src="assets/previews/brianlee0113__hire-your-mck.gif" width="260" alt="brianlee0113/hire-your-mck"></a><br><sub>咨询风、融资路演和工作汇报。</sub><br><a href="#type-business"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>📄 文档转 PPT</b><br><sub>41 个仓库</sub><br><br><a href="https://github.com/M1n-n9/academic-ppt-master"><img src="assets/previews/M1n-n9__academic-ppt-master.jpg" width="260" alt="M1n-n9/academic-ppt-master"></a><br><sub>把论文、PDF、文章、Markdown 转成幻灯片。</sub><br><a href="#type-convert"><b>查看列表 →</b></a></td>
</tr>
</table>

## 目录

- [🧪 端到端实测](#tested)
- [🧱 综合工具与框架](#type-general) (35)
- [📝 可编辑 PPTX](#type-pptx) (127)
- [🖼 图片式 PPT](#type-image) (8)
- [🌐 网页幻灯片](#type-html) (89)
- [💼 商务与咨询风](#type-business) (24)
- [📄 文档转 PPT](#type-convert) (41)

## 什么样的仓库能上榜

1. 它做幻灯片或演示文稿(PPT、PPTX、Keynote、网页幻灯片)。文档、海报生成器不算。
2. 它是给 agent 用的:skill、插件、MCP 服务器,或为 agent 写的工具包。
3. 它有 README。没有 README 就没法评级。
4. 50 星及以上只看是否切题;50 星以下还要过 README 质量线(展示成品、一条命令上手、说清产出、文档完整),并且至少 5 星。

这些问题由决策模型逐个读 README 回答,不是人工挑选。卡在线上的仓库可能判到任一边,归错了请提 issue。

<a id="tested"></a>
## 🧪 端到端实测

2026-10-07 我们实跑了其中 32 个,跑成 28 个:每个在用完即删的沙箱里按同一份测试题做 deck,由 Claude Code (Claude Opus 5.5) 调用。按 PresentBench 的是/否检查单打分([arXiv 2603.07244](https://arxiv.org/abs/2603.07244),gpt-6-astra 核对),可编辑性按 SlidesGen-Bench 的 PEI 分级([arXiv 2601.09487](https://arxiv.org/abs/2601.09487),解析文件得出)。先按交付前返工程度,再按可编辑性,最后按内容检查单排序。

[![The same slide from every deck: "205 PPT skills, three routes", with the same numbers in all 26. In the table's order; under each, rework, editability level and content rubric.](https://agentskillshub.top/best-runs/ppt/compare-routes.jpg)](https://agentskillshub.top/best-runs/ppt/compare-routes.jpg)

*每份 deck 的同一页："205 个 PPT skill、三条路线"，26 份用的是同一组数字。顺序同下表；每张下面是返工程度、可编辑性等级和内容检查单得分。*

[![The cover slide of every deck, in the same order.](https://agentskillshub.top/best-runs/ppt/compare-covers.jpg)](https://agentskillshub.top/best-runs/ppt/compare-covers.jpg)

*每份 deck 的封面页，顺序相同。*

| # | Skill | ★ | 交付前 | 可编辑性(PEI) | 内容检查单 | 分钟 | |
|---|---|---|---|---|---|---|---|
| 1 | [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 27,277 | 小修 | L5 + 动画 | 100% | 10.3 | [证据](https://agentskillshub.top/best-runs/ppt/op7418__guizang-ppt-skill.jpg) |
| 2 | [ppt-master](https://github.com/hugohe3/ppt-master) | 57,780 | 小修 | L3 + 结构化 | 100% | 11.0 | [证据](https://agentskillshub.top/best-runs/ppt/hugohe3__ppt-master.jpg) |
| 3 | [frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) | 527 | 小修 | L3 + 结构化 | 100% | 4.3 | [证据](https://agentskillshub.top/best-runs/ppt/archlizheng__frontend-slides-editable.jpg) |
| 4 | [magic-slide](https://github.com/daniel-style/magic-slide) | 172 | 小修 | L3 + 结构化 | 96% | 5.1 | [证据](https://agentskillshub.top/best-runs/ppt/daniel-style__magic-slide.jpg) |
| 5 | [GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) | 3,183 | 小修 | L3 + 结构化 | 89% | 3.5 | [证据](https://agentskillshub.top/best-runs/ppt/GordenSun__GordenPPTSkill.jpg) |
| 6 | [claude-office-skills](https://github.com/tfriedel/claude-office-skills) | 834 | 小修 | L2 + 矢量图形 | 100% | 3.2 | [证据](https://agentskillshub.top/best-runs/ppt/tfriedel__claude-office-skills.jpg) |
| 7 | [PPTAgent](https://github.com/icip-cas/PPTAgent) | 5,089 | 小修 | L2 + 矢量图形 | 100% | 4.6 | [证据](https://agentskillshub.top/best-runs/ppt/icip-cas__PPTAgent.jpg) |
| 8 | [ppt-agent-skills](https://github.com/sunbigfly/ppt-agent-skills) | 904 | 小修 | L2 + 矢量图形 | 96% | 16.2 | [证据](https://agentskillshub.top/best-runs/ppt/sunbigfly__ppt-agent-skills.jpg) |
| 9 | [skills](https://github.com/anthropics/skills) | 184,498 | 小修 | L2 + 矢量图形 | 96% | 2.4 | [证据](https://agentskillshub.top/best-runs/ppt/anthropics__skills.jpg) |
| 10 | [CyberPPT](https://github.com/crazyykhllc-bit/CyberPPT) | 1,760 | 小修 | L2 + 矢量图形 | 92% | 8.3 | [证据](https://agentskillshub.top/best-runs/ppt/crazyykhllc-bit__CyberPPT.jpg) |
| 11 | [frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 30,187 | 小修 | L1 文字可改 | 100% | 6.2 | [证据](https://agentskillshub.top/best-runs/ppt/zarazhangrui__frontend-slides.jpg) |
| 12 | [GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) | 2,044 | 小修 | L1 文字可改 | 97% | 14.0 | [证据](https://agentskillshub.top/best-runs/ppt/GordenSun__GordenSuperPPTSkills.jpg) |
| 13 | [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) | 413 | 小修 | L1 文字可改 | 93% | 4.9 | [证据](https://agentskillshub.top/best-runs/ppt/ryanbbrown__revealjs-skill.jpg) |
| 14 | [Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) | 1,855 | 小修 | L1 文字可改 | 93% | 6.7 | [证据](https://agentskillshub.top/best-runs/ppt/GongRzhe__Office-PowerPoint-MCP-Server.jpg) |
| 15 | [consulting-pptx-skill](https://github.com/gozen3ji/consulting-pptx-skill) | 1,113 | 小修 | L0 不可编辑 | 100% | 4.5 | [证据](https://agentskillshub.top/best-runs/ppt/gozen3ji__consulting-pptx-skill.jpg) |
| 16 | [marp-slides](https://github.com/robonuggets/marp-slides) | 320 | 小修 | L0 不可编辑 | 93% | 2.8 | [证据](https://agentskillshub.top/best-runs/ppt/robonuggets__marp-slides.jpg) |
| 17 | [dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | 9,174 | 改一轮 | L3 + 结构化 | 94% | 14.3 | [证据](https://agentskillshub.top/best-runs/ppt/chuspeeism__dashi-ppt-skill.jpg) |
| 18 | [academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | 1,114 | 改一轮 | L2 + 矢量图形 | 100% | 2.4 | [证据](https://agentskillshub.top/best-runs/ppt/Gabberflast__academic-pptx-skill.jpg) |
| 19 | [Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | 295 | 改一轮 | L2 + 矢量图形 | 97% | 2.6 | [证据](https://agentskillshub.top/best-runs/ppt/likaku__Mck-ppt-design-skill.jpg) |
| 20 | [mckinsey-pptx](https://github.com/seulee26/mckinsey-pptx) | 594 | 改一轮 | L2 + 矢量图形 | 93% | 1.9 | [证据](https://agentskillshub.top/best-runs/ppt/seulee26__mckinsey-pptx.jpg) |
| 21 | [handdrawn-ppt](https://github.com/moongiadventures-dev/handdrawn-ppt) | 8 | 改一轮 | L2 + 矢量图形 | 89% | 7.5 | [证据](https://agentskillshub.top/best-runs/ppt/moongiadventures-dev__handdrawn-ppt.jpg) |
| 22 | [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 8,588 | 改一轮 | L1 文字可改 | 96% | 3.9 | [证据](https://agentskillshub.top/best-runs/ppt/lewislulu__html-ppt-skill.jpg) |
| 23 | [rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt) | 467 | 改一轮 | L0 不可编辑 | 100% | 8.7 | [证据](https://agentskillshub.top/best-runs/ppt/Pikapika260214__rw-consulting-ppt.jpg) |
| 24 | [visual-style-ppt-skill](https://github.com/irenerachel/visual-style-ppt-skill) | 390 | 改一轮 | L0 不可编辑 | 100% | 8.1 | [证据](https://agentskillshub.top/best-runs/ppt/irenerachel__visual-style-ppt-skill.jpg) |
| 25 | [ppt-image-first](https://github.com/NyxTides/ppt-image-first) | 1,223 | 改一轮 | L0 不可编辑 | 96% | 8.1 | [证据](https://agentskillshub.top/best-runs/ppt/NyxTides__ppt-image-first.jpg) |
| 26 | [gpt-image2-ppt-skills](https://github.com/JuneYaooo/gpt-image2-ppt-skills) | 1,328 | 大改 | L0 不可编辑 | 96% | 9.6 | [证据](https://agentskillshub.top/best-runs/ppt/JuneYaooo__gpt-image2-ppt-skills.jpg) |
| 27 | [codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | 6,354 | 大改 | L0 不可编辑 | 93% | 4.5 | [证据](https://agentskillshub.top/best-runs/ppt/ningzimu__codex-ppt-skill.jpg) |
| 28 | [image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | 2,781 | 小修 | L2 + 矢量图形 | 96% | 10.1 | [证据](https://agentskillshub.top/best-runs/ppt/ningzimu__image-to-editable-ppt-skill.jpg) |

**未能实测:** NanoBanana-PPT-Skills (需要 Google Gemini 的图片 key，未测。); open-kimi-ppt-skill (仓库已被作者以版权为由清空，只剩一个 README。); codex-ppt (只能在 Codex 里用：要用 Codex 内置的画图工具。); MultiAgentPPT (是一个独立的 Web 应用，里面的 agent 需要自己的模型 API key，不是 Claude Code 的 skill。)

[全部结果、提示词和脚本](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/ppt-runs/RESULTS.md) · [https://agentskillshub.top/best/ppt-presentation/#test-results](https://agentskillshub.top/best/ppt-presentation/#test-results)

<a id="type-general"></a>
## 🧱 综合工具与框架

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/ppt-presentation/#type-general)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/wuyoscar/GPT-Image2-Skill"><img src="assets/previews/wuyoscar__GPT-Image2-Skill.jpg" width="260" alt="wuyoscar/GPT-Image2-Skill"></a><br><sub><a href="https://github.com/wuyoscar/GPT-Image2-Skill">wuyoscar/GPT-Image2-Skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/minorun365/minorun-marp-skill"><img src="assets/previews/minorun365__minorun-marp-skill.jpg" width="260" alt="minorun365/minorun-marp-skill"></a><br><sub><a href="https://github.com/minorun365/minorun-marp-skill">minorun365/minorun-marp-skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/StarryKit/starry-slides"><img src="assets/previews/StarryKit__starry-slides.gif" width="260" alt="StarryKit/starry-slides"></a><br><sub><a href="https://github.com/StarryKit/starry-slides">StarryKit/starry-slides</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6.5k | GPT Image 2/2.5 提示词画廊、图像提示词库、agentic skill 和 OpenAI 图像生成/编辑 CLI | [SAFE](https://agentskillshub.top/skill/wuyoscar/GPT-Image2-Skill/) |
| [tfriedel/claude-office-skills](https://github.com/tfriedel/claude-office-skills) | 859 | Claude Code 的办公文档创建与编辑技能，支持 PPTX、DOCX、XLSX 和 PDF 自动化流程 | [SAFE](https://agentskillshub.top/skill/tfriedel/claude-office-skills/) |
| [minhnv0807/ai-business-skills](https://github.com/minhnv0807/ai-business-skills) | 778 | 138个双语AI营销skill（69越南+69全球），适用于Claude Code、OpenCode、Codex、VS Code；含4类角色SOP及策略等。配… | [SAFE](https://agentskillshub.top/skill/minhnv0807/ai-business-skills/) |
| [mucsbr/ppt-agent-workflow-san](https://github.com/mucsbr/ppt-agent-workflow-san) | 661 | 渐进式交互式 PPT 生成 skill | [SAFE](https://agentskillshub.top/skill/mucsbr/ppt-agent-workflow-san/) |
| [minorun365/minorun-marp-skill](https://github.com/minorun365/minorun-marp-skill) | 441 | 用于用 Marp 制作演讲幻灯片的故事、图示、设计平衡技能集，以及黑色背景主题和检查工具 | [SAFE](https://agentskillshub.top/skill/minorun365/minorun-marp-skill/) |
| [epoko77-ai/design-diversity](https://github.com/epoko77-ai/design-diversity) | 396 | 解决AI同质化的100套设计：60 .pptx+30网页+10HTML演示，含Claude Code design-pick skill，基于Opus 5.5 | [SAFE](https://agentskillshub.top/skill/epoko77-ai/design-diversity/) |
| [thePlannerIvan/planners-board](https://github.com/thePlannerIvan/planners-board) | 251 | 把文稿排成可编辑的提案。 | [SAFE](https://agentskillshub.top/skill/thePlannerIvan/planners-board/) |
| [matteoantoci/google-slides-mcp](https://github.com/matteoantoci/google-slides-mcp) | 189 | 让 AI agent 创建、读取和编辑 Google Slides 的 MCP 服务器 | [SAFE](https://agentskillshub.top/skill/matteoantoci/google-slides-mcp/) |
| [rsrohan99/presenter](https://github.com/rsrohan99/presenter) | 187 | 多智能体 AI 工具，可创建带配音的演示文稿 | [SAFE](https://agentskillshub.top/skill/rsrohan99/presenter/) |
| [marekkirejczyk/skills](https://github.com/marekkirejczyk/skills) | 185 | Agent skills：repo-presentation 将代码库转为入职幻灯片，可作为 Claude Code 插件或用 npx skills 安装。 | [SAFE](https://agentskillshub.top/skill/marekkirejczyk/skills/) |
| [Sven-LI-sankyuu/presentation-skills](https://github.com/Sven-LI-sankyuu/presentation-skills) | 183 | Codex CLI 的演示工作流 skill 集合，涵盖可编辑 PPT 图示协作和网页 demo 视频合成。 | [SAFE](https://agentskillshub.top/skill/Sven-LI-sankyuu/presentation-skills/) |
| [TeacherXuAI/corridor-3d-lesson](https://github.com/TeacherXuAI/corridor-3d-lesson) | 155 | 一句话生成可交互3D PPT（离线HTML）与可编辑PPTX的AI技能，内置12组配色与35张版式参考，兼容WorkBuddy、Codex等平台。 | [SAFE](https://agentskillshub.top/skill/TeacherXuAI/corridor-3d-lesson/) |
| [coordinate-lab/qifei-proposal-skill](https://github.com/coordinate-lab/qifei-proposal-skill) | 145 | QIFEI 提案治理与 HTML-first 演示文稿 skill | [SAFE](https://agentskillshub.top/skill/coordinate-lab/qifei-proposal-skill/) |
| [StarryKit/starry-slides](https://github.com/StarryKit/starry-slides) | 105 | AI 幻灯片与演示文稿编辑器。Agent 幻灯片与演示文稿 skill。HTML 编辑器。 | [SAFE](https://agentskillshub.top/skill/StarryKit/starry-slides/) |
| [gnipbao/knowledge-cat-ppt-skill](https://github.com/gnipbao/knowledge-cat-ppt-skill) | 101 | 以故事为先的 Agent skill，用于创建、路由和质检 PPT、HTML 及图像优先的演示文稿 | [SAFE](https://agentskillshub.top/skill/gnipbao/knowledge-cat-ppt-skill/) |
| [SpaceZephyr/space-multi-design-ppt](https://github.com/SpaceZephyr/space-multi-design-ppt) | 86 | 适用于 Codex 的品牌设计系统幻灯片 skill | [SAFE](https://agentskillshub.top/skill/SpaceZephyr/space-multi-design-ppt/) |
| [appautomaton/presentation](https://github.com/appautomaton/presentation) | 77 | 输入业务问题，生成演示文稿。Claude Code 和 Codex 的四种可组合 skill：战略分镜、品牌识别、像素级 PDF、原生可编辑 PPTX。 | [SAFE](https://agentskillshub.top/skill/appautomaton/presentation/) |
| [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) | 64 | 让 Codex、Claude Code 等编程 agent 制作幻灯片的开源 skill 和工具，按类型分类并标注安全等级。English / 中文 | [SAFE](https://agentskillshub.top/skill/zhuyansen/awesome-codex-ppt-skills/) |
| [touying-typ/seaslides](https://github.com/touying-typ/seaslides) | 59 | 使用 Typst 和 Touying 生成演示文稿的 AI skills | [SAFE](https://agentskillshub.top/skill/touying-typ/seaslides/) |
| [wangzan101/html-to-ppt-pdf](https://github.com/wangzan101/html-to-ppt-pdf) | 43 | Agents skill：将 guizang-ppt-skill 横向翻页 HTML 演示文稿转为 PDF 和图片型 PPTX，供线下演讲 | [SAFE](https://agentskillshub.top/skill/wangzan101/html-to-ppt-pdf/) |
| [lalalalulu2/uni-slides](https://github.com/lalalalulu2/uni-slides) | 32 | 高校与职场幻灯片 AI Agent Skill，支持 PPTX/离线 Marp HTML/LaTeX Beamer，复用213所中外高校及7套企业真实模板 | [SAFE](https://agentskillshub.top/skill/lalalalulu2/uni-slides/) |
| [HeiGeAi/HeiGe-PPT](https://github.com/HeiGeAi/HeiGe-PPT) | 20 | 演讲锻造系统：把每页讲成一句话，将整套 deck 导成演出 | [SAFE](https://agentskillshub.top/skill/HeiGeAi/HeiGe-PPT/) |
| [prodigeproject/pradaslides](https://github.com/prodigeproject/pradaslides) | 17 | 基于能力、面向受众的演示 agent skill，支持 PPTX、HTML 幻灯片、PDF 和演示文稿规划。 | [SAFE](https://agentskillshub.top/skill/prodigeproject/pradaslides/) |
| [nugrahalabib/AgentBuff-Presentation-Skills](https://github.com/nugrahalabib/AgentBuff-Presentation-Skills) | 14 | 通用 skill：创建演示文稿并导出为 HTML、PDF、PNG/JPG 或 PPTX（像素级一致），支持 Claude Code、Codex、Hermes… | [SAFE](https://agentskillshub.top/skill/nugrahalabib/AgentBuff-Presentation-Skills/) |
| [ConnorRX56/presentation-delivery-skills](https://github.com/ConnorRX56/presentation-delivery-skills) | 12 | 输入一句话，输出可编辑的 PPTX。逆向分析 Claude Design 和 Fable 的前端模式，用于视觉设计和人类意图 QA。 | [SAFE](https://agentskillshub.top/skill/ConnorRX56/presentation-delivery-skills/) |
| [att6113/ppt-design-system](https://github.com/att6113/ppt-design-system) | 11 | 基于 guizang-ppt-skill 和 Open Design 的 PPT 设计系统：5 套主题、10 种布局，支持 HTML/PPTX 输出 | [SAFE](https://agentskillshub.top/skill/att6113/ppt-design-system/) |
| [kiselas/every-slide-is-code](https://github.com/kiselas/every-slide-is-code) | 11 | Claude Code、Codex 和 ChatGPT 的 Agent Skill：以单个 HTML 文件生成演示文稿，支持图表、图示、转场、演讲者视图及 P… | [SAFE](https://agentskillshub.top/skill/kiselas/every-slide-is-code/) |
| [studio-yebisu/yaoyorozu-ai-toolbox-slides](https://github.com/studio-yebisu/yaoyorozu-ai-toolbox-slides) | 11 | 八百万図AI工具箱：AI幻灯片。根据skill效果、输入、输出和日语示例选择资料制作工具。 | [SAFE](https://agentskillshub.top/skill/studio-yebisu/yaoyorozu-ai-toolbox-slides/) |
| [ThunderOne18/ppt-expert-team](https://github.com/ThunderOne18/ppt-expert-team) | 10 | AI 做 PPT 是工作流问题：八步 Claude/Codex skill，将文章、口播稿转为可编辑 HTML PPT、图片版或 PPTX，含六种风格、风格选… | [SAFE](https://agentskillshub.top/skill/ThunderOne18/ppt-expert-team/) |
| [xukp20/build-beamer-slides](https://github.com/xukp20/build-beamer-slides) | 9 | 用于设计、渲染和视觉审查 Beamer 幻灯片的 Codex skill。 | [SAFE](https://agentskillshub.top/skill/xukp20/build-beamer-slides/) |
| [techwithtk/nopurple](https://github.com/techwithtk/nopurple) | 8 | 看起来像人工设计而非 AI 生成的幻灯片和图表，适用于 Claude Code、Codex 和 Cursor 的 Agent skills。 | [SAFE](https://agentskillshub.top/skill/techwithtk/nopurple/) |
| [josezuma/yc-pitch-deck-max](https://github.com/josezuma/yc-pitch-deck-max) | 7 | The super-skill for startup pitch decks. Combines YC content frameworks, 30+ design styles, PPTX/HTML/Marp output, investor intelligence, and deck an… | [SAFE](https://agentskillshub.top/skill/josezuma/yc-pitch-deck-max/) |
| [chunyifish/soil-teaching-slides](https://github.com/chunyifish/soil-teaching-slides) | 6 | SOIL 风格教学幻灯片 skill，适用于 PPTX、NotebookLM 和离线 HTML 演示文稿 | [SAFE](https://agentskillshub.top/skill/chunyifish/soil-teaching-slides/) |
| [dingjq1216/PPT-Knowledge-Skill](https://github.com/dingjq1216/PPT-Knowledge-Skill) | 6 | PPT-Knowledge-Skill：ppt-illustrator 用 python-pptx 生成可编辑 PPTX，含四角色流程。 | [SAFE](https://agentskillshub.top/skill/dingjq1216/PPT-Knowledge-Skill/) |
| [isatimur/presentation-md](https://github.com/isatimur/presentation-md) | 6 | 用 AI agent 将笔记转为经 schema 验证的幻灯片，导出可编辑 PowerPoint、Keynote、Google Slides。 | [SAFE](https://agentskillshub.top/skill/isatimur/presentation-md/) |

<a id="type-pptx"></a>
## 📝 可编辑 PPTX

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/ppt-presentation/#type-pptx)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/GongRzhe/Office-PowerPoint-MCP-Server"><img src="assets/previews/GongRzhe__Office-PowerPoint-MCP-Server.jpg" width="260" alt="GongRzhe/Office-PowerPoint-MCP-Server"></a><br><sub><a href="https://github.com/GongRzhe/Office-PowerPoint-MCP-Server">GongRzhe/Office-PowerPoint-MCP-Server</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/johnson7788/MultiAgentPPT"><img src="assets/previews/johnson7788__MultiAgentPPT.jpg" width="260" alt="johnson7788/MultiAgentPPT"></a><br><sub><a href="https://github.com/johnson7788/MultiAgentPPT">johnson7788/MultiAgentPPT</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/JuneYaooo/gpt-image2-ppt-skills"><img src="assets/previews/JuneYaooo__gpt-image2-ppt-skills.jpg" width="260" alt="JuneYaooo/gpt-image2-ppt-skills"></a><br><sub><a href="https://github.com/JuneYaooo/gpt-image2-ppt-skills">JuneYaooo/gpt-image2-ppt-skills</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) | 5.4k | 用于反思式 PowerPoint 生成的智能体框架 | [SAFE](https://agentskillshub.top/skill/icip-cas/PPTAgent/) |
| [GordenSun/GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) | 4.7k | AI PPT 构建 skill：17 个中文 PPTX 模板和非破坏性纯文本编辑工具（基于 python-pptx）。选择模板并编写 edits.json，生… | [SAFE](https://agentskillshub.top/skill/GordenSun/GordenPPTSkill/) |
| [ningzimu/image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) | 3.8k | 用于将幻灯片图像、PDF 和基于图像的 PPTX 文件转换为可编辑 PowerPoint 演示文稿的 Codex skill。 | [SAFE](https://agentskillshub.top/skill/ningzimu/image-to-editable-ppt-skill/) |
| [GordenSun/GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) | 2.4k | 使用GPT生成图片格式PPT，并转换为可编辑的PPTX文件。 | [SAFE](https://agentskillshub.top/skill/GordenSun/GordenSuperPPTSkills/) |
| [GongRzhe/Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) | 1.9k | 基于 python-pptx 的 MCP（Model Context Protocol）服务器，用于创建、编辑和操作 PowerPoint 演示文稿。 | [SAFE](https://agentskillshub.top/skill/GongRzhe/Office-PowerPoint-MCP-Server/) |
| [johnson7788/MultiAgentPPT](https://github.com/johnson7788/MultiAgentPPT) | 1.6k | MultiAgentPPT 是集成 A2A、MCP 和 ADK 架构的演示文稿生成系统，支持多智能体协作和流式并发。 | [SAFE](https://agentskillshub.top/skill/johnson7788/MultiAgentPPT/) |
| [JuneYaooo/gpt-image2-ppt-skills](https://github.com/JuneYaooo/gpt-image2-ppt-skills) | 1.6k | 将任意 .pptx 复刻为自己的演示文稿：OpenAI gpt-image-2 模仿版式，你提供内容。含 10 套风格。Claude Code / OpenC… | [SAFE](https://agentskillshub.top/skill/JuneYaooo/gpt-image2-ppt-skills/) |
| [nexu-io/codex-slides](https://github.com/nexu-io/codex-slides) | 1.0k | Codex内开源AI幻灯片工作室，全画布图像，并行渲染4-5分钟生成10+页，实时查看调研至导出PDF/PPTX全流程，浏览器优先、免API密钥、项目持久化。 | [SAFE](https://agentskillshub.top/skill/nexu-io/codex-slides/) |
| [sunbigfly/ppt-agent-skills](https://github.com/sunbigfly/ppt-agent-skills) | 938 | 代码驱动的演示文稿生成框架，像构建软件工程一样生成演示文稿。 | [SAFE](https://agentskillshub.top/skill/sunbigfly/ppt-agent-skills/) |
| [addsumtech/slides_maker](https://github.com/addsumtech/slides_maker) | 782 | 在 Codex / Claude Code 中，将论文、代码和文档转为可演示、原生可编辑的 PPTX，支持原生图表、公式、演讲者备注、点击构建动画，并经独立… | [SAFE](https://agentskillshub.top/skill/addsumtech/slides_maker/) |
| [zhouwei713/luobo-ppt](https://github.com/zhouwei713/luobo-ppt) | 576 | 生成和美化可编辑原生 PPT 的 Agent Skill | [SAFE](https://agentskillshub.top/skill/zhouwei713/luobo-ppt/) |
| [sunchaokun/PPT-Design-Skill](https://github.com/sunchaokun/PPT-Design-Skill) | 572 | 面向 OpenCode/Claude Code/Codex 的 PPT 设计 skill，支持 Build Mode、AI 生图和可编辑 PPTX，涵盖需求分… | [SAFE](https://agentskillshub.top/skill/sunchaokun/PPT-Design-Skill/) |
| [AI272/speaker](https://github.com/AI272/speaker) | 485 | Speaker 是学术演示 Codex skill：读取 real.pptx，结合文本提取、PPTX解析、逐页渲染、OCR和视觉检查生成讲稿，并写入Power… | [SAFE](https://agentskillshub.top/skill/AI272/speaker/) |
| [barun-saha/slide-deck-ai](https://github.com/barun-saha/slide-deck-ai) | 382 | 与 AI 协作制作 PowerPoint 幻灯片演示文稿 | [SAFE](https://agentskillshub.top/skill/barun-saha/slide-deck-ai/) |
| [hustcer/pptx-nova](https://github.com/hustcer/pptx-nova) | 382 | PowerPoint，面向 agent。创建、编辑、翻译和改造可编辑演示文稿，支持 DeckKit 设计系统、模板工作流和视觉质检，由 xdoc 驱动。 | [SAFE](https://agentskillshub.top/skill/hustcer/pptx-nova/) |
| [oil-oil/oil-slide](https://github.com/oil-oil/oil-slide) | 362 | 面向agent的AI幻灯片生成器：先出整套图片设计稿，再重建为可编辑HTML和原生PPTX，支持3:4小红书图文，网页版 slide.oiloil.org | [SAFE](https://agentskillshub.top/skill/oil-oil/oil-slide/) |
| [dminghao12-dotcom/bluewhite-ppt-skills](https://github.com/dminghao12-dotcom/bluewhite-ppt-skills) | 325 | 蓝白学术风 PPT 技能包：research-ppt-skill 用于学术汇报，dachuang-ppt 用于比赛与项目答辩，支持模板套用与讲稿生成。 | [SAFE](https://agentskillshub.top/skill/dminghao12-dotcom/bluewhite-ppt-skills/) |
| [zouchenzhen/thesis-defense-pptx-skill](https://github.com/zouchenzhen/thesis-defense-pptx-skill) | 296 | Codex / Claude skill：从论文 PDF 或 LaTeX 生成可编辑答辩 PPTX，保留 PowerPoint 模板风格 | [SAFE](https://agentskillshub.top/skill/zouchenzhen/thesis-defense-pptx-skill/) |
| [Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill) | 283 | AI演示文稿生成器，支持26种风格和18种图表；Claude Code Skill将一句话生成HTML和可编辑PPTX演示文稿 | [SAFE](https://agentskillshub.top/skill/Akxan/ppt-agent-skill/) |
| [EveryInc/hands-on-deck](https://github.com/EveryInc/hands-on-deck) | 228 | 面向 agent 的 PowerPoint 操作工具：通过 CLI 和原子 JSON 补丁检查、编辑、创建并验证 .pptx 文件，以 Agent Skill… | [SAFE](https://agentskillshub.top/skill/EveryInc/hands-on-deck/) |
| [wwe-dog/ppt-image2-editable-rebuild](https://github.com/wwe-dog/ppt-image2-editable-rebuild) | 210 | 基于截图/参考图重建可编辑PPT的Codex skill：用image2/imagegen生成参考图，以局部截图保留视觉资产并重建可编辑元素。 | [SAFE](https://agentskillshub.top/skill/wwe-dog/ppt-image2-editable-rebuild/) |
| [w1163222589-coder/slide-image-to-editable-pptx](https://github.com/w1163222589-coder/slide-image-to-editable-pptx) | 200 | 将幻灯片截图转换为可编辑 PowerPoint 演示文稿的 Codex skill。 | [SAFE](https://agentskillshub.top/skill/w1163222589-coder/slide-image-to-editable-pptx/) |
| [jinwyp/open-ppt-skill](https://github.com/jinwyp/open-ppt-skill) | 194 | Slides Skill：让 AI Agent 生成可编辑 PPTD、PPTX，并配备本地浏览器编辑器 | [SAFE](https://agentskillshub.top/skill/jinwyp/open-ppt-skill/) |
| [Arinin77/image2editable-ppt](https://github.com/Arinin77/image2editable-ppt) | 192 | 一个 Codex skill，将图像、示意图和论文图表重建为元素级可编辑的 PowerPoint，附带注明来源的示例和视觉检查。 | [SAFE](https://agentskillshub.top/skill/Arinin77/image2editable-ppt/) |
| [xdmlxdml/beamer2pptx](https://github.com/xdmlxdml/beamer2pptx) | 161 | 将 Beamer PDF 转换为含原生公式的可编辑 PowerPoint 演示文稿的 Codex Skill。 | [SAFE](https://agentskillshub.top/skill/xdmlxdml/beamer2pptx/) |
| [knight6669/knight-imagetopptx-skill](https://github.com/knight6669/knight-imagetopptx-skill) | 142 | 将语义幻灯片图像转换为可编辑 PPTX 的 Codex skill | [SAFE](https://agentskillshub.top/skill/knight6669/knight-imagetopptx-skill/) |
| [Noi1r/powerpoint-skill](https://github.com/Noi1r/powerpoint-skill) | 138 | 用于创建 PowerPoint (.pptx) 演示文稿的 AI coding assistant skill，支持原生 OMML、LaTeX 公式及 Gra… | [SAFE](https://agentskillshub.top/skill/Noi1r/powerpoint-skill/) |
| [Ayushmaniar/powerpoint-mcp](https://github.com/Ayushmaniar/powerpoint-mcp) | 135 | 用于 Windows 上 PowerPoint 自动化的开源 Model Context Protocol 服务器，基于 pywin32 | [SAFE](https://agentskillshub.top/skill/Ayushmaniar/powerpoint-mcp/) |
| [gnuhpc/ppt-master-plus](https://github.com/gnuhpc/ppt-master-plus) | 130 | PPT Master Plus skill：可编辑PPTX生成、美化、演讲者备注、实时预览和模板 | [SAFE](https://agentskillshub.top/skill/gnuhpc/ppt-master-plus/) |
| [siril9/presentation-skill](https://github.com/siril9/presentation-skill) | 120 | MIT许可的agent skill和Codex插件，用于内容驱动、可编辑的PowerPoint演示文稿。基于JSON重建；支持原生图表、表格和渲染视觉质检。 | [SAFE](https://agentskillshub.top/skill/siril9/presentation-skill/) |
| [Hasasasa/html-to-editable-pptx](https://github.com/Hasasasa/html-to-editable-pptx) | 105 | 将 HTML 幻灯片转换为可编辑 PPT/.pptx，文本保留为 PowerPoint 原生文本框。支持 Agent skill（Claude Code、Cu… | [SAFE](https://agentskillshub.top/skill/Hasasasa/html-to-editable-pptx/) |
| [123zhaozheng/SlideForge](https://github.com/123zhaozheng/SlideForge) | 101 | 通过多批次 AI 组件表与 OOXML 分层重建，将文档、想法或扁平 AI 幻灯片转为原生可编辑的 PowerPoint (.pptx) 演示文稿。 | [SAFE](https://agentskillshub.top/skill/123zhaozheng/SlideForge/) |
| [ACTAshui/sjtu-ppt-template-skill](https://github.com/ACTAshui/sjtu-ppt-template-skill) | 92 | 用于创建可编辑的上海交通大学风格 PowerPoint 演示文稿的 Codex skill | [SAFE](https://agentskillshub.top/skill/ACTAshui/sjtu-ppt-template-skill/) |
| [henryhyw/slidepoise](https://github.com/henryhyw/slidepoise) | 88 | 开源的智能体幻灯片生成工具，支持自由形式视觉设计和可编辑的 PowerPoint 输出。 | [SAFE](https://agentskillshub.top/skill/henryhyw/slidepoise/) |
| [wiltonesten-web/codeximage-to-editable-ppt-v2-1](https://github.com/wiltonesten-web/codeximage-to-editable-ppt-v2-1) | 84 | 高级 Codex skill：将图像PPT/PPTX忠实还原为可编辑演示文稿，支持语义分层、可编辑文本、原生形状、裁剪与背景审查、渲染质检及交付验证 | [CAUTION](https://agentskillshub.top/skill/wiltonesten-web/codeximage-to-editable-ppt-v2-1/) |
| [CodingFeng101/slide-alchemy](https://github.com/CodingFeng101/slide-alchemy) | 80 | Claude Code / Codex skill：将图片型 PPTX、幻灯片截图和扫描版演示文稿转换为可编辑 PowerPoint，保留文本框、原生形状和… | [SAFE](https://agentskillshub.top/skill/CodingFeng101/slide-alchemy/) |
| [Kyvin-Guan/markdownFly](https://github.com/Kyvin-Guan/markdownFly) | 70 | AI 友好的 CLI 工具，将 Markdown 转为标准 PPTX 幻灯片，支持多语言代码高亮和多领域图表渲染，实现全自动幻灯片生成。 | [SAFE](https://agentskillshub.top/skill/Kyvin-Guan/markdownFly/) |
| [DSY-Xueai/image2editable](https://github.com/DSY-Xueai/image2editable) | 68 | 用于 Codex 和 Claude Code 的 skill 工具，将图像、PDF 和图像型 PPTX 转为可编辑的 PowerPoint 演示文稿。 | [SAFE](https://agentskillshub.top/skill/DSY-Xueai/image2editable/) |
| [NeekChaw/mcp-server-okppt](https://github.com/NeekChaw/mcp-server-okppt) | 68 | MCP OKPPT Server 基于 MCP，让 Claude、GPT 通过 SVG 创建 PowerPoint 并保留矢量特性 | [SAFE](https://agentskillshub.top/skill/NeekChaw/mcp-server-okppt/) |
| [huashu996/PPT-Framework-Skill](https://github.com/huashu996/PPT-Framework-Skill) | 68 | 面向 Codex 的可编辑学术框图 PowerPoint skill，支持参考图复刻、内容生成技术路线图和系统框图，输出可编辑原生对象及公式。 | [SAFE](https://agentskillshub.top/skill/huashu996/PPT-Framework-Skill/) |
| [AIPMAndy/PPTskill](https://github.com/AIPMAndy/PPTskill) | 65 | AI 生成原生可编辑 PPTX | [CAUTION](https://agentskillshub.top/skill/AIPMAndy/PPTskill/) |
| [qybaihe/codex-ppt](https://github.com/qybaihe/codex-ppt) | 61 | Codex PPT 是用于制作16:9演示文稿的 Codex skill，支持图片模式和可编辑PPTX模式：先生成幻灯片图片，再重建为可编辑文字和可移动图层。 | [SAFE](https://agentskillshub.top/skill/qybaihe/codex-ppt/) |
| [wiltonesten-web/codeximage-to-editable-ppt-v1](https://github.com/wiltonesten-web/codeximage-to-editable-ppt-v1) | 57 | 用于将图片型 PPT/PPTX 幻灯片重建为可编辑 PowerPoint 文稿的 Codex skill | [CAUTION](https://agentskillshub.top/skill/wiltonesten-web/codeximage-to-editable-ppt-v1/) |
| [riteouschris-max/journal-club-ppt](https://github.com/riteouschris-max/journal-club-ppt) | 54 | 可复用 skill：根据研究论文制作清晰、基于证据的文献研讨会演示文稿。 | [SAFE](https://agentskillshub.top/skill/riteouschris-max/journal-club-ppt/) |
| [opitaru-sys/deck-dna](https://github.com/opitaru-sys/deck-dna) | 51 | 一个 Claude skill，制作匹配真实设计师演示文稿的 PPTX：提取设计 DNA、测算文字量、渲染质检闭环。 | [SAFE](https://agentskillshub.top/skill/opitaru-sys/deck-dna/) |
| [TianLin0509/img2ppt-lite](https://github.com/TianLin0509/img2ppt-lite) | 50 | 将幻灯片示意图转为可编辑PPTX：原生文本、可拖动语义精灵和修复背景，适用于Claude Code、Codex及任意CLI agent的Agent-as-VL… | [SAFE](https://agentskillshub.top/skill/TianLin0509/img2ppt-lite/) |
| [ewkzcz/bili-2-ppt](https://github.com/ewkzcz/bili-2-ppt) | 47 | bili-2-ppt：将 B 站视频转换为学习笔记、PPT 等格式文档的 skill | [SAFE](https://agentskillshub.top/skill/ewkzcz/bili-2-ppt/) |
| [HututuWorks/sci-diagram-pptx](https://github.com/HututuWorks/sci-diagram-pptx) | 46 | 将科学框架、机制和流程图重构为原生可编辑 PowerPoint，为 Codex 提供基于来源、失败即停的 QA。 | [CAUTION](https://agentskillshub.top/skill/HututuWorks/sci-diagram-pptx/) |
| [Nigmat-future/sci-vector](https://github.com/Nigmat-future/sci-vector) | 41 | 从画作中拖出抗体。根据图片、论文或一句话在 PowerPoint 中制作可编辑的科研插图。Python CLI + Codex skill。 | [SAFE](https://agentskillshub.top/skill/Nigmat-future/sci-vector/) |
| [zairuilab/consulting-deck](https://github.com/zairuilab/consulting-deck) | 41 | 将复杂资料转为证据可追溯、版式稳妥、原生可编辑的 McKinsey 风格 PowerPoint，含45个语义页面契约和经验证的图表数据。 | [SAFE](https://agentskillshub.top/skill/zairuilab/consulting-deck/) |
| [kongzhecn/image-svg-pptx-pro-skill](https://github.com/kongzhecn/image-svg-pptx-pro-skill) | 40 | 将光栅PPT截图或AI生成的幻灯片图像转换为高保真SVG和可编辑PPT的Codex/agent skill | [SAFE](https://agentskillshub.top/skill/kongzhecn/image-svg-pptx-pro-skill/) |
| [2slides/mcp-2slides](https://github.com/2slides/mcp-2slides) | 36 | 2slides 的 MCP Server，用于生成 PPT、演示文稿和幻灯片的 AI agent | [SAFE](https://agentskillshub.top/skill/2slides/mcp-2slides/) |
| [CoraEJones/research_ppt_skill](https://github.com/CoraEJones/research_ppt_skill) | 36 | 科研组会 PPT 制作 skill，一页讲清一件事，将页面收成图、公式和底部结论，支持 GIF 过程演示并可指定中英文。 | [SAFE](https://agentskillshub.top/skill/CoraEJones/research_ppt_skill/) |
| [bvb6417/ppt-studio](https://github.com/bvb6417/ppt-studio) | 35 | 科研风AI-PPT，固化Claude审美，参考公开科研风PPT排版 | [SAFE](https://agentskillshub.top/skill/bvb6417/ppt-studio/) |
| [liustack/pptwise](https://github.com/liustack/pptwise) | 33 | pptwise 根据 AI 指定内容在本机生成可编辑 PPT，支持 Agent skill 和 DSH 插件，无需账号或 API key。 | [SAFE](https://agentskillshub.top/skill/liustack/pptwise/) |
| [zsc58/ustc-ppt-template](https://github.com/zsc58/ustc-ppt-template) | 33 | USTC 中国科学技术大学蓝色学术 PPT 模版，15页骨架、跳转导航、LaTeX公式管线、Claude Code skills | [UNSAFE](https://agentskillshub.top/skill/zsc58/ustc-ppt-template/) |
| [LameGz/MemoPPT](https://github.com/LameGz/MemoPPT) | 32 | 基于 Hermes 的自学习 Agent 转 PPT 套件：支持复用 HTML+SVG 模板、可信复用本地图库与知识库，生成原生可编辑 PPTX。 | [SAFE](https://agentskillshub.top/skill/LameGz/MemoPPT/) |
| [jiadizhunine/deepPPT](https://github.com/jiadizhunine/deepPPT) | 29 | 面向学术演示文稿的研究型 PowerPoint 生成与质量检查 skill | [CAUTION](https://agentskillshub.top/skill/jiadizhunine/deepPPT/) |
| [gonta223/japanese-corporate-pptx-skill](https://github.com/gonta223/japanese-corporate-pptx-skill) | 28 | Japanese Corporate PPTX Agent Skill：制作日本企业风格可编辑PowerPoint一页图，含15种布局。 | [SAFE](https://agentskillshub.top/skill/gonta223/japanese-corporate-pptx-skill/) |
| [LearnAIHubC/LearnDeck](https://github.com/LearnAIHubC/LearnDeck) | 26 | LearnDeck：适用于 Codex 的 AI PPT 生成器，可将主题、笔记、课程资料和大纲转换为可编辑的 PowerPoint 演示文稿。 | [SAFE](https://agentskillshub.top/skill/LearnAIHubC/LearnDeck/) |
| [ziqihe10-droid/shuike-pptskill](https://github.com/ziqihe10-droid/shuike-pptskill) | 26 | 用 Claude Code 输入课题，自动生成PPT和演讲稿，含图表与多种版式风格。 | [SAFE](https://agentskillshub.top/skill/ziqihe10-droid/shuike-pptskill/) |
| [Mr-Q526/PPTMaker-skill](https://github.com/Mr-Q526/PPTMaker-skill) | 25 | 根据主题或文稿生成结构化 PPT，支持自然语言修改页面和组件并导出可编辑 PPT。 | [SAFE](https://agentskillshub.top/skill/Mr-Q526/PPTMaker-skill/) |
| [mathruffian-dot/soil-motion-deck](https://github.com/mathruffian-dot/soil-motion-deck) | 23 | SOIL 教学演示文稿与解说动画：一次制作，生成关键页嵌入动画的 .pptx 和配音字幕解说视频（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/mathruffian-dot/soil-motion-deck/) |
| [mpuig/agent-slides](https://github.com/mpuig/agent-slides) | 22 | 用于生成 PowerPoint 演示文稿的 agent skill，包含 7 个可组合 skill 和专用 CLI。 | [SAFE](https://agentskillshub.top/skill/mpuig/agent-slides/) |
| [ABYR1206/claude-skill-hand-drawn-slides](https://github.com/ABYR1206/claude-skill-hand-drawn-slides) | 19 | Claude Skill：生成手绘涂鸦风格的 PowerPoint 章节分隔页，含低饱和背景、衬线标题和 40 幅插画 SVG 库 | [SAFE](https://agentskillshub.top/skill/ABYR1206/claude-skill-hand-drawn-slides/) |
| [LY2260879/routegraph-skill](https://github.com/LY2260879/routegraph-skill) | 15 | Agent skill：从图片或文本创建可编辑 PowerPoint 技术路线图、流程图与科研插图，含类 Visio 组件模板库、原生绑定连接线和视觉检查。 | [SAFE](https://agentskillshub.top/skill/LY2260879/routegraph-skill/) |
| [vedraut/slidesage](https://github.com/vedraut/slidesage) | 15 | 不依赖特定 Agent 的 skill，通过叙事与教学设计生成静态 .pptx 演示文稿，兼容任意 LLM。 | [SAFE](https://agentskillshub.top/skill/vedraut/slidesage/) |
| [GX-Alex/html2pptx](https://github.com/GX-Alex/html2pptx) | 14 | 将浏览器渲染的 HTML/WebDeck 幻灯片转换为可编辑的 PowerPoint PPTX 的 skill | [SAFE](https://agentskillshub.top/skill/GX-Alex/html2pptx/) |
| [dacnay816y62-hub/FANTASY-ppt-1](https://github.com/dacnay816y62-hub/FANTASY-ppt-1) | 14 | 用于概念方案预演的 PPT skill | [SAFE](https://agentskillshub.top/skill/dacnay816y62-hub/FANTASY-ppt-1/) |
| [fengting124/paper-figure-pptx-skill](https://github.com/fengting124/paper-figure-pptx-skill) | 14 | 将学术论文图表重构为可编辑且经 LibreOffice 验证的 PPTX 幻灯片的 Codex skill | [SAFE](https://agentskillshub.top/skill/fengting124/paper-figure-pptx-skill/) |
| [popokole/powerpoint-ai-pptx-skill](https://github.com/popokole/powerpoint-ai-pptx-skill) | 13 | 用 Claude Code、Codex 或 DeepSeek agent 根据视觉参考生成可编辑 PowerPoint (PPTX) 文稿，含英俄文示例。 | [SAFE](https://agentskillshub.top/skill/popokole/powerpoint-ai-pptx-skill/) |
| [Changhooo/ppt-image-redraw-skill](https://github.com/Changhooo/ppt-image-redraw-skill) | 12 | 用于根据科研图表重绘经保真度检查的可编辑 PowerPoint 的 Codex skill | [SAFE](https://agentskillshub.top/skill/Changhooo/ppt-image-redraw-skill/) |
| [PeterKalmstrom/claude-powerpoint-skill](https://github.com/PeterKalmstrom/claude-powerpoint-skill) | 12 | 用于在 Windows 上通过 MCP + COM 自动化构建高质量 PowerPoint 演示文稿的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/PeterKalmstrom/claude-powerpoint-skill/) |
| [algerchen2024/image-to-editable-pptx](https://github.com/algerchen2024/image-to-editable-pptx) | 12 | ChatGPT skill+可移植的PageIR/PptxGenJS工作流，将扁平幻灯片图像还原为可编辑PowerPoint文件。 | [SAFE](https://agentskillshub.top/skill/algerchen2024/image-to-editable-pptx/) |
| [artifact-kit/html-to-pptx-skill](https://github.com/artifact-kit/html-to-pptx-skill) | 12 | 教 agent 使用 @artifact-kit/pptxgenjs-jsx 将 HTML 页面转换为可下载、可编辑的 PowerPoint 演示文稿 | [SAFE](https://agentskillshub.top/skill/artifact-kit/html-to-pptx-skill/) |
| [tangonho/iml-pptx](https://github.com/tangonho/iml-pptx) | 12 | Claude Code 的 Codex 可编辑 PPTX skill：将PPT图重建为可编辑 PowerPoint，需 gpt-image-2 密钥。 | [SAFE](https://agentskillshub.top/skill/tangonho/iml-pptx/) |
| [Cennyk-learner/ppt-cinematic-animation](https://github.com/Cennyk-learner/ppt-cinematic-animation) | 11 | 将静态 PowerPoint 幻灯片转换为可编辑动画幻灯片，支持照片级画面、循环 GIF、原生动画和 Morph。 | [SAFE](https://agentskillshub.top/skill/Cennyk-learner/ppt-cinematic-animation/) |
| [bruc3van/bruce-pptx-generator](https://github.com/bruc3van/bruce-pptx-generator) | 11 | 为 AI 编程 Agent 设计的 PPT 生成 skill，支持 openclaw 按需用代码生成 PowerPoint 演示文稿。 | [SAFE](https://agentskillshub.top/skill/bruc3van/bruce-pptx-generator/) |
| [marcozhou26/one-slide](https://github.com/marcozhou26/one-slide) | 11 | 单页 PowerPoint skill，将简略或完整输入转为来源可追溯、可编辑的专业幻灯片。 | [SAFE](https://agentskillshub.top/skill/marcozhou26/one-slide/) |
| [Aham-AIAPP/aham-ppt](https://github.com/Aham-AIAPP/aham-ppt) | 10 | AI PPT 制作 skill，提供参数化版式库，生成规范、可编辑的 .pptx | [SAFE](https://agentskillshub.top/skill/Aham-AIAPP/aham-ppt/) |
| [YingYveltal/bento-ppt-skill](https://github.com/YingYveltal/bento-ppt-skill) | 10 | 将主题转为 Bento Grid 风格 16:9 SVG 幻灯片的 Claude Code skill，支持 HTML 预览和可编辑 PowerPoint 导出 | [SAFE](https://agentskillshub.top/skill/YingYveltal/bento-ppt-skill/) |
| [fredliu168/html_to_editable_ppt_skill](https://github.com/fredliu168/html_to_editable_ppt_skill) | 10 | 将 HTML 页面转换为可编辑 PPT 的 skill | [SAFE](https://agentskillshub.top/skill/fredliu168/html_to_editable_ppt_skill/) |
| [lzypython/paper-framework-ppt-skill](https://github.com/lzypython/paper-framework-ppt-skill) | 10 | 面向 AI Agent 的论文框架图生成 Skill，可根据论文 Method 或 method.tex 自动生成原生可编辑的 .pptx。 | [SAFE](https://agentskillshub.top/skill/lzypython/paper-framework-ppt-skill/) |
| [INK-Q/paper-seminar-deck](https://github.com/INK-Q/paper-seminar-deck) | 9 | 本地用Claude Code (Opus)制作学术论文研讨会幻灯片(.pptx+.pdf)的Agent Skill，支持自定义模板、校徽及450 DPI公式图 | [CAUTION](https://agentskillshub.top/skill/INK-Q/paper-seminar-deck/) |
| [LiGonghao3/jnu-academic-skills](https://github.com/LiGonghao3/jnu-academic-skills) | 9 | 暨南大学学术技能与模板：支持组会答辩可编辑PPT(5套官方模板)与本科毕业/课程论文LaTeX排版，兼容Claude Code与Codex，不用AI直接下载。 | [SAFE](https://agentskillshub.top/skill/LiGonghao3/jnu-academic-skills/) |
| [luohui1/PDDPPT](https://github.com/luohui1/PDDPPT) | 9 | 双模式 3D 旗舰与科研原生可编辑 PPTX 引擎及 AI Agent Skill | [SAFE](https://agentskillshub.top/skill/luohui1/PDDPPT/) |
| [Angel-Gril/Kimi-PPT-Skills](https://github.com/Angel-Gril/Kimi-PPT-Skills) | 8 | 非官方 Kimi Slides 演示文稿 AI Agent Skill：一键创建、编辑、复刻并导出 PPTD + PPTX 成品，内置本地在线编辑器 | [SAFE](https://agentskillshub.top/skill/Angel-Gril/Kimi-PPT-Skills/) |
| [JunfengRan/PPTWork](https://github.com/JunfengRan/PPTWork) | 8 | PPTWork提供两个便携的Anthropic风格skill，供AI agent在兼容SKILL.md frontmatter约定的宿主中规划、制作和导出Po… | [SAFE](https://agentskillshub.top/skill/JunfengRan/PPTWork/) |
| [SoberAming/presentation-director](https://github.com/SoberAming/presentation-director) | 8 | PPT 视觉总监，用于可编辑 PowerPoint 演示文稿的 agent skill | [SAFE](https://agentskillshub.top/skill/SoberAming/presentation-director/) |
| [billLiao/PPT-Design-Skill](https://github.com/billLiao/PPT-Design-Skill) | 8 | 融合多种PPT设计风格，直接生成PPT文件，而非HTML。 | [SAFE](https://agentskillshub.top/skill/billLiao/PPT-Design-Skill/) |
| [eluckydog/ppt-scene-graph](https://github.com/eluckydog/ppt-scene-graph) | 8 | PowerPoint场景图：从PPTX提取布局数据，AI agent解析位置、关系和模式，提供边界框与z-order。基于python-pptx，MIT许可。 | [SAFE](https://agentskillshub.top/skill/eluckydog/ppt-scene-graph/) |
| [siddharthrath1999/pptx-native](https://github.com/siddharthrath1999/pptx-native) | 8 | PPTX Native：Gemini 和 Google Antigravity 的 skill，可将单行请求转为可编辑的 PowerPoint 演示文稿。 | [SAFE](https://agentskillshub.top/skill/siddharthrath1999/pptx-native/) |
| [Brusdeylins/ppt-skill](https://github.com/Brusdeylins/ppt-skill) | 7 | 面向 LLM agent 的确定性 PowerPoint（PPTX）工具：pptc CLI，支持模板感知创建编辑及原子化、模式校验操作 | [SAFE](https://agentskillshub.top/skill/Brusdeylins/ppt-skill/) |
| [Categorytyy/ppt-master](https://github.com/Categorytyy/ppt-master) | 7 | ppt skill | [SAFE](https://agentskillshub.top/skill/Categorytyy/ppt-master/) |
| [HututuWorks/journal-club-ppt](https://github.com/HututuWorks/journal-club-ppt) | 7 | 用于根据研究PDF制作可编辑文献研讨会演示文稿的 Codex skill，含证据核查、四个主题和一个PPTX文件。 | [SAFE](https://agentskillshub.top/skill/HututuWorks/journal-club-ppt/) |
| [JamieJustTang/svg2pptx-skill](https://github.com/JamieJustTang/svg2pptx-skill) | 7 | 将扁平的 AI 生成 SVG 转为可编辑的原生 PowerPoint（DrawingML），并导出为 PDF/Keynote/Slides。一个命令；适合 a… | [SAFE](https://agentskillshub.top/skill/JamieJustTang/svg2pptx-skill/) |
| [MiiKiyoshi/html-mcp-web](https://github.com/MiiKiyoshi/html-mcp-web) | 7 | 在浏览器中审阅 agent 制作的幻灯片，并导出为 PowerPoint。 | [SAFE](https://agentskillshub.top/skill/MiiKiyoshi/html-mcp-web/) |
| [Rich627/slides-skill](https://github.com/Rich627/slides-skill) | 7 | Agent skill（Claude Code/Codex/Cursor），根据JSON规范生成可编辑.pptx，含15种幻灯片类型、7种主题和视觉QA循环 | [SAFE](https://agentskillshub.top/skill/Rich627/slides-skill/) |
| [astro-koko/ppt-lai](https://github.com/astro-koko/ppt-lai) | 7 | 生成和翻新千禧年风格演示稿的 AI Skill。 | [SAFE](https://agentskillshub.top/skill/astro-koko/ppt-lai/) |
| [lirunjie0510/ppt-visual-reconstruction](https://github.com/lirunjie0510/ppt-visual-reconstruction) | 7 | 用于高保真将图像重建为可编辑 PPTX 的 Codex skill 工作流 | [SAFE](https://agentskillshub.top/skill/lirunjie0510/ppt-visual-reconstruction/) |
| [shiquda/open-pptd-skill](https://github.com/shiquda/open-pptd-skill) | 7 | 离线 agent skill 与 Rust 编译器，将 PPTD YAML 与可编辑 .pptx 双向编译，支持 LaTeX 公式与矢量图形，无需浏览器和云端 | [SAFE](https://agentskillshub.top/skill/shiquda/open-pptd-skill/) |
| [xiongwenhao112/ppt-template-fill](https://github.com/xiongwenhao112/ppt-template-fill) | 7 | Agent skill：使用自己的 PPTX 模板生成演示文稿，支持保持布局且无需占位符的模板 | [SAFE](https://agentskillshub.top/skill/xiongwenhao112/ppt-template-fill/) |
| [Delicious-Cao/Delicious-PPT](https://github.com/Delicious-Cao/Delicious-PPT) | 6 | 可配置的 PPT 制作与改稿 Skill：询问用途、时长和风格，支持授课、汇报、答辩与阅读，提供 ChatGPT 和 DeepSeek 版本。 | [SAFE](https://agentskillshub.top/skill/Delicious-Cao/Delicious-PPT/) |
| [Enei7/ppt-rebuild-skills](https://github.com/Enei7/ppt-rebuild-skills) | 6 | 将 PDF 幻灯片转换为可编辑 PPTX，支持原生 Office Math、校准公式与文本对齐及精确源图裁剪。自包含 Codex skill。 | [SAFE](https://agentskillshub.top/skill/Enei7/ppt-rebuild-skills/) |
| [IpinZhu/es-ppt-skill](https://github.com/IpinZhu/es-ppt-skill) | 6 | 哈工程风格的 PPT skill | [SAFE](https://agentskillshub.top/skill/IpinZhu/es-ppt-skill/) |
| [Meyt1n/web-to-editable-slides](https://github.com/Meyt1n/web-to-editable-slides) | 6 | 从网页版大纲和逐页参考图重建可编辑PPT的中文Skill，含imagegen流程、交接规范、检查脚本和虚构示例。 | [SAFE](https://agentskillshub.top/skill/Meyt1n/web-to-editable-slides/) |
| [chenyu896235554-boop/lapian-storyboard](https://github.com/chenyu896235554-boop/lapian-storyboard) | 6 | Codex skill：视频拉片、分镜抽帧与横版故事板PPT生成 | [SAFE](https://agentskillshub.top/skill/chenyu896235554-boop/lapian-storyboard/) |
| [gzimmerdev/consulting-slide-skill](https://github.com/gzimmerdev/consulting-slide-skill) | 6 | 根据数据生成完整可编辑咨询风格 PowerPoint 幻灯片的 Claude skill（支持 Claude Code 和 Claude Desktop） | [SAFE](https://agentskillshub.top/skill/gzimmerdev/consulting-slide-skill/) |
| [huhuhu301/ppt-image-rebuilder](https://github.com/huhuhu301/ppt-image-rebuilder) | 6 | 用于将参考图重建为可编辑原生 PowerPoint 幻灯片的 Codex 插件，由 BDSmart Artificial Intelligence Group… | [SAFE](https://agentskillshub.top/skill/huhuhu301/ppt-image-rebuilder/) |
| [qianmo-qp/zjlab-academic-pptx-sklls](https://github.com/qianmo-qp/zjlab-academic-pptx-sklls) | 6 | 生成实验室技术与学术汇报PPTX的 skill | [SAFE](https://agentskillshub.top/skill/qianmo-qp/zjlab-academic-pptx-sklls/) |
| [AshenSeeker/lit-report-ppt](https://github.com/AshenSeeker/lit-report-ppt) | 5 | 将论文 PDF 转为中文组会 PPT(.pptx)、逐页讲解稿(.docx)及答辩预测问答(.html)，全自动抽文本、裁图、排版与自检，版式量自真实汇报稿。 | [SAFE](https://agentskillshub.top/skill/AshenSeeker/lit-report-ppt/) |
| [ChenxiZeng930/editable-ppt-master-skill](https://github.com/ChenxiZeng930/editable-ppt-master-skill) | 5 | 用于编写和重建高保真可编辑 PowerPoint 演示文稿的独立 Codex skill。 | [SAFE](https://agentskillshub.top/skill/ChenxiZeng930/editable-ppt-master-skill/) |
| [Julien339/pptx-builder-skill](https://github.com/Julien339/pptx-builder-skill) | 5 | Claude Code skill：用 HTML 设计幻灯片，编译为真正可编辑的 PowerPoint (python-pptx + Playwright) | [SAFE](https://agentskillshub.top/skill/Julien339/pptx-builder-skill/) |
| [Kevinyyy1/image-to-editable-pptx-v2](https://github.com/Kevinyyy1/image-to-editable-pptx-v2) | 5 | 用于将幻灯片图像重建为高保真、原生可编辑 PowerPoint 文件的 Codex skill，支持场景分解和脚本优先质量检查。 | [SAFE](https://agentskillshub.top/skill/Kevinyyy1/image-to-editable-pptx-v2/) |
| [Liuguanyi2125/editable-pptx-skill](https://github.com/Liuguanyi2125/editable-pptx-skill) | 5 | 生成分层可编辑 PowerPoint 的 Codex/Claude skill 与 Node.js 工具集 | [SAFE](https://agentskillshub.top/skill/Liuguanyi2125/editable-pptx-skill/) |
| [concertoy/glissando](https://github.com/concertoy/glissando) | 5 | 用代码构建幻灯片，供 AI agent 使用。 | [SAFE](https://agentskillshub.top/skill/concertoy/glissando/) |
| [erdou9968/ai-report-ppt](https://github.com/erdou9968/ai-report-ppt) | 5 | 基于研究生汇报经验，提供全流程细节与开源 skill，让 AI 做出看不出是 AI 做的汇报 PPT。 | [SAFE](https://agentskillshub.top/skill/erdou9968/ai-report-ppt/) |
| [gtoxlili/deckforge](https://github.com/gtoxlili/deckforge) | 5 | deckforge — agent 可安装并调用的 PPT 生成 CLI | [UNSAFE](https://agentskillshub.top/skill/gtoxlili/deckforge/) |
| [islide-team/skills](https://github.com/islide-team/skills) | 5 | 遵循 iSlide 模板设计指南创建可编辑 PowerPoint 演示文稿的 Agent Skill。 | [SAFE](https://agentskillshub.top/skill/islide-team/skills/) |
| [jeonghun-app/pptx-deck-skill](https://github.com/jeonghun-app/pptx-deck-skill) | 5 | 按组织自有设计（品牌配置与公司模板）构建原生可编辑 PowerPoint 演示文稿的 Agent skills，支持规划、渲染与布局 QA。 | [SAFE](https://agentskillshub.top/skill/jeonghun-app/pptx-deck-skill/) |
| [johnnyknocke/pptx-from-layouts-skill](https://github.com/johnnyknocke/pptx-from-layouts-skill) | 5 | 使用模板幻灯片母版布局从 Markdown 生成 PowerPoint 演示文稿的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/johnnyknocke/pptx-from-layouts-skill/) |
| [khalil-wu/academic-image-to-editable-ppt](https://github.com/khalil-wu/academic-image-to-editable-ppt) | 5 | 名为 academic-image-to-editable-ppt 的 skill | [SAFE](https://agentskillshub.top/skill/khalil-wu/academic-image-to-editable-ppt/) |
| [przntperfect/prznt-deck](https://github.com/przntperfect/prznt-deck) | 5 | 基于 Prznt Perfect 设计系统构建可编辑 PPT，将内容转化为规范的 .pptx。 | [SAFE](https://agentskillshub.top/skill/przntperfect/prznt-deck/) |
| [xuboboo/apple-keynote-ppt](https://github.com/xuboboo/apple-keynote-ppt) | 5 | 苹果发布会风格PPT生成Skill，Agent Skills格式，兼容WorkBuddy/ZCode/Claude Code，含14种版式与双道QA。 | [SAFE](https://agentskillshub.top/skill/xuboboo/apple-keynote-ppt/) |
| [yinzige/pptx-motion-lite](https://github.com/yinzige/pptx-motion-lite) | 5 | 轻量级 Codex skill，为现有 PPTX 文件添加原生 PowerPoint 动画。 | [SAFE](https://agentskillshub.top/skill/yinzige/pptx-motion-lite/) |
| [zhengnaichuan2022/image-to-editable-ppt](https://github.com/zhengnaichuan2022/image-to-editable-ppt) | 5 | 将论文图表重绘为完全可编辑的原生 PowerPoint（热力图、色条、曲线、公式；零嵌入图片）的 Agent skill。 | [SAFE](https://agentskillshub.top/skill/zhengnaichuan2022/image-to-editable-ppt/) |
| [pptx](https://github.com/anthropics/skills/tree/HEAD/skills/pptx) | 所在仓库 anthropics/skills: 214.2k | Anthropic's own PowerPoint skill, from anthropics/skills: creates, reads and edits .pptx and .potx files, including templates, layouts, speaker notes… | [SAFE](https://agentskillshub.top/skill/anthropics/skills/) |

<a id="type-image"></a>
## 🖼 图片式 PPT

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/ppt-presentation/#type-image)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/ningzimu/codex-ppt-skill"><img src="assets/previews/ningzimu__codex-ppt-skill.jpg" width="260" alt="ningzimu/codex-ppt-skill"></a><br><sub><a href="https://github.com/ningzimu/codex-ppt-skill">ningzimu/codex-ppt-skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/NyxTides/ppt-image-first"><img src="assets/previews/NyxTides__ppt-image-first.jpg" width="260" alt="NyxTides/ppt-image-first"></a><br><sub><a href="https://github.com/NyxTides/ppt-image-first">NyxTides/ppt-image-first</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/moongiadventures-dev/handdrawn-ppt"><img src="assets/previews/moongiadventures-dev__handdrawn-ppt.jpg" width="260" alt="moongiadventures-dev/handdrawn-ppt"></a><br><sub><a href="https://github.com/moongiadventures-dev/handdrawn-ppt">moongiadventures-dev/handdrawn-ppt</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [ningzimu/codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) | 8.8k | GPT-Image-2 图片型 PowerPoint 演示文稿生成 skill，适用于 Codex 等 agent | [SAFE](https://agentskillshub.top/skill/ningzimu/codex-ppt-skill/) |
| [NyxTides/ppt-image-first](https://github.com/NyxTides/ppt-image-first) | 1.3k | 面向 Codex/Claude Code/Opencode CLI 的图片优先 PPT skill | [SAFE](https://agentskillshub.top/skill/NyxTides/ppt-image-first/) |
| [stevenjinlong/awesome-ppt-skills](https://github.com/stevenjinlong/awesome-ppt-skills) | 76 | 将提示词转换为由 gpt-image-2 生成的整页式 PPT 演示文稿 | [SAFE](https://agentskillshub.top/skill/stevenjinlong/awesome-ppt-skills/) |
| [jackylk/huawei-ppt-skills](https://github.com/jackylk/huawei-ppt-skills) | 9 | 面向中文企业汇报、技术规划与介绍视频的三个 Codex skills，用 imagegen 制作素材，交付 16:9 PPTX 或带旁白字幕的 MP4。 | [SAFE](https://agentskillshub.top/skill/jackylk/huawei-ppt-skills/) |
| [moongiadventures-dev/handdrawn-ppt](https://github.com/moongiadventures-dev/handdrawn-ppt) | 9 | 用一张角色图片制作手绘演示文稿的 Claude skill，支持资料调研、可靠来源、图表/表格/流程图，以及韩语和英语 | [SAFE](https://agentskillshub.top/skill/moongiadventures-dev/handdrawn-ppt/) |
| [Scott-Du/codex-ppt](https://github.com/Scott-Du/codex-ppt) | 7 | codex-ppt 是面向 Codex 的 PPT 制作 skill，用 image_gen 生成幻灯片图片并装配成 .pptx。 | [SAFE](https://agentskillshub.top/skill/Scott-Du/codex-ppt/) |
| [rocsgh/ppt-zen](https://github.com/rocsgh/ppt-zen) | 3 | 用于评判 AI 幻灯片的层，不是 PPT 生成器。 | [SAFE](https://agentskillshub.top/skill/rocsgh/ppt-zen/) |
| [uuoov/ppt-image-share-builder](https://github.com/uuoov/ppt-image-share-builder) | 1 | 以 Image2 为先的 Codex skill，用于生成 PPT 页面图、QA 拼图页、PPTX 封装和定时脚本。 | [SAFE](https://agentskillshub.top/skill/uuoov/ppt-image-share-builder/) |

<a id="type-html"></a>
## 🌐 网页幻灯片

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/ppt-presentation/#type-html)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/zarazhangrui/frontend-slides"><img src="assets/previews/zarazhangrui__frontend-slides.jpg" width="260" alt="zarazhangrui/frontend-slides"></a><br><sub><a href="https://github.com/zarazhangrui/frontend-slides">zarazhangrui/frontend-slides</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/archlizheng/frontend-slides-editable"><img src="assets/previews/archlizheng__frontend-slides-editable.jpg" width="260" alt="archlizheng/frontend-slides-editable"></a><br><sub><a href="https://github.com/archlizheng/frontend-slides-editable">archlizheng/frontend-slides-editable</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/daniel-style/magic-slide"><img src="assets/previews/daniel-style__magic-slide.jpg" width="260" alt="daniel-style/magic-slide"></a><br><sub><a href="https://github.com/daniel-style/magic-slide">daniel-style/magic-slide</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35.4k | 使用 coding agent 的前端技能创建网页幻灯片 | [SAFE](https://agentskillshub.top/skill/zarazhangrui/frontend-slides/) |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 31.9k | 用于生成 HTML 幻灯片的 AI-agent Skill：编辑杂志与瑞士风格布局、图像提示词、社交媒体封面及 WebGL/低功耗演示运行时 | [SAFE](https://agentskillshub.top/skill/op7418/guizang-ppt-skill/) |
| [chuspeeism/dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | 12.2k | AI-agent skill，从多种视觉主题生成可在浏览器编辑的演示文稿，并导出为 HTML、PDF 和 PPTX。 | [SAFE](https://agentskillshub.top/skill/chuspeeism/dashi-ppt-skill/) |
| [lewislulu/html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) | 9.6k | HTML PPT Studio——包含24种主题、31种布局和20多种动画的AgentSkill，用于制作HTML演示文稿 | [SAFE](https://agentskillshub.top/skill/lewislulu/html-ppt-skill/) |
| [archlizheng/frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) | 591 | 适用于 Codex/Claude Code 的可编辑 HTML 演示文稿 skill，支持拖拽缩放、幻灯片排序、本地保存导出及 PPTX 转网页。致谢 @za… | [SAFE](https://agentskillshub.top/skill/archlizheng/frontend-slides-editable/) |
| [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) | 432 | 用于制作 reveal.js 演示文稿的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/ryanbbrown/revealjs-skill/) |
| [robonuggets/marp-slides](https://github.com/robonuggets/marp-slides) | 337 | Claude Code 的 MARP 演示 skill：22 个示例、SVG 图表、明暗主题、仪表盘组件 | [SAFE](https://agentskillshub.top/skill/robonuggets/marp-slides/) |
| [borjaperfra/beatdeck](https://github.com/borjaperfra/beatdeck) | 270 | 演讲按节拍而非幻灯片：固定1920×1080 React舞台，一次点击一个节拍，支持离线、确定性、演讲者视图和Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/borjaperfra/beatdeck/) |
| [cclank/lanshu-html-ppt-templates](https://github.com/cclank/lanshu-html-ppt-templates) | 233 | 20个独立HTML演示模板·226张幻灯片·Lanshu的可复用AI skill | [SAFE](https://agentskillshub.top/skill/cclank/lanshu-html-ppt-templates/) |
| [mujingquan835/Dawang-ppt](https://github.com/mujingquan835/Dawang-ppt) | 195 | Dawang-PPT：内容驱动的中文演示 skill，支持场景规划、风格构图、浏览器编辑和 PPTX 导出（实验版） | [SAFE](https://agentskillshub.top/skill/mujingquan835/Dawang-ppt/) |
| [daniel-style/magic-slide](https://github.com/daniel-style/magic-slide) | 170 | 生成独立 HTML 演示文稿，支持流畅的 Magic Move 风格幻灯片过渡。 | [SAFE](https://agentskillshub.top/skill/daniel-style/magic-slide/) |
| [hassaanua01-cpu/build-html-ppt-skill](https://github.com/hassaanua01-cpu/build-html-ppt-skill) | 163 | 构建 HTML PPT Skill：适配受众的幻灯片与演讲者备注模板 | [SAFE](https://agentskillshub.top/skill/hassaanua01-cpu/build-html-ppt-skill/) |
| [code-on-sunday/slide-deck-generator](https://github.com/code-on-sunday/slide-deck-generator) | 153 | 为 coding agents 提供的 AI skill，使用 React + Vite + Framer Motion 创建可用于生产的浏览器演示文稿幻灯片 | [SAFE](https://agentskillshub.top/skill/code-on-sunday/slide-deck-generator/) |
| [Kuneosu/make-slide](https://github.com/Kuneosu/make-slide) | 149 | 用于生成独立 HTML 幻灯片演示文稿的通用 AI skill | [SAFE](https://agentskillshub.top/skill/Kuneosu/make-slide/) |
| [gongnyang/awesome-html-scrolline-deck](https://github.com/gongnyang/awesome-html-scrolline-deck) | 131 | Scrolline Deck：Claude Code skill，滚动驱动 HTML 演示，含 12 种场景技法、进出编排和 10 个滚轮关卡。 | [SAFE](https://agentskillshub.top/skill/gongnyang/awesome-html-scrolline-deck/) |
| [joeseesun/qiaomu-bento-ppt](https://github.com/joeseesun/qiaomu-bento-ppt) | 126 | 使用独立的 qiaomu-bento-ppt skill，根据简报、笔记等创建或编辑 qiaomu 风格演示文稿，输出自包含的 .bento.html 文件 | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-bento-ppt/) |
| [romanticamaj/cinematic-deck](https://github.com/romanticamaj/cinematic-deck) | 125 | Claude Code skill 与引擎：将演讲、课程或幻灯片大纲转为故事化 3D 影片演示（单个离线 HTML 文件）。示例：台湾蓝鹊（11 节 AI 课… | [SAFE](https://agentskillshub.top/skill/romanticamaj/cinematic-deck/) |
| [UniUni2000/slideblocks-skill](https://github.com/UniUni2000/slideblocks-skill) | 98 | 用于创建和改进 Slidev 演示文稿的 SlideBlocks agent skill | [SAFE](https://agentskillshub.top/skill/UniUni2000/slideblocks-skill/) |
| [AIPMAndy/LivePPT](https://github.com/AIPMAndy/LivePPT) | 83 | Markdown 一键转可翻页、可分享的 HTML 演示页（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/AIPMAndy/LivePPT/) |
| [eduardo-de-bastiani/slideshow-skill](https://github.com/eduardo-de-bastiani/slideshow-skill) | 76 | 用于构建和修改自包含 HTML 幻灯片以供离线演示的 agent skill。 | [SAFE](https://agentskillshub.top/skill/eduardo-de-bastiani/slideshow-skill/) |
| [pakco77/pakco-html](https://github.com/pakco77/pakco-html) | 76 | 60+种风格，演示与纵向页面，taste 图文，复制 Prompt | [SAFE](https://agentskillshub.top/skill/pakco77/pakco-html/) |
| [arifszn/slide-wright](https://github.com/arifszn/slide-wright) | 75 | 使用 AI agent skill 生成 reveal.js 幻灯片，每次提示采用新设计。 | [SAFE](https://agentskillshub.top/skill/arifszn/slide-wright/) |
| [ZhouXing-AI/zhouxing-ppt-skill](https://github.com/ZhouXing-AI/zhouxing-ppt-skill) | 73 | 5 套面向 AI agent 的演示主题：中英文可编辑离线 HTML 幻灯片，支持配图替换与 PDF 下载。 | [SAFE](https://agentskillshub.top/skill/ZhouXing-AI/zhouxing-ppt-skill/) |
| [kaisersong/slide-creator](https://github.com/kaisersong/slide-creator) | 65 | 用于 AI 规划、风格探索并导出 PPTX 的 HTML 演示文稿生成 Claude Code skill | [SAFE](https://agentskillshub.top/skill/kaisersong/slide-creator/) |
| [SlideSpeak/slide-design-skill](https://github.com/SlideSpeak/slide-design-skill) | 53 | AI演示引擎：描述内容与风格，生成HTML幻灯片；Agent skill：npx skills add SlideSpeak/slide-design-ski… | [SAFE](https://agentskillshub.top/skill/SlideSpeak/slide-design-skill/) |
| [glukicov/slideops](https://github.com/glukicov/slideops) | 53 | 将代码仓库转换为幻灯片，并提示何时与代码不一致 | [SAFE](https://agentskillshub.top/skill/glukicov/slideops/) |
| [whiteg2030-alt/BWC-XIXI-PPT-HTML](https://github.com/whiteg2030-alt/BWC-XIXI-PPT-HTML) | 49 | 细瘦风格PPT，HTML形式，内置白无常原创字体，可免费商用。调用此skill生成HTML和PPT两份，PPT文字可修改。 | [SAFE](https://agentskillshub.top/skill/whiteg2030-alt/BWC-XIXI-PPT-HTML/) |
| [FeeiCN/slide-writer](https://github.com/FeeiCN/slide-writer) | 47 | 用于根据想法、大纲、文档和演讲稿生成企业级 HTML 演示文稿的 slide-writing skill。 | [SAFE](https://agentskillshub.top/skill/FeeiCN/slide-writer/) |
| [sharptoolbox/consulting-html-ppt](https://github.com/sharptoolbox/consulting-html-ppt) | 42 | 咨询风格 HTML + SVG 演示页生成 skill：McKinsey/BCG 风格、三形态判定、双模板库、ECharts | [SAFE](https://agentskillshub.top/skill/sharptoolbox/consulting-html-ppt/) |
| [OrangeViolin/presentation-skill](https://github.com/OrangeViolin/presentation-skill) | 41 | 演讲脚本和PPT生成器，支持62种设计风格，基于 awesome-design-md，输入主题生成HTML幻灯片。 | [SAFE](https://agentskillshub.top/skill/OrangeViolin/presentation-skill/) |
| [nghiahsgs/skills-slides](https://github.com/nghiahsgs/skills-slides) | 39 | 5万多个独特 HTML 演示设计。零依赖。拒绝 AI 垃圾风。Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/nghiahsgs/skills-slides/) |
| [keanu77/htmlpptskill](https://github.com/keanu77/htmlpptskill) | 37 | reveal.js Agent Skill：离线、QR、PPTX/PDF；Claude Code、Codex CLI、Gemini CLI、Grok Build | [SAFE](https://agentskillshub.top/skill/keanu77/htmlpptskill/) |
| [zhenwusw/orca-ppt-skill](https://github.com/zhenwusw/orca-ppt-skill) | 36 | orca-ppt-skill：供 AI Agent（Claude Code）生成页间连续运动的 HTML 演示稿，浏览器直接播放。 | [SAFE](https://agentskillshub.top/skill/zhenwusw/orca-ppt-skill/) |
| [FluidForm-ai/fluiddocs-deck-builder](https://github.com/FluidForm-ai/fluiddocs-deck-builder) | 34 | 面向 Claude Code 的类型正确、品牌感知 HTML 幻灯片构建工具，用于路演、销售、发布、主题演讲和全员大会，支持导入 PDF 和 PPTX。 | [SAFE](https://agentskillshub.top/skill/FluidForm-ai/fluiddocs-deck-builder/) |
| [dososo/blcaptain-ppt-skill](https://github.com/dososo/blcaptain-ppt-skill) | 33 | AI 原生单文件 HTML 演示 skill：7 套设计体系视觉风格，机器强制执行 WCAG、间距、32 维审计与反伪造规则，零依赖。 | [SAFE](https://agentskillshub.top/skill/dososo/blcaptain-ppt-skill/) |
| [dakjdakd/PPT-Design-DNA](https://github.com/dakjdakd/PPT-Design-DNA) | 31 | PPT-Design-DNA：将参考图转为可复用视觉系统，保存为 Design Profiles，并应用于 HTML 演示文稿的 skill。 | [SAFE](https://agentskillshub.top/skill/dakjdakd/PPT-Design-DNA/) |
| [alchaincyf/huashu-slide-codex](https://github.com/alchaincyf/huashu-slide-codex) | 25 | Codex 专用 AI 视觉素材制作 skill：幻灯片、微信封面及 Bilibili/YouTube 缩略图，使用内置 image_gen | [SAFE](https://agentskillshub.top/skill/alchaincyf/huashu-slide-codex/) |
| [jxshow/Jingge-PPT-skill](https://github.com/jxshow/Jingge-PPT-skill) | 25 | 鲸格PPT：17种视觉风格的可编辑HTML演示文稿、汇报、讲堂和发布模板。 | [SAFE](https://agentskillshub.top/skill/jxshow/Jingge-PPT-skill/) |
| [xiaoli1999/li-talk-skills](https://github.com/xiaoli1999/li-talk-skills) | 25 | AI演讲课件 Skill，支持在线编辑、16种风格、一句话生成，兼容 Claude Code、Codex、Cursor、DeepSeek、WorkBuddy等 | [SAFE](https://agentskillshub.top/skill/xiaoli1999/li-talk-skills/) |
| [andyqiu847-ai/high-quality-slides](https://github.com/andyqiu847-ai/high-quality-slides) | 23 | Claude Code skill，采用研究优先、叙事驱动的5阶段流程制作演示文稿，灵感来自 Genspark AI Slides。 | [SAFE](https://agentskillshub.top/skill/andyqiu847-ai/high-quality-slides/) |
| [lqshow/neon-slides](https://github.com/lqshow/neon-slides) | 20 | 将任意大纲转换为霓虹暗色 HTML 幻灯片的 Claude skill，用于技术直播和落地页。 | [SAFE](https://agentskillshub.top/skill/lqshow/neon-slides/) |
| [KeyboardMaestro/cinematic-presentation-skill](https://github.com/KeyboardMaestro/cinematic-presentation-skill) | 19 | 将主题、论文、研究文件或 URL 转化为附带来源、演讲备注和逼真封面视频的电影感网页幻灯片，适用于 Codex 和 Claude Code。 | [SAFE](https://agentskillshub.top/skill/KeyboardMaestro/cinematic-presentation-skill/) |
| [tjxj/dsh-wanghong-handwritten-ppt](https://github.com/tjxj/dsh-wanghong-handwritten-ppt) | 19 | 王虹学术手写风 PPT Skill for DeepSeek Harness，Notability 风格 HTML 幻灯片和 PNG 导出 | [SAFE](https://agentskillshub.top/skill/tjxj/dsh-wanghong-handwritten-ppt/) |
| [young920/gz-ppt-skill](https://github.com/young920/gz-ppt-skill) | 19 | 归藏 PPT Skill（研究学习用） | [SAFE](https://agentskillshub.top/skill/young920/gz-ppt-skill/) |
| [masaki39/marp-mcp](https://github.com/masaki39/marp-mcp) | 18 | 让 AI agents 通过结构化工具创建和编辑 Marp 幻灯片的 MCP server。 | [SAFE](https://agentskillshub.top/skill/masaki39/marp-mcp/) |
| [icytra/fudan-html-ppt-template](https://github.com/icytra/fudan-html-ppt-template) | 16 | 复旦大学 PPT 模板 skill | [SAFE](https://agentskillshub.top/skill/icytra/fudan-html-ppt-template/) |
| [yevvonlim/kai-presentation](https://github.com/yevvonlim/kai-presentation) | 16 | Claude Code 的 KAI HTML 演示文稿设计 skill | [SAFE](https://agentskillshub.top/skill/yevvonlim/kai-presentation/) |
| [BigSweetPotatoStudio/ai-ppt-tutorial](https://github.com/BigSweetPotatoStudio/ai-ppt-tutorial) | 15 | Claude Code AI PPT 教程 | [SAFE](https://agentskillshub.top/skill/BigSweetPotatoStudio/ai-ppt-tutorial/) |
| [andyluu98/slidemotion](https://github.com/andyluu98/slidemotion) | 15 | Claude Code 的 skill：输入主题，AI 执导，生成带 GSAP 动画的 HTML 演示文稿，86 种风格，无预设模板。 | [SAFE](https://agentskillshub.top/skill/andyluu98/slidemotion/) |
| [caikankan/cyberbin-ppt-skill](https://github.com/caikankan/cyberbin-ppt-skill) | 15 | 用于生成本地 HTML 幻灯片的 CyberBin PPT skill | [SAFE](https://agentskillshub.top/skill/caikankan/cyberbin-ppt-skill/) |
| [shawnzam/keynot](https://github.com/shawnzam/keynot) | 15 | Claude Code skill，将任意提示词转换为独立的 HTML 幻灯片，无需 Keynote 或 PowerPoint。 | [SAFE](https://agentskillshub.top/skill/shawnzam/keynot/) |
| [w1ndys/html-ppt-academic-skill](https://github.com/w1ndys/html-ppt-academic-skill) | 14 | 面向高校师生的 HTML PPT Skill，生成学术汇报风格的静态 HTML 幻灯片。 | [SAFE](https://agentskillshub.top/skill/w1ndys/html-ppt-academic-skill/) |
| [cogine-ai/ai-slide-templates](https://github.com/cogine-ai/ai-slide-templates) | 13 | 带有元数据和 AGENTS.md 指令的自包含 HTML 幻灯片模板，供 AI agent 创建完整演示文稿。 | [SAFE](https://agentskillshub.top/skill/cogine-ai/ai-slide-templates/) |
| [lainshao/modern-ppt](https://github.com/lainshao/modern-ppt) | 13 | 单文件 HTML 演示文稿 Agent Skill：12 种布局、3 个主题、交互式图表和动画，支持 Claude Code、Codex CLI、Gemini… | [SAFE](https://agentskillshub.top/skill/lainshao/modern-ppt/) |
| [lanceli93/aws-html-slides](https://github.com/lanceli93/aws-html-slides) | 13 | 用于从零创建或将 PowerPoint 文件转换为动画丰富的 HTML 演示文稿的 agent skill | [SAFE](https://agentskillshub.top/skill/lanceli93/aws-html-slides/) |
| [shariefabdelmonem/interactive-html-presentation](https://github.com/shariefabdelmonem/interactive-html-presentation) | 13 | Claude skill：为工作坊和课堂制作动画、交互式 HTML 演示文稿 | [SAFE](https://agentskillshub.top/skill/shariefabdelmonem/interactive-html-presentation/) |
| [Chris-yoo80/ppt-to-html-agent](https://github.com/Chris-yoo80/ppt-to-html-agent) | 12 | 可暂停的动画，可讲解的故事。提供源码的 PPT 转 HTML agent skill，含双语交互演示。 | [SAFE](https://agentskillshub.top/skill/Chris-yoo80/ppt-to-html-agent/) |
| [Watermelon4000/sketch-note-ppt](https://github.com/Watermelon4000/sketch-note-ppt) | 12 | 将“制作关于 X 的 PPT”转为 Sketch Notes 风格演示文稿的 AI skill：单个自包含 HTML 文件，无需构建。 | [SAFE](https://agentskillshub.top/skill/Watermelon4000/sketch-note-ppt/) |
| [xintu1314/pptbench](https://github.com/xintu1314/pptbench) | 12 | PPT工作台：HTML设计库、可视化编辑、动态PPTX导出及Claude Code、Cursor、Codex、Windsurf、Antigravity的MCP… | [SAFE](https://agentskillshub.top/skill/xintu1314/pptbench/) |
| [alfredo-hs/quarto-talks](https://github.com/alfredo-hs/quarto-talks) | 11 | 使用 Quarto 制作 RevealJS 幻灯片的 agent skill | [SAFE](https://agentskillshub.top/skill/alfredo-hs/quarto-talks/) |
| [alingowangxr/guizang-ppt-skill](https://github.com/alingowangxr/guizang-ppt-skill) | 11 | 归藏 PPT Skill：网页 PPT、配图、常用社交平台封面生成（支持简繁中文） | [SAFE](https://agentskillshub.top/skill/alingowangxr/guizang-ppt-skill/) |
| [RDDcat/maro-ppt](https://github.com/RDDcat/maro-ppt) | 10 | PPT 制作 skill——通过访谈整理为说服结构的单 HTML 演示文稿（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/RDDcat/maro-ppt/) |
| [thmsgo18/presentation-forge](https://github.com/thmsgo18/presentation-forge) | 10 | 可移植的 Claude skill，用于制作自包含 HTML 演示文稿：编写幻灯片并导入品牌主题（PowerPoint、图片或描述）。 | [SAFE](https://agentskillshub.top/skill/thmsgo18/presentation-forge/) |
| [embabel/decker](https://github.com/embabel/decker) | 9 | 创建幻灯片演示文稿的智能体 | [SAFE](https://agentskillshub.top/skill/embabel/decker/) |
| [karem505/karem-arabic-presentation](https://github.com/karem505/karem-arabic-presentation) | 9 | 用于生成支持 RTL、动画和专业深色主题的阿拉伯语/英语双语 HTML 演示文稿的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/karem505/karem-arabic-presentation/) |
| [theolundqvist/justshowme](https://github.com/theolundqvist/justshowme) | 9 | 让 AI agent 用交互式图表和幻灯片回答，并附加到 PR，而不是 Markdown | [SAFE](https://agentskillshub.top/skill/theolundqvist/justshowme/) |
| [Ihor-Zakharov/deck-workflow](https://github.com/Ihor-Zakharov/deck-workflow) | 8 | 端到端 Claude Code skill：HTML 演示文稿、两套标准演示文稿、3–4 张图片循环、动效、截图验证 | [SAFE](https://agentskillshub.top/skill/Ihor-Zakharov/deck-workflow/) |
| [ahmed-sysy/interactive-presentation-director](https://github.com/ahmed-sysy/interactive-presentation-director) | 8 | AI Agent Skill与Playwright CLI：单文件16:9HTML演示，点击显示、动态图表、演讲模式、PDF/PPTX导出、品牌配置、阿语RTL | [SAFE](https://agentskillshub.top/skill/ahmed-sysy/interactive-presentation-director/) |
| [bjoern2000/deckpipe](https://github.com/bjoern2000/deckpipe) | 8 | 面向 agent 的幻灯片渲染引擎。用 HTML/CSS/JS 制作幻灯片，获取可分享的查看器 URL。 | [SAFE](https://agentskillshub.top/skill/bjoern2000/deckpipe/) |
| [calumhrmurray/lectern](https://github.com/calumhrmurray/lectern) | 8 | AI生成演示文稿的可视化拖放编辑器。让Claude、ChatGPT或编程agent创建演示文稿，再自行调整布局；reveal.js HTML文件即文档。离线、… | [SAFE](https://agentskillshub.top/skill/calumhrmurray/lectern/) |
| [chenyangji666/html-ppt-skill](https://github.com/chenyangji666/html-ppt-skill) | 8 | 纯 HTML/CSS/JS 演示文稿引擎和 AI 生成协议 | [SAFE](https://agentskillshub.top/skill/chenyangji666/html-ppt-skill/) |
| [grunion-ai/decklet](https://github.com/grunion-ai/decklet) | 8 | Claude Code、Codex 的 skill/CLI：将内容生成单文件、零依赖的可编辑 HTML 幻灯片，含115个模板、图表、图示、编辑器和矢量PDF。 | [SAFE](https://agentskillshub.top/skill/grunion-ai/decklet/) |
| [joelbarmettlerUZH/slidev-mcp](https://github.com/joelbarmettlerUZH/slidev-mcp) | 8 | 用于生成、渲染和托管 Slidev 演示文稿的 MCP 服务器 | [SAFE](https://agentskillshub.top/skill/joelbarmettlerUZH/slidev-mcp/) |
| [sharptoolbox/code-walkthrough-ppt-video](https://github.com/sharptoolbox/code-walkthrough-ppt-video) | 8 | 从源代码生成产品讲解 HTML PPT 或中文视频的 Agent Skill | [SAFE](https://agentskillshub.top/skill/sharptoolbox/code-walkthrough-ppt-video/) |
| [voidful/Slider](https://github.com/voidful/Slider) | 8 | 将研究论文转为证据可溯源演讲的 Agent skill：单个 HTML 文件，带演讲备注、计时器，支持手机查看下一页。 | [SAFE](https://agentskillshub.top/skill/voidful/Slider/) |
| [VangelisHaha/deck-stage](https://github.com/VangelisHaha/deck-stage) | 7 | Agent 写演示稿，macOS HTML 演示放映壳，支持双屏、演讲者视图、手机遥控和投屏 | [SAFE](https://agentskillshub.top/skill/VangelisHaha/deck-stage/) |
| [severli93/moonland-deck](https://github.com/severli93/moonland-deck) | 7 | Dopamine-Swiss HTML 演示文稿设计系统——Claude skill | [SAFE](https://agentskillshub.top/skill/severli93/moonland-deck/) |
| [tomacco/deckadence](https://github.com/tomacco/deckadence) | 7 | HTML 演示文稿的 Claude Code skill。单文件、无框架，以摄像机观察一个世界。 | [SAFE](https://agentskillshub.top/skill/tomacco/deckadence/) |
| [CBRR38/learningskill-ppt-html](https://github.com/CBRR38/learningskill-ppt-html) | 6 | 数学课件 skill，生成纯 HTML/CSS/JS 静态幻灯片，支持分页、KaTeX 公式与 2D/3D 交互可视化，不依赖 Python/Node.js。 | [SAFE](https://agentskillshub.top/skill/CBRR38/learningskill-ppt-html/) |
| [Codagent-AI/and-scene](https://github.com/Codagent-AI/and-scene) | 6 | 用于构建动态变形幻灯片演示的 Agent Skill | [SAFE](https://agentskillshub.top/skill/Codagent-AI/and-scene/) |
| [alohays/paper2pr](https://github.com/alohays/paper2pr) | 6 | AI/ML 论文 → 通过 Claude Code 多 agent 工作流生成演示用 Beamer + Quarto 幻灯片 | [SAFE](https://agentskillshub.top/skill/alohays/paper2pr/) |
| [ancarmona/keystone](https://github.com/ancarmona/keystone) | 6 | 用于技术演讲的本地 HTML 幻灯片工具：演示、编辑、样式库、与 Claude Code 反馈、发布 | [SAFE](https://agentskillshub.top/skill/ancarmona/keystone/) |
| [chengzi2333/html-report-skill](https://github.com/chengzi2333/html-report-skill) | 6 | Agent Skill for turning Markdown and PowerPoint into polished, interactive, browser-ready HTML reports.将 Markdown 与 PPT 转为精美、可交互、浏览器即开的 HTML 汇报的 Agen… | [SAFE](https://agentskillshub.top/skill/chengzi2333/html-report-skill/) |
| [jernejk/talk-deck-template](https://github.com/jernejk/talk-deck-template) | 6 | AI 优先的纯 HTML 演讲幻灯片：agent 构建幻灯片，QA 检查每页，全程离线运行 | [SAFE](https://agentskillshub.top/skill/jernejk/talk-deck-template/) |
| [tanglele110-hash/zhongguose-ppt-skill](https://github.com/tanglele110-hash/zhongguose-ppt-skill) | 6 | 中国色汇报演示 Agent Skill | [SAFE](https://agentskillshub.top/skill/tanglele110-hash/zhongguose-ppt-skill/) |
| [cskwork/pptx-to-html-updated](https://github.com/cskwork/pptx-to-html-updated) | 5 | 将 PowerPoint .pptx 转为忠实 HTML 包：实时 Chart.js 图表、SVG 图形、嵌入字体和动画。Python agent skill。 | [SAFE](https://agentskillshub.top/skill/cskwork/pptx-to-html-updated/) |
| [open-deck-org/opendeck](https://github.com/open-deck-org/opendeck) | 5 | OpenDeck：用任意编程 agent 构建带动画和旁白的 HTML 演示文稿，含可移植 SKILL.md skill 与 Claude Code 插件市场 | [SAFE](https://agentskillshub.top/skill/open-deck-org/opendeck/) |
| [syv-ai/prezzi](https://github.com/syv-ai/prezzi) | 5 | 面向 agent 时代的交互式幻灯片：配备可视化编辑器、观众互动和一键导出的 Slidev。 | [SAFE](https://agentskillshub.top/skill/syv-ai/prezzi/) |
| [tokuhn/confidential-html-deck](https://github.com/tokuhn/confidential-html-deck) | 5 | 从机密数据生成 16:9 幻灯片的 Claude skill，Claude 无法看到数据。真实值在浏览器本地输入且不会离开浏览器。支持导出 PDF。 | [UNSAFE](https://agentskillshub.top/skill/tokuhn/confidential-html-deck/) |

<a id="type-business"></a>
## 💼 商务与咨询风

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/ppt-presentation/#type-business)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Pikapika260214/rw-consulting-ppt"><img src="assets/previews/Pikapika260214__rw-consulting-ppt.jpg" width="260" alt="Pikapika260214/rw-consulting-ppt"></a><br><sub><a href="https://github.com/Pikapika260214/rw-consulting-ppt">Pikapika260214/rw-consulting-ppt</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/likaku/Mck-ppt-design-skill"><img src="assets/previews/likaku__Mck-ppt-design-skill.jpg" width="260" alt="likaku/Mck-ppt-design-skill"></a><br><sub><a href="https://github.com/likaku/Mck-ppt-design-skill">likaku/Mck-ppt-design-skill</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Ronnie2025/codex-ppt-skill"><img src="assets/previews/Ronnie2025__codex-ppt-skill.jpg" width="260" alt="Ronnie2025/codex-ppt-skill"></a><br><sub><a href="https://github.com/Ronnie2025/codex-ppt-skill">Ronnie2025/codex-ppt-skill</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [brianlee0113/hire-your-mck](https://github.com/brianlee0113/hire-your-mck) | 2.7k | 简报需求即可生成麦肯锡风格演示文稿，含可编辑图表且每个数据均有来源，由前麦肯锡顾问开发，与麦肯锡公司无关。 | [SAFE](https://agentskillshub.top/skill/brianlee0113/hire-your-mck/) |
| [carnot-tech/jinba-consulting-pptx-skill](https://github.com/carnot-tech/jinba-consulting-pptx-skill) | 1.7k | 让 AI 制作正经 PPTX 的 Claude Code / Codex skill | [SAFE](https://agentskillshub.top/skill/carnot-tech/jinba-consulting-pptx-skill/) |
| [Pikapika260214/rw-consulting-ppt](https://github.com/Pikapika260214/rw-consulting-ppt) | 591 | 带可编辑选项的咨询演示文稿 skill，适用于 Codex | [SAFE](https://agentskillshub.top/skill/Pikapika260214/rw-consulting-ppt/) |
| [likaku/Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | 386 | 面向 AI agent 的咨询公司风格 PowerPoint 设计系统，含 70 种布局模式，扁平设计，基于 python-pptx。 | [SAFE](https://agentskillshub.top/skill/likaku/Mck-ppt-design-skill/) |
| [Ronnie2025/codex-ppt-skill](https://github.com/Ronnie2025/codex-ppt-skill) | 228 | 中文 toB 商业汇报的 Codex PPT 生图、元素重组与 SVG 拆解工作流 | [SAFE](https://agentskillshub.top/skill/Ronnie2025/codex-ppt-skill/) |
| [Krocean/PPHTML-BD](https://github.com/Krocean/PPHTML-BD) | 226 | PowerPoint 幻灯片中实时运行现代网页的 AI skill（Claude Code、Codex、Gemini CLI，Edge WebView2） | [SAFE](https://agentskillshub.top/skill/Krocean/PPHTML-BD/) |
| [kgraph57/mckinsey-style-visualization-skill](https://github.com/kgraph57/mckinsey-style-visualization-skill) | 215 | 将杂乱笔记转为战略咨询视觉图，提供 SVG 示例和验证的 skill | [SAFE](https://agentskillshub.top/skill/kgraph57/mckinsey-style-visualization-skill/) |
| [SenseTime-Copilot/raccoon-ppt-skill](https://github.com/SenseTime-Copilot/raccoon-ppt-skill) | 147 | 为 OpenClaw 提供远程 PPT 生成 skill，支持创建、续接任务、轮询和下载。 | [SAFE](https://agentskillshub.top/skill/SenseTime-Copilot/raccoon-ppt-skill/) |
| [kimsh-1/deck-factory](https://github.com/kimsh-1/deck-factory) | 88 | 一行意图 → 一份演示级深色编辑风 HTML 演示文稿。Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/kimsh-1/deck-factory/) |
| [wilingna/ai-ppt-toolkit](https://github.com/wilingna/ai-ppt-toolkit) | 58 | 三个工具，各司其职。使用 NotebookLM、Gemini 和 Gamma 的幻灯片工作流。 | [SAFE](https://agentskillshub.top/skill/wilingna/ai-ppt-toolkit/) |
| [abxxvrv/spacex-ppt-skill](https://github.com/abxxvrv/spacex-ppt-skill) | 33 | 用于生成 SpaceX 路演风格演示文稿的 AI skill，支持导出 PDF 和 PNG。 | [SAFE](https://agentskillshub.top/skill/abxxvrv/spacex-ppt-skill/) |
| [shenxiaofeng-pro/jiarui-svg-skills](https://github.com/shenxiaofeng-pro/jiarui-svg-skills) | 32 | 伽睿风格PPT图片制作技能包：生成含公司Logo、主色和清晰结构的SVG图片，可取消组合后编辑为PPT图片 | [SAFE](https://agentskillshub.top/skill/shenxiaofeng-pro/jiarui-svg-skills/) |
| [FW1201/visual-presentation-production](https://github.com/FW1201/visual-presentation-production) | 31 | 适用于 Codex 和 ChatGPT Work 的便携式 16:9 图片演示制作 skill | [SAFE](https://agentskillshub.top/skill/FW1201/visual-presentation-production/) |
| [floflo11/mbb-decks](https://github.com/floflo11/mbb-decks) | 23 | 适用于 Claude 的 MBB 风格咨询演示文稿 skill：行动标题式叙事、MECE 要点、公司徽标作项目符号、输出真实 .pptx 文件。 | [SAFE](https://agentskillshub.top/skill/floflo11/mbb-decks/) |
| [airoasting/slide](https://github.com/airoasting/slide) | 22 | 面向 AI agent 的 50 个 HTML 幻灯片模板和 50 个图表，使用 Claude Code、Codex 和可复用设计系统制作商业演示文稿。 | [SAFE](https://agentskillshub.top/skill/airoasting/slide/) |
| [NomiciAI/mbb-page-maker](https://github.com/NomiciAI/mbb-page-maker) | 11 | 使用静态 HTML/CSS/JS 创建咨询风格演示文稿的 AgentSkill。 | [SAFE](https://agentskillshub.top/skill/NomiciAI/mbb-page-maker/) |
| [GZPengyuyan/PengyuyanPPT](https://github.com/GZPengyuyan/PengyuyanPPT) | 9 | 生成高密度、可编辑、咨询风格 PowerPoint 的 Codex Skill，支持 SCR 叙事、风格确认和 PPTX 质量检查 | [SAFE](https://agentskillshub.top/skill/GZPengyuyan/PengyuyanPPT/) |
| [a1271981054/human-craft-ppt](https://github.com/a1271981054/human-craft-ppt) | 9 | Principal Human Presentation Designer & Art Director Agent Skill (v3.1) — editable .pptx, anti-left-right monoculture (N1-N8), 10 visual styles + 26… | [SAFE](https://agentskillshub.top/skill/a1271981054/human-craft-ppt/) |
| [YuanMouJun/yuanmou-ppt-skill](https://github.com/YuanMouJun/yuanmou-ppt-skill) | 8 | AI生成PPT与图片/截图/PDF转可编辑PPTX skill，支持Trae/Qoder/OpenClaw/Claude Code/Codex/Cursor | [SAFE](https://agentskillshub.top/skill/YuanMouJun/yuanmou-ppt-skill/) |
| [hunkim/slide-skill](https://github.com/hunkim/slide-skill) | 7 | 让 Claude/Codex 制作易读幻灯片的 agent skill：每页一个要点、Death by PowerPoint 原则、发布前检查清单。无需密钥和… | [SAFE](https://agentskillshub.top/skill/hunkim/slide-skill/) |
| [marcusnelson/presentation-writing-claude-skill](https://github.com/marcusnelson/presentation-writing-claude-skill) | 7 | 用于撰写有说服力演示文稿的 Claude skill，将笔记、文档和数据转为逐页叙事大纲，适用于路演、董事会演示、主题演讲和销售会议，注重论证结构和故事叙述，… | [SAFE](https://agentskillshub.top/skill/marcusnelson/presentation-writing-claude-skill/) |
| [aboutai-lab/guoqi-report-ppt-skill](https://github.com/aboutai-lab/guoqi-report-ppt-skill) | 6 | 面向国央企、政企和数字化项目汇报材料的 image-first PPT 生产 Skill。 | [SAFE](https://agentskillshub.top/skill/aboutai-lab/guoqi-report-ppt-skill/) |
| [knorq-ai/pptx-mcp-server](https://github.com/knorq-ai/pptx-mcp-server) | 5 | 生成 PowerPoint 演示文稿的 MCP 服务器，支持 McKinsey、Deloitte、Neutral 主题 | [SAFE](https://agentskillshub.top/skill/knorq-ai/pptx-mcp-server/) |
| [xxxd666/special-achievement-report](https://github.com/xxxd666/special-achievement-report) | 5 | 让任何人都能做出咨询公司级的成果汇报 · 9 大方法论 · 一个 Claude 技能 Empower anyone to deliver consulting-grade presentation results · 9 methodologies · One Claude skill | [SAFE](https://agentskillshub.top/skill/xxxd666/special-achievement-report/) |

<a id="type-convert"></a>
## 📄 文档转 PPT

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/ppt-presentation/#type-convert)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/crazyykhllc-bit/CyberPPT"><img src="assets/previews/crazyykhllc-bit__CyberPPT.jpg" width="260" alt="crazyykhllc-bit/CyberPPT"></a><br><sub><a href="https://github.com/crazyykhllc-bit/CyberPPT">crazyykhllc-bit/CyberPPT</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Faust-Donf/beamer-academic"><img src="assets/previews/Faust-Donf__beamer-academic.jpg" width="260" alt="Faust-Donf/beamer-academic"></a><br><sub><a href="https://github.com/Faust-Donf/beamer-academic">Faust-Donf/beamer-academic</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/helloo1568/slidemuse"><img src="assets/previews/helloo1568__slidemuse.jpg" width="260" alt="helloo1568/slidemuse"></a><br><sub><a href="https://github.com/helloo1568/slidemuse">helloo1568/slidemuse</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 88.0k | AI 将文档或主题生成 PowerPoint 演示文稿，支持原生形状、转场、动画、按需数据图表与表格、备注转音频旁白及自定义 .pptx 模板。Hugo He | [SAFE](https://agentskillshub.top/skill/hugohe3/ppt-master/) |
| [op7418/NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | 3.5k | NanoBanana PPT Skills：用 AI 生成 PPT 图片和视频，支持转场和交互式播放 | [CAUTION](https://agentskillshub.top/skill/op7418/NanoBanana-PPT-Skills/) |
| [crazyykhllc-bit/CyberPPT](https://github.com/crazyykhllc-bit/CyberPPT) | 2.0k | 生成高密度、可编辑咨询风格 PowerPoint 的 Codex Skill，支持 SCR 叙事、风格确认和 PPTX 质量检查。 | [SAFE](https://agentskillshub.top/skill/crazyykhllc-bit/CyberPPT/) |
| [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | 2.0k | Claude skill：学术演示文稿制作，规范行动标题、论证、图表和引用，强调沟通优先；支持 Anthropic 内置 PPTX skill。 | [SAFE](https://agentskillshub.top/skill/Gabberflast/academic-pptx-skill/) |
| [irenerachel/visual-style-ppt-skill](https://github.com/irenerachel/visual-style-ppt-skill) | 407 | 【Skill】视觉风格 PPT 生成工作流 | [SAFE](https://agentskillshub.top/skill/irenerachel/visual-style-ppt-skill/) |
| [Noi1r/beamer-skill](https://github.com/Noi1r/beamer-skill) | 399 | 用于创建、编译、审阅和完善学术 Beamer LaTeX 演示文稿的 Claude Code skill，涵盖质量评分、教学审阅和 TikZ 检查等流程。 | [SAFE](https://agentskillshub.top/skill/Noi1r/beamer-skill/) |
| [M1n-n9/academic-ppt-master](https://github.com/M1n-n9/academic-ppt-master) | 389 | 将论文转换为可编辑的学术 PPTX 演示文稿 | [SAFE](https://agentskillshub.top/skill/M1n-n9/academic-ppt-master/) |
| [Faust-Donf/beamer-academic](https://github.com/Faust-Donf/beamer-academic) | 366 | 根据论文生成学术答辩PPT，Claude Code & Codex Skill | [SAFE](https://agentskillshub.top/skill/Faust-Donf/beamer-academic/) |
| [helloo1568/slidemuse](https://github.com/helloo1568/slidemuse) | 350 | 视觉优先的 AI PPT skill，支持4套风格，生成可编辑 PPTX，适用于竞赛、汇报、答辩、路演和课程展示 | [SAFE](https://agentskillshub.top/skill/helloo1568/slidemuse/) |
| [Rimagination/easyslides](https://github.com/Rimagination/easyslides) | 267 | 将论文 PDF 转成可编辑的组会 PPT、文献汇报或答辩 PPTX 幻灯片，保留原图和出处的 Agent skill。 | [SAFE](https://agentskillshub.top/skill/Rimagination/easyslides/) |
| [vigorX777/ppt-svg-generator](https://github.com/vigorX777/ppt-svg-generator) | 264 | ppt-svg-generator 是一个 skill，可将 Markdown 转为 PPT 或 PDF，支持预设风格。 | [SAFE](https://agentskillshub.top/skill/vigorX777/ppt-svg-generator/) |
| [fangyuanopus/literature-report-ppt-builder](https://github.com/fangyuanopus/literature-report-ppt-builder) | 129 | 用于生成学术文献报告 PPT 的开源 Codex skill | [SAFE](https://agentskillshub.top/skill/fangyuanopus/literature-report-ppt-builder/) |
| [deathcats4/scholar-ppt-cn](https://github.com/deathcats4/scholar-ppt-cn) | 75 | Codex / ChatGPT 的 AI 学术 PPT 工作流 skill：将论文转为可编辑 PowerPoint，生成规划表、mockup 系列和 PPTX | [SAFE](https://agentskillshub.top/skill/deathcats4/scholar-ppt-cn/) |
| [hanlulong/econ-slides-skill](https://github.com/hanlulong/econ-slides-skill) | 41 | 将经济学论文转为 Beamer 演示文稿，配定时讲稿，含会议、求职市场和讨论人幻灯片。适用于 Claude Code 和 Codex 的 Agent Skil… | [SAFE](https://agentskillshub.top/skill/hanlulong/econ-slides-skill/) |
| [joeseesun/qiaomu-ppt](https://github.com/joeseesun/qiaomu-ppt) | 38 | 中文优先的演示文稿工作流：将 URL/PDF/NotebookLM/HTML Deck 转为可编辑、可验证的 PPT | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-ppt/) |
| [wendaokeliu-sys/ppt-builder](https://github.com/wendaokeliu-sys/ppt-builder) | 28 | 用 DeepSeek 将方案、报告、手册生成可编辑 PPT 的 skill | [SAFE](https://agentskillshub.top/skill/wendaokeliu-sys/ppt-builder/) |
| [smallSheep123/paper-skills](https://github.com/smallSheep123/paper-skills) | 26 | 学术组会汇报 PPT 的 agent skills | [SAFE](https://agentskillshub.top/skill/smallSheep123/paper-skills/) |
| [codezzzsleep/research-ppt-skill](https://github.com/codezzzsleep/research-ppt-skill) | 22 | 研究组风格中文学术汇报PPT Skill（Agent Skill）：论文精读、文献/组会汇报与综述，生成.pptx，含排版库和渲染检查 | [SAFE](https://agentskillshub.top/skill/codezzzsleep/research-ppt-skill/) |
| [icgma/slide-skill](https://github.com/icgma/slide-skill) | 21 | 以 SVG 为先的幻灯片生成工具包，支持智能内容规划和领域专用布局 | [SAFE](https://agentskillshub.top/skill/icgma/slide-skill/) |
| [realihang/academic-ppt-skill](https://github.com/realihang/academic-ppt-skill) | 16 | 学术 PPT：适用于 Codex 的原生 PowerPoint 模板、可编辑版式库、以证据为导向的学术演示文稿和演讲者备注。 | [SAFE](https://agentskillshub.top/skill/realihang/academic-ppt-skill/) |
| [SHALINS428/Academic-PPT-Skill](https://github.com/SHALINS428/Academic-PPT-Skill) | 14 | 开源 skill：将论文材料整理为严谨、可编辑的学术答辩 PPT，支持规划、验证和基于来源生成幻灯片。 | [SAFE](https://agentskillshub.top/skill/SHALINS428/Academic-PPT-Skill/) |
| [luqiyuan630/campus-ppt-skills](https://github.com/luqiyuan630/campus-ppt-skills) | 14 | 适配大学各场景的 PPT-skills，含四个独立 Codex 技能，覆盖科研组会、国际会议、竞赛答辩与评优，附中文指南及版式预览。 | [SAFE](https://agentskillshub.top/skill/luqiyuan630/campus-ppt-skills/) |
| [wp-a/paper2ppt](https://github.com/wp-a/paper2ppt) | 14 | 将学术论文转换为可编辑、可追溯的中文 PPTX，兼容 Codex 和 Claude Code。 | [SAFE](https://agentskillshub.top/skill/wp-a/paper2ppt/) |
| [SkillMelody/PPT-Smith](https://github.com/SkillMelody/PPT-Smith) | 13 | MeowClaw PPT Smith — 与模型无关的演示文稿编译器 skill | [SAFE](https://agentskillshub.top/skill/SkillMelody/PPT-Smith/) |
| [andre5wwwww/scientific-research-ppt](https://github.com/andre5wwwww/scientific-research-ppt) | 13 | 一个 Codex skill，用于根据论文生成信息密集且可编辑的学术演示文稿，含中英文 PowerPoint 示例。 | [SAFE](https://agentskillshub.top/skill/andre5wwwww/scientific-research-ppt/) |
| [DAIBird-0/pdf2ppt_skill](https://github.com/DAIBird-0/pdf2ppt_skill) | 12 | pdf2ppt_skill：将论文 PDF 制作为可编辑组会 PPT 的 Codex Skill，先确认方案，再输出 PPT、讲稿和预览。 | [SAFE](https://agentskillshub.top/skill/DAIBird-0/pdf2ppt_skill/) |
| [moyoo0/paper-to-latex-ppt](https://github.com/moyoo0/paper-to-latex-ppt) | 12 | 输入论文，输出适合组会汇报并附讲稿的PPT。 | [CAUTION](https://agentskillshub.top/skill/moyoo0/paper-to-latex-ppt/) |
| [doudou1337/deckset-claude-skill](https://github.com/doudou1337/deckset-claude-skill) | 11 | 用于用 Markdown 创建 Deckset 演示文稿的 Claude Code skill，含 29 个文档、3 个示例演示文稿和自动抓取器。 | [SAFE](https://agentskillshub.top/skill/doudou1337/deckset-claude-skill/) |
| [zl190/md-slides](https://github.com/zl190/md-slides) | 11 | 用于将 MD 转为 Slides 的 Claude Code skill | [CAUTION](https://agentskillshub.top/skill/zl190/md-slides/) |
| [FA-T-T/codex-skill-academic-slides](https://github.com/FA-T-T/codex-skill-academic-slides) | 10 | 使用 GPT Image 2 制作学术幻灯片、海报、校样和架构图的 Codex skill | [SAFE](https://agentskillshub.top/skill/FA-T-T/codex-skill-academic-slides/) |
| [Kianzzz/zhouxing-ip-ppt](https://github.com/Kianzzz/zhouxing-ip-ppt) | 9 | 角色参与内容表达的可编辑飞书 PPT Skill，含默认插画、自定义 IP、样机截图与关联排版，附实际样页。 | [SAFE](https://agentskillshub.top/skill/Kianzzz/zhouxing-ip-ppt/) |
| [ficooooo/Paper2ScholarSlides](https://github.com/ficooooo/Paper2ScholarSlides) | 9 | 面向学术综述的PPT生成skill，将初稿、论文资料和模板转为结构严谨、引用清晰、图表公式可解释并经导出校验的汇报稿。 | [SAFE](https://agentskillshub.top/skill/ficooooo/Paper2ScholarSlides/) |
| [yigengjiang/paper-to-slides](https://github.com/yigengjiang/paper-to-slides) | 9 | 将研究论文转为可编辑 Beamer 幻灯片的 agent skill，保留原图并添加计时演讲稿。 | [SAFE](https://agentskillshub.top/skill/yigengjiang/paper-to-slides/) |
| [sujunmin/agy-ppt](https://github.com/sujunmin/agy-ppt) | 7 | Turn reports into PowerPoint decks without the AI-slop look. An agent skill purpose-built for the Antigravity + Kiro + Codex pipeline — GPT-image ren… | [SAFE](https://agentskillshub.top/skill/sujunmin/agy-ppt/) |
| [MaximeRumpler/Make_PPTX](https://github.com/MaximeRumpler/Make_PPTX) | 6 | Make PPTX：笔记转PowerPoint；Make Clean PPTX版式、Make Style PPTX外观、Make Colors PPTX配色，… | [SAFE](https://agentskillshub.top/skill/MaximeRumpler/Make_PPTX/) |
| [Skywalkerjieee/paper-sharing-ppt](https://github.com/Skywalkerjieee/paper-sharing-ppt) | 6 | 用于制作组会论文分享 PPT 的 skill | [SAFE](https://agentskillshub.top/skill/Skywalkerjieee/paper-sharing-ppt/) |
| [demoolight/academic-image-ppt](https://github.com/demoolight/academic-image-ppt) | 6 | 用于生成学术图片型 PPT 的 Codex skill | [SAFE](https://agentskillshub.top/skill/demoolight/academic-image-ppt/) |
| [2654400439/Paper2Seminar](https://github.com/2654400439/Paper2Seminar) | 5 | 将研究论文转为完整、可编辑、适合研讨会的 PPTX 演示文稿的 Agent Skill | [SAFE](https://agentskillshub.top/skill/2654400439/Paper2Seminar/) |
| [2hbeta/PPT-skill-for-academia](https://github.com/2hbeta/PPT-skill-for-academia) | 5 | 学术报告制稿规则，将论文、手稿、实验数据或研究主题交给 Codex，即可制作可编辑的 PPTX 和逐页讲稿，无需安装工作台或另配 API。 | [SAFE](https://agentskillshub.top/skill/2hbeta/PPT-skill-for-academia/) |
| [MURMURE11118586/codex-xkppt-skill](https://github.com/MURMURE11118586/codex-xkppt-skill) | 5 | 面向 Codex 的 PPT 制作 skill，支持从主题、文档、PDF、Markdown 或 PPT 生成演示文稿，并提供模板、导出和 QA 检查。 | [SAFE](https://agentskillshub.top/skill/MURMURE11118586/codex-xkppt-skill/) |
| [jialiruo-png/economics-empirical-ppt-skill](https://github.com/jialiruo-png/economics-empirical-ppt-skill) | 5 | 经管、金融、实证论文 PPT 生成 Claude Code Skill，基于 PptxGenJS，支持有讲稿或无讲稿两种路径，交互式选择页数、字数与风格。 | [SAFE](https://agentskillshub.top/skill/jialiruo-png/economics-empirical-ppt-skill/) |

**安全评级**是 AgentSkillsHub 对仓库 README 和安装步骤的评级。*待评级*表示目录还没评到它。

预览图是各项目 README 里图片的缩小副本,只收录采用宽松许可证的项目,版权归原作者所有。来源和许可证见 [assets/previews/NOTICE.md](assets/previews/NOTICE.md)。如需移除请提 issue。

## 相关合集

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) —— 同样做法的视频 skill 合集。

## 推荐仓库

提一个 issue 附上 GitHub 链接。它会走和每个条目一样的评审;决定上不上榜的是上面的规则,不是星数。

---

机器可读版本:[`data/skills.json`](data/skills.json)。生成于 2027-01-01。
