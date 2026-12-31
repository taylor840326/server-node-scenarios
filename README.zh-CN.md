[English](README.md) | 简体中文

# server-node-scenarios

[server-node-checker (snc)](https://github.com/taylor840326/server-node-checker) 的场景定义与默认评判规则仓库。

场景描述在一组 Linux 服务器节点上要检查*什么*（profile、启用的检查项、插件、选项）；评判规则文件描述*如何*评判结果。`snc` 二进制不再内嵌场景——它从场景仓库（本仓库）或本地目录加载场景。

`example` 场景（版本 1.0.3，需要 snc `v0.7.0`）包含以太网全网状 `iperf2` 打流检查，**默认禁用**。通过 `--check-param iperf2.enabled=true` 启用，并在 `nodes.yaml` 中显式配置一个地址可达的 `role: control` 节点；被测网卡的地址只配置在场景 `iperf2` 的 `options.nics.<节点>.<网卡>` 映射中（`nodes.yaml` 中不再允许 `nics`）。

`amd-epyc` 场景（版本 1.0.0，需要 snc `v0.5.1` 与插件 Release `plugins-v0.1.4`）运行连通性预检和 AMD EPYC 插件 `amd-cpu`、`amd-memory`、`amd-numa`、`amd-iommu`（`amd-memory` 需要 `dmidecode >= 3.0`）。非 AMD 主机上的 AMD 检查报告 SKIP。

## 仓库结构

```text
catalog.yaml                        # 场景索引（供 `snc scenarios list --remote` 使用）
scenarios/<name>/
├── scenario.yaml                   # profile、检查项、插件名、选项
├── criteria-default.yaml           # 该场景的默认评判规则
├── README.md                       # 英文文档
└── README.zh-CN.md                 # 中文文档
```

## 使用场景

```bash
# 拉取全部场景到 ~/.config/snc/scenarios（或指定 --scenario-dir）
snc scenarios pull
snc scenarios pull example
snc scenarios pull amd-epyc

# 查看
snc scenarios list
snc scenarios list --remote
snc scenarios show example
snc scenarios show amd-epyc

# 运行
snc check --scenario example --config nodes.yaml --dry-run
snc check --scenario example --config nodes.yaml --yes

# 或直接指向本仓库的克隆目录
git clone https://github.com/taylor840326/server-node-scenarios.git
snc check --scenario example --scenario-dir server-node-scenarios/scenarios --config nodes.yaml --yes
```

`--scenario <name>` 的查找顺序：`--scenario-dir` → `$SNC_SCENARIO_DIR` →
`./scenarios` → `~/.config/snc/scenarios`（或 `$XDG_CONFIG_HOME/snc/scenarios`）。
包含 `/` 或以 `.yaml`/`.yml` 结尾的值会被当作文件路径。

## 添加场景

1. 创建 `scenarios/<name>/scenario.yaml`，包含 `apiVersion: snc/v1`、`kind: Scenario`、`metadata.{name,version,description}` 与 `spec.{defaultProfile,profiles,checks}`。
2. 可选添加 `criteria-default.yaml`（`apiVersion: snc/v1`、`kind: Criteria`）。
3. 添加 `README.md`，可选添加 `README.zh-CN.md`（存在时 `snc scenarios pull` 会一并拉取）。
4. 在 `catalog.yaml` 中添加条目。
5. 用 `snc scenarios show <name>` 与 `snc check --scenario <name> --dry-run` 验证。

## 发布

推送 `vX.Y.Z` 标签即可使用 `.github/release-notes/<tag>.md` 中的变更说明创建 Release（例如 `.github/release-notes/v1.0.0.md`）；缺少变更说明文件时工作流会失败。详见 [Releases](https://github.com/taylor840326/server-node-scenarios/releases) 页面。
