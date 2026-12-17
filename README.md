<p align="center">
  <img src="docs/logo.png" alt="AI Round Table 图标 · AI Round Table logo" width="180">
</p>

<h1 align="center">AI Round Table · AI多窗口同步消息</h1>

<p align="center"><b>一个问题，九家 AI 同时回答；一位裁判，通读全部给出综合答案。</b></p>
<p align="center"><b>One question, nine AIs answering at once; one referee reading them all for a synthesized answer.</b></p>

<p align="center">
  <a href="https://melinda-mel.github.io/ai-round-table/">在线体验 · Live demo</a> ·
  中文 / English ·
  无需登录即可预览 · Preview without login
</p>

---

## 它解决什么问题 | Why

同一个问题问不同的 AI，答案质量天差地别。逐个打开窗口、复制粘贴、来回对比，又慢又累。

AI Round Table 把这件事变成一次提问：问题同时发给 9 家 AI，回答并排排列；再由你自选的一位「裁判」通读全部回答，写出综合答案，并标明各家的共识、分歧和独有观点。你只需要看结论，需要时再翻原文。

Ask the same question to different AIs and the quality varies wildly. Opening each window, copy-pasting, and comparing by eye is slow and tiring. AI Round Table turns it into one question: nine AIs answer side by side, then a referee of your choice reads them all and writes one synthesized answer, marking consensus, disagreements, and each model's unique points.

## 界面预览 | Screenshots

<table>
  <tr>
    <td width="50%" align="center"><b>提问 + 裁判综合 | Ask & referee summary</b></td>
    <td width="50%" align="center"><b>各家回答对比 | Side-by-side answers</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshot-referee.png" alt="提问区、9 家 AI 胶囊与裁判综合卡" width="100%"></td>
    <td><img src="docs/screenshot-answers.png" alt="各家 AI 回答并排卡片" width="100%"></td>
  </tr>
</table>

## 功能 | Features

- **一次提问，9 家并排** — Codex、豆包、DeepSeek Harness、Claude、WorkBuddy、Antigravity、Muse、Grok、Grok Bot 同时作答，一眼看出谁说得更好。| **One question, 9 answers** — Codex, Doubao, DeepSeek Harness, Claude, WorkBuddy, Antigravity, Muse, Grok and Grok Bot answer side by side.
- **裁判综合** — 裁判通读全部回答，输出综合答案、差异小结、各家独有观点、分歧与共识。| **Referee summary** — synthesized answer, differences, unique points, disagreements and consensus.
- **裁判可自选** — 默认 DeepSeek Harness，可在下拉框换成其余任意一家（Grok Bot 为代理型，不当裁判），下一轮生效。| **Choose your referee** — defaults to DeepSeek Harness; switch anytime, effective next round.
- **追问与单家重试** — 对某一轮继续追问，或只让没答好的那家重跑，不用整轮重来。| **Follow-up & retry** — re-run just the one model that missed.
- **未登录先看** — 不开账号也能看完整界面和 2 轮虚构示例，提问时才提示登录。| **Browse first** — full UI and fictional samples without an account.
- **登录隔离** — 邮箱或手机号 + 6 位验证码，国外也能用；每人只看自己的记录。| **Private by login** — one-time code by email or phone; everyone sees only their own records.

## 怎么运作 | How it works

网页只是你看结果的地方，真正发消息的是你自己电脑上的 AI 客户端——用的是你已登录的订阅，不需要任何 API Key。

1. **网页提问** — 登录后的问题进入云端队列，电脑没开机就先排队。| **Web** — your question enters a cloud queue and waits if your computer is off.
2. **本机执行** — 你电脑上的客户端取走问题，操控 9 个 AI 窗口逐个发送、抓取回答。| **Local client** — drives the 9 AI windows on your own machine, using your own logged-in subscriptions. No API keys.
3. **同步回来** — 回答与裁判综合写回云端，网页自动刷新。| **Sync back** — answers and the referee summary appear automatically.

## 隐私 | Privacy

- 未登录为纯展示，示例问答全部虚构，不读写任何真实数据。| Logged out is display-only with fictional samples.
- 登录后以验证码识别账号，数据以行级权限隔离，互不可见。| Row-level access control keeps each account's data private.

## 仓库结构 | Repository layout

- `index.html` — GitHub Pages 入口，内嵌线上完整版（云端接口按域名校验跨域，登录与数据走云端域名；Safari / iOS 自动整页跳转）。
- `page/` — 线上完整版页面的源文件快照（`index.html` + `assets/icons/`）。
- `docs/` — 图标与界面截图。

## 近期改进 | Recent improvements

- 「新话题」立刻清空旧内容，不再等云端回传。
- 修复裁判卡重复标题、把提问原文当答案开头的问题。
- 修复裁判长文本丢字导致的超时与假死、豆包偶发发送失败。
- 手机端裁判卡不再横向溢出；补齐 favicon。

## License

MIT
