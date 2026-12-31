English | [简体中文](README.zh-CN.md)

# server-node-scenarios

Scenario definitions and default criteria for
[server-node-checker (snc)](https://github.com/taylor840326/server-node-checker).

A scenario describes *what* to check on a set of Linux server nodes (profiles,
enabled checks, plugins, options); a criteria file describes *how* results are
judged. The `snc` binary no longer embeds scenarios — it loads them from a
scenario repository (this one) or a local directory.

The `example` scenario (version 1.0.3, requires snc `v0.7.0`) includes the
Ethernet full-mesh `iperf2` throughput check, **disabled by default**. Enable it
with `--check-param iperf2.enabled=true` and a `nodes.yaml` that defines an
explicit `role: control` node with a reachable address; NIC addresses live only
in the scenario's `iperf2` option `options.nics.<node>.<nic>` (do not put `nics`
in `nodes.yaml`).

The `amd-epyc` scenario (version 1.0.0, requires snc `v0.5.1` and plugin
release `plugins-v0.1.4`) runs the connectivity preflight plus the AMD EPYC
plugins `amd-cpu`, `amd-memory`, `amd-numa` and `amd-iommu` (`amd-memory`
requires `dmidecode >= 3.0`). On non-AMD hosts the AMD checks report SKIP.

## Repository layout

```text
catalog.yaml                        # scenario index (used by `snc scenarios list --remote`)
scenarios/<name>/
├── scenario.yaml                   # profiles, checks, plugin names, options
├── criteria-default.yaml           # default judgement rules for this scenario
├── README.md                       # English documentation
└── README.zh-CN.md                 # Chinese documentation
```

## Using scenarios

```bash
# Pull all scenarios into ~/.config/snc/scenarios (or pass --scenario-dir)
snc scenarios pull
snc scenarios pull example
snc scenarios pull amd-epyc

# Inspect
snc scenarios list
snc scenarios list --remote
snc scenarios show example
snc scenarios show amd-epyc

# Run
snc check --scenario example --config nodes.yaml --dry-run
snc check --scenario example --config nodes.yaml --yes

# Or point directly at a clone of this repository
git clone https://github.com/taylor840326/server-node-scenarios.git
snc check --scenario example --scenario-dir server-node-scenarios/scenarios --config nodes.yaml --yes
```

Search order for `--scenario <name>`: `--scenario-dir` → `$SNC_SCENARIO_DIR` →
`./scenarios` → `~/.config/snc/scenarios` (or `$XDG_CONFIG_HOME/snc/scenarios`).
A value containing `/` or ending in `.yaml`/`.yml` is treated as a file path.

## Adding a scenario

1. Create `scenarios/<name>/scenario.yaml` with `apiVersion: snc/v1`,
   `kind: Scenario`, `metadata.{name,version,description}` and `spec.{defaultProfile,profiles,checks}`.
2. Optionally add `criteria-default.yaml` (`apiVersion: snc/v1`, `kind: Criteria`).
3. Add `README.md` and optionally `README.zh-CN.md` (both are pulled by `snc scenarios pull` when present).
4. Add an entry to `catalog.yaml`.
5. Verify with `snc scenarios show <name>` and `snc check --scenario <name> --dry-run`.

## Release

Push a tag `vX.Y.Z` to publish a release with the changelog from
`.github/release-notes/<tag>.md` (for example `.github/release-notes/v1.0.0.md`).
The workflow fails if the changelog file is missing. See the
[Releases](https://github.com/taylor840326/server-node-scenarios/releases) page.
