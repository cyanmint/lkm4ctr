# vendor_kernel

vendor_kernel is a parallel, vendored copy of the kernel namespace subsystem for `lkm4ctr`. It hooks namespace syscalls unconditionally and installs a real, vendored `struct nsproxy *` directly on `task_struct->nsproxy` (via `vns_switch_task_namespaces()`), so the rest of the kernel (hostname, `/proc`, ipc/netns lookups, future `fork()`s) transparently observes the new namespace instead of the caller's original one.

## Real isolation vs. bookkeeping

- `unshare(CLONE_NEWxxx)` builds the new namespaces and then calls `vns_switch_task_namespaces(current, new_nsp)` to install them on the calling task for real. Because this happens synchronously before the syscall returns, any subsequent `fork()`/`clone()` from that task sees the new namespace state immediately. `CLONE_NEWPID` performs real pid namespace isolation even when the *running* kernel lacks its own pid-namespace core (`copy_pid_ns()` absent, i.e. a stock `CONFIG_PID_NS=n` kernel): `alloc_pid()`/`task_active_pid_ns()` are unconditional of `CONFIG_PID_NS`, so a module-owned `pid_namespace` still gets real per-namespace pid virtualization. The only real danger on such a kernel is the target's own inline `zap_pid_ns_processes()` `BUG()` stub, which the real `do_exit()` would otherwise reach once the namespace's pid 1 exits; vendor_kernel defuses this through `vns_task_exit_cleanup()` in the `exit_task_namespaces()` hook and the 5.10-5.15 `exit_fs()` fallback (`kernel/nsproxy.c`), running its own reduced-scope zap cascade (`vns_zap_pid_ns_processes()`, `kernel/pid_namespace.c`) and handing the namespace's `child_reaper` off to the real init task so the real `find_child_reaper()` never reaches the broken stub.
- `clone(CLONE_NEWxxx, ...)` (namespaces requested directly at clone time, without a prior `unshare()`) has the vns_* flags masked off before the underlying `clone()`/`clone3()` syscall runs, then the new namespaces are built and installed on the just-created child task. This makes UTS/IPC/USER/NET/MNT/CGROUP isolation real for that pattern too. The one caveat: because the real `copy_process()` already allocated the child's own `struct pid` from the *parent's* pid namespace before this hook runs, the child's own pid is not renumbered by this path (only namespaces it creates for its own descendants are new) — fully remapping the child's own pid for direct `clone(CLONE_NEWPID, ...)` would require hooking `copy_process()`/`kernel_clone()` itself.
- `setns(2)` (`vns_sys_setns()`) already performed a real install via the same switch primitive and required no changes.
- The per-tgid registry (`vns_task_find()` / `struct vns_task`) is retained purely for diagfs statistics (`stat_unshare`/`stat_setns`/`stat_clone`); it is no longer the source of truth for which namespaces a task is in — `task_struct->nsproxy` is.

## Slab-cache consistency with the real kernel

Once vendored namespaces are installed on the real `task_struct->nsproxy`/`cred->user_ns`, the real kernel's own exit path (`do_exit` -> `exit_task_namespaces` -> `free_nsproxy` -> `free_uts_ns`/`put_pid_ns`/`__put_user_ns`) would eventually try to free them via `kmem_cache_free()` against the real kernel's private, non-exported `kmem_cache` instances (`uts_ns_cache`, `nsproxy_cachep`, `pid_ns_cachep`, `user_ns_cachep`). If those objects had been allocated with plain `kzalloc()` -- or with the *real* kernel's cache, which then gets freed against a *different*, module-owned cache, or vice versa -- SLUB's `cache_from_obj()` detects the mismatch ("Wrong slab cache") and the resulting corruption crashes the kernel (observed as a `kernel BUG at pid_namespace.h:76` panic on task exit).

**Resolving the 4 real cache pointers by name is fundamentally unreliable on real devices and was abandoned.** An earlier revision resolved them at init time via `shadow_hook_resolve()` (which is itself `register_kprobe()`-based symbol lookup through kallsyms). That only ever works for kallsyms *function* symbols; `uts_ns_cache`/`nsproxy_cachep`/`pid_ns_cachep`/`user_ns_cachep` are all `static struct kmem_cache *` **data** variables, which kallsyms only exposes when the target kernel was built with `CONFIG_KALLSYMS_ALL` -- essentially never the case on production/certified/GKI Android kernels. Worse, `utsname.o`/`user_namespace.o`/`pid_namespace.o` are themselves gated by `obj-$(CONFIG_UTS_NS)`/`obj-$(CONFIG_USER_NS)`/`obj-$(CONFIG_PID_NS)` in upstream's `kernel/Makefile`, so on a target with those configs `=n` (`vendor_kernel`'s entire reason for existing), `uts_ns_cache`/`pid_ns_cachep`/`user_ns_cachep` don't even exist in vmlinib to resolve. This combination made the 4-cache resolution fail unconditionally on real hardware, and `vns_compat_ready()` then failed the whole module load with `-ENOENT` ("uts_ns_cache/nsproxy_cachep/pid_ns_cachep/user_ns_cachep unresolved; vendor_kernel unavailable").

The fix: **all 4 caches are now entirely module-owned**, created via `kmem_cache_create()` in each subsystem's own init function (`vns_uts_ns_init()`, `vns_nsproxy_cache_init()`, `vns_pid_ns_init()`, `vns_user_ns_init()`) instead of ever being resolved from the running kernel. `create_uts_ns()`/`create_nsproxy()`/`create_pid_namespace()`/`alloc_user_ns()` in the corresponding vendored files still allocate/free through `kmem_cache_alloc()`/`kmem_cache_zalloc()`/`kmem_cache_free()` (matching upstream's alloc-vs-zalloc semantics), just against vendor_kernel's own caches -- no call-site changes were needed for this. `vns_compat_ready()` no longer treats any of the 4 caches as part of its readiness gate; `vendor_kernel_init()` fails closed with `-ENOMEM` only if `kmem_cache_create()` itself fails (extremely unlikely).

Making the caches module-owned only solves half the problem: the real kernel's own exit path must now be kept from ever calling `kmem_cache_free()` against these module-owned objects at all, since it would use the wrong (real) cache pointer. `uts_namespace`/`user_namespace` are safe by construction here: when the target's `CONFIG_UTS_NS`/`CONFIG_USER_NS` is `n` (the scenario vendor_kernel targets), the real kernel's own `put_uts_ns()`/`__put_user_ns()` compile to no-ops (see "Namespace refcounting is fully self-contained" below), so the real exit path never reaches a real `kmem_cache_free()` call for these two types regardless. `nsproxy` itself is the one unconditional hazard: `kernel/nsproxy.c` is always `obj-y`, so the real kernel's `free_nsproxy()` *always* unconditionally calls `kmem_cache_free(nsproxy_cachep, ns)` — a guaranteed "wrong slab cache" panic if `ns` is one of vendor_kernel's own objects.

`pid_namespace` has a similar but subtler unconditional hazard, *not* fully closed by `CONFIG_PID_NS=n`: `kernel/pid.c` (`alloc_pid()`/`free_pid()`/`put_pid()`) is always `obj-y` and always calls `get_pid_ns()`/`put_pid_ns()` on `task_active_pid_ns(current)` for every `struct pid` it allocates/frees, regardless of `CONFIG_PID_NS`. When the *target* kernel's own `CONFIG_PID_NS=n`, `get_pid_ns()`/`put_pid_ns()` are no-op `static inline`s, so this is harmless. But on a kernel that already ships real pid-namespace support (`CONFIG_PID_NS=y` -- e.g. the CI "patched" test kernels), `get_pid_ns()`/`put_pid_ns()` are real, unconditional refcount ops, called on whatever `pid_namespace` ends up installed as `task_active_pid_ns()` -- including one of vendor_kernel's own `vns_pid_ns_cachep` objects, whenever `unshare(CLONE_NEWPID)`/`clone(CLONE_NEWPID, ...)` installs one. The real `put_pid_ns()` then eventually reaches the real kernel's own `destroy_pid_namespace()`, which `kmem_cache_free()`s the object against the real, private `pid_ns_cachep` -- a "Wrong slab cache" mismatch (`cache_from_obj()` self-corrects the actual free using `virt_to_cache()`, so this is not a memory-corruption risk, but it is a real, avoidable defect, observed as a live WARNING splat in `delayed_free_pidns()`). To close this, `vns_copy_pid_ns()`/`vns_put_pid_ns()` (`kernel/pid_namespace.c`) delegate pid namespace creation and teardown entirely to the real, by-name-resolved `copy_pid_ns()`/`put_pid_ns()` (`vns_real_copy_pid_ns_fn`/`vns_real_put_pid_ns_fn`, tracked together via `vns_pidns_runtime_supported`) whenever both resolve, i.e. whenever the running kernel already has real pid-namespace support -- the resulting object is then allocated from, and always freed against, the real `pid_ns_cachep`, so there is no mismatch to begin with. `vns_task_exit_cleanup()` (`kernel/nsproxy.c`) already treats `vns_pidns_runtime_supported` as "the real `zap_pid_ns_processes()` will not `BUG()`", so this is a natural extension of an existing runtime check rather than a new one.

To close this, `kernel/nsproxy.c` adds:

