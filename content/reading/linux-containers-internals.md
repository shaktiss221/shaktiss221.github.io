---
title: "Containers under the hood: namespaces, cgroups, overlayfs and runc"
date: 2026-12-21
summary: What a Linux container actually is once you strip away Docker and Kubernetes. Covers the idea that a container is just a configured process, the eight namespace types and what each hides, user namespaces and rootless containers, cgroups v2 and how CPU and memory limits really behave (CFS throttling, memory.high versus memory.max, OOM kills, PSI), images as content-addressed layers and how overlayfs stacks them, the runtime stack from the docker CLI and kubelet through containerd, the shim and runc, the security filters (capabilities, seccomp, LSMs), the PID 1 problem, real escapes such as CVE-2019-5736 and Leaky Vessels, and when to reach for gVisor, Kata or Firecracker instead.
tags: infrastructure, security
daily: true
---

There is no `container` object in the Linux kernel. No system call creates one, no table lists them, and `ps` on the host shows every containerised process as an ordinary process. A container is a **convention**: a normal process that has been started with a restricted view of the system (namespaces), a resource budget (cgroups), a different root filesystem (usually overlayfs over image layers), and a set of filters on what it may ask the kernel to do (capabilities, seccomp, AppArmor or SELinux). Docker, containerd, runc and Kubernetes are tools that set those things up consistently. Once you see it this way, a lot of production behaviour stops being mysterious: why a pod gets throttled at 40% average CPU, why `docker stop` takes ten seconds, why a JVM used to ignore its memory limit, and why "containers are not a security boundary" is said so often and is only half true. This reading builds a container from the kernel up, then looks at where the abstraction leaks.

<!--diagram:container-anatomy-1221-->

## 1. A container is a process, configured

Start with something you can run on any Linux machine:

```
sudo unshare --pid --fork --mount-proc --uts --net bash
hostname demo; ps aux; ip link
```

The shell you get thinks it is PID 1, sees only itself in `ps`, can change the hostname without affecting the host, and has a network stack with only a loopback interface that is down. Nothing was virtualised. `unshare` called the `unshare`/`clone` system calls with flags asking the kernel to give this process new **namespaces**. From the host, `ps` shows the same bash with an ordinary host PID.

Add three more ingredients and you have what Docker calls a container:

1. **A cgroup** so the process tree can only use so much CPU, memory, I/O and so many PIDs.
2. **A root filesystem** of its own, built from an image and swapped in with `pivot_root`.
3. **Privilege reduction**: drop most capabilities, install a seccomp filter, apply an LSM profile, set `no_new_privs`.

The **Open Container Initiative (OCI)** runtime specification, which reached 1.0 in 2017, writes exactly this down as a `config.json`: which namespaces to create or join, which mounts to make, the cgroup limits, the capability sets, the seccomp profile, the user to run as and the command. A runtime such as **runc** reads that file and a root filesystem directory (a "bundle"), makes the system calls, and execs your program. That's the whole trick. Everything else in the stack exists to produce bundles and manage their lifecycle.

Two consequences follow straight away:

- **Containers share the host kernel.** There is one kernel, one scheduler, one page cache, one TCP stack implementation, one set of kernel bugs. Isolation is only as strong as the kernel's enforcement of namespaces and cgroups, and as narrow as the system call interface you leave open.
- **Container startup is process startup.** There is no guest OS to boot, which is why a container starts in milliseconds and why you can run hundreds per host. The cost of isolation is paid in configuration, not in hardware emulation.

## 2. Namespaces: what the process can see

A namespace wraps a global kernel resource so that processes inside it see their own instance. Linux has eight types today, added over about eighteen years:

| Namespace | Flag | Isolates | Since |
|---|---|---|---|
| Mount | `CLONE_NEWNS` | the mount table, so the process can have its own `/` | 2002 (2.4.19), the first |
| UTS | `CLONE_NEWUTS` | hostname and NIS domain name | 2006 |
| IPC | `CLONE_NEWIPC` | System V IPC and POSIX message queues | 2006 |
| PID | `CLONE_NEWPID` | process ID numbering; first process is PID 1 | 2008 |
| Network | `CLONE_NEWNET` | interfaces, routes, iptables/nftables rules, sockets, ports | 2008-2009 |
| User | `CLONE_NEWUSER` | UID/GID mappings and capabilities | 2013 (3.8) |
| Cgroup | `CLONE_NEWCGROUP` | the view of the cgroup hierarchy | 2016 |
| Time | `CLONE_NEWTIME` | offsets for the monotonic and boot clocks | 2020 |

