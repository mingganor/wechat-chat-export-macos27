# Third-party notices

This repository is an unofficial troubleshooting write-up. It does not include
any WeChat data, database keys, account identifiers or screenshots. The patches
in `patches/` are modified portions of the two upstream MIT projects below;
their original copyright and license texts are reproduced under `third_party/`.

## taoking/wechat-archive

- Source: <https://github.com/taoking/wechat-archive>
- Base commit: `bea1322a0f05` (main, 2026-10-13)
- License: MIT at the repository root (`third_party/taoking-wechat-archive/LICENSE-MIT`).
- `tools/wechat_keys/` additionally ships an Apache-2.0 LICENSE and a
  NOTICE for its Rust memory scanner derived from `hum0r23/wx-cli`; both are
  reproduced as `tools_wechat_keys-LICENSE-Apache-2.0` and
  `tools_wechat_keys-NOTICE.md` in the same directory.
- Modified file: `tools/wechat_keys/workflow.py` (two hunks) →
  `patches/taoking-wechat-archive-macos27.patch`.
  Copyright (c) 2026 WeChat Archive contributors; modified by this repository.

## shibanyu333/wechat-chat-export

- Source: <https://github.com/shibanyu333/wechat-chat-export>
- Base commit: `d59c6ba88274` (main, 2026-11-14)
- License: MIT (`third_party/wechat-chat-export/LICENSE`).
- Modified files: `engine.py`, `wechat_ui.py`, `wxexport.py` →
  `patches/wechat-chat-export-session.patch`.
  Copyright (c) 2026 wechat-chat-export contributors; modified by this repository.

## Referenced, not vendored

These projects are linked or described but no source code is copied here:

- <https://github.com/rmqg/wechat-mac-export> — GPL-3.0-only
- <https://github.com/863401402/she-love-me> — MIT
- <https://github.com/hicccc77/WeFlow> — the repo states CC BY-NC-SA 4.0

The documentation in this repository is original work and is licensed under
the root MIT `LICENSE`. The patches remain derivative works of their upstream
projects under the licenses above.
