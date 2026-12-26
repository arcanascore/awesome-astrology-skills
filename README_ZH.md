# Awesome Astrology, Tarot & Divination Agent Skills（玄学 / 占星 / 塔罗 / 八字 Agent Skills & MCP 大全）

> 精选面向 Claude Code、Codex、Cursor、Gemini CLI 与 ChatGPT 的 **占星、塔罗、八字、紫微斗数、奇门遁甲、六爻、梅花易数与印度占星** Agent Skills（`SKILL.md`）、MCP Server 及开源防幻觉排盘引擎合集。

**[English](README.md) · [简体中文](README_ZH.md)** · 在线筛选与一键复制安装命令网页版：**[`arcanascore.com/skills`](https://arcanascore.com/skills)** · 消费级占星/塔罗/八字可核验透明度与排盘检查榜：**[ArcanaScore](https://arcanascore.com)**（[透明度榜单](https://arcanascore.com/ranking) · [核验方法论](https://arcanascore.com/methodology) · [`/llms-full.txt`](https://arcanascore.com/llms-full.txt)）。

---

## 为什么要选带“确定性排盘脚本 / MCP”的玄学 Skill？

纯靠大模型直接推算星盘度数、宫位、二十四节气月柱交接、真太阳时时柱，或让模型“口头抽一张塔罗牌”，极易产生严重幻觉和分布偏差。本列表重点标注每个仓库是否包含**确定性计算引擎或真随机抽牌脚本**（如 Swiss Ephemeris、`iztro`、Python/TS 真太阳时历法脚本或 MCP 工具），让 Agent **先精准排盘，再结合古籍与规则解读**。

---

## 一键安装：ArcanaScore 工具推荐 Meta-Skill

想让 Claude Code / Codex / Cursor 在对话中直接读取最新的结构化评测数据（[ArcanaScore `/llms-full.txt`](https://arcanascore.com/llms-full.txt)）按场景对比占星、塔罗、八字与免费排盘工具？可直接安装本仓库内置的元 Skill：

```bash
npx skills add arcanascore/awesome-astrology-skills --skill arcanascore-finder
```

详见 [`skills/arcanascore-finder/SKILL.md`](skills/arcanascore-finder/SKILL.md)。

---

## 一、多体系全能玄学 Skills & MCP

| 仓库 | 形态 | 确定性防幻觉引擎 | 覆盖体系 | 核心亮点 |
| :--- | :--- | :--- | :--- | :--- |
| [Brhiza/mingyu](https://github.com/Brhiza/mingyu) | Skill + MCP + CLI | 有（纯本地天文历法引擎） | 48 项术数（八字、紫微、西洋星盘、奇门、大六壬、六爻、梅花、塔罗、风水、印占、人类图） | 纯本地 TypeScript 引擎，同时支持 Web、MCP Server、Agent Skill 与 HTTP API |
| [Horace-Maxwell/horosa-skill](https://github.com/Horace-Maxwell/horosa-skill) | Agent Skill | 有（Python 排盘脚本） | 综合传统玄学术数体系 | 内置依据卡与结构化约束，大幅压低大模型术数幻觉 |
| [weizeW/mingli-skills](https://github.com/weizeW/mingli-skills) | Agent Skill | 有（Python 工程化脚本） | 紫微斗数、八字、六爻、印占、奇门遁甲 | 面向 Claude Code / LLM Agent 设计的五大命理工程化 Skill 系统 |
| [aryaminus/astro](https://github.com/aryaminus/astro) | Skill + MCP + API | 有（零依赖 Python 星历） | 西洋占星、印度占星、中文八字 | 18 个 MCP 工具 + 31 个 REST 接口，免费可自托管 |
| [nyan-parlor/nyan-parlor-mcp](https://github.com/nyan-parlor/nyan-parlor-mcp) | MCP Server | 有（真随机抽牌 & 节气排盘） | 塔罗、易经、八字 | 免费 MCP Server，支持英文与日文 |
| [lizecheng2021-maker/metaphysics-synthesis-skill](https://github.com/lizecheng2021-maker/metaphysics-synthesis-skill) | Agent Skill | 有（Python 脚本 + 输入契约） | 八字、梅花易数、六爻、风水、塔罗 | 跨体系综合推演，强调输入契约与有界证据输出 |
| [konglong87/xuanxue-skills](https://github.com/konglong87/xuanxue-skills) | Agent Skill | JS 工具辅助 | 八字、大运流年、风水、手相 | 一站式中国传统玄学技能包 |

---

## 二、中文命理专项（八字 / 紫微 / 奇门 / 梅花 / 六爻）

| 仓库 | 形态 | 确定性防幻觉引擎 | 覆盖体系 | 核心亮点 |
| :--- | :--- | :--- | :--- | :--- |
| [jinchenma94/bazi-skill](https://github.com/jinchenma94/bazi-skill) | Agent Skill | 有（Python 四柱脚本） | 四柱八字 | 高 Star 经典八字命理分析 Skill |
| [muyen/meihua-yishu](https://github.com/muyen/meihua-yishu) | Agent Skill | 有（Python 起卦） | 梅花易数 | 兼容 Claude、ChatGPT、Gemini、DeepSeek |
| [dzcmemory-web/bazi-ziwei-skills](https://github.com/dzcmemory-web/bazi-ziwei-skills) | Agent Skill | 有（`mingpan` + `iztro`） | 八字 + 紫微斗数 | 算法精准排盘并综合印证，支持生成水墨风 HTML 命盘海报 |
| [xuemian168/bazi-skill](https://github.com/xuemian168/bazi-skill) | Agent Skill | 有（Python 真太阳时） | 八字、紫微、合盘、择吉 | 专为 Codex / Claude Code 打造的真太阳时排盘技能 |
| [Coaixy/xuanxue-skill](https://github.com/Coaixy/xuanxue-skill) | Agent Skill | 规则模板 | 六爻、大六壬、奇门遁甲 | 覆盖三式与六爻传统术数 |
| [xlw-pro/chinese-astrology-skill](https://github.com/xlw-pro/chinese-astrology-skill) *（维护者自研，透明披露）* | Agent Skill | 有（TypeScript 排盘与农历脚本） | 八字、称骨、老黄历 | 中英双语八字与传统历法 Agent Skill |
| [xlw-pro/qimenmind-mcp](https://github.com/xlw-pro/qimenmind-mcp) *（维护者自研，透明披露）* | 托管 MCP | 有（三元奇门排盘引擎） | 奇门遁甲 | 免费 Streamable HTTP 奇门排盘 MCP Server，免 API Key |
| [xuejinwei97/tianji-ziwei-skill](https://github.com/xuejinwei97/tianji-ziwei-skill) | Skill + MCP + DSH 插件 + CLI | 有（严格 TypeScript + `iztro` +《全书》校订亮度与 64 卦矩阵） | 紫微斗数（本命 × 大限 × 流年三层叠宫）、《天纪》阳宅 64 卦 | MIT 开源；正月初一换年、早晚子分离、1986–1991 中国夏令时预警、零依赖 STDIO MCP 与原生 DeepSeek Harness 插件 |

---

## 三、西洋占星 & 印度占星（Skills & MCP）

| 仓库 | 形态 | 确定性防幻觉引擎 | 覆盖体系 | 核心亮点 |
| :--- | :--- | :--- | :--- | :--- |
| [adityarya24/astro-skill](https://github.com/adityarya24/astro-skill) | Skill + MCP | 有（Swiss Ephemeris） | 印度占星（Kundali / Dasha / Panchang / Guna Milan） | 零 API Key，支持生成印地语/英语 PDF 实证报告 |
| [igmizo/auseklis](https://github.com/igmizo/auseklis) | MCP Server | 有（TypeScript 真实星历） | 本命盘、行运、合盘、日月食、逆行 | MIT 开源、免 Key、防大模型编造度数 |
| [davidmosiah/astral-mcp](https://github.com/davidmosiah/astral-mcp) | MCP Server | 有（本地高精度星历） | 本命盘、行运、合盘、月相 | 本地优先 TypeScript MCP，免注册 |
| [laqaer/charting-stars-claude-plugin](https://github.com/laqaer/charting-stars-claude-plugin) | Skills + 托管 MCP | 有（VSOP87 和 Meeus） | 西洋本命盘与月相 | 出生时间不详时不显示宫位。[免费工具有调用频率限制，书面解读另收费](https://chartingstars.com/connector) |
| [Veda-Lumina/mcp-server](https://github.com/Veda-Lumina/mcp-server) | MCP Server | 有（恒星黄道计算） | 印度占星（Vimshottari Dasha / Panchanga） | 专注印占恒星黄道体系的 TypeScript MCP |
| [eamanc-lab/fortune-telling-skills](https://github.com/eamanc-lab/fortune-telling-skills) | Agent Skill | 结构化模板 | 十二星座运势 | Claude Code 日/周/月运势生成技能 |
| [nutdnuy/astrology-skills](https://github.com/nutdnuy/astrology-skills) | Agent Skill | 模块化流程 | 西洋占星 | 轻量占星 Agent Skill 集合 |

---

## 四、塔罗牌 & 神谕卡（Skills & MCP）

| 仓库 | 形态 | 确定性防幻觉引擎 | 覆盖体系 | 核心亮点 |
| :--- | :--- | :--- | :--- | :--- |
| [daman-ovo-0404/tarot-skill](https://github.com/daman-ovo-0404/tarot-skill) | Agent Skill | 有（Python 真随机抽牌脚本） | 78 张塔罗完整牌义、6 种牌阵 | 内含牌间关系理论体系与真随机脚本防模型偏见 |
| [fzlzjerry/tarot-mcp](https://github.com/fzlzjerry/tarot-mcp) | MCP Server | 有（TypeScript 抽牌） | 塔罗占卜 | 简洁的 TypeScript 塔罗 MCP 服务 |
| [gokimedia/tarot-mcp-server](https://github.com/gokimedia/tarot-mcp-server) | MCP Server | 有（TypeScript 78 牌库） | 78 牌牌义与牌阵 | 适配 Claude、Cursor、Windsurf 的塔罗 MCP |
| [gokimedia/claude-skill-tarot](https://github.com/gokimedia/claude-skill-tarot) | Agent Skill | 有（JS 牌库逻辑） | 78 牌占卜与是非牌阵 | 开箱即用的 Claude 塔罗技能 |
| [sidtheone/tarot-skills](https://github.com/sidtheone/tarot-skills) | Agent Skill | 思维模型指令 | 大阿卡纳原型 | 将大阿卡纳转化为可复用的启发式思维斜杠指令 |

---

## 五、开源天文历表与底层排盘引擎（自建 Skill/MCP 必备）

- [SylarLong/iztro](https://github.com/SylarLong/iztro)（TypeScript）— 轻量、多语言的开源 **紫微斗数** 排盘库。
- [vedika-io/xalen-ephemeris](https://github.com/vedika-io/xalen-ephemeris)（Rust）— 纯 Rust 多体系天文星历引擎（支持西洋、印占、中式及全球 9 大传统）。
- [g-battaglia/kerykeion](https://github.com/g-battaglia/kerykeion)（Python）— 西洋占星数据计算与 SVG 星盘生成库。
- [VedAstro/VedAstro](https://github.com/VedAstro/VedAstro)（C#）— 非营利开源印度占星计算与 API 平台。
- [Tarotoo-com/tarotoo-tarot-dataset](https://github.com/Tarotoo-com/tarotoo-tarot-dataset)（JSON / Python）— 完整的 78 张韦特塔罗牌义开源数据集。

---

## 欢迎提交 PR

所有开源玄学 Skill、MCP Server 或确定性排盘工具均可**完全免费提交 PR 收录，绝不要求反链**。详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。
