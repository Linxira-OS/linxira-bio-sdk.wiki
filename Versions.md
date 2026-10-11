# 版本历史

所有里程碑均合并到 `main`、打 tag 并触发三平台自动发布。**当前可获取版本:v1.1.3。**

> 2026-10-10:仓库历史完整重写(清理一次意外提交的凭据),早于 v1.1.3 的 tag 与发布件同时撤回;
> 请在 Releases 页获取 v1.1.3 起的工件。

## v1.1.3 (当前)

- `simulate.cell.v1` — 机制型细胞谱系模拟:Telegraph 双态启动子随机表达 + Monod 底物耦合 + 二项分裂;Gillespie 精确直接法、xoshiro256 种子、**跨机字节级可复现**(批 I 插队交付)。
- `expression.batch-correct.v1` — ComBat 参数化批次校正(python / r 双后端字节一致)。
- 计划文档:round-5 多平台租赁计划(摩尔 S4000 / 昇腾 910 系 / NVIDIA 随时插点;AIVC 与 cellpose 轨提级)。
- 目录:132 能力 / 46 技能 / 12 工作流包。

## v1.1.2

- GPU/云租赁验证批次:双厂商原生内核套件(MTT S4000 vs vGPU-32GB)、带宽孪生假说实测、对接收敛性与跨厂确定性研究;存储/内存带宽维度补齐。
- `simulate.sequence.v1` + `simulate.reads.v1`(种子化合成一期)、`sequence.ssr.v1`(rust/pytrf/Biostrings 三后端 parity)、`peak.annotate.v1`。
- GPU 主机抽象层 `GpuBackend`、统一内存 `MemoryModel`、aarch64 可编译性。

## v1.1.1

- 变异断链闭合:`variant.call.v1`(bcftools mpileup+call)、`alignment.markdup.v1`、`alignment.window-depth.v1`、长读 `--bam` 排序输出。
- 化学轨首发:`chemistry.dock.v1`、`chemistry.conformers.v1`。
- `expression.normalize.v2`(tpm/fpkm/rpkm 长度归一化);硬件档位模型(H/M/G 系列)定案。

## v1.1.0

- Benchmark 框架进入实用:`benchmark.run.v1` + 三路一致性核对(六项多后端能力、批量扫描归档);MCP server 进入发布包。
- 可续跑工作流、容器执行模式与执行契约;双语文档站点生成。
- 发布格式评估(AppImage / Windows zip+installer / macOS 源码)、`ETHICAL_USE.md`。

## v1.0.0

**纯本地能力里程碑**:本地完成全部规划能力,云端/GPU 保持计划。

- `medical.pharmacogenomics.v1` — PGx 星号等位基因解读(GRCh38 离线表,纯 Rust)
- `medical.spatial-transcriptomics.v1` — 10x 稀疏矩阵汇总(纯 Rust)
- `medical.microbiome.v1` — Kraken2 分类 + α 多样性(纯 Rust)
- `medical.survival.v1` — Cox 比例风险模型(R 包,CRAN 哈希锁)
- `medical.metabolomics.v1` — mzML 质谱峰值检测(纯 Rust)
- `chemistry.descriptors.v1` — RDKit 理化描述符(Python 包,PyPI 哈希锁)
- UI 视觉打磨;目录:115 能力 / 35 技能 / 5 工作流包

## v0.3.0

- `metagenomics.classify.v1` — Kraken2 分类与丰度表(黄金测试)
- 可续跑工作流清单(resume schema、完成态重放、输出目录保护)
- 容器执行模式(docker/podman 探测、路径重映射、确定性 stub 测试)

## v0.2.0

- `core_compatibility` 版本契约(清单 schema v2、worker/CLI 拒绝不匹配)
- 运行时目录(`LINXIRA_BIO_WORKFLOW_ROOT` 相对路径 + 嵌入回退)
- Agent 工具链冒烟:Codex + OpenCode 全技能安装端到端;MCP stdio 冒烟

## v0.1.x (基线)

- v0.1.1:预发布基线,本地核心能力集
- v0.1.0:初始可用

## 路线

- **Linux 优先**:平台基线为我们的 Arch 系发行版,正式基准与验收一律以 Linux 复现为准;Windows 为开发机。
- GPU/NPU 厂商轨:摩尔线程(cudarc-musa)、NVIDIA(cudarc/wgpu)、昇腾(cann-rs/torch_npu)、AMD(协助测试包)。
- Phase 4(物理拆分):core 树与 methods 树物理分离,拆分就绪检查已内建。
- Python SDK:CLI 契约稳定后发布;MCP:能力与结果 schema 稳定后发布(当前 MCP 服务器已可用)。
