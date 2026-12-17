# AI Round Table · AI多窗口同步消息

把同一个问题同时发给多个 AI 窗口，各家回答并排对比，再由裁判给出综合答案的网页。打开链接不用登录就能看到完整界面和虚构预览示例；用邮箱或手机验证码登录后，只看自己账号名下的问答记录，别人看不到你的，你也看不到别人的。

AI Round Table: send one question to multiple AI windows at once, compare their answers side by side, and let a referee model write the synthesized answer. Open the link without logging in to see the full interface with fictional preview samples; log in with an email or phone verification code to see only the Q&A records under your own account — others cannot see yours, and you cannot see theirs.

- 打开地址 | Open: https://melinda-mel.github.io/ai-round-table/
- 语言 | Language: 中文 / English

## 能做什么 | What it does

- 未登录：完整版界面 + 2 轮虚构预览示例（各家回答卡片、裁判综合、提问框、App 胶囊），点提问会提示先登录。| Logged out: full interface plus 2 fictional preview rounds (answer cards, referee summary, question box, app chips); asking prompts you to log in.
- 登录：支持邮箱或手机号 + 6 位验证码，国外也能用。| Login: email or phone with a 6-digit one-time code, works worldwide.
- 登录后：网页上提问会排进云端队列，由你电脑上的「AI多窗口同步消息」执行，结果自动同步回来；电脑没开时问题先等着。| After login: questions asked on the web are queued in the cloud and executed by the 「AI多窗口同步消息」 client on your own computer, then synced back automatically; if the computer is offline the question waits.

## 仓库结构 | Repository layout

- `index.html`：GitHub Pages 入口页，整页内嵌线上完整版（云端接口按域名校验跨域，所以登录与数据仍走云端域名；Safari / iOS 会自动整页跳转）。| `index.html`: GitHub Pages entry page that embeds the full online page (the cloud API checks the origin, so login and data still go through the cloud domain; Safari / iOS jumps to it directly).
- `page/`：当前线上完整版页面的源文件快照（`index.html` + `assets/icons/` 图标）。| `page/`: snapshot of the source files of the current full online page (`index.html` + `assets/icons/`).
