
## Overview
This guide helps diagnose and resolve eBPF verifier errors that may occur when deploying Mermin on different kernel versions.

The eBPF verifier is a kernel component that validates eBPF programs before loading them. It ensures programs are safe, terminate, and don't access invalid memory. Verifier behavior and strictness varies across kernel versions, which can cause programs that work on newer kernels to fail on older ones.

**Key points:**

* eBPF verifier strictness varies by kernel version
* Older kernels have stricter or less sophisticated verifiers
* Mermin has been optimized for compatibility but some edge cases may still occur
* Most verifier errors are resolved in beta.21 and later

## Symptoms

Mermin pods fail to start with errors in logs like:

```
ERROR Failed to load eBPF program
verification time XXXXX usec
processed XXXX insns (limit 1000000)
```

The pod may be in `CrashLoopBackOff` or `Error` state.

## Common eBPF Verifier Error Patterns

### 1. Invalid Zero-Sized Read

**Error Pattern:**

```
R4 invalid zero-sized read: u64=[0,191]
verification time 38379 usec
stack depth 208+56+0+0+16+0+0
processed 8264 insns (limit 1000000)
```

**What it means:**

The verifier detected an attempt to read zero bytes from memory, which it considers invalid. This typically happens when:
- Length calculation results in zero
- Bounds checking doesn't prove non-zero length to the verifier

**Affected platforms:**

* GKE (observed in beta.20)
* Other platforms with kernel 5.x - 6.x

**Resolution:**

* Fixed in beta.21
* Resolved by changing packet reading approach from `bpf_skb_load_bytes` to simple `ctx.load` loop

**Example from production:**

```
979: (2d) if r1 > r4 goto pc+1 981
981: (07) r9 += 42
982: (bf) r1 = r8
983: (79) r2 = *(u64 *)(r10 -80)
984: (bf) r3 = r9
985: (85) call bpf_skb_load_bytes#26
R4 invalid zero-sized read: u64=[0,191]
```

### 2. Invalid Map Access / Out of Range

**Error Pattern:**

```
invalid access to map value, value_size=234 off=42 size=0
R3 min value is outside of the allowed memory range
verification time 27928 usec
processed 8264 insns (limit 1000000)
```

**What it means:**

The verifier cannot prove that a map access is within bounds. This occurs when:
- Offset + size exceeds map value size
- The verifier's range tracking shows potential out-of-bounds access
- Zero-size reads/writes to maps

**Affected platforms:**

* Debian 12 (observed in beta.20)
* Other platforms with older kernel versions

**Resolution:**

* Fixed in beta.21
* Resolved by simplifying bounds checking logic and using direct `ctx.load` instead of helper functions

**Example from production:**

```
2484: (bf) r4 = r1
2485: (0f) r4 += r3              ; R3_w=1 R4_w=map_value(off=0,ks=4,vs=234,imm=0)
2486: (bf) r5 = r2
2487: (0f) r5 += r3              ; R3_w=1 R5_w=fp-56
2488: (71) r5 = *(u8 *)(r5 +0)
2489: (73) *(u8 *)(r4 +0) = r5
...
985: (85) call bpf_skb_load_bytes#26
invalid access to map value, value_size=234 off=42 size=0
```

### 3. Instruction Limit Exceeded

**Error Pattern:**

```
BPF program is too large. processed 1000001 insns
processed 1000001 insns (limit 1000000) max_states_per_insn 10 total_states 25000
```

**What it means:**

The eBPF program contains too many instructions. The kernel enforces a limit (typically 1 million instructions) to ensure programs terminate.

**Affected platforms:**

* Any platform with complex packet parsing
* Older kernels with lower instruction limits

**Resolution:**

* Simplify eBPF program logic
* Remove unnecessary loops or branches
* Move complex parsing to userspace
* Contact Mermin team if this occurs (should not happen in beta.21+)

### 4. Unbounded Loop Detection

**Error Pattern:**

```
back-edge from insn X to Y
infinite loop detected at insn X
processed XXXX insns (limit 1000000)
```

**What it means:**

The verifier detected a loop without a provable upper bound. eBPF requires all loops to have bounded iterations.

**Affected platforms:**

* All platforms (if it occurs)

**Resolution:**

* Fixed in beta.21+ by using bounded loops with explicit iteration counts
* All loops now have maximum 192 iterations

### 5. Stack Size Exceeded

**Error Pattern:**

```
combined stack size of N calls is XXXX. Too large
max stack depth exceeded
```

**What it means:**

The eBPF program uses more than 512 bytes of stack space (the eBPF limit).

**Affected platforms:**

* All platforms (if it occurs)

**Resolution:**

* Use eBPF maps for large data structures instead of stack
* Simplify function call chains
* Contact Mermin team if this occurs

### 6. BTF Not Supported

**Error Pattern:**

