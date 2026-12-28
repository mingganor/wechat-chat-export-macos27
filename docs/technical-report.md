# 技术复盘：macOS 27 + 微信 4.1.15 的聊天文本导出

日期：2026-12-28。目标：只使用本人 Mac 上、本人账号的数据，把聊天文本导出，且**不修改官方微信应用、不关闭 SIP**。

---

## 尝试一：WeFlow（失败）

[WeFlow](https://github.com/hicccc77/WeFlow) 是中文社区里较常见的微信导出/年度报告应用。Release 同时有 macOS arm64 包。

- 下载了 v1.7.0 和 v1.6.0，解压到工作区，SHA-256 校验通过，`codesign --verify --deep --strict` 通过。
- 打开后 **约 0.1 秒就报「环境异常」**，`启动连接服务` 没有起来。
- 读 `~/Library/Application Support/WeFlow-Lite/logs/weflow-lite-diagnostics.jsonl`，关键记录：
  - `startup_watch_handshake` failed，duration 约 124 ms；
  - 错误码 `176328143360449` → 解出来是 `LITE_RUNTIME_COMPONENT_REJECTED`；
  - `backend.state = unavailable`，`protectionTripped = true`。
- 在仓库源码里查到：这是它自己的防篡改/运行时自检失败，不是聊天数据或登录问题。换 1.6.0、重启应用都复现。
- 上游同类 issue（当时可复现）：[#1358](https://github.com/hicccc77/WeFlow/issues/1358)、[#1350](https://github.com/hicccc77/WeFlow/issues/1350)、[#1334](https://github.com/hicccc77/WeFlow/issues/1334)、[#1320](https://github.com/hicccc77/WeFlow/issues/1320)。

**结论**：没继续。它在 macOS 27 上的运行时兼容问题不是用户能解决的。**不要反复重装浪费时间。**

---

## 尝试二：读屏 + 本地 OCR（可用，但太慢）

[shibanyu333/wechat-chat-export](https://github.com/shibanyu333/wechat-chat-export)：不读数据库，用 `CGWindowListCreateImage` 截取微信窗口、Quartz 滚动、macOS Vision OCR，把当前聊天整理成 Word / Markdown。

### 2.1 先遇到 OCR 失败

第一次跑，Vision 报：

```
TextRecognition.CRImageReaderError.unknownError
```

原因不是图片坏。macOS Vision 的准确识别模型会在 `~/Library/Caches` 写 e5rt 模型缓存。**当时的执行环境被文件沙箱限制，缓存写不进去**，所以准确级识别直接失败（`ImageRequestHandler.performRequests_error_` 返回 `unknownError`）。

把执行环境换成完整文件访问（普通终端/直接跑）后，`VNRecognizeTextRequest` 的 `.accurate` 立刻正常，13 行全识别。也试过自写 Swift 的现代 Vision `RecognizeTextRequest`（macOS 15+），同样受缓存权限影响。

> 正常终端用户：给终端「屏幕录制 + 辅助功能」权限即可；小工具自己也会检查。若在沙箱/容器里跑，请确认可写 `~/Library/Caches`。

### 2.2 滚动到顶判断错误

`engine.scroll_to_top` 在「连续 8 轮不动」后会等约 6 秒然后认定到顶。实测这会把「微信分块加载历史」误判成「已经到最早」：

- 第一次「成功」的导出只有当天下午的一小段；
- 手动往上拨一下，又出现更早一截消息；
- 继续滚还能看到几天前。

我把它改成：**画面不动后，最多等 45 秒，期间每 2 秒重试上滚；只有 45 秒内仍拉不出更早内容才认为到顶**。但它仍会频繁卡在「分块边界」，需要手动拨一下才能继续，于是又做了两个工具：

- 每 5 轮把拼接长图保存到 `_tmp/stitch_checkpoint.png`（中断也不丢）；
- 允许从当前屏幕继续（`WXEXPORT_FLEX_CURRENT=1`，`stitch_down(strict_current=False)`，允许重排后重新对位，接缝可能重复）；
- 用环境变量关掉「连点鼠标 3 下急停」（`WXEXPORT_IGNORE_CLICK_STOP=1`，仍保留 ⌃⌥⌘+. 急停）；
- 关闭输出后自动打开 Finder（`WXEXPORT_NO_OPEN=1`）。

这些改进在 `patches/wechat-chat-export-session.patch`。

### 2.3 为什么放弃

- 对一个持续数月的聊天，初始 **500 屏只回到约一周前**，还没到顶。
- 每隔一段就被分块加载/重排卡住，需要手动触发下一块。
- 接缝重复已经在导出里出现（同一条消息出现两次）。
- 首次 `from-top` 的 500 屏上限到了以后仍不是顶；改成 1000+ 屏需要很久。

它适合应急/少量聊天，不适合完整历史。

---

## 尝试三：直接解密数据库（最终成功）

> 下文命令沿用 [repro-steps.md](repro-steps.md) 的变量约定：`WORK=$HOME/wechat-export-work`。

核心数据：微信本地数据在

```
~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files/<wxid>/db_storage
```

`db_storage` 里约 370 MB，整个账号目录约 6.6 GB。数据库是 SQLCipher 加密、每库独立密钥。微信 4.1.x 的 key 不存成文本，也不能靠旧的内存扫描拿到；但微信每次解数据库时会调用 CommonCrypto：

```
CCCryptorStatus CCCryptorCreate(CCOperation op, CCAlgorithm alg, CCOptions options,
                                const void *key, size_t keyLength,
                                const void *iv, CCCryptorRef *out);
```

arm64 下第 4 个参数 key 在 **x3**，第 5 个参数长度在 **x4**。当 `x4 == 32` 时，`x3` 指向的就是一份 32 字节 SQLCipher raw key。

### 3.1 准备临时微信副本（taoking/wechat-archive）

用 [taoking/wechat-archive](https://github.com/taoking/wechat-archive) 的 `prepare_copy`：复制一份 `WeChat.app` 到你的运行时目录，加 `get-task-allow` 和 `disable-library-validation` 后 ad-hoc 重签。**官方 `/Applications/WeChat.app` 保持原签名、原数据不动。**

它原本跑不通，有 2 个 macOS 27 / App Store 版专属问题（另外它的 LLDB 采集脚本也不稳定，见 3.2）：

#### A. 签名要求写法不兼容 App Store 版

workflow 里原本：

```python
run(["/usr/bin/codesign", "--verify", "-R",
     '=anchor apple generic and certificate leaf[subject.OU] = "5A4RE8SF68"', str(app)])
```

App Store 版微信的签名是 `Apple Mac OS Application Signing`，证书叶子上**没有 OU 字段**，这条要求一定失败。但实际 `/usr/bin/codesign -d -r - /Applications/WeChat.app` 的 designated requirement 是 Apple anchor + App Store 字段组成的，`codesign -dvv` 的 `TeamIdentifier=5A4RE8SF68` 也在。

修复：保留深度严格校验和 TeamIdentifier 检查，把旧的临时 requirement 换成读真实的 `codesign -d -r` 结果，只要求包含 `anchor apple generic`。TeamIdentifier 仍由 `codesign -dvv` 核对。

#### B. ad-hoc 签名带着受限 entitlement，macOS 27 拒绝启动

`prepare_copy` 保留原 entitlements（含 `com.apple.application-identifier`、`com.apple.developer.team-identifier`）再 ad-hoc 签名。`open -n` 返回 1，系统日志：

```
AMFI: ... is adhoc signed.
... not valid: AppleMobileFileIntegrityError Code=-424
"The file is adhoc signed but contains restricted entitlements"
...
Runningboardd ... NSPOSIXErrorDomain Code=163 "Unknown parameter: Launchd job spawn failed"
```

修复：写 entitlements plist 前删掉两个团队身份键：

```python
original.pop("com.apple.application-identifier", None)
original.pop("com.apple.developer.team-identifier", None)
```

保留 `com.apple.security.app-sandbox`、`com.apple.security.application-groups`、`get-task-allow`、`disable-library-validation` 等 `com.apple.security.*` 权限。**这一修完，`open -n` 返回 0，临时微信能启动。**

> 修改在同一个文件 `tools/wechat_keys/workflow.py` 的两处，见 `patches/taoking-wechat-archive-macos27.patch`。

### 3.2 抓密钥：taoking 自带 LLDB 脚本崩了

taoking 的 `capture_keys.py` 会同时断 `CCCryptorCreate`、`CCCryptorCreateWithMode`、`CCCryptorCreateFromData`、`CCCrypt`，workflow 每秒往 lldb 的 stdin 写一行 `script capture_keys.resume_breakpoint(lldb.debugger)`。

macOS 27 上它不稳定：

- 一次：`lldb(...) malloc: *** error for object ... pointer being freed was not allocated`；
- 后续重试：lldb 直接 segmentation fault；
- 因为没有先把密钥落盘，失败时什么都没留下。

### 3.3 改用 rmqg/wechat-mac-export 的事件循环脚本（成功）

[rmqg/wechat-mac-export](https://github.com/rmqg/wechat-mac-export) 的 `wxexport/lldb_capture.py` 更简单：

- 只断 `CCCryptorCreate`；
- 用自己的事件监听循环，而不是反复向 lldb Python 注入命令；
- 每发现一个 32 字节 key，**立即 append 到 `rawkeys.txt`**（每行 64 位 hex）；
- 用 `debugger.GetListener().WaitForEvent` 等事件，遇到 stop 后 `process.Continue()`。

在临时微信登录后：

```bash
cd "$WORK/wechat-mac-export"
TEMP_PID=$(pgrep -f 'manual-temp.app/Contents/MacOS/WeChat' | head -1)
RAW="$WORK/wxexport-work/rawkeys.txt"
/usr/bin/lldb --batch \
  -o "command script import $PWD/wxexport/lldb_capture.py" \
  -o "wxcapture $TEMP_PID 300 $RAW" \
  -o 'quit'
```

**实测**：lldb 跑到 2 分 20 秒左右又 segmentation fault（这次是另一处）；但**已经实时写下了 21 个 distinct keys**。所以核心经验：**候选 key 必须逐条落盘，不能只等采集结束再写。**

要让关键库的 key 出现，需要在采集窗口内打开相关聊天；每个库只有在微信真正解密数据库时才暴露它的 key。

### 3.4 匹配 → 解密 → 导出

```bash
cd "$WORK/wechat-mac-export"
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" match     # 21 raw keys -> 18 个库匹配成功
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" decrypt   # 18/18 成功
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" export    # text/*.txt + index.html + index.csv
```

第一次匹配的结果：

- 20 个加密库中 **18 个匹配成功**；
- 缺：`favorite/favorite.db`、`third_app_icon/third_app_icon.db`（**非聊天库**；如果只需要聊天记录可忽略）；
- 解密：`18 databases (0 failed)`；
- 导出了聊天文本 `text/*.txt` 与 `index.html` / `index.csv`。
- 样本规模只保留量级（数万条单聊）；这里不公开具体条数、时间与身份，避免可识别到当事人。

导出格式：`[YYYY-MM-DD HH:MM:SS] 发送者: 文本`；媒体显示成 `[图片]`、`[语音]`、`[动画表情]`、`[链接/文件]` 等占位符。`index.csv` 有 `name,type,count,first,last,file` 列，可当校验入口。

---

## 4. 可选：she-love-me 做二次统计

[863401402/she-love-me](https://github.com/863401402/she-love-me) 是 Agent Skill + Python 统计引擎。

```bash
cd she-love-me
python3 scripts/convert_markdown.py --input "$EXPORT_TXT" --my-name 我 \
  --contact "$CONTACT" --contact-id "$CONTACT_ID" --output-dir data/contacts
python3 scripts/stats_analyzer.py --input "$BUNDLE/messages.json" --output "$BUNDLE/stats.json"
python3 scripts/build_chat_history.py --input "$BUNDLE/messages.json" --output "$BUNDLE/chat_history.txt"
```

它在本次样本上给出了主动／被爱／冷淡指数、对称性、回复间隔、连续发言、通话次数等。
**这些是启发式分数，不是爱情概率，也不是心理诊断。**

一个必须注意的坑：窗口长度会显著影响分数。做时间窗口重算时，需要先过滤 `messages.json` 并去掉 `messages_digest` 字段（见 repro-steps 的脚本）。这里不列具体数值，也不对某段真实关系做定性判断。
另外，`cold_index` 只按词表统计，不能把分数直接当作关系结论；全期平均也会掩盖短期变化。

---

## 5. 未解决 / 仍存在的限制

- WeFlow 仍会在 macOS 27 报 `LITE_RUNTIME_COMPONENT_REJECTED`。
- LLDB 在 macOS 27 仍可能 segmentation fault；靠「逐条写盘 + 用已有 key 继续」规避。
- 未验证所有媒体类型的原文件恢复（我们只导出了文本占位）。
- 只测试了这一台 Apple Silicon macOS 27.0.1 + 微信 4.1.15；其他版本不保证。
- 别的盘/Windows/Linux/iCloud 未涉及。
- 第三方许可证与安全边界见 [privacy.md](privacy.md)、[THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) 与上游仓库。
