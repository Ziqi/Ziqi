# Ziqi (`@Ziqi`)

Founder, [MatrixStone Labs](https://matrixstone.xcore.bot) · Beijing  
Contact: [`xiaoziqi@gmail.com`](mailto:xiaoziqi@gmail.com) · X [`@sinoziqi`](https://x.com/sinoziqi) · Bluesky [`@sinoziqi.bsky.social`](https://bsky.app/profile/sinoziqi.bsky.social) · [DEV.to](https://dev.to/sinoziqi) · [Hashnode](https://hashnode.com/@sinoziqi)

Systems engineer (B.S. CS, Beijing Institute of Technology) with 12+ years of experience, including cross-border clearing and settlement infrastructure. Current work focuses on offline forensic parsers, tamper-evident evidence integrity, deterministic checks for published research data, and multi-agent verification tooling.

---

## Upstream Open-Source Contributions

- **Velociraptor / LevelDB** — Contributed the pure-Go Chromium/Electron LevelDB state-recovery parser and CLI ([`Velocidex/go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1), Apache-2.0, merged), the native `leveldb()` VQL plugin integration ([`Velocidex/velociraptor#5257`](https://github.com/Velocidex/velociraptor/pull/5257), merged), and live LevelDB file-size refresh & `Generic.Applications.Chrome.LocalStorage` ([`Velocidex/velociraptor#5282`](https://github.com/Velocidex/velociraptor/pull/5282), merged); companion artifact merged at [`Velocidex/velociraptor-docs#1375`](https://github.com/Velocidex/velociraptor-docs/pull/1375).
- **`google/dfindexeddb`** — Issue report on Castagnoli `CRC32C` validation of LevelDB WAL records under 1-bit corruption ([`google/dfindexeddb#92`](https://github.com/google/dfindexeddb/issues/92)).
- **OWASP GenAI Data Security Initiative** — Submitted bilingual (`EN` / `ZH`) indirect prompt-injection test cases `TC-0456`–`TC-0467` ([`GenAI-Data-Security-Initiative#119`](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative/pull/119), merged).

---

## MatrixStone Labs

Shared design boundary across projects: models may parse unstructured inputs, while deterministic code computes arithmetic, provenance checks, and verdicts.

- **[XCore Digital Forensics Suite](https://xcore.bot)** — Institutional digital forensics and compliance workbench: cross-border fraud fund-flow tracing & dossier compilation (**ClearLens / 明察**), agentic & card-network chargeback dispute arbitration (**PaySeal / 明断**), KYB trade-document tamper verification (**PayAnchor / 明鉴**), published source-data auditing (**OpenAudit / 明审**), media authenticity triage (**TruthLens / 明镜**), and claim inspection (**ClaimWatch / 明辨**).
- **[MatrixStone Private AI Appliances](https://matrixstone.xcore.bot)** — On-premises private compute appliances (**矩石**) pairing domain-specialized local LoRA models with deterministic verification engines.
- **StarShield** — Offline DFIR, evidence integrity, and wire-fraud triage ([`starshield-forensics`](https://github.com/Ziqi/starshield-forensics))
- **TruthLens OpenAudit** — Scientific source-data verification and offline CLI tooling ([`truthlens-openaudit`](https://github.com/Ziqi/truthlens-openaudit) · [`openaudit-local`](https://github.com/Ziqi/openaudit-local))
- **AlphaDragon** — Internal point-in-time (`t <= T0`) out-of-sample quantitative research

Internal engineering components: **StarDeck** (event-driven multi-agent orchestration, static safety checks & approval records), **StarTrain** (deduplication & LoRA distillation), **StarExam** (isolated holdout evaluation & Rogan–Gladen judge calibration), **StarCraft** (dual-track blind code review), alongside open-source **DiffQuorum**.

---

## Open-Source Projects

| Project | What It Does | Distribution & Notes |
| :--- | :--- | :--- |
| **[StarShield Forensics](https://github.com/Ziqi/starshield-forensics)** `v0.6.0` | Offline stdlib-only Python DFIR CLI and 11-tool read-only MCP server (`starshield mcp`): Velociraptor Offline Collector ZIP integrity verification, PDF `/ObjStm` & `/ToUnicode` tamper diffing, Chromium/Electron LevelDB tombstone recovery (`.log` WAL, Snappy `.ldb`, `MANIFEST`), `RFC 3161` / `Ed25519` evidence sealing, PNG/JPEG/WebP/MP4 container screening, `CASE/UCO 1.3.0` & `Timesketch` export, and check-digit syntax validation. | PyPI (`PEP 740`) · `brew install Ziqi/tap/starshield-forensics` · [Portal](https://ziqi.github.io/starshield/) · [This Week in 4n6 (W48 2026)](https://thisweekin4n6.com/2026/11/29/week-48-2026/) · [TensorBlock](https://www.tensorblock.co/mcp/servers/github-ziqi-starshield-forensics-7f069a09) / [Glama](https://glama.ai/mcp/servers/Ziqi/starshield-forensics) MCP |
| **[TruthLens OpenAudit](https://github.com/Ziqi/truthlens-openaudit)** `v0.5.0` | Offline stdlib-only verifier and 19-tool read-only MCP server (`openaudit mcp`) using 50-significant-digit `Decimal` arithmetic: `GRIM`/`GRIMMER`/`CLOSURE-SPRITE`/`DEBIT`/`TIDES`, `SEM CR/AVE` feasibility bounds, 8-stream PRNG checks with plot-jitter exemption, vector-curve reuse detection, and `.xlsx`/`.pzfx`/`ClinicalTrials.gov v2`/`T0` Merkle ledger auditing. | PyPI (`PEP 740`) · [10,613-Record Observatory](https://ziqi.github.io/truthlens-openaudit/) · [Technical Note DOI](https://doi.org/10.5281/zenodo.24943547) · [TensorBlock](https://www.tensorblock.co/mcp/servers/github-ziqi-truthlens-openaudit-afad6a29) / [Glama](https://glama.ai/mcp/servers/Ziqi/truthlens-openaudit) MCP · *Manuscript under peer review. Reports arithmetic and structural inconsistencies; does not infer misconduct.* |
| **[OpenAudit-Local](https://github.com/Ziqi/openaudit-local)** `v0.5.1` | Offline CLI companion pairing two `71 MB` Apple Silicon MLX LoRA adapters (`lora-openaudit-slot-v6`, `lora-openaudit-table-v1`) with `truthlens-openaudit`: models extract verbatim JSON slots only; deterministic code computes all verdicts. Ships the 30-item `PUBLIC-REPRO-30` calibration suite and falls back to stdlib-only mode on non-MLX hosts. | MIT · [Preprint DOI](https://doi.org/10.5281/zenodo.25324274) · *Manuscript under peer review.* |
| **[DiffQuorum](https://github.com/Ziqi/diffquorum)** `v0.6.0` | Stdlib-only multi-agent coordination and verification library: file-locked shared state, blind peer diff review (`--diff-sha256`), declarative deck/DAG checks, Rogan–Gladen judge calibration (`95%` Wilson CI), isolated exam-vault verification, HMAC approval records, and zero-LLM regression checks for known failure modes (`93.1%` coverage). | `brew install Ziqi/tap/diffquorum` |
| **[StarHub Kit](https://github.com/Ziqi/starhub-kit)** `v1.3.0` | Declarative stdlib-only firewall and mesh policy compiler with a read-only MCP server (`starhub mcp`): compiles AI coding agent sandbox profiles (`--profile ai-sandbox`) across `nftables`, `macOS pf`, `Tailscale ACL`, `Sing-box`, and `iptables`, with topology security audits. | `brew install Ziqi/tap/starhub-kit` · `flake.nix` reproducible builds |

---

## Standards & Package Distribution

- **Homebrew Tap ([`Ziqi/homebrew-tap`](https://github.com/Ziqi/homebrew-tap))** — Formulae for macOS & Linuxbrew: `starhub-kit`, `starshield-forensics`, `diffquorum`, and [`kline-kronos-suite`](https://github.com/Ziqi/KLine-Kronos-Suite); release artifacts carry `SLSA Build Level 3` provenance.
- **Supply-Chain Baseline** — Linux Foundation **OpenSSF Best Practices Silver** across six repositories (`#16602`, `#16658`, `#16679`, `#16718`, `#16755`, `#17730`), OSPS Baseline Level 3 (self-assessed), `SLSA Build Level 3` provenance, PyPI `PEP 740` and `Ed25519`/Sigstore attestations, `SPDX-2.3` SBOMs, `FSFE REUSE 3.3`, `CodeQL` SAST, automated fuzz/coverage gates, and Software Heritage (`SWHID`) / Zenodo / `RFC 3161` archival.
- **Competition** — 3rd Place, Phantom Go, 4th China National Computer Games Championship (CAAI, 2010).

---

## 中文简介与核心项目

**[MatrixStone Labs（矩石智能）](https://matrixstone.xcore.bot)** 创始人 · 北京理工大学计算机科学与技术学士（2010 第四届全国计算机博弈锦标赛幻影围棋季军 · 中国人工智能学会 CAAI） · 12 年以上跨境清结算与高可靠系统工程经验。设计边界：**模型仅处理非结构化输入，算术校验、溯源与裁决全部由确定性代码执行。**

### 上游开源社区贡献

- **Velociraptor / LevelDB** — 为 Velociraptor 上游贡献纯 Go 的 Chromium/Electron LevelDB 状态恢复解析库与命令行工具（[`Velocidex/go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1)，Apache-2.0，已合入）。主仓原生 `leveldb()` VQL 插件（[`Velocidex/velociraptor#5257`](https://github.com/Velocidex/velociraptor/pull/5257)）、活体 LevelDB 文件尺寸刷新与 `Chrome.LocalStorage` 原生采集规则（[`Velocidex/velociraptor#5282`](https://github.com/Velocidex/velociraptor/pull/5282)）及配套社区规则（[`Velocidex/velociraptor-docs#1375`](https://github.com/Velocidex/velociraptor-docs/pull/1375)）均已合入。
- **`google/dfindexeddb`** — 在 [`google/dfindexeddb#92`](https://github.com/google/dfindexeddb/issues/92) 提交了 LevelDB WAL 单比特损坏下的 Castagnoli `CRC32C` 校验复现报告。
- **OWASP GenAI Data Security Initiative** — 提交中英双语间接提示词注入测试集 `TC-0456`–`TC-0467`（[`GenAI-Data-Security-Initiative#119`](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative/pull/119)，已合入）。

### 研发方向与共享组件

- **商业套件与私有算力**：
  - **[XCore 数字取证与合规套件](https://xcore.bot)**：面向金融、律所与政企机构的数证与合规工作台，覆盖跨境电诈资金链溯源与司法卷宗编排（**ClearLens / 明察**）、智能体与卡组织拒付争议仲裁（**PaySeal / 明断**）、贸易单证防篡改 KYB 核验（**PayAnchor / 明鉴**）、已发表科研源数据审计（**OpenAudit / 明审**）、多模态媒体真实性分诊（**TruthLens / 明镜**）与理赔核查（**ClaimWatch / 明辨**）。
  - **[MatrixStone 私有算力一体机](https://matrixstone.xcore.bot)**：面向政企本地部署的私有算力一体机（**矩石**），将垂直领域本地 LoRA 专精模型与确定性核验引擎一体化封装。
- **开源与研究主线**：**StarShield**（离线隔离环境数字取证与证据链完整性核验）、**TruthLens OpenAudit**（科研原始数据确定性核验与离线辅助工具）、**AlphaDragon**（内部量化研究环境，严格采用 `t <= T0` 时点数据以规避前视偏差）。
- **共享组件**：**StarDeck**（多智能体事件编排、静态安全检查与审批锚点）、**StarTrain**（语义去重与 LoRA 专用模型蒸馏）、**StarExam**（训练与评测题库物理隔离、Rogan–Gladen 评委校准）、**StarCraft**（双轨五分制盲审），以及开源协调库 **DiffQuorum**。

### 核心开源项目

- **[StarShield Forensics](https://github.com/Ziqi/starshield-forensics)**（`v0.6.0` · PyPI `PEP 740` · [项目门户](https://ziqi.github.io/starshield/)）：零外部依赖的离线 Python 数字取证 CLI 与 11 项只读 MCP 服务（`starshield mcp` / `brew install Ziqi/tap/starshield-forensics`）。支持 Velociraptor 离线采集器 ZIP 完整性校验、PDF `/ObjStm` 与 `/ToUnicode` 篡改差异比对、Chromium/Electron LevelDB 墓碑记录恢复（`.log` WAL、Snappy `.ldb`、`MANIFEST`）、`RFC 3161` / `Ed25519` 证据链封箱、常见媒体容器检视、`CASE/UCO 1.3.0` 与 `Timesketch` 导出；获 [This Week in 4n6（2026 第 48 周）](https://thisweekin4n6.com/2026/11/29/week-48-2026/) 报道。
- **[TruthLens OpenAudit](https://github.com/Ziqi/truthlens-openaudit)**（`v0.5.0` · PyPI `PEP 740` · [公开核验结果页](https://ziqi.github.io/truthlens-openaudit/) · [技术笔记 DOI](https://doi.org/10.5281/zenodo.24943547)）：仅使用 Python 标准库的科研源数据投稿前核验工具，采用 50 位有效数字十进制算术并提供 19 项只读 MCP 服务（`openaudit mcp`）。支持 `GRIM`/`GRIMMER`/`CLOSURE-SPRITE`/`DEBIT`/`TIDES`、`SEM CR/AVE` 闭区间与联合可行域校验、8 路 PRNG 与矢量曲线复用检视，以及 `.xlsx`/`.pzfx`/`ClinicalTrials.gov v2` 核验；公开核验结果覆盖 `10,613` 条记录（`10.3M+` 单元格）。*独立方法学工具，相关论文同行评审中；仅报告算术与结构不一致，不推断主观意图。*
- **[OpenAudit-Local](https://github.com/Ziqi/openaudit-local)**（`v0.5.1` · [预印本 DOI](https://doi.org/10.5281/zenodo.25324274)）：离线终端核验辅助工具，组合两个 `71 MB` Apple Silicon MLX LoRA 专用提取模型与 `truthlens-openaudit`。模型仅负责原文结构化槽位抽取，全部裁决均由确定性代码计算；内置 `30` 题 `PUBLIC-REPRO-30` 校准集，在非 MLX 主机自动降级为纯标准库核验。*相关方法学论文同行评审中。*
- **[DiffQuorum](https://github.com/Ziqi/diffquorum)**（`v0.6.0`）：纯标准库多智能体协同与验证库（`brew install Ziqi/tap/diffquorum`）。提供文件锁共享状态、匿名盲审以降低虚假共识风险（`--diff-sha256`）、声明式拓扑校验、Rogan–Gladen 评委校准、训考考库物理隔离检验、HMAC 审批记录及无需模型调用的回归约束机制（覆盖率 `93.1%`）。
- **[StarHub Kit](https://github.com/Ziqi/starhub-kit)**（`v1.3.0`）：零依赖声明式防火墙与组网策略编译器，内置只读 MCP 服务（`starhub mcp` / `brew install Ziqi/tap/starhub-kit` / `flake.nix` 可重现构建）。支持将 AI 编码智能体沙箱规则（`--profile ai-sandbox`）编译为 `nftables`、`macOS pf`、`Tailscale ACL`、`Sing-box` 与 `iptables` 配置并执行拓扑安全检查。

> **供应链基线与包分发**：旗下 6 个仓库通过 Linux 基金会 OpenSSF Best Practices Silver 认证（`#16602`、`#16658`、`#16679`、`#16718`、`#16755`、`#17730`），通过 [`Ziqi/homebrew-tap`](https://github.com/Ziqi/homebrew-tap) 提供 `starhub-kit`、`starshield-forensics`、`diffquorum` 与 [`kline-kronos-suite`](https://github.com/Ziqi/KLine-Kronos-Suite) 的包定义（发布产物附带 SLSA Level 3 溯源证明）。