- `vns_nsproxy_set` — a small spinlock-protected hash table (`kernel/nsproxy.c`) of every live, module-owned `struct nsproxy *` (inserted in `create_nsproxy()`, removed in `vns_free_nsproxy()`). Each tracked object holds a module reference, covering vendored namespaces from creation (before any NSFS inode exists) until the final proxy teardown. A stop gate blocks new namespace creation and refuses controlled teardown while the live count is nonzero. The task-exit, `free_nsproxy()`, and 5.10-5.15 `exit_fs()` lifecycle hooks remain quiesce-exempt so global safe-unload quiescing does not bypass cleanup for already-live proxies. `/v/resources` reports the count as `nsproxy_live`. A pointer-identity check, not a tgid/task lookup, so it works correctly regardless of how many threads/tasks share the pointer via ordinary `fork()`.
- `vns_task_exit_cleanup(struct task_struct *tsk)` — hands off a vendored PID namespace's `child_reaper` when real PID-namespace support is absent, then, if `tsk->nsproxy` is module-owned (per `vns_nsproxy_set`), swaps it onto the pinned `vns_init_nsproxy` singleton and defers the vendored-object free.
- Task-exit cleanup normally runs from a returning `SHADOW_HOOK()` replacement for `exit_task_namespaces()` (`vns_exit_task_namespaces_hook` in `kernel/nsproxy.c`), before native namespace teardown and `exit_notify()`. The separate `free_nsproxy()` hook routes tracked vendored objects through the vendored destructor and repeats PID-reaper handoff as a fallback. The earlier plain `do_exit()` kprobe was removed after it caused an arm64 BRK #0x6 panic on an Android 6.1.138 stock image. On Android 13 5.10 and Android 13/14 5.15 official Images, logs showed the `exit_task_namespaces()` hook installed without callbacks; the free hook handled early reaper exits but missed a later shared-nsproxy exit that reached the `CONFIG_PID_NS=n` BUG. A 5.10-5.15 `exit_fs()` shadow hook now runs cleanup earlier in `do_exit()`, before native namespace teardown and reaper processing. A `switch_task_namespaces()` alternative produced no callback on any of the eight official Images in run `38653950653` and was removed.

Every vendored user namespace object holds a module reference until its final free callback completes, regardless of `CONFIG_USER_NS`. A pointer-identity set distinguishes module-owned namespaces from native non-init user namespaces. With native USER_NS, the required `__put_user_ns()` hook routes vendored final puts to the module-owned ordered workqueue and passes native objects through; without native USER_NS, `copy_creds()`/`prepare_creds()`/`prepare_kernel_cred()` acquire side-table references per credential object and `put_cred_rcu()` releases each only after the RCU grace period. Every queued free callback has its own module reference and contributes to `userns_pending_work`. Controlled stop closes admission before checking live objects, active creations, or pending teardown work, then drains the queue before cache teardown. A mutex-protected creation gate counts in-progress `vns_create_user_ns()` calls, so a creation already admitted cannot complete after the busy check unnoticed. The module-owned user-namespace cache is destroyed only after the workqueue drains and no objects remain; if objects remain, it is deliberately retained rather than freed beneath them.

## NSFS inode lifetime pins

The running kernel's NSFS is not module-owned, so its file operations do not
pin `lkm4ctr` even when an NSFS inode retains a vendored namespace and its
`proc_ns_operations` callbacks. `vendor_kernel_nsfs_lifecycle.c` therefore
hooks the shared path-acquisition helper and `nsfs_evict()`: before a successful
path lookup can return a module-owned inode, it takes a module reference keyed
by inode identity; eviction releases that reference only after the real
`nsfs_evict()` has called the namespace's `put` callback. The path helper is
`__ns_get_path()` through Android 6.6 and `path_from_stashed()` from Android 6.12.
Both hooks, including their in-flight return probes, are mandatory; if a
target kernel cannot resolve/install them, `vendor_kernel` initialization must
fail closed. `/v/resources` reports the number of live or fail-safe-retained
pins as `nsfs_inode_pins`. This complements, rather than replaces, the
namespace/workqueue teardown and the existing mqueue busy checks. User-namespace
destruction uses a dedicated ordered workqueue when
released through the vendored refcount wrappers; teardown flushes it after
deferred nsproxy and IPC-namespace releases. When native USER_NS is present,
object-held module references also cover callbacks queued by native credential
release on the system workqueue.

When native PID namespace support is absent, the kernel's static level-0
`init_pid_ns` has no `ns_common.ops` pointer (`CONFIG_PID_NS` guards its native
initializer), although `nsfs_evict()` still dereferences that pointer. Before
publishing the PID fallback symlink, the procfs hook installs
`vns_pidns_operations` on that initial namespace only if the pointer is empty;
unexpected non-empty state fails closed. This shared pointer holds an
module-owned operations table only while the fallback is active. Existing
procfs and NSFS inode pins protect callback lifetime; controlled stop removes
the pointer only after those pins and in-flight hooks are drained.

SysV IPC shutdown has its own fail-closed lifetime guards. Each live
vendored SHM segment holds a module reference, both SHM file-operation tables
declare `.owner = THIS_MODULE`, and controlled stop refuses while SHM
segments/mappings or their task-exit cleanup work remain. Each live vendored
`sem_undo_list` also holds a module reference on both `CONFIG_SYSVIPC`
variants and blocks controlled stop until its users exit. These guards
deliberately require users to remove remaining SHM segments and let
`SEM_UNDO` users exit before controlled stop. After all
IPC-namespace deferred work and the default SysV tables have been torn down,
`rcu_barrier()` drains the vendored SysV IPC RCU callbacks before module exit
can return.

The hook dispatcher serializes its quiesce gate with module-reference
acquisition and in-flight accounting. NSFS path/eviction and namespace-exit
lifecycle hooks remain quiesce-exempt: controlled stop serializes path
admission, inode-pin insertion, and the stopping gate with a lifecycle mutex,
then drains hook calls and checks the pin count. Eviction remains available
while a stop is refused so existing pins can drain. The resources
file also reports `mqueue_public_fs_registered`, distinguishing this module's
public filesystem owner from a pre-existing native `mqueue` registration.

`ipc_namespace`, `cgroup_namespace`, and `time_namespace` are unaffected — upstream itself allocates those with plain `kzalloc()`/`kmalloc()` + `kfree()`, so there is no cache mismatch to fix. The per-level `struct pid` slab cache (`ns->pid_cachep`, created via `create_pid_cachep()`) is module-owned and sized from `offsetof(struct pid, numbers)` plus `level + 1` `struct upid` entries. This handles both older `numbers[1]` declarations and the flexible `numbers[]` member used by Linux 6.12+, avoiding an undersized cache on newer kernels.

## Namespace refcounting is fully self-contained (UTS_NS / PID_NS / USER_NS)

`get_uts_ns()`/`put_uts_ns()` (`include/linux/utsname.h`),
`get_pid_ns()`/`put_pid_ns()` (`include/linux/pid_namespace.h`) and
`get_user_ns()`/`put_user_ns()`/`__put_user_ns()`
(`include/linux/user_namespace.h`) are declared differently depending on the
*target* kernel's own `CONFIG_UTS_NS`/`CONFIG_PID_NS`/`CONFIG_USER_NS`
setting: a real, exported function (or a real `refcount_inc()`/
`refcount_dec_and_test()` body) when the option is `y`, versus a no-op
`static inline` stub when it is `n`. When these options are `n`,
`put_uts_ns()`/`put_pid_ns()`/`__put_user_ns()` are not merely unexported --
they are entirely absent from vmlinux, so no runtime symbol resolution
(`shadow_hook_resolve()`) can ever find them.
Likewise, several `#ifdef CONFIG_PID_NS`/`#ifdef CONFIG_USER_NS` blocks in
upstream's `kernel/nsproxy.c` (`validate_nsset()`/`commit_nsset()`, used by
`setns(2)`) are compiled out entirely when the target lacks these options,
which would silently skip pid/user namespace installation during `setns(2)`
even though `vendor_kernel` fully implements both namespace types itself.

To make `vendor_kernel` install, refcount, and free its own `uts_namespace`/
`pid_namespace`/`user_namespace` objects correctly regardless of the target
kernel's `CONFIG_UTS_NS`/`CONFIG_PID_NS`/`CONFIG_USER_NS` setting, every
vendored call site uses local, unconditionally-compiled equivalents instead
of calling the real kernel functions or gating on these macros:

- `vns_get_uts_ns()` / `vns_put_uts_ns()` (`kernel/utsname.c`) replace
  `get_uts_ns()`/`put_uts_ns()`, including the two call sites in
  `kernel/nsproxy.c`.
- `vns_get_pid_ns()` / `vns_put_pid_ns()` (`kernel/pid_namespace.c`) replace
  `get_pid_ns()`/`put_pid_ns()`.
- `vns_get_user_ns()` / `vns_put_user_ns()` (`kernel/user_namespace.c`)
  replace `get_user_ns()`/`put_user_ns()`, and `vns_put_user_ns()` itself
  routes to `vns___put_user_ns()` (the already-vendored teardown function)
  on the final put.
- The `#ifdef CONFIG_PID_NS`/`#ifdef CONFIG_USER_NS` blocks in
  `vns_sys_setns()`'s `validate_nsset()`/`commit_nsset()` helpers
  (`kernel/nsproxy.c`) were removed (made unconditional), since
  `vendor_kernel` always vendors both namespace types itself.

