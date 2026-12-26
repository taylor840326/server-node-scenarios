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

`system-disk`, `data-disk` and `ethernet` are planned for v2 and disabled in v1.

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
