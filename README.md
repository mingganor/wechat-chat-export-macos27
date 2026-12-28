# 微信 4.x · macOS 27 聊天记录导出

> **macOS 27.0.1 + 微信 4.1.15（App Store 版）+ Apple Silicon** 的实测记录与可应用补丁。
> 从「WeFlow 打不开」一路排到「成功导出聊天文本」。

[![platform](https://img.shields.io/badge/macOS-27.0.1-000000)](https://www.apple.com/macos/)
[![WeChat](https://img.shields.io/badge/WeChat-4.1.15-07c160)]()
[![license](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)
[![no data](https://img.shields.io/badge/data-none%20included-red)](docs/privacy.md)

---

## 一句话结论

**能导。** WeFlow 在这版 macOS 上启动即报 `LITE_RUNTIME_COMPONENT_REJECTED`，读屏 OCR 又慢到不现实；最终走数据库路线成功：

**临时微信副本 → LLDB 断点 `CCCryptorCreate` 抓 32 字节 key → SQLCipher 解密 → 导出 `text/*.txt` + 索引。**

- ✅ **不修改官方 `/Applications/WeChat.app`**
- ✅ **不关闭 SIP**（不用 `csrutil disable`）
- ✅ 数据全程留在本机（依赖下载和 GitHub 访问除外）
- ✅ 一次导出全部聊天文本；可继续导出全部会话索引
- ⚠️ 只导**文本**；图片、语音、视频只留占位符。收藏库（favorite）未解密。

## 三条路线，实测结果

| 路线 | 结果 | 为什么 |
|---|---|---|
| [WeFlow](https://github.com/hicccc77/WeFlow) 1.7.0 / 1.6.0 | ❌ 启动 0.1 秒报「环境异常」 | 运行时自检 `LITE_RUNTIME_COMPONENT_REJECTED`，换版本也复现 |
| [wechat-chat-export](https://github.com/shibanyu333/wechat-chat-export)（读屏 + Vision OCR） | ⚠️ 可用，但太慢 | 500 屏只回到约一周前；分块加载须手动拨；接缝会重复 |
| **数据库路线（本仓库）** | ✅ **成功** | 20 个加密库匹配 18、解密 18/18（缺 `favorite`、`third_app_icon`，不是聊天库） |
| [she-love-me](https://github.com/863401402/she-love-me) | ✅ 可选 | 统计和分析，启发式分数，不是爱情概率 |

## 仓库里有什么

| 文件 | 内容 |
|---|---|
| [docs/technical-report.md](docs/technical-report.md) | 完整技术复盘：三条路线、报错、根因、修复 |
| [docs/repro-steps.md](docs/repro-steps.md) | 可以照着执行的命令，含环境与前置条件 |
| [docs/troubleshooting.md](docs/troubleshooting.md) | 报错速查：错误码 → 原因 → 修法 |
| [docs/privacy.md](docs/privacy.md) | 隐私清单、清理办法、发布前检查 |
| [patches/taoking-wechat-archive-macos27.patch](patches/taoking-wechat-archive-macos27.patch) | 让 App Store 版微信的临时副本在 macOS 27 上跑起来 |
| [patches/wechat-chat-export-session.patch](patches/wechat-chat-export-session.patch) | 可选：读屏 OCR 路线的超时 / checkpoint 改进 |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 上游版权、许可证与修改声明 |

## 快速开始（TL;DR）

详细命令 → **[docs/repro-steps.md](docs/repro-steps.md)**。

```bash
# 1) 依赖（完整 Xcode + Homebrew）
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
brew install sqlcipher zstd rust

# 2) 拉上游（本仓库的 patches 里有两份 git apply 补丁）
#    taoking/wechat-archive @ bea1322a0f05
#    rmqg/wechat-mac-export  @ e9d2a214dda5

# 3) 退出微信 → 克隆数据 → 准备临时副本 → 在临时副本登录

# 4) 抓 key（LLDB 只断 CCCryptorCreate；key 逐条落盘）
#    rawkeys.txt → match → decrypt → export
```

> 关键点：**先退出微信**；**不要在官方 WeChat.app 上重签**；LLDB 可能崩，但已经写下的 key 仍在。
> 整个过程约需一次登录确认 + 数分钟。

## 为什么选择数据库路线

- **WeFlow**：上游 issue（#1358、#1350、#1334、#1320）里已有 macOS 运行时报；与其重装五次，不如换路。
- **读屏 OCR**：适合「抓一小段」，不适合几万条的历史记录。我们也留了补丁，但别用它做全量。
- **数据库**：微信 4.x 每个库独立 SQLCipher 密钥；微信自己解密时会调用 `CCCryptorCreate(key=... x3, length=32 x4)`。在临时副本的 LLDB 里断这个函数，把 32 字节 key 逐条写盘，再用 page-1 HMAC 匹配到数据库即可。

## 实测环境

- macOS 27.0.1（26A434），Apple Silicon arm64
- 微信 4.1.15，App Store 签名版
- Xcode 27.3；Homebrew：sqlcipher 4.21.0、zstd 1.6.0、rust/cargo 1.100.1
- Python 3.9.6 / 3.14.7

上游版本与 commit 见 [docs/technical-report.md](docs/technical-report.md)；补丁的底本在 `patches/` 文件头。

## 已知限制

- 只导出**聊天文本**；媒体只有 `[图片]`、`[语音]` 等占位符，不保证原文件恢复。
- `favorite/favorite.db`、`third_app_icon/third_app_icon.db` 未解密（非聊天库）。
- 只在 macOS 27.0.1 + 微信 4.1.15 上实测；其他版本不保证。
- LLDB 在 macOS 27 仍可能 segmentation fault；本方案靠**逐条写盘**规避，所以别等它「成功结束」才算数。
- 不是一键脚本；需要对照步骤手动执行与一次微信登录。
- 使用可能违反微信服务条款并带来账号风险；本项目与腾讯、Apple 无关联。

## 隐私

仓库内**没有**聊天内容、数据库、密钥、账号信息、截图或本机路径。
`docs/privacy.md` 里有清理清单和发布前自查。导出的数据永远不要 commit、不要上传网盘。

## 许可

- 本仓库文档与补丁：MIT（[LICENSE](LICENSE)）。
- 两个上游补丁分别基于 MIT 项目；`taoking/wechat-archive` 的 `tools/wechat_keys/` 子树另有 Apache-2.0 NOTICE。
- 详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与 `third_party/`。

---

**如果这个实测帮你少踩一次坑，可以给个 star；遇到别的报错欢迎开 issue 补充环境信息（不要贴聊天原文或 key）。**
