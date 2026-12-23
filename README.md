<div align="center">
  <img src="./assets/hermes-portfolio-hero.svg" alt="zapabob — AI systems engineering and open-source contribution portfolio" width="100%" />
</div>

<h1 align="center">Ryo Minegishi (@zapabob) — AI Systems Architect</h1>

<p align="center">
  <strong>Bare-Metal Inference Optimization · Secure Agentic Infrastructure · Cognitive Memory · Scientific ML</strong>
</p>

<p align="center">
  <a href="https://github.com/NousResearch/hermes-agent/commits/main/?author=zapabob">
    <img src="https://img.shields.io/badge/Hermes_Agent-Commit_Evidence-0EA5E9?style=for-the-badge&logo=github" alt="Hermes Agent commit evidence" />
  </a>
  <a href="https://github.com/zapabob/Strata">
    <img src="https://img.shields.io/badge/Strata-Fork_Development-00A884?style=for-the-badge&logo=github" alt="Strata fork development" />
  </a>
  <a href="https://github.com/sponsors/zapabob">
    <img src="https://img.shields.io/badge/Sponsor-Open_Source-EC4899?style=for-the-badge&logo=githubsponsors" alt="Sponsor zapabob" />
  </a>
</p>

## Vertical Architecture Stack

> **Bridging mathematical modeling (Spin(8), Gated DeltaNet, Non-Commutative Geometry) with bare-metal CUDA efficiency, deterministic OS resource bounds, and fail-closed agentic execution.**

I architect and optimize AI systems across the full vertical stack—from **custom CUDA kernels and Win32/OS-level memory governance** to **zero-trust autonomous agent harnesses and semantic-graph memory**. My engineering workflow centers on deterministic verification, subprocess credential isolation, and specification-driven development (`DESIGN.md` / `AGENTS.md`).

<div align="center">
  <img src="./assets/vertical-architecture-stack.svg" alt="Vertical AI Systems Architecture Stack from L1 Bare-Metal CUDA Kernels to L4 Autonomous Agent Harnesses" width="100%" />
</div>

## Open-source contribution evidence

This snapshot separates code authorship, co-author credit, committers, salvage lineage, and pull-request state. Those signals overlap, so the counts below are not additive. The evidence was checked against the public GitHub repositories on 2026-11-01 JST.

<div align="center">
  <img src="./assets/hermes-contribution-map.svg" alt="Contribution provenance map for Hermes Agent and Strata, distinguishing authored commits, co-authors, maintainer committers, salvage references, and pull-request status" width="100%" />
</div>

### Hermes Agent

The public `main` history contains 18 commits with `zapabob` as the GitHub author. Fourteen of those commits name a maintainer as committer, and four contain a `Co-authored-by` trailer. The latter two categories overlap with the author-commit count; they describe credit metadata, not additional commits.

The author-filtered pull-request search returns 164 PRs: 1 merged, 5 open, and 158 closed without merge. Twenty-two PR descriptions explicitly mention salvage. That records the stated lineage or continuation context; it does not mean every patch was accepted upstream.

<div align="center">
  <img src="./assets/hermes-impact-dashboard.svg" alt="Dated Hermes Agent and Strata contribution metrics and pull-request states" width="100%" />
</div>

