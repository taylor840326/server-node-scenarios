# amd-epyc

AMD EPYC platform tuning check (scenario version 1.0.0, requires snc `v0.5.1` and
plugin release `plugins-v0.1.4`).

The scenario runs only the connectivity preflight plus four AMD plugins:

| check | plugin | what it checks |
|---|---|---|
| connectivity | connectivity | SSH/key auth, privilege escalation, binary dispatch |
| amd-cpu | amd-cpu | AMD EPYC CPU profile, x2APIC, SMT, cpufreq governor |
| amd-memory | amd-memory | DIMMs per socket via `dmidecode` (default `minDimmPerSocket: 8`) |
| amd-numa | amd-numa | NPS inference vs. InfiniBand link speed, L3 as NUMA (record only), HCA NUMA affinity, full PCIe NUMA scan |
| amd-iommu | amd-iommu | IOMMU disabled, or enabled with `iommu=pt` |

The four AMD plugins judge themselves from collected facts (findings include
PASS/WARN/SKIP); the default criteria file therefore has no metric rules.
On non-AMD hosts every AMD check reports SKIP; checks without valid data also
report SKIP. `amd-memory` requires `dmidecode >= 3.0` (install with
`snc deps install --scenario amd-epyc --yes` or `--install-deps`).

## Profiles

| profile | default duration |
|---|---|
| fast | 1m |
| durable | 5m |

## Usage

```bash
snc scenarios pull --force
snc scenarios show amd-epyc --config nodes.yaml
snc check --scenario amd-epyc --config nodes.yaml --yes
```

Run from a clone instead:

```bash
snc check --scenario amd-epyc --scenario-dir server-node-scenarios/scenarios \
  --config nodes.yaml --yes
```
