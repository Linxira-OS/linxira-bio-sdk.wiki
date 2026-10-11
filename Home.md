# Linxira Bio SDK — 使用指南

欢迎使用 Linxira Bio SDK！这是一个本地优先、agent 原生(agent-native)的生物信息学分析平台,提供 **132 项版本化能力**(129 可用、2 计划中、1 实验性)、**46 个 agent 技能包**与 **12 个可安装工作流包**,覆盖序列、结构、表达、变异、比较基因组、化学、模拟器与医学组学等全流程。当前版本 **v1.1.3**:除云端/GPU 批次外,全部能力本地执行。

## 平台优先级(Linux 优先)

- **Linux 为第一优先工况**:平台基线是我们的 Arch 系发行版;所有正式基准与验收数据一律以 Linux 复现为准。
- **Debian (bookworm)** 为兼容提供者(工作站/服务器/HPC)。
- **Windows (x86_64)** 为开发机平台:用于开发与桌面预览,不是基准数据的来源工况。
- macOS 暂非测试/打包目标;WSL 内可直接跑 Linux 侧全部门禁。

## 快速开始

```bash
# 1. 环境检测
linxira-bio environment audit --json

# 2. 序列统计
linxira-bio sequence stats sequences.fa --json

# 3. FASTQ 质量控制
linxira-bio fastq qc reads.fastq --json

# 4. 细胞谱系模拟(种子化、字节级可复现)
linxira-bio simulate cell lineage.tsv --time 120 --seed 42 --json

# 5. 导出结果
linxira-bio export table result.json result.xlsx
```

## 能力亮点(v1.1.x)

- **化学轨**:`chemistry.dock.v1`(native AutoDock Vina 编排)、`chemistry.conformers.v1`(ETKDGv3 种子化构象)、`chemistry.descriptors.v1`(RDKit)。
- **模拟器**:`simulate.sequence.v1` / `simulate.reads.v1`(基准燃料)与 `simulate.cell.v1`(Gillespie 精确随机动力学的机制型细胞谱系模拟,跨机字节级复现)。
- **基准**:`benchmark.run.v1` 与多后端三路一致性核对(python/r/rust)。
- **表达与医学组学**:批次效应校正(`expression.batch-correct.v1`)、单细胞 QC、PGx、空间转录组、微生物组、代谢组、生存分析(均研究用途)。

## 能力目录

132 项能力按域分组,见 [[Capabilities|能力目录]];完整命令行见 [[CLI-Reference|CLI 命令参考]]。每个能力遵循 `<domain>.<verb>.v1` 契约,同一契约贯穿 CLI、worker、MCP、GUI 与 SDK。

## 输出格式

所有分析结果均为结构化 JSON(带版本化信封),支持导出为 CSV、TSV、JSON、JSONL、XLSX 与生信传统格式(FASTA/BED/GFF3/GTF/VCF/SAM)。

## 桌面应用

包含原生 Rust 桌面应用 (`linxira-bio-ui`,无 WebView),4 步分析工作流、中英文切换、交互式 3D 结构查看器,见 [[Desktop-App|桌面应用]]。

## Agent 集成

内置助手遵循受约束的 6 步工作流,可经 MCP 接入 Codex / OpenCode 等外部 agent,见 [[Agent-Integration|Agent 与 SDK 集成]]。

## 发布获取

当前可获取版本为 **v1.1.3**;早于 v1.1.3 的 tag 与发布件已于 2026-10-10 随仓库历史重写撤回,见 [[Versions|版本历史]]。

## 相关链接

- [GitHub 仓库](https://github.com/Linxira-OS/linxira-bio-sdk)
- [官网](https://linxira-os.github.io/bio-sdk/)
- [能力文档](https://github.com/Linxira-OS/linxira-bio-sdk/tree/main/docs/capabilities)
- [Linxira-OS 组织](https://github.com/Linxira-OS)
