English | [简体中文](README.zh-CN.md)

# example — Example storage node pre-deployment check

Example hardware validation for storage nodes, run before a node joins a cluster.

## Profiles

| Profile | Default duration | Use |
| --- | --- | --- |
| `fast` | 1 h | Pre-deployment acceptance, quick regression |
| `durable` | 24 h | Long-running validation / burn-in |

Any duration can be overridden with `snc check --duration <1m..168h>`.

## Checks

| Check | Plugin | Method | What is checked |
| --- | --- | --- | --- |
| `connectivity` | connectivity | SSH key auth, sudo, binary dispatch | Preflight; any node failure ends the run |
| `cpu` | cpu | `stress-ng --cpu 0 --cpu-method all` | Exit code, compute errors, CPU busy ≥ 95 % (WARN) |
| `memory` | memory | `stress-ng --vm 16 --vm-bytes 80% of MemTotal` | Exit code, compute errors, OOM events, peak memory ≥ 80 % |
| `iperf2` | iperf2 | `iperf -i1 -s` servers on all nodes; serial node-pair clients (forward + `-R`) | SUM bandwidth / initiator `ethtool` negotiated speed ≥ 90 %; `nic: eth0`, port 5001, `-P 32`; fast 1 min / durable 5 min per direction; **disabled by default** |

`system-disk` and `data-disk` are planned for v2 and disabled in v1; RDMA is
reserved as well.

### Enabling iperf2

`iperf2` requires at least two nodes, an explicit `role: control` node with a
reachable (non-loopback) address, and `nics: {<name>: <IP>}` on every tested
node (default NIC `eth0`, or `nic`/`nics` option). Its dependencies are
`iperf >= 2.1.0` and `ethtool`.

```bash
snc check --scenario example --config nodes.yaml --only-check iperf2 \
  --check-param iperf2.enabled=true --duration 1m --yes
```

## Judgement rules

Default criteria live in `criteria-default.yaml` and are merged over the
plugins' built-in rules. User-supplied `--criteria` files take precedence.

## Usage

```bash
snc scenarios pull example
snc deps check --scenario example --config nodes.yaml
snc check --scenario example --config nodes.yaml --dry-run
snc check --scenario example --config nodes.yaml --yes
```

Nodes are supplied only through `--config nodes.yaml` (the control node is
included automatically); see the main repository README for the file format.
