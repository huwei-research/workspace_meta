---
trigger: model_decision
description: Apply when locating projects, checking multi-repo source/delivery relationships, or resolving special state entries in 2026Projects.
---

# 2026Projects 项目导航与主源索引

> 权威登记源：[projects.json](../../projects.json) 与 [PROJECTS.md](../../PROJECTS.md)。各项目最新研究状态以其自身入口为准。

## 1. Research 研究主仓与交付映射

| `project_id` | 项目 | 研究主源 | 关联交付/遗留仓 | 特殊状态入口 / 备注 |
|---|---|---|---|---|
| `barn` | BARN | `Research/barn` | `Public/barn-solver` | `STATE.md` |
| `buptr` | BUPTR | `Research/buptr` | `Publish/buptr_paper` (`legacy_source`), `Public/buptr` | **`pending_consolidation`**：v17.0/v17.5 工作稿仍在 `Publish/buptr_paper`，下一次实质修改前须先归并 |
| `disgrem` | DisGRem | `Research/disgrem` | `Publish/disgrem_paper`, `Public/disgrem` | 四项目统一交付规范 |
| `forn` | FoRN | `Research/forn` | — | `STATE.md` |
| `frost` | FROST | `Research/frost` | — | 日志位于 `docs/results_log.md` |
| `matro` | MATRO | `Research/matro` | `Publish/matro_paper`, `Public/matro` | 四项目统一交付规范 |
| `memotro` | MemOTRO | `Research/MemOTRO` (`memotro`) | — | `STATE.md` |
| `nm_geometry` | NMGeometry | `Research/nm_geometry` | `Publish/nm_geometry_paper`, `Public/nm_geometry` | 四项目统一交付规范；日志位于 `research_notes/revision-log.md` |
| `nm_information` | NMInformation | `Research/nm_information` | — | `STATE.md` · `VERSION_MAP.md` |
| `orbit` | QuantumORBIT_DFO | `Research/quantum_orbit_dfo` | `Public/qstr` | 唯一状态入口：`SCIENTIFIC_STATE.md` |
| `pico` | QuantumPICO_BARN | `Research/quantum_pico_barn` | `Public/qgrn` | 唯一状态入口：`SCIENTIFIC_STATE.md` |
| `ritro` | RITRO | `Research/RITRO` (`ritro`) | `Publish/ritro_paper`, `Public/ritro` | 四项目统一交付规范 |
| `rssm` | RSSM | `Research/rssm` | — | `STATE.md` |
| `seertr` | seertr | `Research/seertr` | — | `STATE.md` |
| `sqzo` | SQZO | `Research/sqzo` | — | `STATE.md` |

## 2. Experimental 实验原型主仓

- `Experimental/quasi_newton`（导航入口；当前科学状态与日志在 `curvature_compression/STATE.md` 与 `curvature_compression/research_log.md`）
- `Experimental/self_correcting`
- `Experimental/metricized_muon_p0`
- `Experimental/jev_feasibility`（唯一状态入口：`SCIENTIFIC_STATE.md`）
- `Experimental/railway_maintenance`
- `Experimental/simplex_curvature_probe`
- `Experimental/crn_policy_search`
- `Experimental/safe_rl_filter_probe`
- `Experimental/storm_trpo_feasibility`

## 3. 独立维护源与边界目录

- **独立源（`independent`）**：`Publish/ArXiv`（共享论文包装）、`Public/math_research_harness`（独立软件产品）、`LiteratureLibrary/research_lit_harness`（可选文献服务）、`research_harness`（科研规则与方法统一维护源）。
- **边界目录（`boundaries`）**：`Personal/`（仅导航，无授权禁读正文）、`Archive/`（冻结保留）、`Experimental/lean-libraries`（第三方，排除）、`HelloAlgo`（外部学习，排除）。
