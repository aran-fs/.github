<div align="center">

<a href="https://aran.ivjn.us">
  <img src="https://raw.githubusercontent.com/aran-fs/.github/main/assets/banner.svg" alt="Aran — Encrypted Block Storage & Cross-Platform Ecosystem" width="640" />
</a>

<br />

**下一代 `.Aran` 加密块存储与全平台生态**

[官方网站 aran.ivjn.us](https://aran.ivjn.us) · [aran-core（五语言 SDK）](https://github.com/aran-fs/aran-core) · [aran-cli（跨平台客户端）](https://github.com/aran-fs/aran-cli) · [格式规范](https://github.com/aran-fs/aran-core/blob/main/docs/ARAN-FORMAT.md)

</div>

---

## 核心定位

**Aran** 是一套面向现代分布式与边缘存储场景的**内容寻址加密块存储协议与全平台生态**。每个文件被切分为固定大小的数据块，经认证加密后按密文内容寻址存储，支持跨文件块级去重、HTTP Range 毫秒级随机拖拽播放、以及局域网/广域网 UDP P2P 块级加速。

- **现代认证加密**：支持 `AES-GCM`（随机 nonce 认证加密）与 `AES-GCM-DET`（确定性 nonce，兼顾认证加密与跨文件去重），同时兼容传统 `.Aran` 格式。
- **后量子密钥封装**：内置基于 NIST FIPS 203 的 `ML-KEM-768` / `ML-KEM-1024` 公钥密钥封装与 `PBKDF2-SHA256 + AES-256-GCM` 口令封装（`key_wrap`）。
- **流式随机访问**：原生支持按字节区间按需解密任意块，无需下载完整文件即可实现视频/大文件边下边播与局部读取。
- **全平台一致**：所有核心 SDK 均针对同一份跨语言测试向量（[`canonical-vectors.json`](https://github.com/aran-fs/aran-core/blob/main/docs/canonical-vectors.json)）逐字节互验。

---

## 核心仓库

| 仓库 | 说明 | 快速开始 |
|---|---|---|
| [**`aran-fs/aran-core`**](https://github.com/aran-fs/aran-core) | 五语言核心 SDK（**Go / Rust / Android Kotlin / Python / JS & TS**）与 `.Aran` 协议规范 | `go get github.com/aran-fs/aran-core` |
| [**`aran-fs/aran-cli`**](https://github.com/aran-fs/aran-cli) | 跨平台 CLI、本地 WebDAV 挂载与可视化 Web 控制台 | `npx aran-cli` |

---

## 五语言 SDK 一览（`aran-core`）

| SDK | 路径 | 核心能力 |
|---|---|---|
| **Go** | [`aran/`](https://github.com/aran-fs/aran-core/tree/main/aran) | 全 7 种算法、标准库 `crypto/mlkem`、流式加解密、Tiered LRU 缓存、UDP P2P Swarm & Seeder |
| **Rust** | [`rust-sdk/`](https://github.com/aran-fs/aran-core/tree/main/rust-sdk) | 异步全 7 种算法、纯 Rust FIPS 203 ML-KEM、磁盘 LRU 缓存、镜像容灾、UDP P2P Swarm & Seeder |
| **Android (Kotlin)** | [`android-sdk/`](https://github.com/aran-fs/aran-core/tree/main/android-sdk) | 原生 Android SDK（`org.fos.aran:aran`）、BouncyCastle FIPS 203 ML-KEM、本地/HTTP/P2P 块源 |
| **Python** | [`python-sdk/`](https://github.com/aran-fs/aran-core/tree/main/python-sdk) | 参考引擎（`AranFileDefine`）、零依赖纯 Python ML-KEM、UDP P2P 解析器 |
| **JavaScript / TypeScript** | [`js-sdk/`](https://github.com/aran-fs/aran-core/tree/main/js-sdk) | 零依赖 ESM / CJS / Browser SDK（`@aran-fs/core`）、WebCrypto AEAD、纯 JS ML-KEM、`aran://` 链接解析 |

---

## 快速体验 CLI

```bash
# 直接运行（支持 macOS / Linux / Windows，打开本地 WebDAV 与控制台）
npx aran-cli

# 或使用轻量版按需拉取对应平台二进制
npx aran-cli-slim
```

---

<div align="center">
<sub>MIT License · <a href="https://aran.ivjn.us">aran.ivjn.us</a></sub>
</div>
