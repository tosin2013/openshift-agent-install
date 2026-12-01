# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Claude Instructions for OpenShift Agent-Based Installer

## Project Overview

This repository provides automated deployment tooling for OpenShift clusters using the Agent-Based Installer. It supports SNO, 3-node, and HA cluster deployments on bare metal, vSphere, and platform=none configurations.

**Primary Use Case**: Automate OpenShift cluster deployments with declarative YAML configuration and streamlined DNS management.

## ⚠️ CRITICAL: VyOS Router Deployment - MANUAL CONFIGURATION REQUIRED

**The VyOS router deployment script (`hack/vyos-router.sh`) REQUIRES manual human intervention via Cockpit web console. This is NOT automated.**

### When Helping Users Deploy VyOS:

**BEFORE running vyos-router.sh:**
1. ⚠️ **WARN** them about manual steps (not optional, not automated)
2. ✅ **VERIFY** Cockpit access is working: `cat ~/cockpit-credentials.txt`
3. 📖 **POINT** to manual configuration guide: `docs/vyos-manual-configuration.md`
4. ⏱️ **EXPLAIN** the script will pause and wait for manual configuration (up to 30 min)

### What Happens During Deployment:

1. Script shows instructions and **pauses** with "Press ENTER to continue..."
2. User acknowledges and presses ENTER
3. Script creates VyOS VM and libvirt networks
4. Script waits (5-min checks, 30-min timeout) for VyOS at 192.168.122.2
5. **User must manually configure VyOS** via Cockpit console:
   - Access: `https://<host-ip>:9090` → Virtual Machines → vyos-router → Console
   - Steps: install image, configure network, enable SSH, apply config script
6. Script detects VyOS accessible and continues

**Documentation**: `docs/vyos-manual-configuration.md` (step-by-step guide with screenshots)

**Why manual?** VyOS installation requires interactive console access that cannot be automated via virt-install. The VM boots from ISO and requires manual installation to disk before network configuration can be applied.

---

## Key Resources

### Primary Reference Documents

**llm.txt** - Read this file for comprehensive deployment information:
- Complete deployment workflow (7 phases)
- Scripts documented with usage, arguments, examples (note: llm.txt may not cover the most recently added scripts — see `hack/` for the full set)
- Configuration reference (cluster.yml, nodes.yml)
- Troubleshooting guide
- Quick start commands

**Location**: `/home/vpcuser/openshift-agent-install/llm.txt`

**Usage**: When answering deployment questions, consult llm.txt first for:
- Script usage and examples
- Configuration parameters
- Deployment phases and workflow
- Common troubleshooting steps

### Other Important Files

- `README.md` - Overview and quick start
- `DNS_AUTOMATION.md` - DNS automation implementation details
- `docs/` - Detailed guides and ADRs
- `docs/vyos-manual-configuration.md` - **VyOS router manual configuration guide**
- `examples/` - Reference cluster configurations
- `hack/harden-olm.sh` - **Post-install**: OLM memory and liveness probe hardening (run after install, before cert changes)
- `hack/validate-kvm-deployment.sh` - **Post-install**: KVM cluster health validation (run after `wait-for install-complete`)

## Repository Structure

```
openshift-agent-install/
├── llm.txt                    # COMPREHENSIVE DEPLOYMENT GUIDE - READ FIRST
├── CLAUDE.md                  # This file
├── README.md                  # Project overview
├── DNS_AUTOMATION.md          # DNS automation guide
├── e2e-tests/                 # Bootstrap and testing scripts
│   ├── bootstrap_env.sh       # Complete environment setup
│   ├── validate_env.sh        # Environment validation
│   └── run_e2e.sh             # E2E test workflow
├── hack/                      # Core deployment scripts
│   ├── create-iso.sh          # Generate Agent-Based Installer ISO
│   ├── deploy-on-kvm.sh       # Deploy to KVM/libvirt
│   ├── destroy-on-kvm.sh      # Cleanup/destroy cluster
│   ├── setup-dnsmasq.sh       # Install dnsmasq DNS server
│   ├── configure-dnsmasq-entries.sh  # Manage DNS entries
│   ├── harden-olm.sh          # Post-install: OLM hardening (memory + probes)
│   └── validate-kvm-deployment.sh  # Post-install: KVM cluster health check
├── playbooks/                 # Ansible automation
│   └── create-manifests.yml   # Template ABI manifests
├── examples/                  # Reference cluster configurations (tracked in git)
│   ├── sno-4.20-standard/     # SNO deployment
│   ├── ha-4.21-disconnected/  # HA air-gap deployment
│   └── cnv-bond0-tagged/      # HA with bond+VLAN networking
├── site-config/               # User-specific configs (gitignored)
└── execution-environment/     # Ansible EE container definition
```

