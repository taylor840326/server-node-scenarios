# amd-epyc

AMD EPYC 平台调优检查（场景版本 1.0.0，需要 snc `v0.5.1` 与插件 Release `plugins-v0.1.4`）。

场景仅运行连通性预检和四个 AMD 插件：

| 检查项 | 插件 | 检查内容 |
|---|---|---|
| connectivity | connectivity | SSH/免密认证、提权、二进制分发 |
| amd-cpu | amd-cpu | AMD EPYC CPU 平台、x2APIC、SMT、cpufreq governor |
| amd-memory | amd-memory | 通过 `dmidecode` 统计每插槽 DIMM 数量（默认 `minDimmPerSocket: 8`） |
| amd-numa | amd-numa | NPS 推断与 InfiniBand 速率、L3 作为 NUMA（仅记录）、HCA NUMA 亲和性、完整 PCIe NUMA 扫描 |
| amd-iommu | amd-iommu | IOMMU 关闭，或开启且使用 `iommu=pt` |

四个 AMD 插件根据采集到的事实自行判定（findings 包含 PASS/WARN/SKIP），因此默认评判文件不包含指标规则。
非 AMD 主机上的 AMD 检查全部报告 SKIP；缺少有效数据的检查也报告 SKIP。`amd-memory` 需要
`dmidecode >= 3.0`（可通过 `snc deps install --scenario amd-epyc --yes` 或 `--install-deps` 安装）。

## Profile

| profile | 默认时长 |
|---|---|
| fast | 1m |
| durable | 5m |

## 使用

```bash
snc scenarios pull --force
snc scenarios show amd-epyc --config nodes.yaml
snc check --scenario amd-epyc --config nodes.yaml --yes
```

也可以直接从克隆目录运行：

```bash
snc check --scenario amd-epyc --scenario-dir server-node-scenarios/scenarios \
  --config nodes.yaml --yes
```
