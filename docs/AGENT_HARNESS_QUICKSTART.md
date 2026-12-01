# Agent Harness Quick Start

Orientation for a new human or agent arriving in this repository. Read in this order:

1. **This file** — orientation and read order only
2. **[`AGENTS.md`](../AGENTS.md)** (repository root) — universal guardrails, approval-gated boundaries, skill index, and known drift
3. **The relevant `hack/skills/<name>/SKILL.md`** — the step-by-step procedure for the specific task at hand

Do not skip to a skill before reading `AGENTS.md` — it carries the approval stops that govern every deployment, destroy, and external-access path.

---

## What This Repository Is

`openshift-agent-install` automates OpenShift cluster deployments using the Agent-Based Installer (ABI). It supports SNO (single-node), 3-node compact, and HA cluster topologies on KVM/libvirt (lab), bare metal (production), vSphere, and Nutanix. Source: `AGENTS.md` §"Project Identity".

---

## How to Find the Right Entry Point

| Goal | First command | Skill to follow |
|------|--------------|-----------------|
| Verify the host is ready | `./e2e-tests/validate_env.sh` | `bootstrap-environment` |
| Author cluster config | _(read examples/)_ | `create-cluster-config` |
| Full KVM deployment | `./hack/deploy-connected-full.sh examples/<cluster>` | `deploy-cluster-kvm` |
| ISO generation only | `./hack/create-iso.sh <config>` | `deploy-cluster-kvm` |
| Bare metal delivery | `./hack/deploy-iso-baremetal.sh <nodes.yml> --method redfish --iso <path>` | `deploy-cluster-baremetal` |
| Teardown | `./hack/destroy-on-kvm.sh examples/<cluster>/nodes.yml` | `destroy-cluster` |
| DNS repair | `./hack/verify-dns-resolution.sh <cluster.yml>` | `troubleshoot-dns` |
| External access | `./hack/configure-external-access.sh <cluster.yml>` | `configure-external-access` |

**Before running any deploy or destroy command**, check `AGENTS.md` §"Approval-Gated Boundaries". All paths that create VMs, modify system DNS, trigger physical server boot, or change external DNS require user confirmation.

Source for all commands: `AGENTS.md` §"Quick Reference"; Stage 1 inventory of `hack/` and `e2e-tests/`.

---

## Skills — Paths and Coverage

All skills are in `hack/skills/`. Each `SKILL.md` contains prerequisites, ordered procedure, validation criteria, and a failure-modes table. All 13 paths below were verified present in the tree.

| Skill path | What it covers |
|------------|----------------|
| `hack/skills/bootstrap-environment/SKILL.md` | Install packages, configure KVM/libvirt, set up dnsmasq on a fresh RHEL host |
| `hack/skills/create-cluster-config/SKILL.md` | Author `cluster.yml` and `nodes.yml` for SNO, 3-node compact, or HA deployments |
| `hack/skills/deploy-cluster-kvm/SKILL.md` | Full KVM deployment lifecycle: DNS setup through installation monitoring (7 phases) |
| `hack/skills/deploy-cluster-baremetal/SKILL.md` | Deliver agent ISO to physical servers via Redfish virtual media or IPMI |
| `hack/skills/destroy-cluster/SKILL.md` | Tear down KVM VMs, disk images, DNS entries, and generated assets |
| `hack/skills/configure-external-access/SKILL.md` | HAProxy forwarding, Route53 public DNS, and Let's Encrypt TLS certificates |
| `hack/skills/deploy-vyos-router/SKILL.md` | VyOS virtual router for VLAN networking — requires manual Cockpit console steps |
| `hack/skills/troubleshoot-dns/SKILL.md` | Diagnose and fix DNS issues that block deployment or cluster access |
| `hack/skills/setup-sushy-emulator/SKILL.md` | Configure Redfish BMC emulation for KVM VMs using sushy-tools |
| `hack/skills/validate-and-compare-manifests/SKILL.md` | Generate manifests for multiple OCP versions, diff them, and validate with LLM analysis |
| `hack/skills/generate-acm-hosts/SKILL.md` | Convert `nodes.yml` into BareMetalHost + Secret manifests for RHACM/Metal3 hub deployment |
| `hack/skills/run-e2e-tests/SKILL.md` | Full E2E test suite (ISO + VMs + install) or version validation tests (no VMs) |
| `hack/skills/pre-release-validation/SKILL.md` | Orchestrate all validation phases and generate a release evidence report |

Skills chain together. The `deploy-cluster-kvm` skill documents the 7-phase ordering. `SKILLS.md` (repository root) has the full chain diagram. Source: `hack/skills/README.md`.

Install skills into your IDE:
```bash
./hack/skills/install-skills.sh --all
```

---

## Known Drift (as of Stage 1 inventory)

See `AGENTS.md` §"Known Drift" for the full list with citations. The most action-relevant items:

- **llm.txt version claim**: `llm.txt` header states "tested with 4.20.x and 4.21.x" — examples and skills now cover 4.22 and 5.0. Update the header when next editing `llm.txt`.
- **CI matrix gap**: `.github/workflows/version-validation.yml` does not cover OCP 4.22 or 5.0, though `docs/deployment-standards-4.22.md` and `docs/deployment-standards-5.0.md` both exist.
- **Governance files**: `LICENSE`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` are absent from the repository root.

Do not treat these as corrected — they are open items at their authoritative sources.
