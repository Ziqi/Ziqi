<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/raptor-boundary-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/raptor-boundary-light.svg">
  <img alt="Models extract; deterministic code decides." src="assets/raptor-boundary-dark.svg" width="100%">
</picture>

## Ziqi

Founder, **[MatrixStone Labs](https://matrixstone.xcore.bot)** · Beijing  
B.S. in Computer Science, Beijing Institute of Technology (*3rd Place, Phantom Go — 4th China National Computer Games Championship, CAAI 2010*) · 12+ years building cross-border financial clearing and high-reliability verification systems.

> **Models extract; deterministic code decides.**  
> Where AI is used, neural models reduce messy inputs to candidate structure; zero-dependency code verifies the **raw bytes** (`"rb"`), **50-digit interval arithmetic**, and **cryptographic provenance** before any output is trusted.

### Systems

| System | Deterministic Role | Proof |
| :--- | :--- | :--- |
| **[TruthLens OpenAudit](https://github.com/Ziqi/truthlens-openaudit)** | 50-digit `Decimal` closed-interval & lattice verifier for published scientific data (`0 deps` · 19-tool MCP · *reports arithmetic/structural inconsistencies only*) | [10,613-Record Observatory](https://ziqi.github.io/truthlens-openaudit/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24943547) |
| **[OpenAudit-Local](https://github.com/Ziqi/openaudit-local)** | Pairs `2 × 71 MB` Apple Silicon MLX LoRA slot extractors with `truthlens-openaudit` as the deterministic referee (`PUBLIC-REPRO-30`) | [Preprint DOI](https://doi.org/10.5281/zenodo.25324274) · `MIT` |
| **[StarShield Forensics](https://github.com/Ziqi/starshield-forensics)** | Read-only (`"rb"`) DFIR engine & 11-tool MCP: Velociraptor ZIP reconciliation, LevelDB WAL/SSTable tombstone carving, PDF `/ObjStm` diffs & `RFC 3161` sealing (`0 deps`) | `PyPI` · `brew` · [This Week in 4n6](https://thisweekin4n6.com/2026/11/29/week-48-2026/) |
| **[DiffQuorum](https://github.com/Ziqi/diffquorum)** | Hash-blinded diff review (`SHA-256`), isolated holdout vaults & Rogan–Gladen statistical evaluator calibration (`0 deps`) | `brew` · `OpenSSF Silver` |
| **[StarHub Kit](https://github.com/Ziqi/starhub-kit)** | Declarative AI-sandbox & mesh firewall compiler targeting `nftables`, `macOS pf`, `Tailscale ACL` & `Sing-box` (`0 deps`) | `brew` · `Nix` · `SLSA L3` |

### Upstream

- **[Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)** & **[go-leveldb](https://github.com/Velocidex/go-leveldb)** (`Go`) — Pure-Go Chromium/Electron LevelDB state-recovery engine ([`go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1)), native `leveldb()` VQL plugin ([`#5257`](https://github.com/Velocidex/velociraptor/pull/5257)), and live WAL refresh + `Chrome.LocalStorage` ([`#5282`](https://github.com/Velocidex/velociraptor/pull/5282), shipped in `v0.77.6`).
- **[moov-io/ach](https://github.com/moov-io/ach)** (`Go`) — Fixed `nil`-`Addenda02` dereference panic in `BatchMTE.InvalidEntries` across NACHA financial clearing reader and validation paths ([`#2119`](https://github.com/moov-io/ach/pull/2119)).
- **[OWASP GenAI Security](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative)** — Bilingual indirect prompt-injection test cases for financial triage workflows ([`#119`](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative/pull/119)).

### 中文简介

**[MatrixStone Labs（矩石智能）](https://matrixstone.xcore.bot) 创始人** · 北京理工大学计算机科学与技术学士（2010 第四届全国计算机博弈锦标赛幻影围棋季军 · CAAI） · 12+ 年跨境金融清结算与高可靠系统工程经验。  
**模型提取，代码裁决** —— 凡引入模型处仅做原文结构化抽取；原始字节解析（`"rb"`）、50 位十进制闭区间算术与密码学证据封签全部由**零外部依赖的确定性代码**执行。核心解析引擎已合入 **Velociraptor** 与 **Moov ACH** 上游主仓，6 个开源仓库获 **Linux 基金会 OpenSSF Silver（银牌）** 认证。

---

<sub>OpenSSF Best Practices Silver (×6) · SLSA Build L3 · PyPI PEP 740 · <a href="https://github.com/Ziqi/homebrew-tap">Ziqi/homebrew-tap</a> · ORCID <a href="https://orcid.org/0009-0009-8338-0363">0009-0009-8338-0363</a> · <a href="mailto:xiaoziqi@gmail.com">xiaoziqi@gmail.com</a> · <a href="https://x.com/sinoziqi">@sinoziqi</a> · <a href="https://bsky.app/profile/sinoziqi.bsky.social">Bluesky</a></sub>
