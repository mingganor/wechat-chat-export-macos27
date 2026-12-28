# 微信 4.x / macOS 27 本地聊天记录导出：实测记录与补丁

一次真实排障的整理：在 **macOS 27.0.1（Apple Silicon）+ 微信 4.1.15（App Store 版）** 上，把**本人账号**的聊天文本导出的过程。

> ⚠️ 仅用于你本人登录在本机上的账号、本人有权访问的数据。
> 本仓库不含任何聊天正文、可识别当事人的统计、密钥、账号 ID、昵称、截图或具名用户的路径。

## 实测结论

| 路线 | 结果 |
|---|---|
| [WeFlow](https://github.com/hicccc77/WeFlow) 1.7.0 / 1.6.0 | ❌ 启动即报 `LITE_RUNTIME_COMPONENT_REJECTED`（已知 macOS 兼容问题） |
| [wechat-chat-export](https://github.com/shibanyu333/wechat-chat-export)（读屏 + OCR） | ⚠️ 可用，但太慢；长聊天要翻很久 |
| **wechat-archive 临时副本 + wechat-mac-export 抓密钥** | ✅ **推荐**：一次导出聊天文本；采集窗口 300 秒 |
| [she-love-me](https://github.com/863401402/she-love-me) | ✅ 可选，用于统计和二次分析 |

最终结果（匿名汇总）：**20 个加密数据库匹配 18 个**（缺的 2 个是 `favorite`、`third_app_icon`，不是聊天库），18/18 解密成功；聊天文本与索引已导出。**媒体只保留占位符，收藏库未解密**。

## 实测环境

- macOS 27.0.1（26A434），Apple Silicon arm64
- 微信 4.1.15，App Store 签名版（Apple Mac OS Application Signing）
- Xcode 27.3；`DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`
- Homebrew：sqlcipher 4.21.0、zstd 1.6.0、rust/cargo 1.100.1
- Python 3.9.6 与 3.14；`pycryptodome`、`zstandard`

## 核心流程

```
微信本地加密数据库
   ↓ APFS clone（几乎不占额外空间）
xwechat_files 副本
   ↓ taoking/wechat-archive：准备临时副本 + 去掉受限 entitlement
可调试的临时微信副本（用户登录一次）
   ↓ rmqg/wechat-mac-export：LLDB 断点 CCCryptorCreate
rawkeys.txt（每 32 字节 key 实时写盘）
   ↓ match：HMAC 校验 page 1，匹配每个库的 salt
keys.json
   ↓ decrypt → export
text/*.txt + index.html + index.csv
```

## 仓库结构

- [docs/technical-report.md](docs/technical-report.md) — 完整技术复盘：三次路线、报错、根因和修复
- [docs/repro-steps.md](docs/repro-steps.md) — 可复制执行的复现步骤（含命令）
- [docs/troubleshooting.md](docs/troubleshooting.md) — 常见报错速查
- [docs/privacy.md](docs/privacy.md) — 隐私、合规与发布前自查
- [patches/taoking-wechat-archive-macos27.patch](patches/taoking-wechat-archive-macos27.patch) — 让 App Store 版微信在 macOS 27 上跑起临时副本的两个修复
- [patches/wechat-chat-export-session.patch](patches/wechat-chat-export-session.patch) — 读屏 OCR 路线的可选改进
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — 上游版权/许可证声明与修改说明

## 上游版本（2026-12-28 实测）

| 仓库 | commit |
|---|---|
| [taoking/wechat-archive](https://github.com/taoking/wechat-archive) | `bea1322a0f05` |
| [rmqg/wechat-mac-export](https://github.com/rmqg/wechat-mac-export) | `e9d2a214dda5` |
| [shibanyu333/wechat-chat-export](https://github.com/shibanyu333/wechat-chat-export) | `d59c6ba88274` |
| [hicccc77/WeFlow](https://github.com/hicccc77/WeFlow) | `44ec778815d3` |
| [863401402/she-love-me](https://github.com/863401402/she-love-me) | `3a6ded31eef5` |

## 发布前先读

1. **不要 commit 任何 `wechat/`、`chat-exports/`、`rawkeys.txt`、`keys.json`、`all_keys.json`、`decrypted/`、`.db`、截图。**
2. 本仓库的 `patches/` 只改上游代码，**不含数据、密钥或姓名**。
3. 导出完成后，临时微信副本、解密库和密钥都在本机；按 [docs/privacy.md](docs/privacy.md) 清理。
4. 文档与补丁按 MIT 提供；各上游项目遵循各自的许可证（`wechat-mac-export` 为 GPL-3.0-only，`wechat-archive` 为 MIT + tools 子树另有 Apache-2.0）。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
5. 本项目与腾讯、Apple 无关联；使用可能违反微信服务条款并带来账号风险，请自行评估。不保证数据完整或一定能成功。

---

**为什么不直接用 WeFlow？** 见 [docs/technical-report.md](docs/technical-report.md) 的「尝试一」。
**怎么复现？** 从 [docs/repro-steps.md](docs/repro-steps.md) 开始。
