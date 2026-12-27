# Awesome HappyWan Prompts & 实战最佳实践（阿里万相 Wan 4.0 / Black Falcon）

[English](README.md) | **简体中文**

[![免费评分器](https://img.shields.io/badge/免费工具-0--100%20提示词评分器-E5481F?style=flat-square)](https://happywanprompt.com/zh/grader)
[![25套实测成片](https://img.shields.io/badge/实测库-25%20套带原声成片-0A84FF?style=flat-square)](https://tryhappywan.app/zh)
[![Agensi Agent Skill](https://img.shields.io/badge/免费%20Agent%20Skill-Agensi.io-D4FF00?style=flat-square&labelColor=050507)](https://www.agensi.io/skills/happywan-prompt-director-45s-70-ref-ai-video-architect)
[![结构化 JSON](https://img.shields.io/badge/JSON-prompts.json-16A34A?style=flat-square)](prompts.json)

面向 **阿里 HappyWan（万相 Wan 4.0 / 海外盲测代号 Black Falcon）** 的开源实战指南与提示词库：沉淀 **5 篇深度避坑与最佳实践手册**（原生音频符号语法、45 秒防漂移与道具路由、70 素材正反声明、4 模式互斥与 API 400 排错、480P→1080P 省钱工作流）、**25 套可复现 15s–45s 多镜头脚本**（[`prompts/`](prompts/) + [`prompts.json`](prompts.json)），以及免登录网页工具与 AI Agent Skill。

<table>
  <tr>
    <td align="center" width="33%">
      <a href="guides/04-manga-to-anime-45s-workflow.md">
        <img src="assets/manga-storyboard-split-demo.jpg" alt="黑白漫画转 45 秒热血作画动画上下分屏实测" width="100%" />
      </a><br />
      <sub><a href="guides/04-manga-to-anime-45s-workflow.md"><b>漫画分镜 → 45 秒热血作画</b></a> · <a href="https://tryhappywan.app/zh/use-cases/manga-to-anime-45s">看上下分屏实测 ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="prompts/bamboo-forest-wuxia-duel-45s.md">
        <img src="assets/bamboo-forest-wuxia-duel-45s.jpg" alt="竹林 45 秒写实武侠剑斗" width="100%" />
      </a><br />
      <sub><a href="prompts/bamboo-forest-wuxia-duel-45s.md"><b>竹林 45 秒写实武侠剑斗</b></a> · <a href="https://tryhappywan.app/zh/happywan-prompts/bamboo-forest-wuxia-duel-45s">带原声预览 ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="prompts/arcane-rain-brawl-45s.md">
        <img src="assets/arcane-rain-brawl-45s.jpg" alt="双城之战风格 45 秒雨桥格斗" width="100%" />
      </a><br />
      <sub><a href="prompts/arcane-rain-brawl-45s.md"><b>双城风 45 秒雨桥格斗</b></a> · <a href="https://tryhappywan.app/zh/happywan-prompts/arcane-rain-brawl-45s">带原声预览 ↗</a></sub>
    </td>
  </tr>
</table>

---

## 核心实战手册（`guides/`）

不是堆砌形容词，而是实测总结出的防翻车工程手册：

| 手册 | 核心解决什么问题 |
|---|---|
| **[01 · 原生音频、对白与画面文字语法](guides/01-audio-and-dialogue-syntax.md)** | `「台词」` / `{拟音}` / `「<喘息笑声>」` / `"屏幕文字"` 四套隐藏符号语法、防吞字语速红线（**英文 ≤ 5 词/秒，中文 ≤ 10 字/秒**）、方言锁音色与 `@Audio1` 踩点硬切。 |
| **[02 · 45 秒一致性、硬切时间点与道具路由](guides/02-45s-consistency-and-prop-routing.md)** | 6 段式导演脚本骨架、**每镜头只给 1 个主运镜**法则、用**道具路由（Prop Routing）**杜绝瓶子/道具后半段瞬移，以及用时间戳 `Edit` 局部修补不整段重抽。 |
| **[03 · 70 参考素材正反声明与 4 模式互斥避坑](guides/03-70-reference-manifest-and-pitfalls.md)** | 参考素材必须同时声明“用什么 + 忽略什么”、`References` / `Frames` / `Edit` / `Extend` 4 大模式互斥红线，以及 **480P 10s (`happywan-prime`) 打样 → 1080P 45s 出终版** 的省钱流水线。 |
| **[04 · 黑白漫画分镜 → 45 秒热血番作画完整工作流](guides/04-manga-to-anime-45s-workflow.md)** | 2 张彩色三视图锁色 + 12 张去气泡三格黑白分镜条、24 镜硬切、00:40 黑白 Impact Frame 冲击帧与日配原声完整蓝图。 |
| **[05 · HappyWan API HTTP 400 排错与参数避坑清单](guides/05-api-error-400-and-troubleshooting.md)** | 覆盖 DashScope / Higgsfield 接口 6 大高频 400 报错（传空数组 `[]`、`Frames`+`References` 冲突、参考视频总时长超 45s、Workspace 域名错、非直链媒体 URL）。 |

---

## 一分钟核心避坑速查

1. **四套原生声音/文字标记**：
   - `「台词」`：口播/对白（务必标注语种/方言与情绪，且控制语速 **中文 ≤ 10 字/秒、英文 ≤ 5 词/秒**）
   - `{音效}`：环境拟音/打击声（写在对应动作时间点上）
   - `「<呼吸/轻笑/叹气>」`：非台词人声
   - `"招牌/字幕"`：需要真实渲染进画面的文字
2. **四大模式互斥红线（避免 API 400 报错与浪费额度）**：
   - `Frames`（首尾帧 `first_frame_url` / `last_frame_url`）**严禁**与 `References`（70 全模态参考）在同一次请求混用；
   - `Extend`（续写模式）**只接收 1–10 段视频**，不要混塞额外参考图或音频；
   - `Edit`（局部编辑）单次算力高于全新生成，只在结构已稳的底片上按秒修局部瑕疵；
   - 千万别一上来就跑 `1080P · 45s`：先跑 **`480P · 10–15s`（推荐 `happywan-prime` 通道）** 验证角色锁脸和镜头节奏，跑通再拉满画质与时长。
3. **45 秒防漂移铁律**：
   - 至少安排 **2~4 个逻辑硬切点**，不要硬凹 45 秒纯固定机位一镜到底；
   - 每个分镜只放 **1 个主运镜**，同时用“道具路由”写清楚物品在第几秒在哪个位置。

---

## 免费配套工具（免登录即用）

| 工具 | 功能 | 直达入口 |
|---|---|---|
| **HappyWan 提示词评分与自动改写器** | 粘贴任意草稿 → 按 6 条防漂移规则打 0–100 分，内置 4 个 A 级 100 分真实标杆与一键三幕式重写 | [中文](https://happywanprompt.com/zh/grader) · [EN](https://happywanprompt.com/en/grader) · [日本語](https://happywanprompt.com/ja/grader) · [한국어](https://happywanprompt.com/ko/grader) |
| **实时提示词微调工作台** | 可视化替换主体、镜头、光影与防漂移约束，实时查看 diff 并导出 JSON | [happywanprompt.com/zh](https://happywanprompt.com/zh) |
| **AI Agent Skill（Agensi 四技能矩阵）** | 一键装进 Claude Code（Opus 5.6）/ Cursor / Codex：2 个免费全能导演 + 2 个垂直付费包（漫改 45s & 竖屏真人短剧口型导演） | [HappyWan v2.0（免费）](https://www.agensi.io/skills/happywan-prompt-director-45s-70-ref-ai-video-architect) · [Seedance 2.5/2.6 v2.0（免费）](https://www.agensi.io/skills/seedance-2-5-2-6-prompt-director-4k-multi-shot-architect) · [漫改 45s 导演包（$2）](https://www.agensi.io/skills/manga-to-anime-45s-director-storyboard-impact-frames) · [真人短剧口型导演（$3）](https://www.agensi.io/skills/short-drama-dialogue-45s-director-vertical-ai-cinema) |
| **25 套带原声实测成片库 & 成本计算器** | 悬停即播 25 条真实 15s–45s 带原声成片，支持关键词检索、`15s/30s/45s` 筛选及 480P/720P/1080P 费用测算 | [tryhappywan.app/zh](https://tryhappywan.app/zh) · [价格计算器](https://tryhappywan.app/zh/happywan-pricing) |
| **热门专题与海外免国内手机接入指南** | 漫画转 45 秒动画实测、`happywan-prime` vs 标准版对比、海外无国内手机号实操路径 | [漫画转动画](https://tryhappywan.app/zh/use-cases/manga-to-anime-45s) · [Prime 对比](https://tryhappywan.app/zh/use-cases/happywan-prime-vs-standard) · [海外使用指南](https://tryhappywan.app/zh/use-cases/use-happywan-outside-china) |

---

## 25 套结构化提示词脚本（本地 Markdown + JSON）

全部 25 套多镜头脚本均已拆分为独立 Markdown 文件存放在 [`prompts/`](prompts/) 目录，并汇总为机器可读的 [`prompts.json`](prompts.json)（方便脚本或 AI Agent 直接拉取）。完整分类目录见英文主页 [README.md](README.md#25-structured-happywan-prompts-with-native-ai-audio)，或直接在 [TryHappyWan.app 中文站](https://tryhappywan.app/zh) 按画面悬停试看并开启原声。

---

## 欢迎投稿与共建

如果你在实测 HappyWan（万相 4.0）时发现了新的避坑点、方言口型技巧、V2V 风格切换玩法或高分 45 秒模板，欢迎阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 提交 PR 或 Issue！

## 开源协议

[CC0 1.0 Universal](LICENSE) — 自由复制、二次创作与分享。
