# 排错速查（macOS 27 / 微信 4.1.15）

## WeFlow 启动 0.1 秒后「环境异常」

日志：`~/Library/Application Support/WeFlow-Lite/logs/weflow-lite-diagnostics.jsonl`

```
startup_watch_handshake failed  code 176328143360449
→ LITE_RUNTIME_COMPONENT_REJECTED
```

- 1.7.0、1.6.0 都复现。不是密码、没登录或数据坏。
- 是 WeFlow 自己的运行时完整性检查。别为了它反复重装。
- 同类 issue：#1358、#1350、#1334、#1320。

## Vision OCR 报 `TextRecognition.CRImageReaderError.unknownError`

- 先确认终端有「屏幕录制」「辅助功能」。
- 如果你在沙箱/容器中跑：Vision 需要写 `~/Library/Caches` 的 e5rt 模型缓存，写不进去会直接报这个。
- 给完整文件访问/在普通终端里跑后，`.accurate` 就正常（本次 13 行全对）。
- `fast` 级能跑但中文错得很厉害；不要用它评估准确度。
- macOS 27 的 legacy `VNRecognizeTextRequest` 有已知异常；现代 API 是 `RecognizeTextRequest`（macOS 15+）。

## 读屏工具抓一半就停

- 「已到会话开头」是误判：原版只等约 6 秒。补丁把它改成最多 45 秒。
- 仍然卡在分块边界 → 手动往下一拨，再重新抓。
- 补丁后，从当前屏继续用 `WXEXPORT_FLEX_CURRENT=1`（允许重排后重新对位；接缝可能重复）。
- `WXEXPORT_IGNORE_CLICK_STOP=1` 关掉 3 连点急停（你误触鼠标会停）；仍可用 ⌃⌥⌘.。
- `_tmp/stitch_checkpoint.png` 是每 5 轮保存的进度图，中断后可 `--from-image` 解析。

## `codesign --verify -R '... leaf[subject.OU] = "5A4RE8SF68"'` 失败

App Store 版微信的证书是 `Apple Mac OS Application Signing`，没有 OU 字段。
用 `codesign -d -r - /Applications/WeChat.app` 看真实的 designated requirement；
`codesign -dvv` 的 TeamIdentifier 应仍为 `5A4RE8SF68`。补丁已处理。

## 临时副本 `open -n` 失败，报 Code 163

系统日志里找：

```
AMFI ... adhoc signed but contains restricted entitlements
AppleMobileFileIntegrityError Code=-424
NSPOSIXErrorDomain Code=163 Launchd job spawn failed
```

原因：ad-hoc 的临时签名还带着 App Store 团队身份 entitlement。
修法：重签前删除：

- `com.apple.application-identifier`
- `com.apple.developer.team-identifier`

保留 `com.apple.security.app-sandbox`、`application-groups`、`get-task-allow`、`disable-library-validation` 等 `com.apple.security.*`。补丁已处理。

## 临时副本登录后，LLDB 报 malloc / segmentation fault

- 两个上游的 LLDB 脚本都可能崩（macOS 27 的 LLDB + Python 问题）。
- 关键保命操作：**raw key 每发现一条就写盘**。本次用 rmqg 的 `lldb_capture.py` 拿到 21 条，lldb 在 2 分 20 秒崩掉，但 key 还在。
- 先 `wc -l rawkeys.txt`；直接跑 `match` 看能匹配多少。
- 若匹配不全：重新打开临时微信、再跑一次 capture，继续打开还没读过的聊天/库。

## `match` 输出 `no key yet for: favorite/favorite.db, third_app_icon/third_app_icon.db`

- 这两个是非聊天库（收藏、第三方图标）。聊天消息已经能导出。
- 想补：在采集窗口内打开「收藏」页面等；或者接受缺失。

## 为什么官方微信需要退出？

- 复制数据库和挂调试器前都应在没有写入时操作；并且 `prepare_copy` 检测到微信仍在运行时会直接报错，**不会主动 kill**，要先自己退出。
- 临时副本和官方微信不要同时登录同一个账号。完成后打开官方应用重新登录。

## 仍然必须做的事

- 跑 `python -m wxexport ... match` 后，再 `decrypt` / `export`。
- 用 `index.csv` 核对会话条数和起止时间。
- 查看 `wxexport-work/export/text/` 里有没有你的目标会话。
- 用完清理密钥、解密副本（见 privacy.md）。
