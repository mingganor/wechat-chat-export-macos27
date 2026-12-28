# 复现步骤（macOS 27 / 微信 4.1.15）

下面的流程在 2026-12-28 实测通过。把路径换成你自己的。**不要提交 `wxexport-work` 目录。**

```bash
ROOT=/path/to/this/repo                    # 本仓库
WORK=$HOME/wechat-export-work               # 临时工作区，含敏感数据，别放公共目录
```

## 0. 前置条件

- **Apple Silicon（arm64）** + macOS 15+（本次 macOS 27.0.1）。x3/x4 寄存器读法不适用于 Intel。
- Python 3.9+（推荐 Homebrew Python 3.11+；本次用了 3.9.6 和 3.14.7）和 `git`
- 能访问 GitHub / PyPI / crates.io（git clone、pip、cargo 构建）
- 微信已在本机登录过，知道账号目录（`~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files/<wxid>/db_storage`）
- 完整 Xcode（不是只装 Command Line Tools），并确认可用：
  ```bash
  export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
  "$DEVELOPER_DIR/usr/bin/xcodebuild" -version
  ```
- Homebrew 依赖：
  ```bash
  brew install sqlcipher zstd rust
  ```
- 全程**不需要** `sudo`，**不要**给官方 `/Applications/WeChat.app` 重签。
- 若终端读取容器/数据库被拒：给终端「完全磁盘访问」权限。
- 本方案**不需要关闭 SIP**。`wechat-mac-export` 上游要求关 SIP，是因为它重签官方微信；本方案用 taoking 的临时副本（带 `get-task-allow`）让 LLDB 可以附加。

## 1. 拉两个上游仓库并打补丁

```bash
mkdir -p "$WORK" && cd "$WORK"
git clone https://github.com/taoking/wechat-archive.git
git -C wechat-archive checkout bea1322a0f05
git -C wechat-archive apply "$ROOT/patches/taoking-wechat-archive-macos27.patch"

git clone https://github.com/rmqg/wechat-mac-export.git
git -C wechat-mac-export checkout e9d2a214dda5
cd wechat-mac-export && python3 -m venv .venv \
  && .venv/bin/pip install -r requirements.txt
```

补丁做两件事：

1. `taoking/wechat-archive`：App Store 版微信签名检查兼容 + 去掉 ad-hoc 签名里的两个受限 team entitlement；
2. `wechat-chat-export`（可选，见文末）：读屏 OCR 路线的超时/checkpoint 等改进。

## 2. 退出微信，克隆数据库（APFS clone）

完全退出微信（`⌘Q`），然后：

```bash
cd "$WORK/wechat-mac-export"
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" copy
```

它会把 `~/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files`
用 `cp -Rc`（APFS clone，几乎不占额外空间）复制到 `$WORK/wxexport-work/xwechat_files`。

## 3. 准备可以调试的临时微信副本

```bash
cd "$WORK/wechat-archive"
python3 - <<'PY'
from pathlib import Path
import sys
sys.path.insert(0, 'tools/wechat_keys')
import workflow

app = Path('/Applications/WeChat.app')
dest = Path('wechat/runtime/manual-temp.app').resolve()
import shutil
if dest.exists():
    shutil.rmtree(dest)
dest.parent.mkdir(parents=True, exist_ok=True)
workflow.prepare_copy(app, dest, Path('/tmp/wechat-temp-prepare.log'))
print('temp app:', dest)
PY
/usr/bin/open -n "$WORK/wechat-archive/wechat/runtime/manual-temp.app"
```

先确认微信已完全退出（`prepare_copy` 在有微信进程时会拒绝执行，不会主动 kill 它）；它会在退出后复制一份到 `wechat/runtime/manual-temp.app`，加 `get-task-allow` 后 ad-hoc 重签（官方应用的签名不变）。屏幕上会弹出临时微信的登录页：**只在这个临时副本里登录**，按提示扫码/手机确认。这可能需要几分钟。

确认临时进程：

```bash
pgrep -fl 'manual-temp.app/Contents/MacOS/WeChat'
```

## 4. 抓密钥（LLDB 断点 CCCryptorCreate）

登录后在临时微信里打开目标聊天并上下滚几下。然后在另一个终端：

```bash
cd "$WORK/wechat-mac-export"
TEMP_PID=$(pgrep -f 'manual-temp.app/Contents/MacOS/WeChat' | head -1)
OUT="$WORK/wxexport-work/rawkeys.txt"

/usr/bin/lldb --batch \
  -o "command script import $PWD/wxexport/lldb_capture.py" \
  -o "wxcapture $TEMP_PID 300 $OUT" \
  -o 'quit'
```