These shims reuse the same `ns.count`/`kref.refcount` field that the real
kernel functions operate on (via the existing `vns_pid_get_ref`/
`vns_pid_put_ref`/`vns_user_get_ref`/`vns_user_put_ref` macros in
`vendor_kernel.h`, which are already version-gated for the pre-5.15
`kref`-based layout vs. the 5.15+ `ns_common.count` layout), so refcounting
stays correct and slab-cache-consistent (see "Slab-cache consistency with
the real kernel" above) no matter what the target kernel's own
`CONFIG_PID_NS`/`CONFIG_USER_NS` says.

**Do not instead force these `CONFIG_*` options to `=1` at compile time
(e.g. via `-DCONFIG_PID_NS=1`/`-DCONFIG_USER_NS=1` compiler flags) to work
around a target kernel that lacks them.** Forcing the macro to `1` at
compile time makes vendor_kernel's compiled code take the `extern` branch
of the *kernel's own* declarations (e.g. `from_kuid()`/`from_kgid()` in
`include/linux/uidgid.h`) and reference the real exported symbol
unconditionally; if the actual running kernel was truly built with that
option `=n`, the symbol is genuinely absent there (not just unexported),
and `insmod` fails with `Unknown symbol from_kuid`/`put_pid_ns`/
`__put_user_ns`/etc. (err -2). This was tried once and reverted after
reproducing exactly this failure -- the local-shim approach above is the
supported fix instead.

## Required kernel Kconfig options

