# MDZ

Small, native, zero-bloat software built on one shared C11 core — no Electron, no cloud relay, no telemetry.

Every codebase is guarded by strict static checks (`-Werror`, `clang-tidy`, layer-isolation gates) and real-device verification.

### Open Source Projects

| Project | What it is | Stack & Footprint | License |
|---|---|---|---|
| [**dm**](https://github.com/dm-mdz/dm) | Cross-platform C11 service framework: 5-layer isolation over unmodified `libuv` + `mbedTLS`, 16B multiplexed framing, TCP/UDP/IPC/TLS mTLS, zero-disconnect `.dylib`/`.so` hot reload, 22 static architecture gates. | Pure C11 · macOS / Linux / Windows | Apache-2.0 |
| [**afar**](https://github.com/dm-mdz/afar) | Turn an iPad into a dual-mode display for a headless Mac mini: low-latency HEVC direct stream (LAN / USB-C, ChaCha20-Poly1305 + XOR FEC) + native Sidecar, no HDMI dummy plug. | C11 + thin ObjC · **1.4 MB** notarized DMG · `<10 MB` idle RAM | Apache-2.0 |
| [**yiwei**](https://github.com/dm-mdz/yiwei) | Lightweight daily utilities for a fresh machine: macOS Pinyin IME, screenshot & annotation, and cross-platform keyboard/mouse sharing (macOS / Windows). | Native macOS / Windows · single-digit MB binaries | Apache-2.0 |

---

### 中文简介

基于统一纯 C11 底座打造的小巧、原生、不臃肿的跨平台框架与桌面工具——不用 Electron、不走云端中转、零遥测。所有项目统一受静态架构门禁（`-Werror`、`clang-tidy`、分层隔离检查）与真机验收约束，全部采用 **Apache-2.0** 开源。

- [**dm**](https://github.com/dm-mdz/dm)：极简跨平台 C11 服务框架（五层隔离、四协议全双工、0 断连动态热替换、22 项静态架构门禁）
- [**afar**](https://github.com/dm-mdz/afar)：无头 Mac mini + iPad 双模触控屏（低延迟 HEVC 加密直连 + 原生随航，已公证 DMG 仅 **1.4 MB**）
- [**yiwei**](https://github.com/dm-mdz/yiwei)：轻量日常工具集（macOS 拼音输入法、截图与跨平台 macOS/Windows 键鼠共享）

X: [@QmQ377](https://x.com/QmQ377)