- 采集 300 秒。期间继续在临时微信里打开更多会话、滚动历史。
- `rawkeys.txt` 每行一个 32 字节 key 的 hex，**出现时立即 append**。
- 本次实测 LLDB 在约 2 分 20 秒时分段错误退出，但已写下的 **21 个 keys 仍然可用来匹配**。所以 lldb 退出不一定代表白抓：先看 `wc -l "$OUT"`。

## 5. 匹配 → 解密 → 导出

```bash
cd "$WORK/wechat-mac-export"
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" match
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" decrypt
.venv/bin/python -m wxexport --work "$WORK/wxexport-work" export
```

本次实测：

```
matched 18 databases
no key yet for: favorite/favorite.db, third_app_icon/third_app_icon.db   # 非聊天库
decrypted 18 databases (0 failed)
exported N conversations, M messages
```

结果在 `$WORK/wxexport-work/export/`：

- `text/<会话名>__<id>.txt` — 每行 `[YYYY-MM-DD HH:MM:SS] 发送者: 内容`
- `index.html`、`index.csv` — 用条数/起止时间核对

## 6. 可选：she-love-me 统计

```bash
cd "$WORK" && git clone https://github.com/863401402/she-love-me.git
git -C she-love-me checkout 3a6ded31eef5
cd she-love-me
CONTACT="联系人名"
CONTACT_ID="stable-id"
EXPORT_TXT="$WORK/wxexport-work/export/text/填你的会话文件.txt"
python3 scripts/convert_markdown.py --input "$EXPORT_TXT" \
  --my-name 我 --contact "$CONTACT" --contact-id "$CONTACT_ID" \
  --output-dir data/contacts
# 接上一步输出的 bundle 路径（或者 ls data/contacts）
BUNDLE="data/contacts/xxx"
python3 scripts/stats_analyzer.py --input "$BUNDLE/messages.json" --output "$BUNDLE/stats.json"
python3 scripts/build_chat_history.py --input "$BUNDLE/messages.json" --output "$BUNDLE/chat_history.txt"
```

注意：system 消息（原文件里的「对方: [系统]...」）会被统计为对方消息；全期分数会被甜蜜期拉高，要按时间窗口重算。`stats_analyzer.py` 本身没有窗口参数，需要先过滤 `messages.json`：

```bash
export BUNDLE       # 填上面那个 bundle 目录
python3 - <<'PY'
import json, copy, os
B = os.environ["BUNDLE"]
d = json.load(open(os.path.join(B, "messages.json"), encoding="utf-8"))
last = max(m["timestamp"] for m in d["messages"])
cut = last - 30 * 86400
s = copy.deepcopy(d)
s["messages"] = [m for m in d["messages"] if m["timestamp"] >= cut]
s["total"] = len(s["messages"])
s.pop("messages_digest", None)
out = os.path.join(B, "messages-last30.json")
json.dump(s, open(out, "w", encoding="utf-8"), ensure_ascii=False)
print(out, s["total"])
PY
python3 scripts/stats_analyzer.py --input "$BUNDLE/messages-last30.json" \
  --output "$BUNDLE/stats-last30.json"
```

## 7. 清理（重要）

结束后先退出临时微信，再打开官方 `/Applications/WeChat.app` 正常登录。然后按需删除：

- `$WORK/wxexport-work`（含 `rawkeys.txt`、`keys.json`、`decrypted/`、明文 `export/`）
- `$WORK/wechat-archive/wechat/`（临时副本、快照、运行日志）
- 任何其它截图、导出文本、搜索索引

不要把它们 git add 或上传网盘。

## 可选：读屏 OCR 路线

如果你只想导出一点聊天，不想碰数据库：

```bash
git clone https://github.com/shibanyu333/wechat-chat-export.git
git -C wechat-chat-export checkout d59c6ba88274
git -C wechat-chat-export apply "$ROOT/patches/wechat-chat-export-session.patch"
cd wechat-chat-export && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
# 终端需有「屏幕录制」「辅助功能」；微信打开目标会话
CONTACT="联系人名"
WXEXPORT_IGNORE_CLICK_STOP=1 WXEXPORT_FLEX_CURRENT=1 \
  .venv/bin/python wxexport.py --max 600 --format md --name "$CONTACT" \
  --no-video --no-video-download --no-file-download --no-orig-image
```

效率低、容易重复/漏，不建议做全量。详见 technical-report。
