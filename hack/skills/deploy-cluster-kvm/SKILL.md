---
name: deploy-cluster-kvm
description: Full lifecycle KVM deployment from DNS setup through VM creation to installation monitoring (7 phases)
compatibility: "RHEL 9.x or 10.x host. OpenShift 4.15-4.22 and 5.x. Requires: libvirt, ansible-core, yq, openshift-install CLI."
triggers:
  - deploy cluster
  - deploy on KVM
  - create VMs
  - run deployment
  - deploy OpenShift
  - install cluster
  - deploy SNO
  - deploy HA cluster
---

# Deploy Cluster on KVM

## When to Use This Skill

Activate when a user wants to:
- Deploy an OpenShift cluster on a local KVM/libvirt host
- Run the full deployment pipeline (DNS, ISO, VMs, monitoring)
- Use `deploy-connected-full.sh` or `deploy-ha-full.sh`
- Deploy VMs and monitor the installation

## Prerequisites

- Environment bootstrapped: `./e2e-tests/validate_env.sh` passes
- Cluster configuration ready: `cluster.yml` + `nodes.yml` in examples/ or site-config/
- Pull secret at `~/pull-secret.json`
- Sufficient resources: SNO=8 vCPU/32GB RAM/130GB disk; HA=40 vCPU/96GB RAM/600GB disk
- DNS infrastructure: dnsmasq running (`sudo ./hack/setup-dnsmasq.sh`)
- VyOS router active if using VLAN networking (`virsh net-list` shows 1924-1928)
- sudo access for libvirt/DNS operations

## Procedure

### Quick Diagnostics (run first)

```bash
# DNS state
sudo systemctl is-active dnsmasq 2>/dev/null && echo "dnsmasq: running" || echo "dnsmasq: not running"

# Available cluster configs
ls "${SITE_CONFIG_DIR:-examples}/"

# VMs already running
virsh list --all 2>/dev/null | head -20

# Existing ISOs
ls ~/generated_assets/*/agent.x86_64.iso 2>/dev/null || echo "No ISOs found"

# Environment check
./e2e-tests/validate_env.sh 2>&1 | tail -10
```

If a cluster config name was mentioned, check if DNS entries exist and if an ISO already exists for that cluster.

### Hardware Validation — Run Before Sizing Any Cluster

**Always run this before recommending or deploying a cluster topology.** Calculate whether the host can support the requested number of VMs, and explicitly gate OpenShift Virtualization deployments.

```bash
# Host resources
HOST_RAM_GB=$(free -g | awk '/^Mem:/{print $2}')
HOST_CPUS=$(nproc)
HOST_STORAGE_GB=$(df -BG /var/lib/libvirt/images | awk 'NR==2{gsub("G",""); print $4}')

echo "Host RAM:     ${HOST_RAM_GB}GB"
echo "Host CPUs:    ${HOST_CPUS}"
echo "VM storage:   ${HOST_STORAGE_GB}GB free in /var/lib/libvirt/images"

# Already-allocated RAM from running VMs
ALLOCATED_RAM_GB=$(sudo virsh list --name 2>/dev/null | while read vm; do
  [ -n "$vm" ] && sudo virsh dominfo "$vm" 2>/dev/null | awk '/Max memory/{printf "%d\n", $3/1024/1024}'
done | paste -sd+ | bc 2>/dev/null || echo 0)
AVAILABLE_RAM_GB=$((HOST_RAM_GB - ALLOCATED_RAM_GB - 5))  # reserve 5GB for host OS

echo "Already used: ${ALLOCATED_RAM_GB}GB by running VMs"
echo "Available:    ${AVAILABLE_RAM_GB}GB for new VMs"
```

**Decision table** — before proceeding, verify the topology fits:

