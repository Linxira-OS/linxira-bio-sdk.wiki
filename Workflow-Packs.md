# 工作流包 (Workflow Packs)

第一方 Python/R 工作流脚本位于仓库 `workflows/`,带清单(manifest)、输入/输出 schema、测试、依赖锁与许可证声明。它们是**本地可选后端**:发布包不捆绑第三方解释器、包、数据库或模型。`linxira-bio workflow run` 在直接调用已批准的本机解释器前先验证每个包。已编目 (cataloged) 的包 ≠ 已安装运行时或可用分析能力。

共 **12 个工作流包**,全部遵循 manifest schema v2(`core_compatibility` 契约,可续跑 resume)。

| 包 ID | 版本 | 运行时 | 入口 | 能力 |
|---|---|---|---|---|
| `org.linxira.batch-combat-py` | v0.1.0 | python | `src/run_combat.py` | `` |
| `org.linxira.batch-combat-r` | v0.1.0 | r | `src/run_combat.R` | `` |
| `org.linxira.benchmark-python` | v0.1.0 | python | `src/benchmark_harness.py` | `` |
| `org.linxira.benchmark-r` | v0.1.0 | r | `src/benchmark_harness.R` | `` |
| `org.linxira.bulk-expression-deseq2` | v0.2.0 | r | `src/run_deseq2.R` | `` |
| `org.linxira.chemistry-conformers-rdkit` | v0.1.0 | python | `src/conformers.py` | `` |
| `org.linxira.chemistry-descriptors-rdkit` | v0.1.0 | python | `src/descriptors.py` | `` |
| `org.linxira.expression-wgcna` | v0.1.0 | r | `src/run_wgcna.R` | `` |
| `org.linxira.medical-survival` | v0.1.0 | r | `src/run_survival.R` | `` |
| `org.linxira.sequence-conversion-biopython` | v0.1.0 | python | `src/convert_sequences.py` | `` |
| `org.linxira.visualization-ggplot2` | v0.1.0 | r | `src/render.R` | `` |
| `org.linxira.visualization-matplotlib` | v0.1.0 | python | `src/render.py` | `` |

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
- 化学/可视化/批次校正等包在 CI 按各自的锁文件安装依赖(如 RDKit 轮子、ComBat 双后端)。
