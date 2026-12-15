{"message":"Not Found","documentation_url":"https://docs.github.com/rest/repos/contents#get-repository-content","status":"404"}

## 分享（重要：静态托管没有原站后端）

底模自带的「分享链接」要 POST `/api/share`、「分享文件」要拉 `/offline.html`，这俩在 GitHub Pages 上都跑不通，已在本项目里接管：

- **「复制链接」**（原「分享链接」）：把当前的名字/祝福语/落款拼成 `?clean=1&to=…&msg=…&from=…` 复制到剪贴板。**链接里带不走照片**——对方看到的是页内嵌的样片。页面上自己传过照片时 toast 会提示改用「分享文件」。
- **「分享文件」**：把当前状态（IndexedDB 里的照片 + 音乐 + 祝福语 + 名字/落款 + clean）打包成一个单文件 HTML 下载；文件里的 `./assets/` 改成了绝对地址（指回本站），发微信/QQ 让对方用浏览器打开就能看到自己的照片。
- 想要「一个链接带照片发给任何人」需要能存数据的后端（Cloudflare Pages + KV / 自家 API）。有账号的话可以接。