`vendor_kernel` resolves a handful of the running kernel's namespace-adjacent
*function* symbols (e.g. `init_ipc_ns`) by name at module
load time via `shadow_hook_resolve()`; the namespace object slab caches
themselves (`uts_ns_cache`/`nsproxy_cachep`/`pid_ns_cachep`/`user_ns_cachep`)
are no longer resolved from the running kernel at all -- see "Slab-cache
consistency with the real kernel" above. For any namespace type whose
backing `CONFIG_*_NS` option is not built into the running kernel, the
corresponding resolved function does not exist, and `unshare(2)`/
`clone(2)`/`setns(2)` for that namespace type either falls back to
bookkeeping-only behaviour or fails with `-EINVAL` (this is the root cause
of `ns_net` unshare test failures seen on kernels that ship with
`CONFIG_NET_NS=n`, even though `vendor_kernel` itself
loads and activates successfully). `UTS_NS`, `PID_NS`, `USER_NS`, `IPC_NS`,
and `CGROUP_NS` are the exception: as documented above under "Namespace
refcounting is fully self-contained" and below under "Module-owned default
cgroup namespace, always vendored", vendor_kernel no longer depends on the
target's `CONFIG_UTS_NS`/`CONFIG_PID_NS`/`CONFIG_USER_NS`/`CONFIG_IPC_NS`/
`CONFIG_CGROUPS` at all for these to install and refcount correctly (real,
per-task `CLONE_NEWCGROUP` isolation itself remains bookkeeping-only --
see "Known remaining gaps" below -- but that has never depended on the
running kernel's `CONFIG_CGROUPS` setting either way). The running kernel
still must be built with the remaining options for full namespace coverage:

- `CONFIG_NAMESPACES=y`
- `CONFIG_NET_NS=y`
- `CONFIG_TIME_NS=y`


Of these, `CONFIG_IPC_NS=n` (and, on kernels that still gate it,
`CONFIG_PID_NS=n`) remain procfs-visibility caveats. Namespace creation and
the associated vendored IPC/PID behavior are separate from procfs visibility:
`fs/proc/namespaces.c` compiles its `ns_entries[]` table according to the
running kernel's configuration, so those names are absent when the native
options are disabled.

`glue/vendor_kernel_procfs.c` hooks `proc_ns_dir_lookup()`. After the native
lookup returns `-ENOENT` for `ipc` or `pid`, it retries only when native
support for that namespace is absent and the parent is a confirmed procfs
namespace directory. For `/proc/<pid>/ns`, the fallback obtains the exact
`struct pid *` native procfs associated with the process-specific directory
inode. Before 6.18, an inode-keyed side table records that pointer. Where the
native `proc_pid_make_inode()` entry is hookable, the capture hook brackets
the constructor with referenced `get_task_pid()` snapshots and records the
identity only when the PID association stays unchanged. This older-KMI path
does not inspect private `proc_inode` layout. Android 17-6.18's stock LTO build
can inline this constructor into direct pathname lookup, so the entry hook
misses live `/proc/<pid>/ns` inodes. On 6.18+, the fallback calls
`proc_pid(inode)` from the matching KMI's `fs/proc/internal.h` to obtain the
exact `struct pid *` stored in the inode, takes its own PID reference, and
then resolves the task. It is compiled against the matching KMI source and
its actual `proc_inode` definition (including layout randomization); it does not
copy the struct, infer offsets, or reconstruct identity from a pathname. It
also avoids the `de_thread()` gap in `security_task_to_inode()`, which runs
after the PID pointer is stored and does not receive that pointer. Older KMI
lines retain the inode-keyed side table and constructor-bracketing hook.

`/proc/self/ns` and
`/proc/thread-self/ns` retain a current-task alias fallback when no side-table
record is available. The namespace lookup then obtains the task from the
saved PID object and calls procfs's own `proc_ns_instantiate()` with the
vendored namespace operations, creating a real procfs symlink inode. The
ordinary VFS path walk continues, so path permissions, LSM checks,
symlink-follow checks, and nsfs behavior are not replaced by a syscall-level
success result. If an identity or required helper is unavailable, the
affected lookup remains `ENOENT`.

On pre-6.18 KMI lines, the PID side table is cleaned by the native procfs
inode-eviction hook and cleared after compatibility hooks are quiesced and
drained. It holds PID references, not task pointers or module callbacks. If a
`/proc/<pid>/ns` directory inode was already cached before those hooks were
installed, no side-table identity exists for it and arbitrary-PID fallback
stays fail-closed until procfs recreates that directory. On 6.18+, the direct
inode accessor also works for a directory inode cached before module load.
The `/proc/self` and `/proc/thread-self` aliases remain independently
supported in either case.

For PID fallback on `CONFIG_PID_NS=n`, `init_pid_ns.ns.ops` is NULL by the
native kernel's configuration. The hook attaches the vendored PID namespace
operations to that immortal initial namespace before instantiation; it does
not overwrite another operations table or attach to unexpected namespace
objects. The pointer is cleared during controlled stop after both procfs and
NSFS inode pins have drained. Those inode pins protect active callbacks, so a
normal `rmmod` can run the same teardown and clear the pointer.

The procfs namespace inode itself keeps the selected `proc_ns_operations`
pointer but has no module owner. Before instantiating a fallback inode, the
hook therefore takes a module reference and tracks it by inode identity;
`proc_evict_inode()` releases the reference only after native procfs eviction
has completed. The newly instantiated dentry is immediately unhashed so a
normal path lookup does not leave a positive dentry cached and pin the module
until unrelated dcache reclaim. This also covers retained no-follow symlink
descriptors: a controlled subsystem stop refuses while such inode pins remain.
The lookup fallback is disabled unless the eviction and dentry-drop helpers
are available.

Droidspaces' `access("/proc/self/ns/{ipc,pid}", F_OK)` probe and the
checker's self-path diagnostics therefore exercise this real lookup path.
The compatibility is deliberately limited: it does not add these names to
directory enumeration. Before 6.18, arbitrary-PID fallback requires a target
identity captured when procfs creates that task's `ns` directory; on 6.18+,
it reads the stored identity through the matching KMI's procfs accessor. The previous
readlink/stat/open fallbacks for IPC/PID were removed because a syscall's
`-ENOENT` cannot distinguish a missing entry from path, permission, or LSM
denial. No permission check is bypassed to emulate namespace links.

The procfs compatibility hooks are best-effort/non-fatal (a resolution
failure only logs a warning), so they do not block `vendor_kernel`'s core
namespace functionality from loading. On KMI lines before 6.18, target-PID
capture is installed independently of the optional lookup-hook group so inode
identity tracking and eviction cleanup remain paired if that group is toggled
at runtime. On 6.18+, the matching private procfs header supplies the stored
PID accessor directly, so no target-PID capture hook or side-table entry is
needed.
Only IPC and PID get this treatment: `UTS`/`USER` are likewise vendored
unconditionally of their respective `CONFIG_*_NS` option, but no device has
been observed lacking `CONFIG_UTS_NS`/`CONFIG_USER_NS` while also lacking
`CONFIG_IPC_NS`/`CONFIG_PID_NS`, so no equivalent gap has been seen for
them. `NET`/`MNT`/`CGROUP` are deliberately **not** given the same
treatment: unlike IPC/PID, `vendor_kernel` has no real per-task namespace
object backing those on a kernel missing the corresponding `CONFIG_*_NS`,
so fabricating their `/proc/<pid>/ns/*` entries would misreport nonexistent
isolation as real.

`lkm4ctr/Kconfig`'s `LKM4CTR_VENDOR_KERNEL` option `select`s `CONFIG_UTS_NS`,
`CONFIG_PID_NS`, and `CONFIG_USER_NS` too (along with the rest), so any
future in-tree build sourcing that file still forces them on for
consistency and for any code elsewhere in the kernel that assumes them, but
`vendor_kernel` itself does not require any of the three any more for its
own uts/pid/user namespace support.

`glue/vendor_kernel_procfs.c`/`glue/vendor_kernel_procfs_userns.c` also
fabricate `/proc/<pid>/{uid_map,gid_map,projid_map,setgroups}` on a kernel
genuinely missing `CONFIG_USER_NS`: `fs/proc/base.c` only wires up those
per-pid dentries `#ifdef CONFIG_USER_NS`, so (a) modern `runc`/`containerd`'s
unconditional `open()`/`openat2()` sanity-check of `self/setgroups` (part of
its "is this really an unrestricted procfs" probe, run independent of
whether the container itself asked for a new user namespace) fails with
plain `-ENOENT` and aborts container creation with `"unsafe procfs detected
... setgroups: no such file or directory"`, and (b) every container
runtime's classic `"0 <host-id> 1"` `uid_map`/`gid_map` write — the actual
mechanism establishing a container's uid/gid remap, not merely a probe —
fails outright the same way before it can even be attempted.
`open`/`openat`/`openat2` are hooked to let the real syscall run first and
only fabricate a descriptor once it has already failed with `-ENOENT` for a
path unambiguously naming one of these four leaves under a procfs-rooted pid
directory. Unlike an earlier revision (a disconnected one-way
`"allow"` -> `"deny"` `setgroups` latch, unrelated to any real namespace),
all four fabricated descriptors are now genuinely wired to the target
task's own real per-task `user_namespace`
(`kernel/user_namespace.c`'s `vns_proc_{uid,gid,projid}_seq_operations`
+ `vns_proc_{uid,gid,projid}_map_write()` for the three id-map files,
`vns_proc_setgroups_show()`/`_write()` for `setgroups`) — required not
just for `setgroups(7)`'s own allow/deny semantics but because
`new_idmap_permitted()`'s unprivileged single-mapping rule for `gid_map`
explicitly checks the real per-namespace `USERNS_SETGROUPS_ALLOWED` flag
(CVE-2014-8989), so `setgroups` has to be real for an unprivileged
`gid_map` write to behave correctly at all.

`glue/vendor_kernel_syscalls_userns.c` closes the other half of the gap:
even with a real per-task `user_namespace` installed (by
`vns_unshare_userns()`/`vns_create_user_ns()`) and real `uid_map`/`gid_map`
content in it (via the procfs fabrication above), a kernel genuinely
missing `CONFIG_USER_NS` makes `<linux/uidgid.h>`'s `make_kuid()`/
`from_kuid()`/`from_kuid_munged()` (and the `kgid` equivalents) collapse to
trivial identity functions that ignore their `user_namespace *` argument
entirely, so the real, unhooked `getuid()`/`setuid()`/etc. syscalls in
vmlinux never actually consult it — every id stays unmapped end to end.
`getuid`/`geteuid`/`getgid`/`getegid`/`getresuid`/`getresgid` are hooked to
call the real syscall first (whose result is always the raw, global id
here) and then translate it down into the caller's own `user_namespace` via
`vns_from_kuid_munged()`/`vns_from_kgid_munged()`; `setuid`/`setgid`/
`setreuid`/`setregid`/`setresuid`/`setresgid` are hooked to translate each
supplied (non `-1`) id *up* into a raw global id via `vns_make_kuid()`/
`vns_make_kgid()` before delegating unchanged to the real syscall, so every
one of its own privilege/capability checks (none of which are gated by
`CONFIG_USER_NS`) still runs, just against the already-translated value.
Both directions are skipped outright while the caller is still in the real
`init_user_ns` (`vns_real_init_user_ns`), so non-namespaced processes are
unaffected. Installed best-effort (a resolution failure only logs a
warning, matching the IPC/PID `/proc/<pid>/ns/*` hooks above): without them
`unshare(CLONE_NEWUSER)` + a `uid_map`/`gid_map` write still install a real,
isolated `user_namespace` on the task, only the ordinary credential
syscalls' observability of it is affected.

## SysV IPC and POSIX mqueue (real isolation, not bookkeeping)

The vendored SysV IPC (`ipc/msg.c`, `ipc/sem.c`, `ipc/shm.c`, `ipc/util.c`, `ipc/msgutil.c`, `ipc/compat.c`) and POSIX message-queue (`ipc/mqueue.c`) implementations are compiled into `lkm4ctr.ko` and hooked to their syscalls by `glue/vendor_kernel_ipc_syscalls.c`, mirroring the `SHADOW_HOOK()` pattern used for `unshare`/`setns`/`clone` in `glue/vendor_kernel_syscalls.c`. All twelve SysV syscalls (`msgget`/`msgsnd`/`msgrcv`/`msgctl`, `semget`/`semop`/`semtimedop`/`semctl`, `shmget`/`shmat`/`shmdt`/`shmctl`) and all six mqueue syscalls (`mq_open`/`mq_unlink`/`mq_timedsend`/`mq_timedreceive`/`mq_notify`/`mq_getsetattr`) are redirected to their `vns_*` handlers.

- **Unconditional redirect.** On `vendor_kernel`'s primary target (`CONFIG_SYSVIPC=n && CONFIG_POSIX_MQUEUE=n`) the real syscalls are `sys_ni_syscall()` stubs returning `-ENOSYS`. Even so, `COND_SYSCALL(msgget)`/etc. in `kernel/sys_ni.c` still emit the `__arm64_sys_msgget`/`__x64_sys_msgget` symbols as weak aliases of the ni-stub, so `shadow_hook_resolve()` finds a real function entry to hook. Unlike the `unshare`/`clone` hooks (which pass native-flag requests through to the real syscall), the IPC hooks *always* call the vendored `vns_*` handler — there is nothing useful to pass through to.
- **Per-syscall namespace lookup gives real isolation and preserves ownership.** Each vendored handler resolves the caller's effective `ipc_namespace` internally through `vns_current_ipc_ns()` → `vns_task_ipc_ns(current)`, which accepts only the module-owned default or an exact pointer in `vns_ipc_ns_set`; a native non-init namespace is never passed to vendored get/put/free helpers and falls back to the vendored default. Dynamic IPC namespaces enter the ownership set before publication and keep a module pin through deferred free; `/v/resources` reports `ipcns_live` and `ipcns_free_work_pending`. The `copy_namespaces()` shadow hook builds and installs requested vendored namespaces before PID allocation and child wakeup, so a `CLONE_NEWIPC` child cannot use the inherited IPC namespace first. `unshare(CLONE_NEWIPC)` continues through `vns_unshare_nsproxy_namespaces()`.
- **Module-owned default namespace, always vendored.** Tasks that never unshared need a fully-initialised namespace. `vns_ipc_default_init()` (in `glue/vendor_kernel_ipc_syscalls.c`, called from `vendor_kernel_init()` before the hooks go live) builds the mqueue half (`vns_mqueue_fs_init()`: registers the real `mqueue` filesystem type, installs the mq sysctls, runs `mq_init_ns()`) and the SysV half (ipc sysctls + `msg_init_ns()`/`sem_init_ns()`/`shm_init_ns()`) on the vendored `vns_default_ipc_ns` singleton (upstream's `init_ipc_ns`, renamed via `#define init_ipc_ns vns_default_ipc_ns`) — replicating the piecemeal `device_initcall()`/`module_init()` setup that never runs for an out-of-tree module. This build is **unconditional**: it runs regardless of the running kernel's own `CONFIG_SYSVIPC`/`CONFIG_POSIX_MQUEUE`, and `vns_ipc_active_default()` **always** returns `&vns_default_ipc_ns`, never the real kernel's `init_ipc_ns`.
- **No dependency on real IPC objects, even when the kernel ships them.** The IPC subsystem is deliberately self-contained: namespace init/free helpers (`mq_init_ns`/`msg_init_ns`/`sem_init_ns`/`shm_init_ns`, sysctl setup/retire, `mq_put_mnt`/`mq_clear_sbinfo`) are unconditionally aliased to vendored implementations, independent of `CONFIG_SYSVIPC`/`CONFIG_POSIX_MQUEUE`. `vns_init_ipc_ns_ptr` remains cosmetic only; exact pointer membership in `vns_ipc_ns_set` is authoritative for dynamic namespaces, and `&vns_default_ipc_ns` is the only untracked vendored singleton. `vns_copy_ipcs()` maps any native or NULL source namespace to the vendored default before taking a vendored ref. Consequently native init and non-init IPC namespaces never enter vendored teardown or IPC syscall handlers; hooked tasks with no vendored namespace operate on the module-owned default.
- **`vns_free_ipc_ns()` fully tears down a per-task IPC namespace, mirroring upstream `free_ipc_ns()`.** `sem_exit_ns()`/`msg_exit_ns()`/`shm_exit_ns()` (`ipc/sem.c`/`ipc/msg.c`/`ipc/shm.c`, `#define`-aliased to `vns_sem_exit_ns`/`vns_msg_exit_ns`/`vns_shm_exit_ns`) are called from `ipc/namespace.c`'s `vns_free_ipc_ns()` exactly where upstream calls them, right after `mq_put_mnt(ns)`. A previous version of this function skipped all three, reasoning they were "not exported to out-of-tree modules" — but they don't need to be: they are vendored, non-static functions linked into the very same `lkm4ctr.ko`, resolved at link time like every other cross-file call in this module. Skipping them leaked every SysV queue/array/segment still registered in the namespace and, critically, never called `percpu_counter_destroy()` on `msg_exit_ns()`'s own `ns->percpu_msg_bytes`/`percpu_msg_hdrs` (`vns_msg_accounting_destroy()`), so the immediately-following `kfree(ns)` freed memory that was still linked into the kernel-wide `percpu_counters` list. That corrupted the list for the next *unrelated* `percpu_counter_init()` call anywhere in the kernel (observed via a real `cgroup_mkdir` -> `mem_cgroup_css_alloc` -> `wb_domain_init` -> `fprop_global_init` -> `__percpu_counter_init` call site, minutes after the container that triggered the leaking `unshare(CLONE_NEWIPC)` had already exited): `kernel BUG at lib/list_debug.c:29` ("list_add corruption"). This may also be the true root cause (or a contributing one) behind the similarly-shaped `percpu_counters` corruption documented below for `CLONE_NEWNET`/`xfrm4_net_init`, since both share the same global list.
- **Non-exported symbol resolution.** The vendored `ipc/*.c` pull in ~40 non-exported kernel helpers (mm, `wake_q`, ucounts, vfs, netlink, audit and the `security_*` LSM ipc/msg/sem/shm hooks) plus a handful of data symbols (`ipc_mni`, `ipc_mni_shift`, `ipc_min_cycle`, `sysctl_overcommit_memory`). `glue/vendor_kernel_ipc_compat.c` resolves the functions by name via `shadow_hook_resolve()` (reliable for kallsyms *function* symbols) with safe fallback stubs, and defines the data symbols directly from their upstream constant values; the POSIX-mqueue exact-name wrappers there also cover trimmed VFS/mount helpers such as `getname`/`putname`, `dentry_open`, `fs_context_for_mount`, `fc_mount`, `get_tree_{nodev,keyed}` and `simple_lookup`, so production GKI `CONFIG_TRIM_UNUSED_KSYMS` no longer leaves `mq_open()`/`mq_unlink()` unresolved at insmod time. This mirrors the `glue/vendor_kernel_compat.c` strategy used for the namespace core.
- **Non-target caveat.** On a kernel that genuinely ships `CONFIG_SYSVIPC=y`/`CONFIG_POSIX_MQUEUE=y` (e.g. the host used for local `make` type-checking), loading these hooks *shadows* the already-working syscalls and routes them through the vendored code operating on the vendored `vns_default_ipc_ns` (or a per-task vendored `ipc_namespace`) — **not** the running kernel's real `init_ipc_ns`, per the self-containment guarantee above. That is still not the intended deployment — `vendor_kernel` targets kernels where these configs are `n` — but it is harmless in practice since the vendored implementation is a faithful copy of the same kernel version's code, and it will never corrupt or read the host kernel's own message queues / SysV IDRs.
- **`/dev/mqueue` availability, without requiring `--ipc host`.** `mqueue_fs_type.name` (`ipc/mqueue.c`) is registered under the real name `"mqueue"`, not a module-private alias, so an unmodified `runc`/`containerd`/`dockerd`'s own `mount("mqueue", "/dev/mqueue", "mqueue", MS_NOSUID|MS_NODEV|MS_NOEXEC, ...)` during container init finds it through the ordinary `get_fs_type("mqueue")` lookup and just works — no `--ipc host` workaround needed. `register_filesystem()` tolerates losing that name to a real `CONFIG_POSIX_MQUEUE=y` kernel's own builtin mqueue filesystem (`-EBUSY`): `mqueue_fs_type_registered` tracks whether registration actually succeeded, so `vns_mqueue_fs_exit()`/the error path never call `unregister_filesystem()` on a struct that was never linked in, and `mq_create_mount()`'s own `fs_context_for_mount(&mqueue_kern_fs_type, SB_KERNMOUNT)` (used for the module's own internal ipc_namespace bookkeeping) never depends on the name lookup succeeding either way, since it references the local struct pointer directly. On top of that, `glue/vendor_kernel_ipc_mount.c`'s `vns_mqueue_dev_ensure()` (called from `vendor_kernel_init()` itself, deliberately last -- after every other step that could still fail has already succeeded; see that call site's own comment for why) proactively creates `/dev/mqueue` and mounts it at module load time, since `lkm4ctr.ko` is typically insmod'd late (e.g. a KernelSU/Magisk post-fs-data module), well after init.rc's own one-shot `mount mqueue mqueue /dev/mqueue ...` line already ran and silently failed with `-ENODEV` (init never retries a failed boot-time mount). It proactively mounts the real, vendored `mqueue` filesystem type first, falling back to `tmpfs` only if that unexpectedly fails. The public filesystem type sets `.owner = THIS_MODULE`, so any active userspace mount (including `/dev/mqueue`) pins the module; normally unmount `/dev/mqueue` and other mqueue mounts before `rmmod` or hot-reload. A normal unmount completes its task_work while the module is still resident, and `rmmod` safely refuses while any owned mqueue superblock remains active. All of the VFS helpers this needs (`path_mount`, `vfs_mkdir`, `kern_path`/`kern_path_create`/`done_path_create`, `path_put`) are resolved at runtime via `shadow_hook_resolve()`, same as the rest of vendor_kernel's non-exported-symbol handling; this step is best-effort and never fails module init. The proactive `/dev/mqueue` mount has a separate superblock/root inode from `mq_create_mount()`'s internal `SB_KERNMOUNT` instance. When this module owns the public filesystem registration, `.owner = THIS_MODULE` pins the module for every active user-visible superblock, including `/dev/mqueue`; `delete_module()` cannot enter the exit path until userspace normally unmounts those superblocks, and the unmounting task completes its `task_work` before returning. The internal namespace mount is then removed with `kern_unmount()` during module exit before `mqueue_inode_cachep` is destroyed. If a built-in filesystem already owns the public `mqueue` name, its mounts use the built-in callbacks and do not pin this module.
- **`sysvsem`/`sysvshm` exit-time state is self-contained too.** Upstream keeps the per-task semaphore-undo list (`task_struct->sysvsem`) and the per-task orphaned-shm-segment list (`task_struct->sysvshm`) as real `task_struct` members. The vendored IPC state uses its own per-task side tables on both `CONFIG_SYSVIPC` variants, rather than mixing module-owned IPC objects with native task fields. `copy_creds()` reserves a child credential's USER_NS reference before later fork failures can unwind it. The syscall hook reserves clone context before native dispatch; the `copy_namespaces()` hook creates and installs requested vendored namespaces before PID allocation and child wakeup, while `wake_up_new_task()` installs the preallocated `CLONE_SYSVSEM` side-table state before the child can run. Failed clones discard their pending context/reference. The wrappers reject invalid masked combinations (`CLONE_NEWIPC|CLONE_SYSVSEM`, `CLONE_NEWUSER|CLONE_THREAD/CLONE_FS`, `CLONE_NEWNS|CLONE_FS`, and `CLONE_NEWPID|CLONE_THREAD`) before native dispatch. `vns_prepare_exit_sem()`/`vns_exit_sem()` and `vns_prepare_exit_shm()`/`vns_exit_shm()` handle task exit in `kernel/nsproxy.c`'s `vns_task_exit_cleanup()`. The native `exit_sem()` therefore sees no vendored undo list, while each vendored undo list and queued cleanup worker holds its own module reference until cleanup completes.

