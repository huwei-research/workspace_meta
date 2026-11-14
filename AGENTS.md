# 科研工作区说明

本文件说明工作区的项目导航、文件职责与仓库组织。通用行为要求沿用用户级AGENTS.md，其维护源为[通用工作要求](research_harness/policies/core_rules.md)。

## 项目定位

本工作区按研究问题组织项目。通过[项目导航](PROJECTS.md)或实际目录定位目标，阅读目标项目的AGENTS.md及当前任务相关的README和状态片段；进入有专门规则的子目录时，继续读取适用于该目录的AGENTS.md。

## 文件职责与维护入口

- 项目AGENTS.md说明项目身份、真实入口、特殊数学条件与可用检查，并指向该项目明确指定的唯一当前状态入口。
- 每个逻辑项目另指定一份统一Markdown科研过程日志，默认research_log.md，沿用已有等价入口；各类科研实质推进后记录时间、问题、操作、核心结论、依据及下一步。大规模数据配套可上传、低内存读取的精简版本与内容说明。具体字段、保存和同步要求见[项目管理说明](research_harness/policies/project_management.md)。
- projects.json登记逻辑项目、关联仓库与各仓库角色；PROJECTS.md由它生成，作为阅读导航。
- workspace-repos.json登记仓库远端与分支信息；研究进展和结论由项目内文件维护。
- research_harness/policies维护通用要求和详细规范；research_harness/skills维护专业方法。命名、路径、运行与存储细则见[项目管理说明](research_harness/policies/project_management.md)，维护工具用法见[使用指南](research_harness/README.md)。

## 仓库组织

工作区根仓库workspace-meta、各项目仓库和research_harness分别拥有独立的Git边界。识别边界时同时检查.git目录和.git文件；暂存操作限定于目标仓库，避免从父仓递归暂存子项目。

## 目录类别

| 类别 | 职责 |
|---|---|
| Research | 研究源码、证明、实验与探索 |
| Publish | 确定版本论文与交付构建；可编辑主稿在研究主仓 |
| Public | 可分发软件代码；远端可见性以实际配置为准 |
| Experimental | 轻量探索与原型，按项目需要使用Git |
| LiteratureLibrary | 文献资料及相关工具服务 |
| Personal | 个人资料，具体保存与访问要求见该目录的AGENTS.md |
| Archive | 历史归档，具体内容和保存要求查阅对应归档说明 |

一个逻辑项目可以关联多个类别下的仓库，具体分工以projects.json及项目入口说明为准。

## 研究主源与交付方向

研究项目的算法、实验、结果、理论、可编辑论文及技术文档统一在 Research 主仓维护；Experimental 原型沿用自身主仓。Publish/Public 在版本确定后接收交付副本。独立软件、服务与共享包装工具按 projects.json 中明确登记的例外维护。
projects.json 的 ownership 指定实际主源和待整理状态，各仓 AGENTS 的 project-ownership 声明必须一致。旧布局尚未迁移时登记 pending_consolidation，保留实际文件位置；下一次实质修改前归并受影响源文件与依赖，禁止仅改登记就声称迁移完成。
新建项目、改变仓库分工、迁移主源或准备交付时，从工作区执行 `python research_harness/tools/check_project_ownership.py --workspace . --project PROJECT_ID`。退出码 1 为声明错误，2 为仍有待归并来源；先处理涉及的项目再交付。日常局部研究无需反复运行全工作区检查。
导出前核对副本的独有修改，保存版本/摘要、文件清单与验证结果；冻结资产和原始结果保持原有保存要求。此次核查与待办见 [项目主源核查](research_harness/docs/project_ownership_audit_20261110.md)。
