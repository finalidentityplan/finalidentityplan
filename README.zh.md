# 最终身份计划 · Final Identity Plan

[English](README.md) | **简体中文**

> 一个抗量子（post-quantum）的公钥身份项目。当前版本：**v1**。

v1 的构造：根秘密 `K`（35 字节）→ 44 个 BIP39 单词 → 四槽派生 → 四组 SLH-DSA-256s 密钥（SHA-2 / SHAKE / BLAKE2b / Skein）→ 256 字节公钥集合作为公开身份。签名是四路 AND：任意一路失败即整体拒绝，因此安全性只假设这四个哈希里至少一个未被攻破。

> 四路哈希、44 词助记词、256 字节公钥集合，**都是 v1 的具体选择，不是这个项目的定义**。后续版本可以换参数、换哈希、换助记词长度；需要保持的是「多重哈希对冲 + 可离线备份的主秘密」这个思路。

- 官网：**[finalidentityplan.org](https://finalidentityplan.org)**
- 在线演示：**[demo.finalidentityplan.org](https://demo.finalidentityplan.org)**
  v1 的 C 核心与 Rust 排版引擎以两个 WebAssembly 在浏览器内运行，数据不出本机。

## v1 仓库

| 层 | 仓库 | 内容 |
|---|---|---|
| 规范 | [v1-core-spec](/v1-core-spec) | 核心协议、API 手册、规范性测试向量 |
| 规范 | [v1-shell-cert-spec](/v1-shell-cert-spec) | 证书编码：Crockford Base32、Data Matrix 分片 |
| 规范 | [v1-shell-icons-spec](/v1-shell-icons-spec) | 公钥哈希图标映射，256 个 SVG 资产 |
| 实现 | [v1-core-reference-implementation](/v1-core-reference-implementation) | C11 参考实现，15 个公开函数 |
| 实现 | [v1-shell-paper-generator](/v1-shell-paper-generator) | 证书 → A4 分发函，Rust（原生 + wasm） |
| 站点 | [v1-homepage](/v1-homepage) | 官网单页 |
| 站点 | [v1-demo](/v1-demo) | 浏览器演示 |

## 实现方式

协议与字节格式由人类设计；**文档编纂与代码实现大部分由 LLM（DeepSeek-V4.1-Flash）完成**。

## 许可

规范 CC BY 4.0；实现 Apache-2.0；官网与图标资产 CC0。各仓库自带 `LICENSE`。
