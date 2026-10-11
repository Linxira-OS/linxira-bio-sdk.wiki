# 支持平台与执行模型

## 平台优先级

**Linux 优先**:平台基线是我们的 **Arch 系 Linux 发行版**;所有正式基准与验收数据以 Linux 复现为准。Windows 是我们当前的开发机平台(开发与桌面预览),不产生正式基准数据;Debian 为兼容提供者。

| 优先级 | 平台 | 角色 |
|---|---|---|
| 1 | **Arch 系 Linux 发行版** | 平台基线与第一优先工况(正式基准/验收来源) |
| 2 | **Debian** (bookworm, x86_64) | 兼容性提供者(工作站/服务器/HPC) |
| 3 | **Windows** (x86_64) | 开发机平台:开发、桌面预览 |
| — | WSL Arch / WSL Debian | Linux 侧全门禁可直接在 WSL 内运行;WSL 发行版安装保持规划,直至发布版本化 rootfs 与升级契约 |
| — | macOS | 暂非测试或打包目标 |

## 执行模型

- **本地执行为默认**。仅当实测 CPU 时间、内存、GPU、数据库或存储需求超出本地执行包络时,才将工作移至本地 GPU、机构调度器或经批准的云算力。
- 浏览器专属服务是**连接器而非计算内核**;要求显式用户操作门、人工控制认证并遵守服务条款。项目绝不存储或自动填充账户凭据。
- `environment.plan.v1` 支持 `local-core`、`scripting`、`managed-runtimes`、`containers`、`sequence-search`、`genomics-cli`、`full-local` 档案,只读;安装是独立、需显式批准的 `environment.apply.v1`(保持规划)。计划模式:`use-existing`、`managed-user`、`project-isolated`、`system-missing-only`。每个计划含 dry-run 事务边界。
- 容器执行(`ExecutionMode::Container`):docker/podman 探测 + 路径重映射,经 stub 的确定性测试。

## 能力状态

- 132 项能力中 **129 可用、2 计划中、1 实验性**。
- 计划中的能力(如 `protein.af2.predict.v1`、`protein.af3.server.v1`)不可调用;发布包**不**捆绑第三方解释器、包、数据库或模型。
- 工作流包是本地可选后端:`linxira-bio workflow run` 调用前先验证包(契约、core 版本、文件哈希)。

## 格式与边界

- 详细读取/检查/分析/导出矩阵见仓库 `docs/DATA_FORMATS.md`。
- 结构文件本地处理,解压后 ≤128 MiB、≤100,000 原子;mmCIF 当前为查看器输入而非分析能力。
- `GITHUB_PROXY` 可经受信下载代理解析规范 GitHub 发布 URL。

## 验证门

发布前 CI/本地门:`cargo fmt/clippy/test`、`scripts/validate-repository.py`(目录形状、文档节、嵌入快照新鲜度、P2.5 拆分就绪)、`scripts/stage-release.py --check`(锁定发布图与第三方许可)、`scripts/verify_coverage_v1.py`(能力覆盖)、包清单哈希测试、MCP 冒烟。打包平台仅发布经 `packaging/bundle-manifest.json` 暂存的工件(含双语文档树、schema、目录、技能与许可声明)。

> 工程实践:Windows 开发机上的构建缓存(`target/`)与临时工件应定期清理,避免占满工作盘;Linux/WSL 侧构建使用独立 target 目录。