| Evidence type | Example | State and attribution |
| --- | --- | --- |
| Merged PR | [#68382 — update protobufjs](https://github.com/NousResearch/hermes-agent/pull/68382) | Merged 2026-07-29 |
| Salvage / continuation | [#114613 — provider fallback policy](https://github.com/NousResearch/hermes-agent/pull/114613) | Closed without merge; body preserves the original implementation and Omar Baradei’s authorship from [open PR #63418](https://github.com/NousResearch/hermes-agent/pull/63418) |
| Salvage of an incomplete fix | [#70343 — GitHub Skills Hub fetches](https://github.com/NousResearch/hermes-agent/pull/70343) | Closed without merge; describes follow-up work on #63920 |
| Open proposal | [#126301 — recover partial Windows pauses](https://github.com/NousResearch/hermes-agent/pull/126301) | Open at the snapshot date |
| Open proposal | [#142749 — share the compression token budget](https://github.com/NousResearch/hermes-agent/pull/142749) | Open at the snapshot date |

Additional source links: [all author-attributed upstream commits](https://github.com/NousResearch/hermes-agent/commits/main/?author=zapabob), [all authored Hermes PRs](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+author%3Azapabob), and [the upstream Hermes Agent repository](https://github.com/NousResearch/hermes-agent).

### Strata

`zapabob/Strata` is a fork of [Niko1221/Strata](https://github.com/Niko1221/Strata). At this snapshot, its `main` has 208 commits ahead of and none behind the upstream `main`; all 208 commits identify `zapabob` as author, and 33 include co-author trailers. These are fork-development figures, separate from upstream acceptance.

One upstream change has maintainer-preserved credit: [PR #3954](https://github.com/Niko1221/Strata/pull/3954) is closed without a merge record, while its change appears in [an upstream commit authored by zapabob and committed by Niko1221](https://github.com/Niko1221/Strata/commit/c7833932a1a3515bb6e4f4c27255f4bb90a53fc4). The fork also has three open proposals: [#4248 — local inference silence timeout](https://github.com/Niko1221/Strata/pull/4248), [#4249 — 1K/2K local GGUF contexts](https://github.com/Niko1221/Strata/pull/4249), and [#4250 — record child absence before publishing host state](https://github.com/Niko1221/Strata/pull/4250).

### Representative engineering areas

| Area | Examples |
| --- | --- |
| Bare-metal CUDA & inference kernels | Template-specialized register-spill elimination (`UNGROUPED=true`), Spin(8) & GDN updates, orthogonal KV-cache quantization |
| OS & hardware resource governance | Win32 Job Objects & `SetProcessWorkingSetSizeEx` hard limits (`win32_memory_guard.hpp`), automated preflight harnesses for 16GB VRAM / 32GB RAM |
| Agent security and data boundaries | Zero-trust subprocess credential isolation, GHSA/responsible vulnerability disclosure, SSRF redirect checks, credential-path filtering, archive extraction limits |
| Runtime reliability & cognitive memory | Tool-call preservation, compression budget recovery, semantic-graph long-term memory with Obsidian sync and 3D visualization |
| Desktop and cross-platform work | Windows-native agent workstation harness, Windows update recovery, standard-pipe handling, local-provider lifecycle control |

## Selected projects

| Project | Focus | Why it matters |
| --- | --- | --- |
| [Strata](https://github.com/zapabob/Strata) | Upstream fork & bare-metal CUDA / Win32 optimization for local inference | 208+ commit fork delta with register-spill elimination, Spin(8) KV quantization, and deterministic 16GB VRAM / 32GB RAM memory clamping |
| [hermes-agent-windows](https://github.com/zapabob/hermes-agent-windows) | Windows-native autonomous agent workstation harness | Zero-trust subprocess credential isolation, Git CRUD tooling, and fail-closed process-tree control |
| [hermes-agent](https://github.com/zapabob/hermes-agent) | Agent runtime, plugins, tools, desktop and local AI workflows | Ongoing implementation, salvage lineage, security auditing, and upstream contribution work |
| [hakua-memory](https://github.com/zapabob/hakua-memory) | Cognitive long-term memory engine for local AI agents | Semantic graph storage, bi-directional Obsidian reflection sync, and Three.js 3D knowledge visualization |
| [Turboquant-CUDA](https://github.com/zapabob/Turboquant-CUDA) | KV-cache quantisation and CUDA measurement | Reproducible LLM systems analysis and model-efficiency experiments |
| [multi-target-pIC50-predictor](https://github.com/zapabob/multi-target-pIC50-predictor) | Transformer-based drug-discovery modelling | Scientific ML with molecular descriptors, receptor targets and Optuna |
| [elastic-looped-transformer](https://github.com/zapabob/elastic-looped-transformer) | Experimental Transformer research | Architecture implementation, self-distillation and GRPO experiments |
| [jaxa-earth-vrchat-terrain](https://github.com/zapabob/jaxa-earth-vrchat-terrain) | Earth-observation to VR pipeline | Data engineering across JAXA inputs, Blender, Unity and VRChat |
| [liltoon-pcss-extension](https://github.com/zapabob/liltoon-pcss-extension) | Unity shader tooling | Production-minded C# and Unity extension development |

## Engineering Standards & Workflow

* **Spec-Driven Development:** Repositories are anchored by root-level `DESIGN.md` (architectural invariants) and `AGENTS.md` (deterministic SOPs for human/AI collaboration), ensuring asynchronous clarity and reproducible execution.
* **Fail-Closed Verification:** Systems are built with explicit memory guards, preflight audits, and security boundaries that halt deterministically on invariant violations.

## Engineering stack

```text
Systems & GPU  CUDA · C++20 · Rust · Win32 API · Docker · Windows · Linux
AI / ML        Python · PyTorch · Transformers · llama.cpp · RDKit · Optuna
Agent Systems  Hermes Agent · Subprocess Isolation · MCP · Cognitive Graph Memory
Frontend       TypeScript · React · Electron · Three.js · WebUI · TUI
Formal & 3D    Lean 4 · Coq · C# · Unity · Blender · VRChat
```

<details>
<summary><b>🇯🇵 日本語プロフィール / Japanese Executive Summary（クリックで展開）</b></summary>
<br>

### 峯岸 亮 (Ryo Minegishi / `@zapabob`)
**AIシステムアーキテクト / 推論基盤・自律エージェント基盤エンジニア**

数理モデル（Spin(8)、Gated DeltaNet、非可換幾何学等）の理論実装から、カスタムCUDAカーネルによるベアメタル推論最適化、OSレベルのメモリ制御、そしてエンタープライズ水準のセキュリティを備えた自律型AIエージェント基盤までを垂直統合で設計・実装しています。

#### 主な技術実績・コントリビューション
1. **推論基盤「Strata」におけるCUDA最適化とOSリソース制御**
   * テンプレート特殊化（`UNGROUPED=true`）による Spin(8) / GDN カーネルのレジスタスピル解消および Spin(8) 直交KVキャッシュ量子化の実装。
   * 16GB VRAM / 32GB システムRAM環境でOOM（メモリ枯渇）を物理的に防ぐ、Win32 API (`SetProcessWorkingSetSizeEx`) と Job Object によるハードリミット制御（`win32_memory_guard.hpp`）および自動プリフライト検証基盤を構築。
2. **自律型AIエージェント「Hermes-Agent」のセキュリティ監査・Windowsネイティブ移植**
   * サブプロセス起動時のクレデンシャル漏洩リスク等の脆弱性を特定し、Responsible Disclosure（GHSA相当・企業向け脆弱性報告）を実施。
   * 環境変数サニタイズとプロセスツリー管理を徹底した `hermes-agent-windows` を独自設計。
3. **認知型長期記憶「hakua-memory」＆独自LLM開発**
   * セマンティックグラフ記憶、Obsidian双方向同期、自律的自己省察ループ、Three.jsによる3D知識グラフ可視化を統合した長期記憶基盤を開発。
   * 独自LLM（AEGISシリーズ等）の学習・量子化、および主要ベンチマーク（GSM8K, MATH, ARC-C, MMLU, ELYZA等）での定量評価パイプラインを構築。

#### 開発スタイル・学術背景
* **仕様駆動開発（Spec-Driven）：** 全プロジェクトに `DESIGN.md` と `AGENTS.md` を配置し、非同期・テキストベースで再現性と堅牢性の高い開発を遂行。
* **学術背景：** 東京理科大学 理学部第二部化学科 / 放送大学 教養学部 心理と教育コース。化学・数理物理のモデリング力と認知心理学の知見をAIアーキテクチャ設計に統合しています。

</details>

## Contact & Availability

- **Open to:** AI Systems Architect, Inference Optimization Engineer, Agentic Infrastructure / Security Roles (Full-Remote / Contract / Full-Time)
- GitHub: [@zapabob](https://github.com/zapabob)
- X: [@zapabob_ouj](https://x.com/zapabob_ouj)
- Sponsorship: [GitHub Sponsors](https://github.com/sponsors/zapabob)