### Configuration Directory Pattern

- **examples/** - Tracked in git, reference configurations for documentation
- **site-config/** - Gitignored, for user's actual cluster deployments
- Use `SITE_CONFIG_DIR` environment variable to switch between them

## Bash Script Patterns

All scripts in `hack/` and `e2e-tests/` follow these conventions:

### Standard Script Structure

```bash
#!/bin/bash
set -e  # Exit on any error

# Environment variable with default
SITE_CONFIG_DIR="${SITE_CONFIG_DIR:-examples}"
GENERATED_ASSET_PATH="${GENERATED_ASSET_PATH:-${HOME}/generated_assets}"

# Argument validation
if [ -z "$1" ]; then
    echo "Usage: $0 <cluster-config-name>"
    exit 1
fi

# Script directory detection (for relative paths)
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"
cd $SCRIPT_DIR/..  # Work from repo root

# Extract values from YAML with grep/awk
CLUSTER_NAME=$(grep "cluster_name" ${SITE_CONFIG_DIR}/${1}/cluster.yml | awk '{print $2}' | tr -d '"')
```

### When Modifying Scripts

1. **Preserve `set -e`** - Scripts fail fast on errors
2. **Use existing env vars** - Don't hardcode paths that have env var equivalents
3. **Maintain YAML parsing pattern** - Use `grep | awk | tr -d '"'` for consistency
4. **Keep script directory agnostic** - Use `$SCRIPT_DIR` pattern for relative paths
5. **Add error messages** - Use `|| { echo "Error message"; exit 1; }` pattern

## Ansible-Bash Integration

The deployment workflow uses both Bash and Ansible:

### Pattern: Bash Orchestration → Ansible Templating

```
hack/create-iso.sh (Bash)
  ↓ Validates arguments and environment
  ↓ Extracts cluster_name, base_domain from YAML
  ↓ Calls Ansible playbook:
playbooks/create-manifests.yml (Ansible)
  ↓ Templates Jinja2 manifests
  ↓ Outputs to ${GENERATED_ASSET_PATH}/${CLUSTER_NAME}/
  ↓ Returns to Bash script:
hack/create-iso.sh (Bash)
  ↓ Runs openshift-install agent create image
  ↓ Generates post-install instructions
```

### Why This Pattern

- **Bash**: File system operations, CLI tool invocation, user interaction
- **Ansible**: YAML templating, complex data transformations, idempotency

### When Adding Features

- **Validation/Orchestration** → Add to bash script
- **Manifest templating** → Add to Ansible playbook
- **Both needed** → Follow the bash-calls-ansible pattern

## Common User Tasks

### 1. Initial Environment Setup
```bash
sudo ./e2e-tests/bootstrap_env.sh
./e2e-tests/validate_env.sh
```

### 2. DNS Configuration
```bash
sudo ./hack/setup-dnsmasq.sh
sudo ./hack/configure-dnsmasq-entries.sh add examples/sno-4.20-standard/cluster.yml
```

### 3. Create Cluster ISO
```bash
./hack/create-iso.sh sno-4.20-standard
```

### 4. Deploy to KVM
```bash
./hack/deploy-on-kvm.sh examples/sno-4.20-standard/nodes.yml --redfish
```

### 5. Monitor Installation
```bash
# bin/ is created by ./download-openshift-cli.sh — run that first if the binary is missing
./bin/openshift-install agent wait-for install-complete --dir ~/generated_assets/sno-4-20/
```

### 6. Post-Install Hardening (KVM)
```bash
# Health check (run after install-complete)
export KUBECONFIG=~/generated_assets/${CLUSTER_NAME}/auth/kubeconfig
./hack/validate-kvm-deployment.sh

# OLM hardening (recommended before any cert changes or operator installs)
./hack/harden-olm.sh
```

### 7. Cleanup
```bash
./hack/destroy-on-kvm.sh examples/sno-4.20-standard/nodes.yml
```

## Helping Users

### When Users Ask About...

**"How do I deploy OpenShift?"**
→ Reference llm.txt "Quick Start" section and "Deployment Steps (Ordered Workflow)"

**"What scripts are available?"**
→ Reference llm.txt "Scripts Reference" section and `hack/` directory (llm.txt may not cover the most recently added scripts)

**"How do I configure DNS?"**
→ Reference llm.txt sections on setup-dnsmasq.sh and configure-dnsmasq-entries.sh
→ Also reference DNS_AUTOMATION.md for implementation details

**"What parameters can I set in cluster.yml?"**
→ Reference llm.txt "Configuration Reference" → "cluster.yml Parameters"

**"I'm getting an error..."**
→ Reference llm.txt "Troubleshooting" section

**"What are the example configurations?"**
→ Reference llm.txt "Additional Resources" → "Example Configurations"
→ Or examine files in examples/ directory directly

### Script Documentation Pattern

When asked about a specific script, provide:
1. **Location**: Full path
2. **Description**: What it does
3. **Usage**: Command syntax with arguments
4. **Example**: Concrete usage example
5. **Phase**: Where it fits in deployment workflow

All this information is available in llm.txt "Scripts Reference" section.

### Configuration Help Pattern

When helping with cluster.yml or nodes.yml:
1. **Read the example** from examples/ directory
2. **Reference parameters** from llm.txt "Configuration Reference"
3. **Provide concrete examples** for the user's use case
4. **Validate YAML syntax** if creating new configurations

## Key Concepts

### Deployment Patterns

1. **SNO (Single Node OpenShift)**
   - control_plane_replicas: 1
   - app_node_replicas: 0
   - platform_type: none
   - VIPs match node IP

2. **3-Node Compact Cluster**
   - control_plane_replicas: 3
   - app_node_replicas: 0
   - platform_type: baremetal or none

3. **HA Cluster**
   - control_plane_replicas: 3
   - app_node_replicas: 2+ (workers)
   - platform_type: baremetal or vsphere

### DNS Architecture

- **Current**: Lightweight dnsmasq (preferred)
  - setup-dnsmasq.sh installs dnsmasq
  - configure-dnsmasq-entries.sh manages DNS entries
  - Automatic DNS configuration in deploy-on-kvm.sh

- **Legacy**: FreeIPA (deprecated)
  - deploy-freeipa.sh
  - configure_dns_entries.sh
  - freeipa_vars.sh

Always recommend dnsmasq approach for new deployments.

### Environment Variables

Key variables (see llm.txt for complete list):

- `SITE_CONFIG_DIR` - Where cluster configs live (default: "examples")
- `GENERATED_ASSET_PATH` - Where ISOs/manifests go (default: "~/generated_assets")
- `CLUSTER_NAME` - Cluster identifier (auto-detected or override)

**Precedence**:
1. Explicitly exported environment variable
2. Default value in script: `${VAR:-default}`
3. Auto-detected from YAML files

## Code Analysis Guidelines

### When Reading Scripts

1. **Check shebang and set options**: Look for `set -e`, `set -x`, etc.
2. **Identify dependencies**: What packages/tools are required?
3. **Find environment variables**: What can be configured?
4. **Locate main logic**: What's the primary function?
5. **Check error handling**: How are failures handled?

### When Suggesting Modifications

1. **Maintain existing patterns**: Match the coding style
2. **Preserve error handling**: Keep `set -e` and error checks
3. **Document changes**: Add comments for complex logic
4. **Consider determinism**: Ensure reproducible behavior
5. **Test suggestions**: Verify syntax and logic before suggesting

### When Debugging Issues

1. **Check llm.txt troubleshooting**: Most common issues are documented
2. **Examine logs**: Point users to relevant log locations
3. **Verify prerequisites**: Use validate_env.sh output
4. **Check file permissions**: Many scripts need sudo/root
5. **Validate YAML**: cluster.yml and nodes.yml syntax errors are common

## File Editing Patterns

### Cluster Configuration

When helping users create/modify cluster.yml:
- Use examples/ as templates
- Validate required fields: cluster_name, base_domain, api_vips, app_vips
- Check network CIDR overlaps
- Verify platform_type matches deployment pattern

### Node Configuration

When helping users create/modify nodes.yml:
- Ensure MAC addresses are unique
- Validate NMState syntax (use nmstatectl gc for validation)
- Check interface names match actual hardware
- Verify root device hints

### Network Configuration

Three common patterns (see llm.txt for full examples):
1. **VLAN**: Tagged VLAN on single interface
2. **Bond**: Link aggregation (LACP, active-backup, etc.)
3. **Bond + VLAN**: Tagged VLAN on bonded interface

## DNS Troubleshooting (dnsmasq)

### Common DNS Issues

**Problem**: DNS entries not resolving
```bash
# Verify dnsmasq is configured
sudo ./hack/configure-dnsmasq-entries.sh list

# Check libvirt DNS entries
sudo virsh net-dumpxml default | grep -A 2 "<cluster-name>.<domain>"

# Test resolution
dig @192.168.122.1 api.<cluster-name>.<domain>
```

**Problem**: Host not using libvirt DNS
```bash
# Check system DNS
cat /etc/resolv.conf

# Reconfigure NetworkManager
PRIMARY_CONN="<connection-name>"
sudo nmcli connection modify "$PRIMARY_CONN" ipv4.dns "192.168.122.1"
sudo nmcli connection up "$PRIMARY_CONN"
```

**Problem**: Wildcard routes not working
- Libvirt dnsmasq doesn't support `*.apps.<domain>` wildcards
- Common routes are pre-configured automatically
- For custom routes, manually add with `configure-dnsmasq-entries.sh`

## Important Notes

### Do NOT

- ❌ Suggest modifying core deployment scripts without clear justification
- ❌ Recommend deprecated FreeIPA approach for new deployments
- ❌ Ignore error handling in suggested code
- ❌ Provide untested complex script modifications
- ❌ Override security-critical settings without explanation
- ❌ Remove `set -e` from scripts without documenting why

### DO

- ✅ Reference llm.txt for accurate information
- ✅ Provide concrete examples from examples/ directory
- ✅ Explain the deployment workflow phases
- ✅ Point to troubleshooting section for common errors
- ✅ Validate YAML syntax when helping with configs
- ✅ Recommend environment validation (validate_env.sh)
- ✅ Explain the dnsmasq DNS approach for new setups
- ✅ Preserve bash error handling patterns
- ✅ Use existing environment variables instead of hardcoding paths

## Version Information

- **Supported OpenShift**: 4.15+ (tested with 4.20.x, 4.21.x)
- **Supported RHEL**: 9.x (recommended), 8.x (supported)
- **Repository**: https://github.com/tosin2013/openshift-agent-install

## Quick Command Reference

```bash
# Read comprehensive guide
less llm.txt

# Validate environment
./e2e-tests/validate_env.sh

# List available examples
ls -la examples/

# Check script usage (all scripts support -h or have usage functions)
./hack/create-iso.sh --help  # (will show usage when run without args)

# View DNS entries
sudo ./hack/configure-dnsmasq-entries.sh list

# Check cluster status
export KUBECONFIG=~/generated_assets/${CLUSTER_NAME}/auth/kubeconfig
oc get nodes
oc get co
```

## When in Doubt

1. **Read llm.txt first** - It contains comprehensive, deterministic documentation
2. **Check examples/** - Reference configurations for common patterns
3. **Run validate_env.sh** - Verify prerequisites before deployment
4. **Review DNS_AUTOMATION.md** - Understand DNS implementation
5. **Examine error logs** - Most errors have clear log outputs

## Memory Context

When working with this repository, Claude should:
- Load llm.txt into context for deployment questions
- Reference example configurations for cluster setup help
- Check script documentation in llm.txt before explaining scripts
- Use troubleshooting section for error diagnosis
- Maintain awareness of deployment phases and workflow

This ensures accurate, consistent, and helpful responses based on the actual repository content.

<!-- SKILLS-AUTO-START -->

## Skills Reference

The following task-specific skills are available in `hack/skills/`. Read the full SKILL.md file when a user's request matches the trigger conditions.

### bootstrap-environment

- **File:** `hack/skills/bootstrap-environment/SKILL.md`
- **Description:** Install packages, configure libvirt/KVM, set up dnsmasq, and validate a fresh RHEL host is ready for OpenShift ABI deployments
- **Triggers:**
  - bootstrap environment
  - set up host
  - fresh install setup
  - install prerequisites
  - prepare KVM host
  - environment setup
  - first time setup
  - bootstrap_env
  - validate_env fails
  - setup new machine

### configure-external-access

- **File:** `hack/skills/configure-external-access/SKILL.md`
- **Description:** Set up HAProxy forwarding, Route53 public DNS, and Let's Encrypt TLS certificates for external cluster access
- **Triggers:**
  - external access
  - configure HAProxy
  - Route53 DNS
  - Let's Encrypt certificates
  - public access to cluster
  - expose cluster externally
  - configure-external-access
  - TLS certificates

### create-cluster-config

- **File:** `hack/skills/create-cluster-config/SKILL.md`
- **Description:** Author cluster.yml and nodes.yml for SNO, 3-node compact, or HA OpenShift deployments
- **Triggers:**
  - create cluster configuration
  - new cluster config
  - write cluster.yml
  - write nodes.yml
  - configure new cluster
  - add a cluster
  - SNO configuration
  - HA cluster setup

### deploy-cluster-baremetal

- **File:** `hack/skills/deploy-cluster-baremetal/SKILL.md`
- **Description:** Deliver agent ISO to physical servers via Redfish virtual media or IPMI and monitor installation
- **Triggers:**
  - deploy bare metal
  - deploy to physical servers
  - redfish deploy
  - IPMI deploy
  - bare metal installation
  - production deployment
  - deploy-iso-baremetal

### deploy-cluster-kvm

- **File:** `hack/skills/deploy-cluster-kvm/SKILL.md`
- **Description:** Full lifecycle KVM deployment from DNS setup through VM creation to installation monitoring (7 phases)
- **Triggers:**
  - deploy cluster
  - deploy on KVM
  - create VMs
  - run deployment
  - deploy OpenShift
  - install cluster
  - deploy SNO
  - deploy HA cluster

### deploy-vyos-router

- **File:** `hack/skills/deploy-vyos-router/SKILL.md`
- **Description:** Deploy VyOS virtual router for VLAN networking in KVM lab (requires manual Cockpit console configuration)
- **Triggers:**
  - deploy VyOS
  - VyOS router
  - vyos-router
  - VLAN networking setup
  - lab router
  - network infrastructure
  - inter-VLAN routing

### destroy-cluster

- **File:** `hack/skills/destroy-cluster/SKILL.md`
- **Description:** Tear down a KVM cluster — removes VMs, disk images, DNS entries, and generated assets to free resources or prepare for redeployment
- **Triggers:**
  - destroy cluster
  - tear down cluster
  - delete cluster
  - remove cluster
  - clean up cluster
  - destroy on KVM
  - delete VMs
  - cluster cleanup
  - start over
  - redeploy cluster

### generate-acm-hosts

- **File:** `hack/skills/generate-acm-hosts/SKILL.md`
- **Description:** Convert nodes.yml BMC credentials into Kubernetes Secret and BareMetalHost manifests for RHACM/Metal3 hub-based cluster deployment
- **Triggers:**
  - generate ACM hosts
  - BareMetalHost manifest
  - generate BMC hosts
  - ACM deployment
  - metal3 hosts
  - generate_bmc_acm_hosts
  - RHACM bare metal
  - hub cluster deployment
  - spoke cluster via ACM

### pre-release-validation

- **File:** `hack/skills/pre-release-validation/SKILL.md`
- **Description:** Orchestrate the full pre-release test suite across all phases (version tests, platform manifests, disconnected workflow, E2E deployment) and generate a markdown report
- **Triggers:**
  - pre-release validation
  - release validation
  - pre-release-validation
  - prepare release
  - validate for release
  - release testing
  - cut a release
  - release checklist
  - v4.x validation

### run-e2e-tests

- **File:** `hack/skills/run-e2e-tests/SKILL.md`
- **Description:** Execute the full E2E test suite (ISO creation, VM deployment, installation monitoring) or version validation tests against configured cluster examples
- **Triggers:**
  - run e2e tests
  - end-to-end tests
  - e2e testing
  - run tests
  - run_e2e
  - test version validation
  - full deployment test
  - automated testing
  - CI testing
  - test deployment

### setup-sushy-emulator

- **File:** `hack/skills/setup-sushy-emulator/SKILL.md`
- **Description:** Configure sushy-emulator as a Redfish BMC emulator for KVM VMs, enabling bare-metal-style ISO delivery workflows on a KVM lab host
- **Triggers:**
  - sushy emulator
  - setup sushy
  - redfish emulator
  - virtual BMC
  - sushy-emulator
  - configure BMC emulation
  - test libvirt ssh
  - redfish for KVM
  - BMC testing
  - virtual redfish

### troubleshoot-dns

- **File:** `hack/skills/troubleshoot-dns/SKILL.md`
- **Description:** Diagnose and fix DNS issues that block OpenShift cluster deployment or access
- **Triggers:**
  - DNS not resolving
  - DNS troubleshooting
  - can't resolve cluster
  - NXDOMAIN
  - dig fails
  - dnsmasq not working
  - verify-dns-resolution fails
  - cluster unreachable
  - API connection refused
  - name resolution error

### validate-and-compare-manifests

- **File:** `hack/skills/validate-and-compare-manifests/SKILL.md`
- **Description:** Generate ABI manifests for multiple OCP versions, diff them to surface breaking changes, and validate against version-specific deployment standards using LLM analysis
- **Triggers:**
  - validate manifests
  - compare manifests
  - version manifests
  - generate version manifests
  - deployment standards validation
  - version comparison
  - compare version manifests
  - manifest validation
  - LLM manifest analysis
  - OCP version upgrade check

<!-- SKILLS-AUTO-END -->