## Module-owned default cgroup namespace, always vendored

`vns_default_cgroup_ns` (`kernel/cgroup/namespace.c`) is a module-owned default
`cgroup_namespace` singleton, analogous to `vns_default_ipc_ns`/`vns_init_time_ns`.
`vendor_kernel_init()` calls `vns_cgroup_default_init()` (pinning its refcount to
a large sentinel, same pattern as `vns_init_nsproxy.count`) and unconditionally
points `vns_init_nsproxy.cgroup_ns` at it -- **never** at the running kernel's
real `init_cgroup_ns`, regardless of whether `shadow_hook_resolve("init_cgroup_ns")`
succeeds. `vns_init_cgroup_ns_ptr` is still resolved for cosmetic bookkeeping only
(mirroring `vns_init_ipc_ns_ptr`) and is never installed anywhere.

This closes the one remaining case where `vendor_kernel`'s pinned default
nsproxy depended on the target kernel's own resolved namespace object instead
of a vendored one, bringing `CGROUP_NS` bookkeeping in line with
`UTS_NS`/`PID_NS`/`USER_NS`/`IPC_NS`/overlayfs. It does **not** change the
scope of cgroup namespace *isolation* itself: `vns_copy_cgroup_ns()` still
unconditionally returns the caller's existing `cgroup_ns` (`get_cgroup_ns(old_ns)`)
rather than allocating a new one on `unshare(CLONE_NEWCGROUP)`, so
`vns_default_cgroup_ns.root_cset` is deliberately left `NULL` and never
dereferenced -- building a real, isolated per-namespace `root_cset` would
require duplicating the running kernel's non-exported cgroup core (`css_set`
table, `cgroup_mutex`, `task_css_set()`), which is out of scope for this
module (see "Known remaining gaps" below).

## Clang CFI (`CONFIG_CFI_CLANG`) compatibility

