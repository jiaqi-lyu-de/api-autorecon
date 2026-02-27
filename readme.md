# web-scraper-analyst

> **[English](#english) | [简体中文](#simplified-chinese)**

---

<a name="english"></a>

# web-scraper-analyst (English)

An AI skill that reverse-engineers web pages and outputs a structured JSON spec your crawler can consume directly — no guesswork, no boilerplate.

---

## To-Do

- [ ] Token reduction: trim and compress DOM fragments before model injection
- [ ] User-selected areas: highlight a DOM region, auto-capture its structure and triggered network requests
- [ ] Few-shot prompt injection for high-frequency interface patterns
- [ ] Framework detection prior to extraction strategy selection
- [ ] Fine-tuning research: specialized model for interface pattern classification

---

## Origin Story

This project started from a simple hypothesis: **finding URL patterns and API rules behind websites should be a natural strength for AI.** LLMs are good at pattern recognition, deduction, and code generation — all exactly what reverse engineering needs.

But the first attempts failed badly.

The first attempt fed full-page HTML into the model. **Two problems emerged immediately:**

1. **Token overload** — full DOM context is massive. Costs skyrocket and context windows fill up fast.
2. **Disordered reasoning** — when given too much noise, the model's analysis became inconsistent. It would miss the right request, hallucinate endpoints, or give contradictory instructions across turns.

After testing many approaches — direct prompting, tool-assisted scraping, DOM analysis — the **API Architect skill prompt** became the highest success-rate method. It works by turning the user into a "remote sensor" inside the browser, relaying only the precise signals (URLs, payloads, cURL output) the AI needs to reason cleanly.

It works well. But it still requires human-in-the-loop at every phase. **The next goal is full automation.**

---

## What This Skill Does

the API Architect skill activates a structured 5-phase extraction workflow:

| Phase | Name | Goal |
|-------|------|------|
| I | Target Discovery | Find the XHR/Fetch request behind a UI action |
| II | Payload Analysis | Classify parameters as static, dynamic, or cryptographic |
| III | Token Traceability | Trace where auth tokens come from |
| IV | Minimal Viable Request | Strip headers to the minimum required set |
| V | Final Delivery | Output a JSON template + batch automation script |

The model acts as a commanding analyst. The user follows 3-bullet instructions per phase and pastes results back. The model deduces the API structure and delivers a working `fetch`-based script.

### Trigger phrases

- "Find the API behind this page"
- "Reverse engineer this site"
- "I want to extract data from [site] using fetch"

---

## Current Limitations

The skill works, but the human-in-the-loop requirement is the ceiling. Every phase asks the user to open DevTools, copy output, and paste it back. This is fine for power users — but it blocks full automation and limits scale.

Three root problems have been identified:

**1. Token consumption is too high**  
Feeding full page HTML or large DOM trees into the model is not feasible. The context bloats, costs rise, and reasoning quality degrades.

**2. Noisy signal in automatic mode**  
Without user guidance, AI cannot easily distinguish which network requests are relevant (data API) vs. irrelevant (ads, analytics, resource loads). This produces unreliable targeting.

**3. Inconsistent pattern recognition**  
General-purpose AI doesn't reliably classify common interface patterns.  Execution results vary across runs.

---

## Roadmap

These are the next steps toward a fully automated, human-free extraction pipeline. Each item requires feasibility testing.

---

### 🔲 Token Reduction Strategy

**Problem:** Token consumption is too high when AI processes page context. Full-page HTML is not feasible.

**Planned approach:** Avoid fetching the entire DOM. Instead, trim and compress only the necessary HTML fragments before feeding them to the model — keeping each context window within a reasonable, cost-effective range. Techniques include: targeting specific DOM subtrees, stripping scripts/styles, and compressing whitespace before injection.

---

### 🔲 User-Selected Areas

**Problem:** In automatic mode, AI cannot determine which part of the page the user actually cares about. Irrelevant requests (event tracking, ads, resource loads) create noise that hurts positioning accuracy.

**Planned approach:** Let the user highlight a region on the page. Once selected, the system automatically extracts the DOM structure of that highlighted element and intercepts any network requests triggered by interacting with it. Both the DOM snapshot and the captured requests are passed directly to the AI for analysis — no manual copy-pasting required at any step.

---

### 🔲 Pre-training / Few-shot Optimization

**Problem:** General AI's recognition of common interface acquisition patterns is unstable. The same site can produce different diagnoses across sessions.

**Planned approaches (multiple tracks):**

- **Few-shot prompt injection:** Build examples for high-frequency interface patterns and embed them directly into the skill prompt. The model applies known patterns at inference time, reducing hallucination and trial-and-error.
- **Framework detection first:** Before attempting extraction, have the AI identify the front-end/back-end framework (Next.js, Nuxt, React, Vue, etc.) and use that as a prior for which extraction strategy to apply.
- **Fine-tuning (research track):** Collect real reverse-engineering examples as training data. Fine-tune a small, specialized model specifically trained to classify interface patterns. *(Feasibility testing required — this is the most ambitious path.)*

---

## License

MIT

---

---

<a name="simplified-chinese"></a>

# web-scraper-analyst（简体中文）

一款 AI 技能插件，能对网页进行逆向工程，并输出结构化的 JSON 规范，供爬虫直接消费——无需猜测，无需样板代码。

---

## 待办事项

- [ ] 降低 Token 消耗：将 DOM 裁剪压缩后再注入模型
- [ ] 圈选即分析：高亮选中区域后自动提取 DOM 结构并捕获交互触发的网络请求
- [ ] 针对高频接口模式内置少样本示例
- [ ] 提取前先识别前后端框架，再选择对应策略
- [ ] 探索微调方向：训练专用小模型识别接口模式

---

## 为什么会有这个项目

这个项目来自一个直觉：**AI 天生就该擅长找规律——URL 结构、API 参数、请求逻辑，这些不就是模式识别吗？** 大语言模型会推理、会归纳、会写代码，而这些恰好也是逆向工程的核心。

结果一上来就碰壁了。

第一次尝试把完整页面的 HTML 直接扔给模型，马上遇到两个问题：

1. **Token 撑爆** —— 一整张页面的 DOM 塞进上下文，费用蹭蹭涨，窗口直接打满。
2. **推理跑偏** —— 噪声太多，模型容易抓错请求、捏造接口，或者前后说法自相矛盾。

后来试过很多路子——直接写提示词、工具辅助抓取、分析 DOM 结构——最终跑通的是 **API Architect 技能提示词**这套方案。它的核心思路很简单：把用户当成浏览器里的"眼线"，只把 AI 真正需要的信号（URL、请求体、cURL 输出）递过来，其余的一概不看。

这套方法能跑，但每一步都要人盯着操作。**下一步：把人从链路里彻底摘出去。**

---

## 工作原理



这个技能会启动一套五阶段的结构化提取流程：

| 阶段 | 名称 | 目标 |
|------|------|------|
| I | 锁定目标 | 找到某个页面操作背后真正的 XHR/Fetch 请求 |
| II | 拆解载荷 | 把请求参数分成静态、动态、加密三类 |
| III | Token 溯源 | 搞清楚鉴权 Token 从哪儿来 |
| IV | 剥到最简 | 把请求头砍到刚好能跑通 |
| V | 交付结果 | 输出 JSON 模板 + 批量跑的自动化脚本 |

模型全程主导，用户只需按每阶段的 3 条提示操作、把结果粘回来，模型就能推断出完整的 API 结构，最后给出一份能直接跑的 `fetch` 脚本。

### 唤醒关键词

- "帮我找这个页面背后的 API"
- "逆向分析这个网站"
- "我想用 fetch 抓 [某网站] 的数据"

---

## 现在的瓶颈

流程本身没问题，卡点在于"人工接力"这件事。每个阶段都要用户自己开 DevTools、复制输出、粘回来——老手用着还行，但做不到全自动，也没法规模化。

问题根源有三个：

**1. Token 烧得太多**  
把完整 HTML 或大段 DOM 丢进模型代价太高，上下文一膨胀，质量就掉。

**2. 自动模式里噪声太大**  
没有人指路，AI 很难从一堆网络请求里分清哪个是数据接口、哪个是埋点统计或广告加载，容易认错目标。

**3. 接口模式识别靠不住**  
通用模型对接口这些模式的识别时好时坏，同一个网站换个会话可能给出完全不同的结论。

---

## 下一步计划

目标是把人从整条链路里摘掉，做到全自动提取。以下每项都需要先验证可行性。

---

### 🔲 压缩上下文输入

**问题：** AI 处理完整页面时 Token 消耗太高，全量 HTML 行不通。

**方向：** 不抓整个 DOM，只切出必要的 HTML 片段再压缩后喂给模型——控住每次的上下文体量。具体手段包括：只取目标 DOM 子树、剥掉 script/style 标签、注入前折叠多余空白。

---

### 🔲 圈选即分析

**问题：** 自动模式下 AI 不知道用户在意页面哪一块，埋点、广告、资源加载的请求混进来就全乱了。

**方向：** 用户在页面上高亮选中某个区域后，系统自动提取该区域的 DOM 结构，同时监听用户与该区域交互后触发的网络请求——DOM 快照和捕获到的请求直接送给 AI 分析，全程不需要用户手动复制粘贴任何东西。

---

### 🔲 少样本 + 预训练优化

**问题：** 通用模型对接口模式的识别不稳，同一个站换次会话可能得出不同结论。

**几条路并行探索：**

- **内置少样本示例：** 把高频接口模式的例子直接写进技能提示词，让模型推理时有样可依，减少瞎猜和幻觉。
- **先判框架再动手：** 提取之前先让 AI 识别一下前后端框架（Next.js、Nuxt、React、Vue……），拿框架类型当先验，再选对应的提取策略。
- **微调专用小模型（长线研究）：** 收集真实逆向案例做训练数据，微调一个专门识别接口模式的小模型。*（最难啃的一块，需要先验证能不能做。）*

---

## 许可证

MIT