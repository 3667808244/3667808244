---
name: prefer-proven-libraries
description: 在正确性敏感的实现上优先用经过充分验证的成熟库，而不是手写解析、序列化、编解码、加密、时间时区、金额、网络协议等逻辑（例如 C++ 解析 JSON 应该用 nlohmann/json 而不是手写解析器）。
whenToUse: 需要解析或生成格式（JSON/YAML/CSV/TOML/XML）、做加解密与哈希、处理日期时区、金额计算、压缩、URL/HTML 转义、Unicode、正则、序列化协议，或评审别人手写的这类代码时。
user-invocable: true
metadata:
  version: 1
  tags: [correctness, dependencies, security]
---

# 正确性优先：能用库就别手写

## 一句话规则

**凡是「边界情况决定结果对不对」的逻辑，默认找经过验证的库；手写只留给业务独特、边界可控的部分。**

手写解析器、编解码、加密的失败方式是**静默的**：程序不崩溃，只是在某个输入上给出错误结果，或者直接变成安全漏洞。这类领域的正确性来自「已经被几十万个真实用例和畸形输入打过」，不是靠一次想得周全。

## 决策流程

1. **归类**：这段代码属于哪个已被反复解决的领域？（解析、序列化、时间、金额、加密、压缩、网络、正则、Unicode、模板……）属于，就走第 2 步；不属于，才考虑手写。
2. **找现成的**：项目已有依赖 → 语言标准库 → 生态成熟库 → 单头文件/轻量实现。优先复用已有依赖，别再引入第二个同类库。
3. **判定是否「充分验证」**（见下节信号）。不达标就换一个库，而不是退回手写。
4. **只有在「允许手写的场景」成立时**才自己写，并在提交说明里写明理由和边界假设。

## 什么算「经过充分验证」

- 有明确规范，且做过**一致性测试**（JSONTestSuite、tzdata、Unicode conformance、W3C/WHATWG 套件、RFC 示例）
- 持续维护：近 12 个月有提交与发版，issue 有人处理
- 真实下游规模大：被主流项目、发行版或包管理器收录
- 有 fuzz 测试或长期修复 CVE 的历史（说明被审计过）
- 错误模型明确：失败返回错误，而不是静默截断、忽略、回退
- 许可与分发方式兼容，来源可审计、可锁版本

反例（不满足就去换库）：只有 README 示例、无测试、单人维护且 3 年未更新、API 只有 `char*` 没有长度、遇到错误直接 `abort()`。

## 各领域的默认选择（索引，不是教条）

| 领域 | 别手写 | 成熟选择 |
|---|---|---|
| JSON | 手写词法/递归下降 | C++ `nlohmann/json`（易用）、`simdjson`（高性能）、`RapidJSON`；Rust `serde_json`；Go `encoding/json`；Python `json` |
| YAML | 缩进/锚点/多文档 | `libyaml`、`yaml-cpp`、Python `ruamel.yaml`（1.1 与 1.2 差异很大） |
| TOML / INI | 手写键值切分 | `toml11`、Python `tomllib`、Go `BurntSushi/toml` |
| CSV | `split(',')` | RFC 4180 库（引号内逗号/换行/双引号、BOM、CRLF） |
| 日期时间 | 手算月份天数/时区偏移 | C++ `chrono` + Howard Hinnant `date`；Rust `chrono`/`time`；Python `zoneinfo`；JS `Temporal`/Luxon |
| 时区 | 自己写夏令时表 | 一律用 `tzdata`（IANA 数据库） |
| 金额 | `double`/`float` | 定点整数分，或 decimal 库（Python `decimal`、Java `BigDecimal`、Rust `rust_decimal`） |
| 加密/哈希/KDF | 自己实现算法或拼装 | `libsodium`、`OpenSSL`、`ring`、系统 CryptoAPI；密码比较用常量时间函数 |
| 随机数（安全用途） | `rand()`/时间种子 | 系统 CSPRNG（`getrandom`/`BCryptGenRandom`/`urandom`） |
| 压缩 | 自己写 deflate | `zlib`/`libdeflate`、`zstd`、`lz4` |
| HTTP/TLS/DNS | 手写报文解析 | 成熟 client/server 库；TLS 绝不自己碰 |
| URL 解析/转义 | 正则或字符串替换 | WHATWG URL 库、`percent-encoding` 库 |
| HTML 转义/清理 | 手写 replace 链 | 语言生态的 escape/sanitize 库（防 XSS） |
| 正则 | 手写匹配器 | 标准库；需要线性时间用 RE2 或 Rust `regex` |
| Unicode | 手写大小写/规范化 | ICU 或语言内建；大小写、NFC/NFD、grapheme、IDN 都别手写 |
| 编码 | 手写 base64/hex | 标准库或 `base64` 库 |
| 二进制协议/IDL | 手写打包解包 | protobuf / flatbuffers / capnproto 官方实现 |
| 版本号比较 | 按字符串比较 | semver 库 |
| 浮点转字符串 | `printf("%f")` 后截断 | Ryu / Grisu（最短往返表示） |
| 通配/glob | 手写 `*` `?` | 生态里的 glob/fnmatch 库（注意各语言语义差异） |
| 文件类型识别 | 看后缀名 | `libmagic` |
| 图像/音视频编解码 | 手写格式解析 | `libpng`/`libjpeg-turbo`/`ffmpeg` |
| Office/PDF | 手写 zip+XML 解析 | 官方 SDK 或成熟库 |