| Topology | RAM needed | Fits if available > |
|----------|-----------|---------------------|
| SNO | 32GB | 35GB |
| 3-node compact | 3 × 32GB = 96GB | 100GB |
| HA (3M + 2W) minimal | 3×24 + 2×16 = 104GB | 108GB |
| HA with ODF (workers) | 3×24 + 3×16 = 120GB | 125GB |
| CNV lab (3M + 6W minimal) | 3×16 + 6×12 = 120GB | 125GB |
| CNV lab (3M + 6W full) | 3×32 + 6×48 = 384GB | 390GB |

**OpenShift Virtualization gate** — if the user asks to deploy OpenShift Virtualization, run this check and ask before proceeding:

```bash
# Count worker nodes that will be available for VM workloads
WORKER_COUNT=$(grep "role: worker" "${SITE_CONFIG_DIR:-examples}/${1}/nodes.yml" 2>/dev/null | wc -l)
WORKER_RAM_GB="${WORKER_RAM_GB:-16}"  # from deploy env var or default
WORKER_HEADROOM=$((WORKER_RAM_GB - 4))  # ~4GB for OS + kubelet overhead

if [ "$WORKER_COUNT" -lt 2 ]; then
    echo "⚠️  WARNING: OpenShift Virtualization needs at least 2 worker nodes for live migration."
    echo "   Current topology has ${WORKER_COUNT} workers."
    echo "   Proceed anyway? (y/N)"
fi

if [ "$WORKER_RAM_GB" -lt 12 ]; then
    echo "❌ BLOCKED: Worker nodes have only ${WORKER_RAM_GB}GB RAM."
    echo "   OpenShift Virtualization VMs need headroom beyond the OS (~4GB)."
    echo "   With ${WORKER_RAM_GB}GB workers, only $((WORKER_RAM_GB - 4))GB is available for VMs."
    echo "   Minimum recommended: 16GB per worker. For meaningful demos: 32GB+"
    echo "   Change WORKER_RAM_GB or use a larger host."
fi
```

Do not proceed with a CNV deployment if workers have < 12GB RAM — tell the user to use a larger host or choose a different topology.

### Option A: One-Shot Deployment (Recommended)

For connected clusters with full automation:

```bash
# SNO or simple connected deployment
./hack/deploy-connected-full.sh examples/sno-4.20-standard

# HA deployment with HAProxy external access
export EXTERNAL_IP="<your-host-public-ip>"
./hack/deploy-ha-full.sh examples/ha-4.22-standard

# Connected deployment with VyOS router
./hack/deploy-connected-full.sh examples/cnv-bond0-tagged --with-router
```

