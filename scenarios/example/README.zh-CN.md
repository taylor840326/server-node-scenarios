[English](README.md) | 简体中文

# example — 示例存储节点交付前检查场景

存储节点交付前的示例硬件验证，在节点加入集群之前运行。

## Profile

| Profile | 默认时长 | 用途 |
| --- | --- | --- |
| `fast` | 1 h | 交付前验收、快速回归 |
| `durable` | 24 h | 长时间验证 / 老化测试 |

任何时长都可通过 `snc check --duration <1m..168h>` 覆盖。

> 插件更名说明（场景 1.0.4，插件 Release `plugins-v0.1.11`）：检查项 ID 仍为 `cpu` 与 `memory`，插件名称改为 `stress-ng-cpu` 与 `stress-ng-mem`。`--only-check`、`--check-param` 与 criteria 文件继续使用检查项 ID。

## 检查项

| 检查项 | 插件 | 方法 | 检查内容 |
| --- | --- | --- | --- |
| `connectivity` | connectivity | SSH 免密、sudo、二进制分发 | 预检；任一节点失败即终止运行 |
| `cpu` | stress-ng-cpu | `stress-ng --cpu 0 --cpu-method all` | 退出码、计算错误、CPU 占用 ≥ 95 %（WARN） |
| `memory` | stress-ng-mem | `stress-ng --vm 16 --vm-bytes 80% of MemTotal` | 退出码、计算错误、OOM 事件、峰值内存 ≥ 80 % |
| `iperf2` | iperf2 | 所有节点启动 `iperf -i1 -s` 服务端；串行执行节点对客户端（正向 + `-R`） | SUM 带宽 / 发起端 `ethtool` 协商速率 ≥ 90 %；`options.nics.<node>.<nic>` 嵌套映射示例（`eth0`/`eth1`）、端口 5001、`-P 32`；fast 每方向 1 min / durable 5 min；**默认禁用** |

`system-disk`、`data-disk` 计划在 v2 实现，v1 中禁用；RDMA 也保留给后续版本。

### 启用 iperf2

`iperf2` 至少需要 2 个节点，且必须显式配置地址可达（非回环）的 `role: control` 节点；被测网卡地址只配置在场景 `iperf2` 的 `options.nics.<节点>.<网卡>: <IP 或 IP/CIDR>` 中（示例场景使用 `snc-01`/`snc-02`/`snc-03` 与 `eth0`/`eth1`，启用前请替换为你的节点名与地址；`nodes.yaml` 中不再允许 `nics`，旧 `options.nic` 与列表形式 `nics` 会被拒绝）。依赖工具为 `iperf >= 2.1.0` 与 `ethtool`。

```bash
snc check --scenario example --config nodes.yaml --only-check iperf2 \
  --check-param iperf2.enabled=true --duration 1m --yes
```

## 评判规则

默认评判规则位于 `criteria-default.yaml`，合并到插件内置规则之上。用户通过 `--criteria` 提供的文件优先级最高。

## 用法

```bash
snc scenarios pull example
snc deps check --scenario example --config nodes.yaml
snc check --scenario example --config nodes.yaml --dry-run
snc check --scenario example --config nodes.yaml --yes
```

节点只能通过 `--config nodes.yaml` 提供（控制节点会自动加入）；文件格式参见主仓库 README。
