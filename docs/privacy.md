# 隐私、合规与发布前检查

## 适用边界

- 仅用于**你本人登录在本机上的账号**、你本人有权访问的数据。
- 不要用来读别人的账号、别人的手机备份或别人的数据库。
- 不要使用这些结果骚扰、跟踪、威胁、曝光或操控对方。
- 「本地处理」不等于「没有风险」：导出的文本、解密库和密钥都是最高敏感级别。
- 本项目与腾讯、Apple 无关联；使用可能违反微信服务条款并产生账号风险，不保证数据完整或一定能成功。

## 产物清单：哪些绝不能提交/上传

- `wxexport-work/rawkeys.txt` — 32 字节数据库 key，hex 文本
- `wxexport-work/keys.json` — 已归属的 key
- `wxexport-work/decrypted/` — 明文 SQLite
- `wxexport-work/xwechat_files/` — 原始聊天数据库与媒体（约 6–8 GB）
- `wxexport-work/export/text/*.txt`、`index.html`、`index.csv` — 聊天正文
- `wechat-archive/wechat/` — 临时微信副本、`wechat/runs/*/tools.log`、`wechat/snapshots/`、`wechat/keys/`
- 任何聊天截图（包括系统截图、OCR 长图、`.DS_Store`）

`this repo/.gitignore` 已预先列出常见目录；**它不能替代你的检查**。

## 临时副本的安全影响

- 未修改官方 `/Applications/WeChat.app`；没有关闭 SIP。
- `prepare_copy` 用 ad-hoc 签名复制了一份微信到临时目录，并添加 `get-task-allow` 和 `disable-library-validation` 以便附加调试器。
- 这份副本对同机其它进程更易调试；**任务结束就删掉**。
- 本轮还临时删了它从 App Store 继承的两个团队身份 entitlement（见 technical-report），这不是官方应用。
- 结束后：退出临时微信 → 打开 `/Applications/WeChat.app` → 正常登录官方应用。

## 发布前自查（建议真的跑）

```bash
# 1) 看工作区，只提交文档/补丁
git status --short

# 2) 不能出现数据、密钥或本机绝对路径（只查路径名）
git ls-files | grep -Ein 'wxid_|/Users/|chat-exports|wxexport-work|rawkeys|all_keys|\.db$|\.sqlite|\.png|\.jpg'

# 3a) 真实登录用户名不写死在文档里：运行时用 $(id -un) 查全仓
git grep -nF -- "$(id -un)" -- . || true
# 3b) 其它敏感形态（会命中本文件的示例字符串，故排除本文件）
git grep -nE 'wxid_|/Users/|[0-9a-f]{64}|rawkeys|手机号' -- . ':!docs/privacy.md' ':!patches/*' || true
git grep -nE '/Users/|wxid_' -- patches || true

# 4) 查提交作者/邮箱与 reflog（.gitignore 管不到这些）
git log --all --format='%h %an <%ae> | %cn <%ce>'

# 5) 看哪些敏感路径被忽略了（也应该没有已跟踪的）
git status --ignored --short | head -50
```

- 不要提交 `index.html` 或 `text/` 的样例；若要演示格式，手写虚构消息。
- 不要放二维码、聊天截图、个人头像、好友列表、联系电话。
- `patches/` 里只应有代码改动；本次生成已检查不含 `/Users/` 或 `wxid_`。
- 本次导出数据没有复制进本仓库。
- 如果之前用真实 Git 身份做过提交：**改写 author/committer**（或用干净目录重新 `git init` 再提交），然后
  `git reflog expire --expire=now --all && git gc --prune=now`，并复查 `git log --all` 与 unreachable objects。

## 上游许可证

- `taoking/wechat-archive` — 根目录 MIT；`tools/wechat_keys/` 下另有 Apache-2.0（其 Rust 内存扫描器部分，含 NOTICE）。本仓库对该 repo 的补丁只改 `tools/wechat_keys/workflow.py`；两份上游许可/NOTICE 收在 `third_party/taoking-wechat-archive/`，详见 `THIRD_PARTY_NOTICES.md`。
- `shibanyu333/wechat-chat-export` — MIT；补丁沿用其许可证，原文收在 `third_party/wechat-chat-export/LICENSE`。
- `rmqg/wechat-mac-export` — GPL-3.0-only；这里只链接、描述用法，**没有复制它的源码**。
- `863401402/she-love-me` — MIT；只链接。
- `hicccc77/WeFlow` — 其仓库声明 CC BY-NC-SA 4.0；这里只链接，不复制其代码。
- 本仓库原创文档/补丁：MIT（见根目录 `LICENSE`）；补丁为对上游的修改版（modified）。

## 最后

这份 repo 只负责把**别人的开源工具**在特定版本上的排障经验串起来。`patches/` 可以直接应用；上游若更新，可能不再适用。发布前读一遍本文件，别让自己或对方的聊天在不经意间被推到互联网上。