A few details matter in practice.

**Mount namespaces and `pivot_root`.** A new mount namespace starts as a copy of the parent's mounts. The runtime then mounts the container's root filesystem, mounts `/proc`, `/sys`, `/dev` and any volumes inside it, and calls `pivot_root` to make that the new `/` and detach the old root entirely. `chroot` alone isn't enough: a root process can escape a chroot, and the old root would still be reachable in the mount table. Runtimes also **mask** sensitive paths (for example `/proc/kcore`, `/proc/keys`, parts of `/sys/firmware`) by mounting over them, and make others read-only, because `/proc` and `/sys` expose a lot of host-wide state that namespaces don't cover.

**PID namespaces.** PIDs are hierarchical: a process has a PID in its own namespace and in every ancestor namespace. The first process in a new PID namespace becomes PID 1 there, with PID 1's special duties (section 7). When it exits, the kernel kills everything else in the namespace.

**Network namespaces.** A new network namespace is empty except for a loopback interface. To connect it, the runtime (or a CNI plugin in Kubernetes) creates a **veth pair**, a virtual cable with one end in the container and the other on the host, attaches the host end to a bridge (Docker's `docker0`) or routes it, and sets up NAT for outbound traffic and port publishing. In Kubernetes, all containers in a pod share one network namespace, which is why they can talk over `localhost` and can't both bind port 8080. The pause container that you see in `crictl ps` exists mainly to hold that namespace open.

**What namespaces don't isolate.** The kernel's own state is shared: the system clock (only monotonic and boottime offsets are namespaced), kernel modules, most of `/sys`, the kernel keyring, `dmesg` unless restricted, and performance counters. This is why the seccomp profile blocks calls such as `kexec_load`, `keyctl` and `bpf`, and why runtimes mask parts of `/proc`. Michael Kerrisk, the Linux man-pages maintainer, sums up the model in a talk title: the container is an illusion maintained by the kernel, and there are "plenty of clues if one looks."

## 3. User namespaces and rootless containers

The user namespace is the one that changes the security story. Inside a user namespace, a process can have UID 0 and a full set of capabilities, but those capabilities only apply to resources owned by that namespace (its mount, network and PID namespaces, for instance), not to the host. A mapping written to `/proc/<pid>/uid_map` says how IDs translate: a common mapping is "UID 0 to 65535 inside correspond to 100000 to 165535 outside."

The effect is that "root in the container" becomes "an unprivileged user on the host." If that process escapes the container's filesystem view, it finds files owned by real host UIDs it can't touch. Several historical escapes, including CVE-2019-5736 described in section 8, didn't work against containers using user namespaces for exactly this reason.

User namespaces also make **rootless containers** possible. Creating a user namespace needs no privilege, so an ordinary user can run Podman, rootless Docker or BuildKit: the tool creates a user namespace mapping their own UID to root inside, plus a range of subordinate IDs from `/etc/subuid` (assigned via the setuid helpers `newuidmap` and `newgidmap`), and then creates the other namespaces from inside it. Networking needs a user-space helper such as slirp4netns or pasta, because an unprivileged user can't create veth pairs on the host.

Why isn't this the default everywhere? Historically there were three reasons. First, file ownership: image layers are stored with real UIDs, and shifting them for every container was expensive until **idmapped mounts** (kernel 5.12, 2021) let the kernel translate ownership at mount time. Second, attack surface: letting unprivileged users create user namespaces exposes kernel code paths that used to be reachable only by root, and a series of privilege-escalation bugs came through that door. Several distributions restrict unprivileged user namespaces for this reason. Third, compatibility with workloads that expect real root. Kubernetes added per-pod user namespaces (`hostUsers: false`) and has been moving it through beta in recent releases. It's worth turning on for multi-tenant clusters once your kernel and runtime support it.

## 4. cgroups: what the process may use

Namespaces control visibility; **control groups** control consumption. A cgroup is a directory in a special filesystem (`/sys/fs/cgroup`). You put processes in it by writing their PIDs to `cgroup.procs`, and you set limits by writing to files such as `memory.max`. Google engineers started the work in 2006 as "process containers," and it was merged in 2008 (2.6.24). The first version let each controller (cpu, memory, blkio and so on) have its own hierarchy, which turned out to be hard to reason about. **cgroup v2**, declared stable in 2016 (4.5), uses a single unified hierarchy with a few strict rules, such as "no internal processes": a non-root cgroup that hands out resources to child cgroups can't also hold processes itself. Most current distributions boot with v2 only, and Kubernetes support for v2 went GA in 1.25 (2022).

The controllers you will meet:

- **CPU.** `cpu.weight` (default 100, range 1 to 10000) sets a proportional share when the CPU is contended. `cpu.max` takes `"$MAX $PERIOD"`, default `"max 100000"`, and caps the group at MAX microseconds of CPU time per PERIOD. Kubernetes maps a container's CPU **request** to weight and its CPU **limit** to `cpu.max`.
- **Memory.** `memory.max` is the hard limit: if usage hits it and reclaim can't bring it down, the kernel's OOM killer runs inside the cgroup. `memory.high` is a softer ceiling: going over it throttles the group and forces aggressive reclaim, and the kernel documentation is explicit that going over it "never invokes the OOM killer." `memory.min` and `memory.low` protect memory from reclaim (hard and best-effort respectively). `memory.oom.group` makes the OOM killer kill the whole group together rather than picking one process, useful when a half-dead set of workers is worse than a restart.
- **PIDs.** `pids.max` caps the number of tasks, which is the defence against a fork bomb in one container taking down the host.
- **I/O.** `io.max` sets bandwidth and IOPS limits per device; `io.weight` sets proportional share. Buffered writes are attributed correctly in v2, which was one of the main motivations for the redesign.
- **Pressure stall information (PSI).** `cpu.pressure`, `memory.pressure` and `io.pressure` report the share of time tasks in the group were stalled waiting for that resource, over 10, 60 and 300 second windows. PSI is a better saturation signal than utilisation, and tools such as Meta's oomd and systemd-oomd use it to kill or shed load before the kernel OOM killer has to.

Memory accounting includes the page cache that the group's processes bring in, and kernel memory such as socket buffers and dentries. That surprises people: a container that reads a large file "uses" that memory until it is reclaimed. It's usually reclaimable, but dashboards that show `memory.current` instead of the working set make healthy containers look close to their limit.

## 5. How limits actually behave

Most container performance incidents come from the gap between what a limit sounds like and what the kernel does.

**CPU limits are quotas over a period, not a speed.** A limit of 2 CPUs becomes `cpu.max = "200000 100000"`: 200 ms of CPU time per 100 ms period, across all the cgroup's threads. A single-threaded service can never hit that. But a service with 16 threads handling a burst can burn 200 ms of quota in the first 12.5 ms of a period, and then every thread is **throttled** for the remaining 87.5 ms. Average utilisation over a minute might be 30%, and p99 latency still jumps by tens of milliseconds. The metric to watch is `nr_throttled` and `throttled_usec` in `cpu.stat`, not utilisation. A long-running Kubernetes issue (#51135) collected years of these reports, and a kernel bug that made throttling worse than intended was fixed around 5.4. Common responses are to set CPU requests but no CPU limits for latency-sensitive services (letting weights share spare CPU), to size thread pools to the limit, or to use the `cpu.max.burst` setting where available.

**Runtimes read the host, not the cgroup, unless told otherwise.** A process that asks "how many CPUs do I have?" via `/proc/cpuinfo` or `sched_getaffinity` sees the host's cores. The JVM used that to size its heap and GC threads until container support arrived in JDK 10 and was backported to 8u191 (`-XX:+UseContainerSupport`, now default). Go's runtime set `GOMAXPROCS` to the host core count for years, which combined badly with CPU quotas; Go 1.25 (2025) made the default respect the cgroup CPU limit. Node.js, Python worker pools and many thread pool libraries still need explicit configuration. Check what your runtime thinks it has.

**Memory limits end in a kill.** When `memory.max` is hit and reclaim fails, the OOM killer picks a process in the cgroup and sends SIGKILL. In Kubernetes you see `OOMKilled` and exit code 137 (128 + 9). There's no exception, no graceful shutdown and often no log line from the application. Two practical rules: set heap and cache sizes as a fraction of the limit (leaving room for thread stacks, native buffers and page cache), and alert on OOM kills and on memory PSI, not just on usage.

**Requests are a scheduling promise; limits are enforcement.** Kubernetes puts pods into QoS classes: *Guaranteed* (requests equal limits for every container), *Burstable* and *BestEffort*. Under node memory pressure, the kubelet evicts BestEffort and over-request Burstable pods first, and `oom_score_adj` is set so the kernel prefers to kill them too. If a service must not be killed, give it requests that match its real use.

## 6. Images and the root filesystem

An **OCI image** is not a disk. It's a small graph of content-addressed blobs:

- A **manifest** listing a config blob and an ordered list of layer blobs, each referenced by its SHA-256 digest.
- A **config** with the default command, environment, user, working directory and the history of how the image was built.
- **Layers**, each a tar archive (usually gzip or zstd compressed) of the files added, changed or deleted by one build step.

Because blobs are addressed by digest, two images built on the same base share those layers on disk and in the registry, and a pull only downloads the layers you don't already have. Referencing an image by digest (`image@sha256:...`) rather than by tag pins exactly what runs, which is the basis of supply-chain controls such as signature verification.

At run time the layers have to look like one directory tree. The default way to do that on Linux is **overlayfs**, merged into the kernel in 3.18 (2014). An overlay mount takes one or more read-only **lower** directories (the extracted image layers), one writable **upper** directory (this container's private layer) and a work directory, and presents their union:

- **Reads** find the topmost layer that has the file.
- **The first write to a file from a lower layer triggers a copy-up**: the whole file is copied into the upper directory, then modified. Appending one line to a 2 GB file in an image copies 2 GB. Databases and logs should live on volumes, not in the container's layer.
- **Deleting a file from a lower layer** creates a **whiteout** in the upper layer (a character device with device number 0/0) that hides it. Deleting a directory and recreating it uses an "opaque" marker so lower contents don't show through.

This explains several Dockerfile habits. Deleting a file in a later `RUN` step doesn't shrink the image, because the earlier layer still contains it; you only add a whiteout. Secrets copied in and then deleted are still in the earlier layer. Combining install and cleanup in one `RUN`, using multi-stage builds, and ordering steps so that rarely changing layers come first (dependencies before source) all follow from the layer model.

Container runtimes call the code that prepares these mounts a **snapshotter** (containerd) or **storage driver** (Docker's `overlay2`). Alternatives exist for special cases: lazy-pulling snapshotters such as stargz or SOCI fetch file contents on demand so large images start before the full download finishes, which matters for multi-gigabyte ML images.

## 7. The runtime stack, and PID 1

When you type `docker run` or the kubelet starts a pod, several programs are involved:

1. **The client or orchestrator.** The `docker` CLI talks to the Docker daemon; the kubelet talks to a runtime over the **Container Runtime Interface (CRI)**, a gRPC API. Kubernetes removed its built-in Docker adapter ("dockershim") in 1.24 (2022), and clusters now use containerd or CRI-O directly. Images built with Docker still run unchanged, because both sides speak OCI.
2. **The high-level runtime (containerd or CRI-O).** Pulls and unpacks images, manages snapshots, creates the OCI bundle, and tracks container lifecycle and events.
3. **The shim.** One small process per container (`containerd-shim-runc-v2`). It is the container's parent after setup, holds its stdio and exit status, and lets containerd restart or upgrade without killing running containers.
4. **The low-level runtime (runc, crun, youki).** Reads `config.json`, creates namespaces, writes cgroup files, mounts the root filesystem, applies capabilities, seccomp and LSM profiles, and finally `execve`s your program. Then it exits. runc is not running while your container runs.

Swapping the last layer is how sandboxed runtimes plug in (section 9): Kubernetes' `RuntimeClass` selects a different OCI runtime handler, such as `runsc` for gVisor or Kata's shim, without changing anything above it.

**The PID 1 problem.** Whatever process is first in the container becomes PID 1 in its PID namespace, and Linux treats PID 1 specially in two ways. First, the kernel doesn't apply default signal actions to it: a SIGTERM that the process hasn't installed a handler for is simply ignored. That's why `docker stop` on a shell-script entrypoint often waits the full 10-second grace period and then sends SIGKILL, and why Kubernetes pods hang in Terminating for `terminationGracePeriodSeconds`. Second, PID 1 inherits orphaned processes and is expected to reap them with `wait`. A program that spawns children and doesn't reap them accumulates zombies, which eventually exhaust `pids.max`. The fixes: use the exec form of `CMD`/`ENTRYPOINT` so your program is PID 1 rather than `/bin/sh -c`; use `exec` at the end of wrapper scripts; handle SIGTERM explicitly; or run a tiny init such as tini (`docker run --init`), which forwards signals and reaps zombies.

## 8. The security model, and where it has broken

Because the kernel is shared, container security is defence in depth around the system call interface. A default Docker or containerd container gets:

- **Capabilities.** Root's powers are split into about forty capabilities (41 as of recent kernels). The default set keeps 14, such as `CHOWN`, `NET_BIND_SERVICE`, `SETUID` and `KILL`, and drops the dangerous ones such as `SYS_ADMIN` (mount, many namespace operations), `SYS_MODULE`, `SYS_PTRACE`, `NET_ADMIN` and `SYS_TIME`. You can drop more with `--cap-drop=ALL` and add back only what's needed.
- **Seccomp.** Docker's default seccomp profile is an allowlist that, per its documentation, "disables around 44 system calls out of 300+," including `mount`, `reboot`, `kexec_load`, `bpf`, `ptrace`, and the keyring calls `keyctl`, `add_key` and `request_key`, which aren't namespaced. Kubernetes doesn't apply a seccomp profile unless you ask for `RuntimeDefault`, which the Pod Security "restricted" standard requires.
- **LSMs.** AppArmor (Ubuntu, Debian) or SELinux (RHEL, Fedora) profiles limit which files and operations the process may touch, even as root. SELinux's per-container MCS labels stop one container from reading another's files even if both escape their mount views.
- **`no_new_privs`** so setuid binaries in the image can't gain privileges, and a read-only root filesystem where the app allows it.

**`--privileged` turns most of this off**: all capabilities, no seccomp, no LSM confinement, access to host devices. A privileged container is root on the host with extra steps. The same goes for mounting the Docker socket (`/var/run/docker.sock`) into a container: anything that can talk to the daemon can start a privileged container. Treat both as host access, because they are.

Real escapes show where the layers matter:

- **CVE-2019-5736 (runc, February 2019).** A process in the container could make runc execute itself via `/proc/self/exe` (for example through a script whose interpreter line was `#!/proc/self/exe`), keep a file descriptor to that `/proc/<pid>/exe`, and once runc exited, write through it to **overwrite the runc binary on the host**. The next `docker exec` or container start then ran attacker code as host root. The fix made runc copy itself into a sealed, anonymous in-memory file (`memfd_create`) and re-execute from that, so `/proc/self/exe` no longer points at the host binary. Containers using user namespaces weren't exploitable, because container root couldn't write to a host-root-owned file.
- **CVE-2024-21626, "Leaky Vessels" (runc, January 2024).** runc leaked a file descriptor for a host directory into the container setup, and called `chdir` to the image's working directory before closing it. Setting `WORKDIR` to a path under `/proc/self/fd/` let a process start with its current directory on the host filesystem. A malicious image, or a Dockerfile built `FROM` a malicious base, was enough. Fixed in runc 1.1.12.
- **Kernel bugs** such as Dirty COW (2016) and Dirty Pipe (2022) were usable from inside default containers, because the vulnerable code was reachable by ordinary system calls that any process needs. No amount of runtime configuration closes a hole in the shared kernel.

The pattern: most escapes hit either the runtime's setup code (a short, privileged window) or the kernel's system call surface. The first is mitigated by keeping runtimes patched and using user namespaces. The second is why multi-tenant platforms that run untrusted code add a stronger boundary.

## 9. Stronger boundaries: gVisor, Kata and Firecracker

When the workload is untrusted (customer code, CI jobs from forks, AI agents running generated code), the usual answer is to stop sharing the host kernel, or at least to stop exposing it directly.

- **gVisor** (Google, 2018) is an application kernel written in Go. Its "Sentry" implements Linux system calls in user space and only uses a small set of host system calls itself, so a bug in, say, the host's networking code isn't directly reachable from the container. It runs as an OCI runtime (`runsc`). The cost is system call overhead and incomplete compatibility for unusual syscalls, so I/O-heavy and syscall-heavy workloads slow down most.
- **Kata Containers** run each pod inside a lightweight virtual machine with its own guest kernel, using a hypervisor such as QEMU, Cloud Hypervisor or Firecracker, while presenting a normal OCI and CRI interface. The boundary is hardware virtualisation; the cost is a guest kernel's memory and slower startup than a plain container.
- **Firecracker** (AWS, NSDI 2020) is a minimal virtual machine monitor built for Lambda and Fargate. The paper explains that per-function containers forced "a fundamental tradeoff between security and code compatibility," so AWS built microVMs instead: about 50,000 lines of Rust (the paper says 96% fewer than QEMU), booting "to application code in less than 125ms," with "memory overhead of less than 5MB" per microVM and up to 150 microVMs created per second per host. Firecracker itself runs inside a **jailer** that uses the same container tricks around the VMM process: chroot, PID and network namespaces, dropped privileges and a seccomp filter allowing 24 system calls and 30 ioctls.

That last detail is the useful mental model. These aren't alternatives to namespaces and cgroups so much as extra layers: Firecracker puts a hardware boundary between untrusted code and the host, then confines the VMM with container primitives in case the VMM itself is compromised.

A rough decision rule: your own services from your own CI can share a kernel with defaults tightened (non-root user, `RuntimeDefault` seccomp, dropped capabilities, read-only root, user namespaces if available). Code from people you don't trust deserves a sandboxed runtime or a microVM, selected per workload through `RuntimeClass` or the platform's equivalent.

## 10. A practical checklist

For the containers you already run:

1. **Run as non-root** (`USER` in the Dockerfile, `runAsNonRoot` in Kubernetes), drop all capabilities and add back only what's needed, and set `allowPrivilegeEscalation: false`.
2. **Turn on `RuntimeDefault` seccomp** cluster-wide, and enforce the Pod Security "restricted" or "baseline" standard per namespace.
3. **Never mount the Docker socket or use `--privileged`** for application workloads; treat existing uses as host-root access in threat models.
4. **Patch runc/containerd/CRI-O and the kernel** like you patch anything else that is internet-facing, because they are your isolation boundary.
5. **Watch `cpu.stat` throttling and memory PSI**, not just utilisation. Reconsider CPU limits on latency-sensitive services.
6. **Make runtimes cgroup-aware**: check JVM, Go, Node and thread pool sizing against the limit, and size heaps below `memory.max` with headroom.
7. **Fix PID 1**: exec-form entrypoints, SIGTERM handlers, or `--init`/tini.
8. **Keep data out of the container layer**: volumes for databases and logs to avoid copy-up costs and lost data.
9. **Pin images by digest** in production and keep images small with multi-stage builds.
10. **Use a sandboxed runtime for untrusted code**, and test that your workloads actually run on it before you need it.

## Key takeaways

- The kernel has no "container." A container is a process with namespaces (its view), cgroups (its budget), an overlay root filesystem and privilege filters, described by an OCI `config.json` and set up by a runtime such as runc, which then exits.
- Eight namespace types (mount, UTS, IPC, PID, network, user, cgroup, time) hide parts of the system, but the kernel itself, its clock, keyring, modules and much of `/proc` and `/sys` stay shared.
- User namespaces map container root to an unprivileged host user and enable rootless containers; they would have blocked notable escapes, and idmapped mounts removed much of their cost.
- cgroup v2 limits behave in specific ways: `cpu.max` is a quota per 100 ms period that bursty multi-threaded code can exhaust early; `memory.max` ends in an OOM kill while `memory.high` throttles; PSI measures stalls.
- Images are content-addressed layers stacked by overlayfs; writes copy whole files up, deletes leave whiteouts, so deleted files and secrets stay in earlier layers.
- PID 1 ignores unhandled SIGTERM and must reap zombies; use exec-form entrypoints or a tiny init.
- Security is defence in depth around a shared kernel: capabilities, seccomp (Docker's default blocks around 44 syscalls), LSMs and user namespaces. `--privileged` and the Docker socket are host root. For untrusted code, use gVisor, Kata or Firecracker.

## Discussion questions

1. Pick one latency-sensitive service you run in containers. Does it have a CPU limit? How would you find out from `cpu.stat` whether it is being throttled during bursts, and what would you change if it is?
2. Your service was OOM-killed with exit code 137 but its dashboard showed memory at 70% of the limit a minute earlier. What could explain that gap, and which metrics would you add?
3. Which of your containers run as root, mount the Docker socket, or run privileged? What would an attacker who got code execution in each one be able to do on the host?
4. Why did user namespaces stop CVE-2019-5736 but wouldn't have stopped Dirty Pipe? What does that tell you about which layer protects against which class of bug?
5. If you had to run untrusted user-submitted code (for example, a code-execution feature for an AI assistant), would you choose gVisor, Kata, Firecracker, or hardened plain containers? What would you measure to decide?

## Sources

- Linux kernel documentation, "Control Group v2" (admin-guide/cgroup-v2): `cpu.max`, `cpu.weight`, `memory.high`, `memory.max`, `memory.min/low`, `memory.oom.group`, PSI files, no-internal-process rule. https://docs.kernel.org/admin-guide/cgroup-v2.html
- Michael Kerrisk, "Containers as an illusion", NDC Security 2022 slides, and the `namespaces(7)`, `user_namespaces(7)` and `capabilities(7)` man pages. https://www.man7.org/conf/ndcsecurity2022/containers_as_an_illusion-NDC-Security-2022-Kerrisk.pdf
- Open Container Initiative, Runtime Specification and Image Specification (v1.0, 2017). https://github.com/opencontainers/runtime-spec
- Docker documentation, "Seccomp security profiles for Docker" (default profile, blocked syscalls). https://docs.docker.com/engine/security/seccomp/
- Linux kernel documentation, "Overlay Filesystem" (lower/upper/work directories, copy-up, whiteouts, opaque directories).
- Palo Alto Networks Unit 42, "Breaking Docker via runC: Explaining CVE-2019-5736", February 2019. https://unit42.paloaltonetworks.com/breaking-docker-via-runc-explaining-cve-2019-5736/
- Snyk Labs, "CVE-2024-21626: runc process.cwd container breakout" (Leaky Vessels), January 2024. https://labs.snyk.io/resources/cve-2024-21626-runc-process-cwd-container-breakout/
- Alexandru Agache et al., "Firecracker: Lightweight Virtualization for Serverless Applications", NSDI 2020. https://www.usenix.org/conference/nsdi20/presentation/agache
- gVisor documentation (architecture, Sentry, platforms) and Kata Containers documentation.
- Kubernetes issue #51135, "CFS quotas can lead to unnecessary throttling", and Kubernetes documentation on resource management, QoS classes, RuntimeClass, Pod Security Standards and user namespaces.
- Liz Rice, *Container Security* (O'Reilly, 2020), chapters on container isolation and runtimes.
- Earlier readings on this site: Kubernetes control plane, secrets management, mTLS and workload identity, software supply chain, multi-tenant SaaS.

*Verification note: the cgroup v2 file semantics and defaults, Docker's seccomp profile description, the mechanisms and fixes for CVE-2019-5736 and CVE-2024-21626, the user-namespace points from Kerrisk's slides, and all Firecracker figures were checked against the sources above today. Namespace introduction dates, the overlayfs, idmapped-mount, cgroup v2, dockershim-removal and Kubernetes cgroup v2 GA versions, the default capability count, the JVM and Go container-awareness versions, and the gVisor and Kata descriptions are from memory and the cited books and docs rather than re-checked today. The decision rules and checklist are my synthesis.*