体积敏感（嵌入式、无堆、ROM 受限）时，选**经过验证的轻量实现**（`cJSON`、`jsmn`、`miniz`），并先跑一遍规范测试向量——仍然不要从零写。

## 手写几乎总会漏的边界（为什么这事很危险）

- **JSON**：`\uD83D\uDE00` 代理对、超长整数精度、重复键语义、深嵌套爆栈、非法 UTF-8 透传
- **CSV**：引号内的逗号/换行、转义双引号、BOM、行尾 CRLF
- **日期**：夏令时跳变、闰年与闰秒、时区历史变更、2038、本地时间歧义
- **金额**：`0.1 + 0.2`、四舍五入方向、不同货币小数位
- **Unicode**：多字节截断、组合字符、土耳其语 `i`、大小写长度变化（`ß` → `SS`）
- **密码学**：时序侧信道、ECB 误用、自创 KDF、常量时间比较缺失
- **网络**：分片读、粘包、字节序、长度字段溢出、超时与半关闭
- **正则**：灾难性回溯（ReDoS）、方言差异（PCRE vs RE2 vs JS）
- **并发**：自己写的无锁队列、双检锁、自旋等待

## 什么时候可以手写

- **业务规则本身**（订单状态机、计费策略、权限判定）—— 这不属于「通用格式/协议」
- 内部固定格式，读写双方同版本、同仓库，格式极简，且输入不可越界
- 性能关键路径且确实有 profile 证据表明库不达标：先证明瓶颈，再用库实现做**差分测试**当参照
- 原型/一次性脚本（但合并前必须替换，或明确标注「不用于生产」）
- 许可或供应链硬约束下确实无库可用：以最接近的成熟实现为起点，附上规范条款，并写规范测试向量

## 引入与使用一个库的正确姿势

1. 锁版本：lockfile / 固定 tag / 校验和，记录来源
2. 查许可、维护状态、已知漏洞：`npm audit`、`cargo audit`、`pip-audit`、`osv-scanner`
3. 在**边界层封装**：项目内只暴露窄接口（例如 `parse_config(text) -> Result<Config>`），不让库类型蔓延到全代码，方便日后替换
4. 别为了一个小功能拖进巨大依赖树——但这通常仍好过手写一个不完整的实现
5. 把库的错误映射成项目错误类型；禁止 `unwrap()`、忽略返回值、遇错 `abort()`

## 用了库也要做的验证

- 跑规范**测试向量**（JSONTestSuite、tzdata、W3C 用例、RFC 示例）
- **差分测试**：对同一批输入，与另一个独立实现比结果
- **fuzz** 解析入口：libFuzzer / AFL++ / cargo-fuzz，要求不 crash、不 UB、不 OOM
- 对不可信输入加**资源上限**：总长度、嵌套深度、元素个数（防 DoS）
- 明确失败策略：截断、忽略未知字段、静默回退，选一个并写进文档

## 提交前自检

- [ ] 这段代码所处领域有成熟库吗？我用的是它，还是我自己写的？
- [ ] 手写部分的边界情况有测试吗（空、超长、畸形、非法 UTF-8、整数溢出、并发）？
- [ ] 解析不可信输入处，有长度/深度/总量上限吗？
- [ ] 时间、金额、加密这三类里，有没有出现手写？
- [ ] 依赖已锁版本、许可兼容、无已知高危 CVE？
- [ ] 库的错误被正确传播，而不是被某处吞掉？

> 上表的库名是索引而非永久答案：动手前用 web 检索或包管理器确认当前主流、维护状态与最新版本。