```
BTF is not supported
Error: failed to load BTF
```

**What it means:**

The kernel doesn't support BPF Type Format (BTF), which is required for CO-RE (Compile Once, Run Everywhere) eBPF programs.

**Affected platforms:**

* Very old kernels (< 5.0)
* Kernels compiled without BTF support

**Resolution:**

* Upgrade to a newer kernel (5.4+)
* Ensure kernel is compiled with `CONFIG_DEBUG_INFO_BTF=y`
* See [Deployment Issues - BTF Support](deployment-issues.md#btf-not-supported)

## Diagnosis Steps

### 1. Check Mermin Version

```bash
kubectl get pods -l app.kubernetes.io/name=mermin -o jsonpath='{.items[0].spec.containers[0].image}'
```

**Important:** Ensure you're running beta.21 or later. Many verifier issues were resolved in beta.21.

### 2. Get Full Verifier Output

```bash
kubectl logs <mermin-pod> > verifier-error.log
```

The full verifier output includes:
- Instruction trace showing register states
- Stack depth information
- Verification time
- Total instructions processed

### 3. Check Kernel Version

```bash
kubectl exec <mermin-pod> -- uname -r
```

Compare against verified platforms:

| Platform | Kernel Version | Status |
|----------|----------------|--------|
| Debian 13 | 6.x+ | Verified ✓ |
| Debian 12 | 6.1.x | Verified ✓ (beta.21+) |
| GKE Standard | 5.15+ | Verified ✓ (beta.21+) |
| GKE Autopilot | Managed | Verified ✓ (beta.21+) |
| Kind | 5.x - 6.x | Verified ✓ |

### 4. Check Pod Events

```bash
kubectl describe pod <mermin-pod>
```

Look for events indicating eBPF loading failures.

## Solutions and Workarounds

### Update to Latest Beta Version

Most verifier errors are resolved in beta.21 and later:

```bash
helm upgrade mermin mermin/mermin \
  --namespace elastiflow \
  --set image.tag=v0.1.0-beta.22 \
  --reuse-values
```

### Verify Kernel Compatibility

Check that your kernel version meets minimum requirements:

* Linux kernel 5.4 or later
* BTF support enabled (`CONFIG_DEBUG_INFO_BTF=y`)
* eBPF support enabled

```bash
# Check BTF support
ls /sys/kernel/btf/vmlinux

# Check eBPF support
zgrep CONFIG_BPF /proc/config.gz
```

### Simplify Configuration

If using custom interface patterns, try the defaults first:

```hcl
discovery "instrument" {
  # Use defaults - leave empty or omit entirely
  interfaces = []
}
```

### Check for Kernel Updates

Some cloud providers release kernel updates:

```bash
# GKE: Check available node versions
gcloud container get-server-config --region=<region>

# EKS: Check available AMI versions
aws eks describe-addon-versions
```

## When to Report

Report eBPF verifier errors to the Mermin team if:

* You're running beta.21 or later
* Error persists after following troubleshooting steps
* You're on a verified platform but still seeing errors
* Error message doesn't match patterns above

**Include in your report:**

* Full verifier output (from `kubectl logs`)
* Kernel version (`uname -r`)
* Platform details (GKE, EKS, bare metal, etc.)
* Mermin version
* Configuration (especially interface patterns)

## Technical Background

### Why Verifier Errors Vary by Kernel

The eBPF verifier has evolved significantly across kernel versions:

* **Kernel 5.4-5.10**: Basic verifier, stricter bounds checking
* **Kernel 5.11-5.15**: Improved range tracking, better loop handling
* **Kernel 5.16+**: Enhanced verifier with better state pruning
* **Kernel 6.0+**: Most sophisticated verifier, relaxed some restrictions

Older kernels may reject programs that newer kernels accept because:
- Less sophisticated range tracking
- Stricter bounds checking requirements
- Different handling of helper function return values
- More conservative loop analysis

### Mermin's Approach

Mermin optimizes for compatibility by:

* Using simple, bounded loops (max 192 iterations)
* Direct packet reads via `ctx.load` instead of helper functions
* Explicit bounds checking that satisfies even old verifiers
* Minimal stack usage
* Avoiding complex control flow

**Historical context:**

* **beta.20**: Used `bpf_skb_load_bytes` helper, caused verifier issues on GKE and Debian 12
* **beta.21**: Switched to simple `ctx.load` loop, resolved most issues
* **beta.22**: Further simplified byte reading logic

## Related Documentation

* [Deployment Issues](deployment-issues.md) - General deployment troubleshooting
* [No Flows](no-flows.md) - What to check if eBPF loads but no flows appear
* [Platform Compatibility](../deployment/cloud-platforms.md) - Platform-specific requirements
* [Beta Program - Known Limitations](../welcome/beta-program.md#known-limitations) - Current beta limitations