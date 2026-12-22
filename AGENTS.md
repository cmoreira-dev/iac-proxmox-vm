# iac-proxmox-vm: One guarded Proxmox VM

Reusable OpenTofu/Terraform module for one `proxmox_virtual_environment_vm` guarded with `prevent_destroy`, with `on_boot` and `reboot_after_update` as inputs so a plan can be made unable to reboot the VM.

This repo is PUBLIC: no IPs, hostnames, domains, account or client ids, node names, secret paths or private repo
names in code, docs or commits. Environment values live in the consumer's Terragrunt inputs, never here.

## Map

| Path | What |
|---|---|
| `module/` | the module (inputs in `variables.tf`) |
| `docs/` | module docs (Backstage TechDocs, `mkdocs.yml`), product, decisions, log |
| `.github/workflows/ci.yml` | the gates below on every pull request |
| `renovate.json` | provider bumps |

Providers: `bpg/proxmox`; OpenTofu `>= 1.10.0`.

## Gates

```bash
tofu fmt -check -recursive
(cd module && tofu init -backend=false -input=false && tofu validate)
```

CI runs the same in `.github/workflows/ci.yml`. Do not commit `.terraform/`; a `.terraform.lock.hcl` changed only
by a local `init` is not part of the change.

## Conventions

- Consumers pin a semver tag (`?ref=vX.Y.Z`), never `main`. Release: merge to `main` through a pull request, then tag
  the merge commit (`git tag vX.Y.Z && git push origin vX.Y.Z`): patch for fixes and docs, minor for new inputs or
  resources, major for breaking input changes or anything that destroys. Renovate opens the bump in the consumer,
  and merging that bump applies it, so its plan is the real review.
- Every input documented in [docs/index.md](docs/index.md) when it is added or changed.
- Code, comments, docs and commit messages in English.

## Guardrails

- `prevent_destroy` stays: never remove it, and never turn a change into a replace.
- Adopting an existing VM: write the inputs from the live config, import, and the first plan must show no change. Any diff is a stop: fix the inputs to match reality, never the other way round.
- The provider calls the API even for provider-only attribute changes: with a read-mostly token, avoid pins that differ from the provider default.
- Snapshots, unused disks and cloud-init are not covered; add inputs only when a consumer needs them.
- Paths in `.agents/protected-paths.txt` need a human sign-off: the module itself (a consumer applies it), CI and
  the agent files. `agent-guard` fails on them and ai-review sends the pull request to a human.

## Docs and memory

- [docs/index.md](docs/index.md): inputs, rules, adoption. [docs/PRODUCT.md](docs/PRODUCT.md): what it is for.
- [docs/adr/](docs/adr/): decisions. [docs/LOG.md](docs/LOG.md): what shipped and how it was checked.
- [specs/](specs/README.md) for features; [evals/](evals/README.md).
- Skills: `.agents/skills/` (`write-spec`, `start-task`, `finish-task`).
