# 工作流包 (Workflow Packs)

第一方 Python/R 工作流脚本位于仓库 `workflows/`,带清单(manifest)、输入/输出 schema、测试、依赖锁与许可证声明。它们是**本地可选后端**:发布包不捆绑第三方解释器、包、数据库或模型。`linxira-bio workflow run` 在直接调用已批准的本机解释器前先验证每个包。已编目 (cataloged) 的包 ≠ 已安装运行时或可用分析能力。

共 **12 个工作流包**,全部遵循 manifest schema v2(`core_compatibility` 契约,可续跑 resume)。

| 包 ID | 版本 | 运行时 | 入口 | 能力 | 许可证 |
|---|---|---|---|---|---|
| `org.linxira.batch-combat-py` | v0.1.0 | python | `src/run_combat.py` | `expression.batch-correct.v1` | AGPL-3.0-or-later |
| `org.linxira.batch-combat-r` | v0.1.0 | r | `src/run_combat.R` | `expression.batch-correct.v1` | AGPL-3.0-or-later |
| `org.linxira.benchmark-python` | v0.1.0 | python | `src/benchmark_harness.py` | `sequence.stats.v1` (别名 `enrichment.overrepresentation.v1,expression.pca.v1,fastq.qc.v1,set.venn.v1,structure.pdb.summary.v1,variant.stats.v1,sequence.ssr.v1`) | AGPL-3.0-or-later |
| `org.linxira.benchmark-r` | v0.1.0 | r | `src/benchmark_harness.R` | `sequence.stats.v1` (别名 `enrichment.overrepresentation.v1,expression.pca.v1,fastq.qc.v1,set.venn.v1,structure.pdb.summary.v1,variant.stats.v1,sequence.ssr.v1`) | AGPL-3.0-or-later |
| `org.linxira.bulk-expression-deseq2` | v0.2.0 | r | `src/run_deseq2.R` | `expression.differential.v1` (别名 `medical.bulk-rnaseq.v1,expression.deseq2.v1`) | AGPL-3.0-or-later |
| `org.linxira.chemistry-conformers-rdkit` | v0.1.0 | python | `src/conformers.py` | `chemistry.conformers.v1` | AGPL-3.0-or-later |
| `org.linxira.chemistry-descriptors-rdkit` | v0.1.0 | python | `src/descriptors.py` | `chemistry.descriptors.v1` | AGPL-3.0-or-later |
| `org.linxira.expression-wgcna` | v0.1.0 | r | `src/run_wgcna.R` | `expression.wgcna.v1` | AGPL-3.0-or-later |
| `org.linxira.medical-survival` | v0.1.0 | r | `src/run_survival.R` | `medical.survival.v1` | AGPL-3.0-or-later |
| `org.linxira.sequence-conversion-biopython` | v0.1.0 | python | `src/convert_sequences.py` | `sequence.convert.biopython.v1` | AGPL-3.0-or-later |
| `org.linxira.visualization-ggplot2` | v0.1.0 | r | `src/render.R` | `plot.render.v1` | AGPL-3.0-or-later |
| `org.linxira.visualization-matplotlib` | v0.1.0 | python | `src/render.py` | `plot.render.v1` | AGPL-3.0-or-later |

## 用法

```bash
# 列出已编目包
linxira-bio workflow packs [--json]

# 运行包(请求/结果均为 schema v2 信封)
linxira-bio workflow run org.linxira.medical-survival request.json result.json
```

## 执行安全

- 每个包在调用前经 `validate_workflow_request` / `validate_workflow_result` 校验身份(能力、作业 ID)与 `core_compatibility` 版本匹配。
- 依赖锁含 SHA-256 哈希;文件哈希不匹配即失败(`workflows/tests/test_pack_manifests.py` 强制)。
- 具备历史实测对位的能力会写入 `runtime-preferences.json`(wall/峰值内存/一致性),供默认后端选择。
