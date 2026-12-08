# 最终身份计划 · Final Identity Plan

> 抗量子的公钥身份：安全性只假设 —— **四个构造不同的哈希函数中，至少一个未被攻破**。

`K`（35 字节）→ 44 个 BIP39 单词 → 四槽派生 → 四组 SLH-DSA-256s 密钥（SHA-2 / SHAKE / BLAKE2b / Skein）→ 256 字节公钥集合 = 公开身份。签名是四路 AND：任意一路失败即整体拒绝。

- 官网：**[finalidentityplan.org](https://finalidentityplan.org)**
- 在线演示：**[demo.finalidentityplan.org](https://demo.finalidentityplan.org)**
  核心协议（C）与分发函排版（Rust）以两个 WebAssembly 在浏览器内运行，数据不出本机。

## 仓库

| 层 | 仓库 | 内容 |
|---|---|---|
| 规范 | [v1-core-spec](/v1-core-spec) | 核心协议、API 手册、规范性测试向量 |
| 规范 | [v1-shell-cert-spec](/v1-shell-cert-spec) | 证书编码：Crockford Base32、Data Matrix 分片 |
| 规范 | [v1-shell-icons-spec](/v1-shell-icons-spec) | 公钥哈希图标映射，256 个 SVG 资产 |
| 实现 | [v1-core-reference-implementation](/v1-core-reference-implementation) | C11 参考实现，15 个公开函数 |
| 实现 | [v1-shell-paper-generator](/v1-shell-paper-generator) | 证书 → A4 分发函，Rust（原生 + wasm） |
| 站点 | [v1-homepage](/v1-homepage) | 官网单页 |
| 站点 | [v1-demo](/v1-demo) | 浏览器演示 |

## 实现方式 · How this was built

协议与全部字节格式由人类设计；**文档编纂与代码实现大部分由 LLM（DeepSeek-V4.1-Flash）完成**。

The protocol and every byte format are human design. **Most of the documentation and the code was produced by an LLM (DeepSeek-V4.1-Flash)**.
