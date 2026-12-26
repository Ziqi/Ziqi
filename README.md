<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://ziqi.github.io/assets/raptor-boundary-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://ziqi.github.io/assets/raptor-boundary-light.svg">
  <img alt="Computational Forensics · Deterministic Verification · AI Systems Security" src="https://ziqi.github.io/assets/raptor-boundary-dark.svg" width="100%">
</picture>

## Ziqi

**Computational Forensics · Deterministic Verification · AI Systems Security**  
Founder, **XCore** & **MatrixStone Labs** · Beijing · [ziqi.github.io](https://ziqi.github.io) · B.S. in Computer Science, BIT (*3rd Place, Phantom Go — CAAI 2010*)

Technical founder and hands-on systems architect — leading **XCore** (digital forensics & deterministic compliance verification) and **MatrixStone Labs** (on-premises AI compute & verification infrastructure), following 12+ years founding three cross-border clearing and customs-supervision infrastructure ventures (`USD 200M+` CPA-attested `9610` settlement, `RMB 30M` NDRC central-budget hub, `CAC`-filed blockchain traceability, China UnionPay clearing integration) and serving as Outbound Expert Advisor to Beijing DHH & Dongwei Law Firms and former concurrent regional Deputy GM at CIECC. Building zero-dependency deterministic verifiers over **raw bytes** (`"rb"`), **50-digit interval bounds**, **hardware Roofline limits**, and **cryptographic provenance** (`Ed25519` / `RFC 3161`) for AI-native workflows.

### Systems

| System | Deterministic Role | Proof |
| :--- | :--- | :--- |
| **[TruthLens OpenAudit](https://github.com/Ziqi/truthlens-openaudit)** | 50-digit `Decimal` closed-interval & lattice verifier for published scientific data (`0 deps` · `preflight` CI hook · 19-tool MCP · `0/1,000` benign holdout · *reports arithmetic/structural inconsistencies only*) | [100k-Record Observatory](https://ziqi.github.io/truthlens-openaudit/) · 9 PubPeer Audits · [DOI](https://doi.org/10.5281/zenodo.24943547) |
| **[OpenAudit-Local](https://github.com/Ziqi/openaudit-local)** | Pairs `2 × 71 MB` Apple Silicon MLX LoRA slot extractors with `truthlens-openaudit` as the deterministic referee (`PUBLIC-REPRO-30`) | [Preprint DOI](https://doi.org/10.5281/zenodo.25324274) · `MIT` |
| **[StarShield Forensics](https://github.com/Ziqi/starshield-forensics)** | Read-only (`"rb"`) DFIR engine & 11-tool MCP: Velociraptor ZIP reconciliation, LevelDB WAL/SSTable tombstone carving, PDF `/ObjStm` diffs & `RFC 3161` sealing (`0 deps`) | `PyPI` · `brew` · [This Week in 4n6](https://thisweekin4n6.com/2026/11/29/week-48-2026/) |
| **[DiffQuorum](https://github.com/Ziqi/diffquorum)** | Hash-blinded diff review (`SHA-256`), isolated holdout vaults & Rogan–Gladen statistical evaluator calibration (`0 deps`) | `brew` · `OpenSSF Silver` |
| **[StarHub Kit](https://github.com/Ziqi/starhub-kit)** | Declarative AI-sandbox & mesh firewall compiler targeting `nftables`, `macOS pf`, `Tailscale ACL` & `Sing-box` (`0 deps`) | `brew` · `Nix` · `SLSA L3` |

### Upstream

- **[Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)** & **[go-leveldb](https://github.com/Velocidex/go-leveldb)** (`Go`) — Pure-Go Chromium/Electron LevelDB state-recovery engine ([`go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1)), native `leveldb()` VQL plugin ([`#5257`](https://github.com/Velocidex/velociraptor/pull/5257)), and live WAL refresh + `Chrome.LocalStorage` ([`#5282`](https://github.com/Velocidex/velociraptor/pull/5282), shipped in `v0.77.6`).
- **[moov-io/ach](https://github.com/moov-io/ach)** (`Go`) — Fixed `nil`-`Addenda02` dereference panic in `BatchMTE.InvalidEntries` across NACHA financial clearing reader and validation paths ([`#2119`](https://github.com/moov-io/ach/pull/2119)).
- **[OWASP GenAI Security](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative)** — Bilingual indirect prompt-injection test cases for financial triage workflows ([`#119`](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative/pull/119)).

---

### 中文简介 · 肖子琦

**计算取证 · 确定性核验 · AI 系统安全**  
**XCore & MatrixStone Labs（矩石智能）创始人** · 北京 · [个人主页 ziqi.github.io](https://ziqi.github.io)（[中文简历 PDF](https://ziqi.github.io/cv-zh.pdf) / [English CV](https://ziqi.github.io/cv.pdf)） · 北京理工大学计算机学士 · 北京大学课题组助研（2010 第四届全国计算机博弈锦标赛幻影围棋季军 · CAAI）。

技术创始人兼一线系统构建者 —— 现创立 **XCore**（数字取证与确定性合规核验平台）与 **MatrixStone Labs · 矩石智能**（私有化 AI 算力与专精核验底座）；此前连续创立三家跨境清结算与海关监管基建企业（主导会计师鉴证逾 2 亿美元 `9610` 三单清结算、国家发改委 3,000 万海关监管中心投建、商业银行受控支付、国家网信办备案区块链溯源及中国银联清关对接），兼任北京德和衡、北京东卫律师事务所出海专家顾问及原央企中咨公司区域专家兼副总。面向 AI 原生工作流构建零外部依赖的计算取证与确定性核验基础设施 —— 以原始字节溯源（`"rb"`）、50 位闭区间算术、硬件物理带宽边界与密码学证据封签（`Ed25519` / `RFC 3161`）约束概率模型抽取误差。

| 开源系统 | 确定性核验定位 | 公开实证与分发 |
| :--- | :--- | :--- |
| **[TruthLens OpenAudit](https://github.com/Ziqi/truthlens-openaudit)** | 50 位精度十进制闭区间与格点科研/临床源数据核验引擎（`0` 依赖 · `preflight` CI 门禁 · 19 工具只读 MCP · `0/1,000` 良性留出 · *仅报告算术与结构不一致*） | [100,000 记录公开观测站](https://ziqi.github.io/truthlens-openaudit/) · 9 篇 PubPeer 审计 · [DOI](https://doi.org/10.5281/zenodo.24943547) |
| **[OpenAudit-Local](https://github.com/Ziqi/openaudit-local)** | 本地双 `71 MB` Apple Silicon MLX LoRA 槽位抽取与 `truthlens-openaudit` 确定性裁决协同终端（`PUBLIC-REPRO-30`） | [预印本 DOI](https://doi.org/10.5281/zenodo.25324274) · `MIT` |
| **[StarShield Forensics](https://github.com/Ziqi/starshield-forensics)** | 离线只读取证引擎与 11 工具 MCP：Velociraptor 采集包对账、LevelDB 墓碑恢复、PDF `/ObjStm` 差异检视与 `RFC 3161` 固证（`0` 依赖） | [门户](https://ziqi.github.io/starshield/) · `PyPI` · `brew` · [4n6 报道](https://thisweekin4n6.com/2026/11/29/week-48-2026/) |
| **[DiffQuorum](https://github.com/Ziqi/diffquorum)** | 哈希绑定盲审（`SHA-256`）、训考物理隔离金库校验与 Rogan–Gladen 统计评委偏差校准（`0` 依赖） | `brew` · `OpenSSF Silver` |
| **[StarHub Kit](https://github.com/Ziqi/starhub-kit)** | 声明式 AI 沙箱与多站点组网防火墙编译器，确定性输出 `nftables`、`macOS pf`、`Tailscale ACL` 与 `Sing-box`（`0` 依赖） | `brew` · `Nix` · `SLSA L3` |

- **上游主仓代码合入**：**Velociraptor & go-leveldb**（纯 Go LevelDB 状态与墓碑恢复引擎 [`go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1)、原生 `leveldb()` VQL 插件 [`#5257`](https://github.com/Velocidex/velociraptor/pull/5257)、实时 WAL 刷新与 `Chrome.LocalStorage` [`#5282`](https://github.com/Velocidex/velociraptor/pull/5282)，已随 `v0.77.6` 正式发布） · **moov-io/ach**（NACHA 清算报文空指针校验修复 [`#2119`](https://github.com/moov-io/ach/pull/2119)） · **OWASP GenAI Security**（金融单证提示词注入测试集 [`#119`](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative/pull/119)）。

---

<sub>OpenSSF Best Practices Silver (×6) · SLSA Build L3 · PyPI PEP 740 · <a href="https://ziqi.github.io">ziqi.github.io</a> · <a href="https://github.com/Ziqi/homebrew-tap">Ziqi/homebrew-tap</a> · ORCID <a href="https://orcid.org/0009-0009-8338-0363">0009-0009-8338-0363</a> · <a href="mailto:xiaoziqi@gmail.com">xiaoziqi@gmail.com</a> · <a href="https://x.com/sinoziqi">@sinoziqi</a> · <a href="https://bsky.app/profile/sinoziqi.bsky.social">Bluesky</a></sub>