Options:
- `--with-haproxy` - Include HAProxy forwarder
- `--with-router` - Use VyOS router instead of dnsmasq only
- `--skip-dns` - Use existing DNS (don't reconfigure)
- `--skip-monitor` - Deploy VMs only, don't wait for install

### Option B: Step-by-Step Deployment

#### Phase 1: DNS Infrastructure

```bash
# Install dnsmasq (one-time)
sudo ./hack/setup-dnsmasq.sh

# Add DNS entries for this cluster
sudo ./hack/configure-dnsmasq-entries.sh add examples/<cluster>/cluster.yml

# Verify DNS resolves
./hack/verify-dns-resolution.sh examples/<cluster>/cluster.yml
```

DNS verification is a HARD REQUIREMENT. Do not proceed if it fails.

#### Phase 2: Generate ISO

```bash
./hack/create-iso.sh <cluster-config-name>
# Example: ./hack/create-iso.sh sno-4.20-standard
```

Verify the ISO was created:
```bash
ls -la ~/generated_assets/<cluster-name>/agent.x86_64.iso
```

#### Phase 3: Deploy VMs

```bash
./hack/deploy-on-kvm.sh examples/<cluster>/nodes.yml --redfish
```

#### Phase 4: Start VM Reboot Watcher (CRITICAL)

Agent-Based Installer VMs shut down after writing the image to disk. They MUST be restarted automatically:

```bash
./hack/watch-and-reboot-kvm-vms.sh examples/<cluster>/nodes.yml &
```

This runs in the background and auto-restarts any cluster VM that shuts off.

#### Phase 5: Monitor Installation

```bash
# bin/ is populated by ./download-openshift-cli.sh — run that first if the binary is missing

# Wait for bootstrap (5-15 min)
./bin/openshift-install agent wait-for bootstrap-complete \
  --dir ~/generated_assets/<cluster-name>/

# Wait for full install (20-45 min)
./bin/openshift-install agent wait-for install-complete \
  --dir ~/generated_assets/<cluster-name>/
```

#### Phase 6: Validate

```bash
export KUBECONFIG=~/generated_assets/<cluster-name>/auth/kubeconfig
oc get nodes       # All should be Ready
oc get co          # All operators Available=True
```

#### Phase 7: Access

```bash
# Console URL
echo "https://console-openshift-console.apps.<cluster-name>.<base-domain>/"

# Admin password
cat ~/generated_assets/<cluster-name>/auth/kubeadmin-password
```

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `SITE_CONFIG_DIR` | `examples` | Where cluster configs live |
| `GENERATED_ASSET_PATH` | `~/generated_assets` | Where ISOs/manifests are written |
| `CLUSTER_NAME` | From cluster.yml | Override cluster name |
| `EXTERNAL_IP` | None | Host's public IP (for HAProxy) |
| `DEPLOY_DNS` | `true` | Whether to set up DNS infra |
| `DEPLOY_HAPROXY` | `false` (connected) / `true` (HA) | Deploy HAProxy |
| `MONITOR_INSTALL` | `true` | Wait for install completion |
| `VALIDATION_TIMEOUT` | `3600` | Install timeout in seconds |

## Validation Criteria

Deployment is successful when:
1. `./hack/verify-dns-resolution.sh` passes before VM deployment
2. All VMs are created and booting (`virsh list --all`)
3. `wait-for bootstrap-complete` exits 0
4. `wait-for install-complete` exits 0
5. `oc get nodes` shows all nodes Ready
6. `oc get co` shows all operators Available=True, none Degraded

## Common Failure Modes

| Phase | Symptom | Cause | Fix |
|-------|---------|-------|-----|
| DNS | `verify-dns-resolution.sh` fails | dnsmasq entries missing | `sudo ./hack/configure-dnsmasq-entries.sh add <cluster.yml>` |
| DNS | Host can't resolve cluster names | NetworkManager not using libvirt DNS | `nmcli conn mod <conn> ipv4.dns 192.168.122.1` |
| ISO | "Failed to template manifests" | Ansible error in create-manifests.yml | Check cluster.yml syntax; verify pull secret path |
| ISO | Version mismatch warning | openshift-install version != ocp_version | `rm -rf ./bin && ./download-openshift-cli.sh <version>` |
| VMs | "Please generate the agent.iso first" | ISO not at expected path | Set `CLUSTER_NAME` env var to match cluster.yml |
| VMs | Permission denied creating VM | User not in libvirt group | `sudo usermod -aG libvirt $USER` then re-login |
| Install | Stuck at "Waiting for bootstrap" | VMs didn't reboot after disk write | Ensure `watch-and-reboot-kvm-vms.sh` is running |
| Install | Bootstrap hangs >45 min | DNS from node can't resolve | Check node's dns-resolver in networkConfig points to 192.168.122.1 |
| Install | Insufficient resources | Not enough RAM/CPU for nodes | Reduce node count or increase host resources |
| Post | `oc get nodes` - connection refused | KUBECONFIG not set or API VIP unreachable | `export KUBECONFIG=...`; check DNS resolves api.<cluster> |

## Version Notes

| OCP Version | Key Requirements |
|-------------|-----------------|
| 4.15–4.19 | `imageContentSources` for disconnected; OpenShiftSDN allowed |
| 4.20–4.21 | `imageDigestSources` required; OVNKubernetes required |
| 4.22 | Same as 4.20–4.21; last OCP 4.x release |
| 5.0+ | RHCOS 10 default (opt: `os_image_stream: rhel-9` to pin RHCOS 9); CLI from `openshift-v5` mirror; upgrade from 4.22 is in-place standard update |

## Related Skills

- **Before this skill**: `bootstrap-environment` and `create-cluster-config` must be complete; `validate_env.sh` must pass
- **If DNS fails**: Use `troubleshoot-dns` — DNS verification is a hard gate before proceeding to VM deployment
- **For VLAN networking**: `deploy-vyos-router` must be complete if using the 192.168.50.x VLAN network
- **Post-install**: Run `./hack/validate-kvm-deployment.sh` for a KVM-specific health check, then `./hack/harden-olm.sh` to proactively harden OLM memory limits and liveness probes before any cert changes or operator installs
- **Post-install external**: Optionally run `configure-external-access` to expose the cluster publicly
- **Teardown**: Use `destroy-cluster` to remove VMs, disks, and DNS entries

## Cleanup

To destroy a deployed cluster and start over:

```bash
./hack/destroy-on-kvm.sh examples/<cluster>/nodes.yml
```

This removes VMs, disks, and DNS entries.

## Key Files

- `hack/deploy-connected-full.sh` - One-shot connected deployment orchestrator
- `hack/deploy-ha-full.sh` - One-shot HA deployment with HAProxy
- `hack/deploy-on-kvm.sh` - VM creation script
- `hack/create-iso.sh` - ISO generation
- `hack/watch-and-reboot-kvm-vms.sh` - VM auto-restart (REQUIRED)
- `hack/destroy-on-kvm.sh` - Cluster teardown
- `hack/configure-dnsmasq-entries.sh` - DNS entry management
- `hack/verify-dns-resolution.sh` - DNS verification
- `hack/validate-kvm-deployment.sh` - Post-install KVM health check
- `hack/harden-olm.sh` - Post-install OLM memory/probe hardening
- `e2e-tests/validate_env.sh` - Environment validation

## Lessons Learned (IBM Cloud KVM / OCP 5.0 CNV — 2026-11-25)

### etcd High Read Latency on qcow2 Disks

**Symptom**: etcd alert fires shortly after install:
```
etcd cluster "etcd": 99th percentile of gRPC read requests is 4.18s on etcd instance 192.168.50.22:9979
```

**Root cause**: VM disks (`/dev/vda`) default to 4MB read-ahead (`/sys/block/vda/queue/read_ahead_kb = 4096`). etcd does many small random reads — 4MB prefetch per read causes massive I/O amplification and latency spikes on qcow2-backed disks.

**Immediate fix** (live, no reboot):
```bash
for ip in <ctlplane-0-ip> <ctlplane-1-ip> <ctlplane-2-ip>; do
    ssh -i ~/generated_assets/<cluster>/ssh_key core@$ip \
      "sudo sh -c 'echo 0 > /sys/block/vda/queue/read_ahead_kb'"
done
```

**Permanent fix** — apply after install completes:
```bash
./hack/tune-etcd-kvm.sh   # applies MachineConfig to all master nodes
```

Or manually:
```bash
cat <<'YAML' | oc apply -f -
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 98-etcd-disk-tuning-master
  labels:
    machineconfiguration.openshift.io/role: master
spec:
  config:
    ignition:
      version: 3.4.0
    systemd:
      units:
        - name: etcd-disk-tuning.service
          enabled: true
          contents: |
            [Unit]
            Description=Tune disk read-ahead for etcd performance
            After=local-fs.target
            Before=etcd.service
            [Service]
            Type=oneshot
            RemainAfterExit=yes
            ExecStart=/bin/sh -c 'echo 0 > /sys/block/vda/queue/read_ahead_kb'
            [Install]
            WantedBy=multi-user.target
YAML
```

**Applies to**: KVM/qcow2 deployments only. Not needed on bare metal (NVMe/SAS drives manage read-ahead natively).

**Verification**:
```bash
# Wait ~5 min then check etcd logs for slow request warnings
oc -n openshift-etcd logs etcd-<ctlplane-node> -c etcd --tail=30 | grep -i "slow\|latency"
```

## Lessons Learned — MachineConfig & Cert Rotation Best Practices (2026-11-26)

### The Problem We Hit

Applying Let's Encrypt API server cert + etcd MachineConfig in the same window triggered **3 separate rolling update passes** through all 3 control plane nodes, causing 3+ hours of operator churn, worker CNI disruption, and repeated API server outages.

### Root Causes (confirmed vs Red Hat docs)

**1. Applying MachineConfig mid-rollout creates a new rendered config and a new rollout pass**

Each `oc apply -f mc.yaml` while a rollout is in progress generates a new `rendered-master-*` config and starts another full 3-node rolling update. We did this twice (systemd → udev fix) = 3 total passes.

**Fix: Pause the MCP before applying MachineConfigs:**
```bash
# Pause master MCP
oc patch mcp/master --patch '{"spec":{"paused":true}}' --type=merge

# Apply ALL your MachineConfig changes here (get them right first!)
oc apply -f etcd-tuning-mc.yaml
# ... any other MCs ...

# Unpause — ONE rollout pass for everything
oc patch mcp/master --patch '{"spec":{"paused":false}}' --type=merge
oc get mcp master -w   # watch until UPDATED=True
```

⚠️ **Never leave MCPs paused during CA cert rotation** — MCO cannot push new certs to paused nodes.

**2. Adding API server cert for the first time triggers a full kube-apiserver rolling update (~45-90 min per 3-node CP)**

The Red Hat docs distinction:
| Action | kube-apiserver rollout? | Time |
|---|---|---|
| Adding a custom named cert (first time) | ✅ YES | 45-90 min |
| Renewing an existing named cert | ❌ NO (hot-reload) | Seconds |

**Fix: Apply the API cert change in a separate window from MachineConfig changes.** Never combine them. Wait for `oc get co kube-apiserver` to show `PROGRESSING=False` before applying anything else.

**3. maxUnavailable on master MCP is not adjustable**

Red Hat explicitly recommends NOT changing `maxUnavailable` for control plane MCPs. Masters always roll one at a time — this is by design and cannot be sped up.

### Correct Post-Install Procedure

```bash
# Step 1: Apply Let's Encrypt ingress cert (fast, workers only)
./hack/configure-letsencrypt-certs.sh
# → Answer 'N' to API cert prompt

# Step 2: Wait for all operators green
oc get co | grep -v "True.*False.*False" | grep -v NAME

# Step 3: Apply MachineConfigs (pause MCP first!)
oc patch mcp/master --patch '{"spec":{"paused":true}}' --type=merge
oc apply -f ... # all MachineConfigs at once, get them right before unpausing
oc patch mcp/master --patch '{"spec":{"paused":false}}' --type=merge
oc get mcp master -w

# Step 4: Wait for MCP rollout to complete
# Step 5: THEN apply API server cert (if desired — budget 45-90 min)
INSTALL_API_CERT=y ./hack/configure-letsencrypt-certs.sh
```

### References
- [OCP 4.18 MachineConfig Overview](https://docs.openshift.com/container-platform/4.18/machine_configuration/index.html)
- [OCP 5.0 Configuring Certificates](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/security_and_compliance/configuring-certificates)
- [OCP 4.11 Understanding Update Duration](https://docs.openshift.com/container-platform/4.11/updating/understanding-openshift-update-duration.html)

## Lessons Learned — API Cert Rotation Cascade (OCP 5.0, IBM Cloud KVM, 2026-11-26)

### The API Server Cert Change Triggered a Multi-Hour Cascade

Applying `oc patch apiserver cluster` (Let's Encrypt cert) while a MachineConfig rollout was
already running caused a chain reaction that took 4+ hours to fully recover from:

| Component | Impact | Why |
|---|---|---|
| kube-apiserver | 1-2hr rolling update on all 3 control plane nodes | Adding API cert = new revision on every node |
| Workers (5/6) | Went NotReady | ovnkube-controller lost API connection, CNI files wiped |
| oauth pods | Stuck Pending during each cordon | Anti-affinity limits 1 pod/master — no room when node cordoned |
| console-operator | 22 CrashLoopBackOff restarts | 1s liveness probe timed out under API load |
| packageserver | 30+ restarts | Same 1s probe timeout |
| catalog-operator | 29 restarts | Same 1s probe timeout |
| redhat-operators catalog | 14 restarts + OOMKilled | **30Mi memory limit** — insufficient under restart storm load |
| OperatorHub / GitOps install | Blocked for hours | Catalog OOMKilling → subscription `ErrorPreventedResolution` |

### Root Cause Chain

```
API cert patch
  → kube-apiserver rolling update (3 nodes × 20-30 min = 60-90 min)
  → API latency spikes during each static pod replacement
  → 1s liveness probes on OLM components fail → mass restarts
  → catalog-operator restarts → gRPC ListBundles calls time out
  → redhat-operators catalog pod gets OOMKilled (only 30Mi limit)
  → subscription ErrorPreventedResolution
  → GitOps operator never installs
```

### Fixes Applied

```bash
# 1. Increase OLM component liveness probe timeouts (1s → 5s)
oc patch deployment packageserver -n openshift-operator-lifecycle-manager \
  --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/timeoutSeconds","value":5}]'
oc patch deployment catalog-operator -n openshift-operator-lifecycle-manager \
  --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/timeoutSeconds","value":5},
                  {"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/timeoutSeconds","value":5}]'
oc patch deployment package-server-manager -n openshift-operator-lifecycle-manager \
  --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/timeoutSeconds","value":5},
                  {"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/timeoutSeconds","value":5}]'

# 2. Increase catalog source memory targets (30Mi is too low under load)
oc patch catalogsource redhat-operators -n openshift-marketplace \
  --type=merge -p='{"spec":{"grpcPodConfig":{"memoryTarget":"200Mi"}}}'
oc patch catalogsource certified-operators -n openshift-marketplace \
  --type=merge -p='{"spec":{"grpcPodConfig":{"memoryTarget":"100Mi"}}}'
oc patch catalogsource community-operators -n openshift-marketplace \
  --type=merge -p='{"spec":{"grpcPodConfig":{"memoryTarget":"100Mi"}}}'
```

### Prevention

**Apply these proactively after any new cluster install, before doing anything else:**

```bash
# Increase OLM probe timeouts cluster-wide (run once after install)
for dep in packageserver catalog-operator package-server-manager; do
  oc patch deployment $dep -n openshift-operator-lifecycle-manager \
    --type=json -p='[
      {"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/timeoutSeconds","value":5},
      {"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/timeoutSeconds","value":5}
    ]' 2>/dev/null || true
done

# Increase catalog memory targets (run once after install)
oc patch catalogsource redhat-operators -n openshift-marketplace \
  --type=merge -p='{"spec":{"grpcPodConfig":{"memoryTarget":"200Mi"}}}'
oc patch catalogsource certified-operators -n openshift-marketplace \
  --type=merge -p='{"spec":{"grpcPodConfig":{"memoryTarget":"100Mi"}}}'
oc patch catalogsource community-operators -n openshift-marketplace \
  --type=merge -p='{"spec":{"grpcPodConfig":{"memoryTarget":"100Mi"}}}'
```

**And never apply the API server cert when other rollouts are in progress:**
```bash
# Check before patching API cert
oc get co | grep -v "True.*False.*False"   # must be empty
oc get mcp                                  # must show UPDATED=True, UPDATING=False
# Only then apply the cert change
```

### References
- OCP 5.0 default catalog memory limits are too low for production use under load
- OLM liveness probe 1s timeout is too aggressive on clusters under API server rollout stress
- Both are known field issues; file Bugzilla if encountered
