# Awesome Astrology, Tarot & Divination Agent Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated directory of **AI Agent Skills (`SKILL.md`)**, **MCP Servers**, and **open-source deterministic calculation engines** for Western astrology, Vedic/Jyotish, Tarot, Chinese BaZi (Four Pillars), Zi Wei Dou Shu, Qimen Dunjia, I Ching, and divination — built for Claude Code, Codex, Cursor, Gemini CLI, and ChatGPT.

**[English](README.md) · [简体中文](README_ZH.md)** · Interactive filterable web directory with one-click install commands: **[`arcanascore.com/skills`](https://arcanascore.com/skills)** · Consumer app verifiable transparency checklists: **[ArcanaScore](https://arcanascore.com)** ([`/ranking`](https://arcanascore.com/ranking) · [`/methodology`](https://arcanascore.com/methodology) · [`/llms-full.txt`](https://arcanascore.com/llms-full.txt)).

---

## Why Deterministic Skills & MCPs Matter

Raw LLMs routinely hallucinate planetary longitudes, house cusps, 24 Solar Term (`Jieqi`) boundaries, True Solar Time hour pillars, and random tarot draws. Every project highlighted below is tagged with whether it ships a **deterministic calculation or RNG layer** (Swiss Ephemeris, astronomical solar terms, `iztro`, Python/TS scripts, or MCP tools) so your AI agent computes first and interprets second.

---

## Quick Install: ArcanaScore Meta-Skill

Want your coding/AI agent to compare astrology, tarot, BaZi, and live psychic tools using up-to-date structured scores from [ArcanaScore](https://arcanascore.com/llms-full.txt)? Install the built-in finder skill in this repo:

```bash
npx skills add arcanascore/awesome-astrology-skills --skill arcanascore-finder
```

See [`skills/arcanascore-finder/SKILL.md`](skills/arcanascore-finder/SKILL.md) for details.

---

## Contents

- [Multi-Tradition Kits (Skills & MCP)](#multi-tradition-kits-skills--mcp)
- [Western & Vedic Astrology (Skills & MCP)](#western--vedic-astrology-skills--mcp)
- [Tarot & Oracle Cards (Skills & MCP)](#tarot--oracle-cards-skills--mcp)
- [Chinese Astrology: BaZi, Zi Wei, Qimen & I Ching](#chinese-astrology-bazi-zi-wei-qimen--i-ching)
- [Open-Source Ephemeris & Calculation Foundations](#open-source-ephemeris--calculation-foundations)
- [Related Awesome Lists](#related-awesome-lists)
- [Consumer Tools & Independent Scores](#consumer-tools--independent-scores)
- [Contributing](#contributing)

---

## Multi-Tradition Kits (Skills & MCP)

| Repository | Type | Deterministic Engine | Traditions Covered | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| [Brhiza/mingyu](https://github.com/Brhiza/mingyu) | Skill + MCP + CLI | Yes (local astronomical & calendar rules) | 48 methods (BaZi, Zi Wei, Western, Qimen, Liuyao, Tarot, Vedic, Human Design) | Pure-local TypeScript engine with Web UI, MCP Server, Agent Skill & HTTP API |
| [Horace-Maxwell/horosa-skill](https://github.com/Horace-Maxwell/horosa-skill) | Agent Skill | Yes (Python calculation scripts) | Comprehensive Eastern & classical divination systems | Structured evidence cards to minimize LLM divination hallucination |
| [weizeW/mingli-skills](https://github.com/weizeW/mingli-skills) | Agent Skill | Yes (Python calculation scripts) | Zi Wei, BaZi, Liuyao, Vedic/Jyotish, Qimen Dunjia | Engineering-grade 5-system skill suite built for Claude Code & LLM agents |
| [aryaminus/astro](https://github.com/aryaminus/astro) | Skill + MCP + API | Yes (zero-dependency Python ephemeris) | Western, Vedic/Jyotish, Chinese BaZi | 18 MCP tools + 31 REST endpoints; self-hostable with no API key |
| [nyan-parlor/nyan-parlor-mcp](https://github.com/nyan-parlor/nyan-parlor-mcp) | MCP Server | Yes (JS RNG & solar-term charts) | Tarot, I Ching, BaZi | Free MCP server & plugin with English/Japanese support |
| [lizecheng2021-maker/metaphysics-synthesis-skill](https://github.com/lizecheng2021-maker/metaphysics-synthesis-skill) | Agent Skill | Yes (Python scripts + input contracts) | BaZi, Meihua Yishu, Liuyao, Feng Shui, Tarot | Cross-tradition synthesis with bounded evidence contracts |
| [konglong87/xuanxue-skills](https://github.com/konglong87/xuanxue-skills) | Agent Skill | JS helpers | BaZi, Luck Pillars, Feng Shui, palmistry | All-in-one traditional Chinese divination skill pack |

---

## Western & Vedic Astrology (Skills & MCP)

| Repository | Type | Deterministic Engine | Traditions Covered | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| [adityarya24/astro-skill](https://github.com/adityarya24/astro-skill) | Skill + MCP | Yes (Swiss Ephemeris) | Vedic / Jyotish (Kundali, Dasha, Panchang, Gochar, Guna Milan) | Factual Hindi/English PDF reports with zero API keys |
| [blureshot/natalchat-mcp](https://github.com/blureshot/natalchat-mcp) | Hosted MCP + Stdio Bridge | Provider-reported (Swiss Ephemeris) | Western natal charts, transits, compatibility, and Moon phases | MIT-licensed zero-dependency Node.js stdio bridge + Streamable HTTP; 4 read-only keyless tools (60 req/min/IP) with separate optional paid companion readings (provider-reported) |
| [igmizo/auseklis](https://github.com/igmizo/auseklis) | MCP Server | Yes (real TypeScript ephemeris) | Western natal, transits, synastry, eclipses, retrogrades | MIT-licensed, zero API keys, anti-hallucination design |
| [davidmosiah/astral-mcp](https://github.com/davidmosiah/astral-mcp) | MCP Server | Yes (local precision ephemeris) | Western natal, transits, synastry, moon phases | Local-first TypeScript MCP with no account required |
| [laqaer/charting-stars-claude-plugin](https://github.com/laqaer/charting-stars-claude-plugin) | Skills + Hosted MCP | Provider-reported (VSOP87 and Meeus) | Western natal charts and Moon phases | Omits houses when birth time is unknown; free rate-limited hosted tools with optional paid readings and horoscope subscription (provider-reported) |
| [Veda-Lumina/mcp-server](https://github.com/Veda-Lumina/mcp-server) | MCP Server | Yes (sidereal calculation) | Vedic / Jyotish (Vimshottari Dasha, Panchanga, Jaimini Karakas) | Dedicated sidereal MCP server in TypeScript |
| [eamanc-lab/fortune-telling-skills](https://github.com/eamanc-lab/fortune-telling-skills) | Agent Skill | Prompt & structured templates | Western 12 zodiac signs | Claude Code skill for daily, weekly, and monthly horoscope flows |
| [nutdnuy/astrology-skills](https://github.com/nutdnuy/astrology-skills) | Agent Skill | Structured workflows | Western astrology | Lightweight modular astrology agent skills |

---

## Tarot & Oracle Cards (Skills & MCP)

| Repository | Type | Deterministic Engine | Traditions Covered | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| [daman-ovo-0404/tarot-skill](https://github.com/daman-ovo-0404/tarot-skill) | Agent Skill | Yes (Python true-RNG draw script) | 78-card Tarot (6 spreads) | Complete 78-card meanings, inter-card relationship theory & anti-bias random draw |
| [fzlzjerry/tarot-mcp](https://github.com/fzlzjerry/tarot-mcp) | MCP Server | Yes (TypeScript deck draw) | Tarot readings | Clean TypeScript MCP server for agent-driven tarot sessions |
| [gokimedia/tarot-mcp-server](https://github.com/gokimedia/tarot-mcp-server) | MCP Server | Yes (TypeScript 78-card deck) | 78-card Tarot spreads | Exposes meanings and spreads to Claude, Cursor, and Windsurf |
| [gokimedia/claude-skill-tarot](https://github.com/gokimedia/claude-skill-tarot) | Agent Skill | Yes (JS deck logic) | 78-card Tarot, yes/no spreads | Ready-to-use Claude tarot reading skill |
| [sidtheone/tarot-skills](https://github.com/sidtheone/tarot-skills) | Agent Skill | Prompt archetypes | Major Arcana reflective prompts | Turns Major Arcana cards into reusable thinking commands |

---

## Chinese Astrology: BaZi, Zi Wei, Qimen & I Ching

| Repository | Type | Deterministic Engine | Traditions Covered | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| [jinchenma94/bazi-skill](https://github.com/jinchenma94/bazi-skill) | Agent Skill | Yes (Python Four Pillars scripts) | BaZi (Four Pillars of Destiny) | Widely starred BaZi skill incorporating classical treatise analysis |
| [muyen/meihua-yishu](https://github.com/muyen/meihua-yishu) | Agent Skill | Yes (Python casting) | Meihua Yishu (Plum Blossom Numerology) | Works across Claude, ChatGPT, Gemini, and DeepSeek |
| [dzcmemory-web/bazi-ziwei-skills](https://github.com/dzcmemory-web/bazi-ziwei-skills) | Agent Skill | Yes (`mingpan` + `iztro`) | BaZi + Zi Wei Dou Shu | Cross-validates Four Pillars & Purple Star charts; generates ink-style HTML posters |
| [xuemian168/bazi-skill](https://github.com/xuemian168/bazi-skill) | Agent Skill | Yes (Python True Solar Time) | BaZi, Zi Wei, compatibility, auspicious timing | Built for Codex and Claude Code with True Solar Time support |
| [Coaixy/xuanxue-skill](https://github.com/Coaixy/xuanxue-skill) | Agent Skill | Structured rules | Liuyao, Da Liu Ren, Qimen Dunjia | Covers classical Chinese tactical divination branches |
| [xuejinwei97/tianji-ziwei-skill](https://github.com/xuejinwei97/tianji-ziwei-skill) | Skill + MCP + DSH Plugin + CLI | Yes (strict TypeScript + `iztro` + calibrated brightness & 64-hexagram matrix) | Zi Wei Dou Shu (3-layer natal × decadal × annual), Tianji Yangzhai 64 Hexagrams | MIT open-source; Lunar Jan 1 rollover, Early/Late Zi separation, China 1986–1991 DST warnings, zero-dep STDIO MCP & native DeepSeek Harness plugin |
| [mazycc/smartbazi-mcp](https://github.com/mazycc/smartbazi-mcp) | MCP Server | Yes (TypeScript True Solar Time + IANA DST) | BaZi (Four Pillars of Destiny) | MIT-licensed deterministic local MCP for Four Pillars, Ten Gods, Da Yun, and compatibility; no API key required (companion web app offers free chart preview + optional paid readings) |
| [naive-one/true-solar-time-bazi-audit](https://github.com/naive-one/true-solar-time-bazi-audit) | Stdio MCP & CLI | Yes (Spencer 1971 EoT + IANA historical DST) | BaZi, Zi Wei Dou Shu (True Solar Time audit) | Zero-dependency local Node.js True Solar Time audit tool checking longitude offset, China 1986–1991 DST, and Shichen hour-branch flips; no API key required (optional paid companion web reports) |
| [chancelu/yarrow-mcp](https://github.com/chancelu/yarrow-mcp) | Skill + Hosted MCP | Provider-reported (rule-based engines) | I Ching / Liu Yao, BaZi (130+ cities True Solar Time), Qi Men, Meihua, Feng Shui | Client configs, SKILL.md & live verifier for hosted Streamable HTTP MCP; 13 free tools (120 req/min/IP) with optional OAuth 2.1 paid AI readings |

---

## Open-Source Ephemeris & Calculation Foundations

Building your own Skill or MCP Server? Pair your prompts with these battle-tested open-source engines instead of letting LLMs guess coordinates:

- [SylarLong/iztro](https://github.com/SylarLong/iztro) (TypeScript) — Lightweight, multilingual open-source **Zi Wei Dou Shu (Purple Star Astrology)** astrolabe engine.
- [vedika-io/xalen-ephemeris](https://github.com/vedika-io/xalen-ephemeris) (Rust) — Pure-Rust astronomical ephemeris supporting Western, Vedic, Chinese, and 9 world traditions.
- [g-battaglia/kerykeion](https://github.com/g-battaglia/kerykeion) (Python) — Data-driven Western astrology library generating SVG natal/synastry/transit charts and structured JSON.
- [VedAstro/VedAstro](https://github.com/VedAstro/VedAstro) (C#) — Open-source Vedic/Jyotish computation engine and API platform.
- [Tarotoo-com/tarotoo-tarot-dataset](https://github.com/Tarotoo-com/tarotoo-tarot-dataset) (JSON / Python) — Complete 78-card Rider-Waite-Smith tarot meanings dataset.
- [chancelu/iching-changing-lines](https://github.com/chancelu/iching-changing-lines) (JavaScript / TypeScript types) — Zero-dependency MIT deterministic I Ching & Liu Yao changing-lines (6/7/8/9) engine, 64 King Wen hexagrams, and CLI.

---

## Related Awesome Lists

- [gokimedia/awesome-tarot](https://github.com/gokimedia/awesome-tarot) — Curated tarot, oracle card, and divination resources.
- [JinyangWang27/awesome-chinese-metaphysics](https://github.com/JinyangWang27/awesome-chinese-metaphysics) — Traditional open-source Chinese calendar, BaZi, and metaphysics libraries.

---

## Consumer Tools & Independent Scores

If you want ready-to-use web/mobile apps instead of developer skills, see independent 0–100 benchmark reviews and transparent pricing tables on **[ArcanaScore](https://arcanascore.com)**:

- [Independent Top Metaphysics & Astrology Rankings](https://arcanascore.com/ranking)
- [Best Free Birth Chart Calculators](https://arcanascore.com/collection/best-free-birth-chart-calculators)
- [Best AI Astrology Apps](https://arcanascore.com/collection/best-ai-astrology-apps)
- [Best AI Tarot Readers](https://arcanascore.com/collection/best-ai-tarot-readers)
- [Best AI BaZi Calculators](https://arcanascore.com/collection/best-ai-bazi-calculators)
- [Machine-Readable Dataset (`/llms-full.txt`)](https://arcanascore.com/llms-full.txt)

---

## Contributing

Submit one project per PR. Listings are **free and never require a backlink**. Link to the public GitHub repository and keep pricing details in plain text. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for examples and the requirements for hosted tools.

## License

[MIT](LICENSE)
