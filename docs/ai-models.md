# Updating kagent models

Add `github>giantswarm/renovate-presets:ai-models.json5` after the base preset
in the consuming repository's `extends` array. The preset inherits the
repository schedule, groups proposals by family and disables automerge.
Repositories restricting `enabledManagers` need `custom.jsonata`.

Renovate reads YAML files directly under `modelconfigs/` and files named
`modelconfig.yaml` or `modelconfig-*.yaml` anywhere. Both YAML extensions work.
Use one `api.kagent.dev` ModelConfig per file. Only `spec.model` is tracked.

| Provider | Families | Example |
| --- | --- | --- |
| OpenAI | Astra, Luna, Sol, Terra | `gpt-6.2-astra` → `gpt-6.3-astra` |
| Anthropic | Haiku, Sonnet, Opus, Fable | `claude-opus-5` → `claude-opus-5-5` |

Resource names ending in a numeric suffix such as `-5`, `-5-5` or `-5.5`
are treated as pins so separately named generations can coexist. Use a
stable name such as `claude-sonnet` for a rolling configuration. Keep display
names version-independent too. The preset does not rename resources or
migrate references.

The [models.dev catalog](https://models.dev/api.json) supplies candidate IDs.
The preset compares numeric versions within each family, including major
upgrades. It excludes dated snapshots, preview and healthcare suffixes and
entries marked alpha, beta or deprecated. Check availability with the actual
account (especially for ChatGPT subscriptions) and run agent evaluations
before merging.

## Local verification

From a disposable directory containing copies of ModelConfigs in their
original paths, copy this preset to `renovate.json5` and run the Renovate
version pinned in the preset repository's lint workflow.

```sh
LOG_LEVEL=debug renovate --platform=local --dry-run=lookup
```

Inspect the `packageFiles with updates` log entry for the current and proposed
IDs. Check that versioned resource names are absent and that two different
versions of the same family have the same target branch when both are stale.