Production Android GKI kernels (5.15+) are typically built with
`CONFIG_CFI_CLANG=y`, which instruments every indirect call with a
compile-time type-hash check. `vendor_kernel`/`shadow_hijack` fundamentally
call kernel-internal functions by resolving their runtime address via
`shadow_hook_resolve()` (the `register_kprobe()` trick) and invoking them
through a function pointer; since the compiler never sees a real
declaration/definition pair for these indirect calls the way CFI's checker
expects, every one of them is a guaranteed, fatal false positive under CFI
(observed as `Kernel panic - not syncing: CFI failure` during
`vendor_kernel_init()`). `Makefile` disables CFI instrumentation
(`CFLAGS_REMOVE_*.o += $(CC_FLAGS_CFI)`) for every object that performs
this kind of call -- `shadow_hijack.c` (the hook engine itself), every
`glue/vendor_kernel_*_compat.c` real-name
wrapper (e.g. the resolved `fs_context_for_mount()`/`fc_mount()` used by
`vns_mq_init_ns()`/`vns_mqueue_fs_init()`), and the vendored overlayfs
sources (whose `glue/vendor_kernel_ovl_vfs_compat.h` macro-redirects every
VFS helper call site directly to a resolved pointer) -- mirroring how
upstream's own `arch/arm64/kernel/Makefile` disables `CC_FLAGS_FTRACE` for
`ftrace.o`/`insn.o` for the same underlying reason (code that must
transfer control to an address only known at runtime cannot satisfy a
compile-time check). CFI protection for the rest of the running kernel is
entirely unaffected.

Several objects are deliberately kept **out** of this CFI-disabled set even
though they use `shadow_hook_resolve()`-based lookups, because they define
functions the real, CFI-instrumented kernel itself calls back into
indirectly (a `kprobe`/`kretprobe` `pre_handler`/`handler`, a
`ftrace_ops.func`, or a `file_operations`/`proc_ops`/`file_system_type`
struct wired into a real mount/procfs entry). Compiling such an object with
CFI disabled strips the KCFI type-hash prefix the compiler would otherwise
emit for those callback functions, so the *caller's* (real kernel's) CFI
check on the indirect call into them fails instead of the module's own
call -- observed as `CFI failure at alloc_fs_context+... (target:
mqueue_init_fs_context+...)` and `CFI failure at
kprobe_breakpoint_handler+... (target: shadow_hook_pre_handler+...)`
immediately on `insmod`. For each of these, either the whole file makes no
unsafe resolved-pointer indirect call at all, or the specific function(s)
that do are marked with the kernel's own `__nocfi` function attribute
(`<linux/compiler_types.h>`) instead, so the rest of the object keeps
ordinary CFI instrumentation:
- `shadow_hijack/shadow_hijack.o` -- defines `shadow_hook_pre_handler()`
  (kprobe `pre_handler`) and `shadow_hook_thunk()` (`ftrace_ops.func`); the
  ftrace-backend `shadow_hook_install()`/`shadow_hook_remove()` (the only
  functions here making a genuine resolved-pointer call, through
  `shadow_{,un}register_ftrace_function_fn`/`shadow_ftrace_set_filter_ip_fn`)
  are marked `__nocfi` individually.
- `vendor/kernel/nsproxy.o` -- defines `vns_exit_kprobe_pre_handler()`
  (kprobe `pre_handler` on `do_exit()`) plus the `exit_fs`/`free_nsproxy`/
  `exit_task_namespaces` shadow-hook replacements. Every function here that
  calls through a resolved pointer is marked `__nocfi` individually:
  `create_new_namespaces()`, `vns_free_nsproxy()`,
  `vns_call_real_exit_fs()`, `vns_call_real_exit_task_namespaces()` and
  `vns_call_real_free_nsproxy()`.
- `vendor/ipc/util.o` -- registers `sysvipc_proc_ops` via
  `proc_create_data()`; makes no unsafe indirect calls of its own.
- `vendor/ipc/shm.o` -- defines `shm_file_operations`/
  `shm_file_operations_huge`/`shm_vm_ops`; makes no unsafe indirect calls of
  its own (unlike `msg.c`/`sem.c`/`util.c`/`compat.c`, which stay
  CFI-disabled).
- `glue/vendor_kernel_procfs_userns.o` -- defines
  `vns_idmap_fops[]` (the `/proc/*/{uid_map,gid_map,projid_map,setgroups}`
  `file_operations`); the one genuine resolved-pointer call here
  (`vns_idmap_create_fd()`, through `anon_inode_getfd_secure_fn`) is marked
  `__nocfi` individually.
- `vendor/ipc/mqueue.o` -- registers `mqueue_fs_type`/
  `mqueue_super_ops`/`mqueue_file_operations`, which the real kernel calls
  back into once mounted (e.g. `alloc_fs_context()`'s
  `fs_type->init_fs_context(fc)` call into `mqueue_init_fs_context()`).
  Makes no unsafe indirect calls of its own (`fs_context_for_mount()`/
  `fc_mount()` etc. are ordinary by-name calls into the compat wrapper
  functions in `glue/vendor_kernel_ipc_compat.o`, which stays CFI-disabled
  for the actual resolved-pointer call inside it).
- `vendor/ipc/namespace.o` -- defines `vns_ipcns_operations` (a
  `proc_ns_operations`, called back e.g. via `/proc/pid/ns/ipc` opens) and
  `free_ipc()` (a `work_struct` callback the real kernel's own
  `process_one_work()` calls back into on the `free_ipc_work` workqueue
  item). A live `CFI failure at process_one_work+... (target:
  free_ipc+...)` panic from this was observed in CI. Makes no unsafe
  indirect calls of its own (`vns_alloc_inum()`/`vns_free_inum()`/
  `vns_put_user_ns()` are ordinary by-name calls into
  `glue/vendor_kernel_module.o`, which stays CFI-disabled;
  `sem_exit_ns()`/`msg_exit_ns()`/`shm_exit_ns()` are ordinary by-name
  calls into their own vendored files).
- `vendor/kernel/utsname.o`, `vendor/kernel/pid_namespace.o`,
  `vendor/kernel/user_namespace.o`,
  `vendor/kernel/cgroup/namespace.o`,
  `vendor/kernel/time/namespace.o`, `vendor/fs/nsfs.o` --
  each defines its own `proc_ns_operations` struct
  (`vns_utsns_operations`, `vns_pidns_operations`/
  `vns_pidns_for_children_operations`, `vns_userns_operations`,
  `vns_cgroupns_operations`, `vns_timens_operations`/
  `vns_timens_for_children_operations`) and/or (for `nsfs.o`) the `nsfs`
  pseudo-filesystem's own dentry/file callbacks, all real-kernel-invoked
  via `/proc/pid/ns/*` opens and `ns_get_path()`. None make any unsafe
  resolved-pointer indirect calls of their own (`user_namespace.o`'s
  `bsearch()` calls resolve to `<linux/bsearch.h>`'s self-contained
  `__inline_bsearch()` via the macro redirect in `vendor_kernel.h`, not a
  kallsyms-resolved pointer).

The vendored overlayfs sources (`vendor/fs/overlayfs/*.c`) also
define real-kernel-invoked callback structs (`super_operations`,
`file_operations`, `file_system_type`, ...) while pervasively using
`glue/vendor_kernel_ovl_vfs_compat.h`'s macro-redirected resolved-pointer
calls throughout nearly every function in every file. Untangling that into
a precise per-function `__nocfi` split (as done for the objects above) is a
larger, separate effort; this remains a known gap where the same class of
CFI panic could in principle occur once overlay mounts are actually
exercised on a `CONFIG_CFI_CLANG=y` kernel.

### Diagnosing which resolved symbols are CFI-unsafe

Not every `shadow_hook_resolve()`d symbol is equally dangerous. Under the
legacy `CONFIG_CFI_CLANG` + `CONFIG_CFI_CLANG_SHADOW` scheme a symbol can
only serve as an indirect-call target once the kernel emitted a CFI
jump-table slot for it, which `/proc/kallsyms` shows as a second entry:

```sh
grep -w free_nsproxy.cfi_jt /proc/kallsyms   # no output -> indirect call panics
grep -w vfs_mkdir.cfi_jt     /proc/kallsyms   # present    -> indirect call is fine
```

Functions whose address is never taken inside `vmlinux` -- `free_nsproxy`,
`exit_fs`, `do_mmap`, `proc_alloc_inum`, `path_mount`, ... -- have no slot,
so an instrumented indirect call through the resolved address reaches
`__cfi_slowpath_diag()` -> `__cfi_check_fail()` -> `panic()`, with a
backtrace that names the module function which made the call:

```
panic <- __cfi_check_fail <- __cfi_slowpath_diag <-
vns_free_nsproxy_hook [lkm4ctr] <- kretprobe_trampoline <- do_group_exit
```

Query the target device's `/proc/kallsyms` this way before deciding whether
a call site needs `__nocfi`, instead of inferring it from the callee's name
or prototype: `module_refcount` and `vfs_mkdir` are safe on the same kernel
on which `free_nsproxy`, `exit_fs`, `do_mmap` and `proc_alloc_inum` are not
(the `do_mmap`/`security_*`/`__audit_*` wrappers are only saved today by
living in CFI-disabled objects such as `vendor_kernel_ipc_compat.o`, not by
their own annotations).

## `lookup_one` symbol resolution (KMI >= 6.3)

`glue/lkm4ctr_compat.h`'s `lkm4ctr_lookup_one_len()` calls the
idmap-taking `lookup_one()` directly by name on kernels >= 6.3, since that
replaced the older `lookup_one_len()` API `ipc/mqueue.c` needs here.
Unlike `lookup_one_len()` (already wrapped) `lookup_one()` had no
module-local real-name override, so on any KMI where
`CONFIG_TRIM_UNUSED_KSYMS` drops it from the exported symbol table (e.g.
android15-6.6+) `insmod` failed with `Unknown symbol lookup_one`.
`glue/vendor_kernel_ipc_compat.c` now defines a real-name `lookup_one()`
wrapper, resolved via `shadow_hook_resolve()` like `inode_permission()`/
`vfs_unlink()` right next to it.

