<p align="center">
  <img src="docs/logo.png" alt="AI Round Table 图标 · AI Round Table logo" width="180">
</p>

<h1 align="center">AI Round Table · AI多窗口同步消息</h1>

把同一个问题同时发给 9 家 AI 窗口，各家回答并排对比，再由一位你自选的裁判通读全部回答、给出综合答案（默认 DeepSeek Harness）。打开链接不用登录就能看到完整界面和虚构预览示例；用邮箱或手机验证码登录后，只看自己账号名下的问答记录，别人看不到你的，你也看不到别人的。

AI Round Table: ask one question across 9 AI windows at once, compare their answers side by side, and let a referee of your choice read them all and write one synthesized answer (DeepSeek Harness by default). Open the link without logging in to see the full interface with fictional preview samples; log in with an email or phone verification code to see only the Q&A records under your own account — others cannot see yours, and you cannot see theirs.

- 打开地址 | Open: https://melinda-mel.github.io/ai-round-table/
- 语言 | Language: 中文 / English

## 界面预览 | Screenshots

一次提问，9 家回答并排，自选裁判给出综合答案与差异对比。| One question, 9 answers side by side, with a referee of your choice giving a summary and differences.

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

## 能做什么 | What it does

- **一次提问，9 家并排**：同一个问题同时发到 Codex、豆包、DeepSeek Harness、Claude、WorkBuddy、Antigravity、Muse、Grok、Grok Bot，回答左右排列，一眼看出谁说得更好。| **One question, 9 answers side by side**: send the same question to Codex, Doubao, DeepSeek Harness, Claude, WorkBuddy, Antigravity, Muse, Grok and Grok Bot; compare them in one view.
- **裁判综合**：由你选一位裁判通读全部回答，输出综合答案、差异小结、各家独有观点、分歧与共识。| **Referee summary**: pick a referee to read every answer and write the synthesized answer, differences, each model's unique points, disagreements and consensus.
- **裁判可自选**：裁判默认 DeepSeek Harness，也能在裁判下拉框里换成 Codex、豆包、Claude、WorkBuddy、Antigravity、Muse、Grok 中任意一家（Grok Bot 是代理型，不当裁判）；换裁判从下一轮生效。| **Choose your referee**: the referee defaults to DeepSeek Harness, but you can switch it in the dropdown to any of Codex, Doubao, Claude, WorkBuddy, Antigravity, Muse or Grok (Grok Bot is agent-type and can't referee); the change takes effect from the next round.
- **追问与重试**：对某一轮继续追问，或单独让没答好的那家重跑，不用整轮重来。| **Follow-up & retry**: ask a follow-up, or re-run just the one model that missed — no need to restart the whole round.
- **登录隔离**：邮箱或手机号 + 6 位验证码登录，国外也能用；每个人只看自己的记录。| **Private by login**: email or phone with a 6-digit one-time code, works worldwide; everyone sees only their own records.
- **未登录先看**：不开账号也能看到完整界面和 2 轮虚构问答示例，点提问时才提示登录。| **Browse first**: no account needed to see the full UI and 2 fictional preview rounds; login is only prompted when you ask.

## 怎么运作 | How it works

这套东西分三层，网页只是你看结果的地方，真正发消息的是你自己电脑上的 AI 客户端：

1. **网页提问** → 登录后的问题进入云端队列，电脑没开机就先排队等着。| **Web**: after login, your question enters a cloud queue; if your computer is off, it waits.
2. **本机客户端执行** → 你电脑上的「AI多窗口同步消息」定时取走队列里的问题，操控那 9 个 AI 窗口逐个发送、抓取回答。| **Local client**: the "AI multi-window sync" app on your computer picks up queued questions and drives the 9 AI windows to send and collect answers.
3. **结果同步回来** → 各家回答和裁判综合写回云端，网页自动刷新显示，不用手动刷。| **Sync back**: answers and the referee summary are written back to the cloud and the page updates automatically.

## 隐私 | Privacy

- 未登录是纯展示，示例问答是虚构的，不读也不写任何真实数据。| Logged out is display-only: samples are fictional and no real data is read or written.
- 登录后通过邮箱/手机验证码识别账号，每个账号的数据用行级权限隔开，别人看不到。| Login identifies you by a one-time code; row-level access control keeps each account's data separate and private.

## 仓库结构 | Repository layout

- `index.html`：GitHub Pages 入口页，整页内嵌线上完整版（云端接口按域名校验跨域，所以登录与数据仍走云端域名；Safari / iOS 会自动整页跳转）。| `index.html`: GitHub Pages entry page that embeds the full online page (the cloud API checks the origin, so login and data still go through the cloud domain; Safari / iOS jumps to it directly).
- `page/`：当前线上完整版页面的源文件快照（`index.html` + `assets/icons/` 图标），与本仓库发布时的线上版本一致。| `page/`: snapshot of the source files of the current full online page (`index.html` + `assets/icons/`), matching the live version at release time.

## 近期改进 | Recent improvements

- 点「新话题」后页面立刻清空旧内容，不再等待云端回传。| "New topic" now clears the page instantly instead of waiting for the cloud.
- 修复裁判卡重复出现「综合答案」标题、以及把提问原文当答案开头的问题。| Fixed duplicate "synthesized answer" headings and the referee echoing the question as its answer.
- 修复裁判长文本丢字导致的超时、假死，以及豆包消息偶发发送失败。| Fixed timeouts from lost characters in long referee prompts, frozen states, and occasional Doubao send failures.
- 手机端裁判卡不再横向溢出；补齐 favicon。| Fixed mobile horizontal overflow on the referee card and added a favicon.