## Known remaining gaps

- `SHM_HUGETLB` shared-memory segments are a best-effort gap: `ipc/shm.c` references the running kernel's hugetlb `hstates[]`/`default_hstate_idx`/`size_to_hstate()`, which are not exported and are absent entirely on `CONFIG_HUGETLB_PAGE=n`. `glue/vendor_kernel_ipc_compat.c` defines these as zeroed/NULL-returning stubs, so `shmget(..., SHM_HUGETLB)` fails cleanly with `-EINVAL` (`shm.c` null-checks `hstate_sizelog()`) rather than doing anything unsafe; ordinary (non-hugetlb) `shmget()` is fully functional.
- `NET_NS` and `MNT_NS` are still resolved via optional function pointers (`vns_copy_net_ns_fn`/`vns_copy_mnt_ns_fn` in `glue/vendor_kernel_module.c`) rather than being fully vendored, so they still silently fall back to bookkeeping-only/no-op behaviour on a target kernel with `CONFIG_NET_NS=n`/`CONFIG_NAMESPACES` MNT support missing.
- `CGROUP_NS` bookkeeping (`vns_init_nsproxy.cgroup_ns`, `/proc/<pid>/ns/cgroup` refcounting) is fully vendored and independent of the target's `CONFIG_CGROUPS` setting (see "Module-owned default cgroup namespace, always vendored" above), but `unshare(CLONE_NEWCGROUP)` itself remains bookkeeping-only: `vns_copy_cgroup_ns()` always returns the caller's existing `cgroup_namespace` rather than allocating an isolated one, since a real one requires a live `root_cset` from the running kernel's own (non-exported) cgroup hierarchy. Same posture as `NET_NS`/`MNT_NS` above.
- `CLONE_NEWNET` is *always* bookkeeping-only (`create_new_namespaces()` in `kernel/nsproxy.c` masks `CLONE_NEWNET` out of the flags it passes to the real, resolved `copy_net_ns()`), even on a target kernel that genuinely has `CONFIG_NET_NS=y` and where `copy_net_ns()` resolves successfully. Letting `copy_net_ns()` actually build a brand-new `struct net` from this call site was observed to corrupt the kernel-wide `percpu_counters` list the first time it ran (`kernel BUG at lib/list_debug.c:29`, call trace `xfrm4_net_init` -> `__percpu_counter_init` -> `ops_init` -> `setup_net` -> `copy_net_ns` -> `create_new_namespaces` [lkm4ctr]), even though every other namespace type built alongside it in the same call is unaffected. The exact mechanism was not fully root-caused (no live KASAN/SLUB-debug reproduction was available), so real `NET_NS` isolation is disabled here rather than risk that crash; `unshare(CLONE_NEWNET)`/`ns_net` reports STUB (no real isolation) instead of PASS.
- `kernel/cgroup/namespace.c` and `kernel/time/namespace.c` store `user_ns` without taking a reference on it (`(void)user_ns;` in their copy functions), unlike `kernel/pid_namespace.c`/`kernel/user_namespace.c`/`kernel/utsname.c`/`ipc/namespace.c` which now use `vns_get_user_ns()`/`vns_put_user_ns()`; this is a pre-existing gap unrelated to `CONFIG_PID_NS`/`CONFIG_USER_NS` and was not changed here.
- `cred->user_ns` can be freed independently of nsproxy teardown via a deferred RCU callback (`put_cred_rcu()`), decoupled from task exit -- see "Slab-cache consistency with the real kernel" above for why this is an accepted, no-op-leak-only gap.
- overlayfs upper/work directory cloning failures are an in-tree overlayfs behavior on the stock vendor kernel binary; `vendor_kernel` (an out-of-tree LKM) cannot patch code that is already compiled into the running kernel, so this is out of scope for this module.
- **redroid's Android `init` can abort second-stage boot with `init: Failed to initialize property area` (`InitFatalReboot`) before any app process starts.** Traced against AOSP `android13-release` (`system/core/init/{init,property_service}.cpp`, bionic `libc/system_properties/{system_properties,contexts_serialized,context_node,prop_area}.cpp`): `SecondStageMain()` calls `PropertyInit()` very early, well before cgroup setup or zygote start; `PropertyInit()` -> `__system_property_area_init()` -> `ContextsSerialized::Initialize()` only ever does `mkdir("/dev/__properties__")`, an anonymous `mmap(MAP_PRIVATE|MAP_ANONYMOUS)` for context-node bookkeeping, and per-context `open(..., O_CREAT|O_EXCL|O_NOFOLLOW)`+`fsetxattr(XATTR_NAME_SELINUX)`+`ftruncate`+`mmap(MAP_SHARED)` on plain tmpfs files under `/dev/__properties__`. None of this goes through `unshare`/`clone`/`setns`/`reboot`, or any cgroup/mount-namespace bookkeeping that `vendor_kernel` hooks or vendors -- it is pure userspace tmpfs file I/O inside the container's own already-established mount namespace, so there is no `vendor_kernel` code path to fix here. The failure is consistent with generic redroid/host-kernel SELinux or tmpfs extended-attribute misconfiguration reported independently of this module (e.g. `redroid-doc` issue [#413](https://github.com/remote-android/redroid-doc/issues/413), resolved there by disabling SELinux enforcement on the host). **Workaround**: verify the host kernel actually supports/enables SELinux (or set it permissive/disabled) and that `/dev` inside the container is a real, writable, `xattr`-capable tmpfs (not read-only or missing `CONFIG_TMPFS_XATTR`), before assuming a namespace/cgroup-emulation bug.
- **No vendored cgroup filesystem/controllers, so `systemd`-as-PID-1 containers can fail with `Failed to initialize kmod context: Operation not supported`, then `Unknown filesystem type f2f52010 mounted on /sys/fs/cgroup`.** As described above, `vendor_kernel` only vendors cgroup *namespace* bookkeeping (`CGROUP_NS`) -- it never vendors a `cgroup`/`cgroup2` pseudo-filesystem, controller hierarchy, or `css_set` table the way `fs/overlayfs` is vendored for `mount -t overlay`. If the running kernel cannot actually mount a working `cgroup2` filesystem at `/sys/fs/cgroup` (e.g. `CONFIG_CGROUPS` disabled, or the container runtime's own cgroup mount step silently fails/is skipped), the path handed to the container is left backed by whatever real filesystem underlies it on the device (commonly an F2FS-formatted `/data`/userdata partition, hence `statfs(2)` on `/sys/fs/cgroup` reporting F2FS's `0xf2f52010` magic instead of `CGROUP_SUPER_MAGIC`/`CGROUP2_SUPER_MAGIC`), and `systemd` refuses to boot as PID 1 once it detects this. Building a real, safe cgroup v2 filesystem/controller implementation out-of-tree would be a major new vendored subsystem (on the order of the overlayfs work), not a small fix, and carries the same class of crash risk noted above for the reverted real `NET_NS` attempt, so it is out of scope here. **Workaround**: ensure the target kernel is actually built with working `CONFIG_CGROUPS`/cgroup v2 support and that the container runtime successfully mounts it at `/sys/fs/cgroup` (verify with `mount | grep cgroup` and `stat -f /sys/fs/cgroup` from inside the container/namespace before starting `systemd`), or avoid `systemd`-as-PID-1 container images on kernels that lack this, since no in-kernel-module fix can fabricate real cgroup enforcement.

## Vendoring rules

- upstream sources for `kernel/`, `ipc/`, and `fs/nsfs.c` were copied from `kernel-common` `android14-6.1` (kernel `6.1.124`); vendored overlayfs is now a single `fs/overlayfs/` tree copied from `android16-6.12`, with `glue/vendor_kernel_ovl_vfs_compat.{h,c}` adapting it across the supported OLD/MID/NEW VFS tiers (see "Vendored overlayfs" below)
- all non-static global symbols are renamed with a `vns_` prefix
- slab-cache users for `ipc_namespace`/`cgroup_namespace`/`time_namespace` are `kzalloc`/`kfree` (matches upstream, which also uses plain kzalloc/kmalloc for these); `uts_namespace`/`nsproxy`/`pid_namespace`/`user_namespace` allocate/free through vendor_kernel's own module-owned `kmem_cache_create()` caches (see "Slab-cache consistency with the real kernel" above), never the real kernel's private caches
- `get_uts_ns()`/`put_uts_ns()`/`get_pid_ns()`/`put_pid_ns()`/`get_user_ns()`/`put_user_ns()` call sites are replaced with `vns_get_uts_ns()`/`vns_put_uts_ns()`/`vns_get_pid_ns()`/`vns_put_pid_ns()`/`vns_get_user_ns()`/`vns_put_user_ns()` (see "Namespace refcounting is fully self-contained" above), and the `#ifdef CONFIG_PID_NS`/`#ifdef CONFIG_USER_NS` blocks gating pid/user namespace installation in `vns_sys_setns()`'s helpers are made unconditional, for the same reason
- inode-number allocation uses `vns_alloc_inum()` / `vns_free_inum()`
- diagfs statistics are emitted through `vendor_kernel_diag_snprintf()`

## Vendored files

- `kernel/utsname.c`
- `kernel/nsproxy.c`
- `kernel/pid_namespace.c`
- `kernel/user_namespace.c`
- `ipc/namespace.c`
- `ipc/util.c`
- `ipc/msgutil.c`
- `ipc/msg.c`
- `ipc/sem.c`
- `ipc/shm.c`
- `ipc/mqueue.c`
- `ipc/compat.c`
- `fs/nsfs.c`
- `kernel/cgroup/namespace.c`
- `kernel/time/namespace.c`
- `fs/overlayfs/{super.c,namei.c,util.c,inode.c,dir.c,readdir.c,copy_up.c,export.c,file.c,params.c,xattrs.c,overlayfs.h,ovl_entry.h,params.h}` - single vendored overlayfs tree from `android16-6.12`, built across multiple KMIs by `glue/vendor_kernel_ovl_vfs_compat.{h,c}`

### Vendored overlayfs

`fs/overlayfs/` is now a single vendored copy of upstream's out-of-tree-buildable
overlay filesystem, taken from the `android16-6.12` branch. The source keeps
the 6.12-era layout (`params.c`/`params.h`, `xattrs.c`, `ovl_entry.h`, etc.);
cross-KMI support is provided by `glue/vendor_kernel_ovl_vfs_compat.{h,c}`,
which lets that one 6.12-shaped tree build across the repository's supported
Android GKI ranges instead of carrying separate per-era copies.

- `module_init(ovl_init)`/`module_exit(ovl_exit)` were replaced with plain
  `vns_ovl_init()`/`vns_ovl_exit()` functions (renamed from `ovl_init`/
  `ovl_exit`, and no longer `static`), since lkm4ctr.ko already has a
  single `module_init`/`module_exit` pair in `lkm4ctr_main.c`. These are
  chained in from `vendor_kernel_init()`/`vendor_kernel_exit()` via
  `glue/vendor_kernel_overlay.c`.
- The `file_system_type` (`vns_ovl_fs_type`, renamed from the static
  `ovl_fs_type` so `glue/vendor_kernel_overlay.c` can reference it) keeps
  upstream's name, `"overlay"`, but is **never** passed to
  `register_filesystem()`/`unregister_filesystem()`. Instead,
  `glue/vendor_kernel_overlay.c` hooks the exported `get_fs_type()` kernel
  function (the same lookup `mount(2)` itself uses to resolve a filesystem
  name) and, for the name `"overlay"`, always hands out `vns_ovl_fs_type`
  -- unconditionally, regardless of whether the running kernel also ships
  its own built-in overlayfs or a separate `overlay.ko`. This means
  `mount -t overlay ...` always uses this vendored implementation while
  `lkm4ctr.ko` is loaded, with zero risk of a `register_filesystem()`
  `-EBUSY` collision against a real one (since it is never registered into
  the global `file_systems` list at all).
- `vns_ovl_mount_count` (new, not upstream) tracks live vendored-overlay
  mounts (incremented in `ovl_fill_super()` on success, decremented in the
  new `vns_ovl_kill_sb()` wrapper around `kill_anon_super()`) and is
  surfaced through vendor_kernel's diagfs status
  (`glue/vendor_kernel_diag.c`, via `vns_overlay_diag_snprintf()`).
- `glue/vendor_kernel_ovl_vfs_compat.{h,c}` is the single compatibility shim
  for that unified tree. It resolves the VFS/security/exportfs/fileattr
  helpers production GKI may trim from the module symbol table, and also
  bridges the API differences between the 6.12 baseline and older kernels:

  | Tier | `LINUX_VERSION_CODE` range | How the 6.12 tree is adapted | KMI(s) covered |
  |------|----------------------------|-------------------------------|----------------|
  | `OLD` | `[5.10, 5.12)` | No idmapped mounts yet: real VFS helpers take no idmap argument, so the compat layer drops the threaded idmap parameter and reaches old inode/file callbacks through thin wrapper thunks. | `android12-5.10`, `android13-5.10` |
  | `MID` | `[5.12, 6.3)` | Idmapped mounts exist but still use `struct user_namespace *`; the compat layer aliases `mnt_idmap` to that type, translates the newer helper surface back to the older equivalents, and uses the manual backing-file I/O fallback. | `android13-5.15`, `android14-5.15`, `android14-6.1` |
  | `NEW` | `[6.3, 6.19)` | The 6.12 source is mostly native; the shim resolves trim-prone helpers, uses the manual backing-file I/O fallback before 6.9, adapts lookup helpers to `struct qstr *` on 6.17+, and bridges the 6.18 fileattr, mkdir, rename, dentry-revalidation, and default dentry-op API changes. | `android15-6.6`, `android16-6.12`, `android17-6.18` |

  On Linux 6.18, `override_creds()`/`revert_creds()` became inline pointer swaps
  that do not manage credential references. The vendored 6.12 overlayfs call
  sites rely on the earlier reference-managing contract; the NEW-tier compat
  header wraps the inline helpers to acquire the replacement cred and release
  the displaced cred on revert. Using the raw 6.18 inlines with those call
  sites can free the active `current->cred` during overlay file creation.

  The detailed tier rationale lives in the header comment of
  `glue/vendor_kernel_ovl_vfs_compat.h` and should be treated as the
  authoritative design note when extending the compat layer.
- `fs/overlayfs/super.c` carries `MODULE_IMPORT_NS(ANDROID_GKI_VFS_EXPORT_ONLY);`
  so the vendored overlayfs can link on kernels that place the needed VFS
  exports in that namespace. Omitting the import causes hard `Unknown
  symbol ... (err -2)` failures on kernels that enforce it, while importing
  an unused namespace is harmless.

**KMI support range**: the single `fs/overlayfs/` tree is active for
`LINUX_VERSION_CODE` in `[5.10, 6.19)`. Every vendored overlayfs file shares
that outer guard, compiling to nothing outside the supported span.
`glue/vendor_kernel_overlay.c` uses the same range for its `get_fs_type()`
override and calls one unified `vns_ovl_init()`/`vns_ovl_exit()` path; on
kernels outside `[5.10, 6.19)`, `vns_overlay_init()` simply skips the
override and `mount -t overlay ...` falls back to the running kernel's own
overlay implementation.

**Known limitation: case-insensitive-capable (casefold) backing filesystems.**
`fs/overlayfs/params.c`'s unmodified `ovl_mount_dir_check()` rejects any
layer path (`upperdir=`/`workdir=`/`lowerdir=`) whose backing superblock has
`sb_has_encoding()` set, i.e. any filesystem mounted with `CONFIG_UNICODE`
case-insensitive/casefold support enabled at mkfs time -- returning
`-EINVAL` with `"case-insensitive capable filesystem on %s not supported"`,
logged via this module's `pr_warn`/diagfs log wiring. This is unmodified,
faithfully-vendored upstream behavior (a deliberate safety check, not a
vendoring bug): a casefold-enabled superblock can hand back dentries
without the expected `d_op`, which overlayfs cannot safely reconcile, so
this check must not be weakened or bypassed here.

On real Android devices this bites when a container runtime's data root
(e.g. Docker/containerd's `graphroot`, or Termux's
`$PREFIX/var/lib/docker`) lives directly on `/data`, since many Android
`userdata` partitions (notably F2FS) have casefold support enabled at the
whole-partition level even when no individual directory actually opts into
case-insensitive lookups -- `sb_has_encoding()` only sees the superblock
flag, not per-directory usage. `mount -t overlay` (and therefore
`dockerd --storage-driver=overlay2`) then fails outright for every layer
path under `/data`, regardless of this module being loaded and otherwise
fully able to service `overlay` mounts.

**Workaround**: point the container runtime's data root at a filesystem
without casefold support instead of directly at `/data` -- e.g. a
loopback-mounted ext4 (or non-casefold F2FS) image file, exactly as this
repository's own `qemu_test.sh`/`testsuite.zip` test harness already does
via `image1.ext4`. There is no in-kernel fix available for a data root that
must remain directly on a casefold-enabled superblock; the
`overlay2`/`vfs` storage-driver auto-probe in `dockerd` already falls back
to `vfs` silently in that case if `overlay2` isn't explicitly forced.

## Helper files

- `vendor_kernel.h` - shared internal declarations
- `glue/vendor_kernel_module.c` - lifecycle, symbol resolution, registry
- `glue/vendor_kernel_syscalls.c` - syscall hooks; installs real namespaces via `vns_switch_task_namespaces()`
- `glue/vendor_kernel_ipc_syscalls.c` - SysV IPC + POSIX mqueue syscall hooks; module-owned default `ipc_namespace` init/exit
- `glue/vendor_kernel_ipc_compat.c` - resolves/stubs the non-exported mm/vfs/netlink/audit/security/ucounts symbols the vendored `ipc/*.c` pull in
- `glue/vendor_kernel_overlay.c` - vendored overlayfs lifecycle + `get_fs_type("overlay")` hook (see "Vendored overlayfs" above)
- `glue/vendor_kernel_ovl_vfs_compat.{c,h}` - unified kallsyms-based VFS helper resolution and tiered API bridging for the single vendored overlayfs tree
- `glue/vendor_kernel_diag.c` - diagfs renderer
- `include/uapi/vendor_kernel.h` - minimal UAPI marker header

## Diffing against upstream

Run:

```sh
./vendor_kernel_diff.sh [path-to-kernel-common]
```

With no argument it defaults to `$RUNNER_TEMP/kernel-common`.
