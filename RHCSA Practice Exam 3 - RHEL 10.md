---
title: RHCSA Practice Exam 3 - RHEL 10
tags: [certifications, rhcsa, rhel10, practice, linux, gap-fill]
created: 2026-09-09
covers: [EX200 objectives untested by Practice Exams 1 and 2]
note: Answer key is at the BOTTOM of this file. Do not scroll past the Grading Checklist during a timed run.
---
# 🧪 RHCSA Practice Exam 3 — RHEL 10 (EX200) — Gap-Fill Edition

> **Format:** Performance-based | **Time budget:** 4 hours, or two sittings | **Pass Score:** 25 / 35
>
> All configurations **must persist after reboot** without intervention.
>
> You may use `man`, `info`, and `/usr/share/doc` — no internet access on exam day.

> **🧭 Read every task before you start.** Network and repo setup are prerequisites for several later tasks, so plan your order before touching a VM — the task numbers are not a dependency order.

> **⏱️ This is a 4-hour paper, not a 2.5-hour one.** Tasks 22, 32, 34 and 35 each have six or seven sub-answers to capture, and Tasks 1, 21 and 29 are open-ended diagnosis with no hint of the cause. Splitting into two timed sittings (Sections 1–6, then 7–11) is the better drill. **Do not read a timer overrun here as "not ready"** — the real EX200 presents far fewer, larger tasks.
>
> **First cold run: expect 15–20 / 35.** Twenty-six of these tasks cover objectives or scenarios Exams 1 and 2 never touched. A low first score is the diagnostic working, not a failure.

> **⚠️ This exam is deliberately different from Exams 1 and 2.**
> Roughly two-thirds of these tasks cover EX200 objectives that Exams 1 and 2 **barely touch or never test** — I/O redirection, `grep`/regex, `tar`/archives, system documentation, per-user Flatpak, SELinux violation *diagnosis*, service failure diagnosis, and unbootable-system recovery. The rest re-test core objectives through tools and angles you haven't used yet (`grubby`, `systemctl edit`, `dnf history`, `sfdisk` table dumps, LVM **shrink**, bind mounts, `/etc/cron.d`).
>
> **No hints or solutions appear beside the tasks.** The full answer key lives in a single section at the end. Exams 1 and 2 trained recognition; this one trains recall.

---

## 🖥️ Lab Environment Setup

### Required Virtual Machines

| VM                 | vCPU | RAM  | Primary Disk       | Extra Disks                          |
| ------------------ | ---- | ---- | ------------------ | ------------------------------------ |
| `rhel10-echo`    | 2    | 2 GB | 20 GB `/dev/vda` | 8 GB `/dev/vdb`, 6 GB `/dev/vdc` |
| `rhel10-foxtrot` | 2    | 2 GB | 20 GB `/dev/vda` | 8 GB `/dev/vdb`                    |

### Network — third isolated subnet

| Host    | Hostname              | IPv4                | IPv6            | Gateway         | DNS                      |
| ------- | --------------------- | ------------------- | --------------- | --------------- | ------------------------ |
| echo    | `echo.ex200.net`    | `172.16.40.21/24` | `fd10::21/64` | `172.16.40.1` | `172.16.40.1, 1.1.1.1` |
| foxtrot | `foxtrot.ex200.net` | `172.16.40.22/24` | `fd10::22/64` | `172.16.40.1` | `172.16.40.1, 1.1.1.1` |

### Build and seed

Build and seed both VMs with [README.md](README.md): Phase 1 for `rhcsa-net3`, Phase 2 for `add-disk.sh`, Phase 2.5 for the DVD ISO, and Phase 5 for the VMs and the `exam3-ready` snapshot.

> **Reset for a retake:** `virsh destroy` then `virsh snapshot-revert <vm> exam3-ready`.

---

## 📋 Exam Instructions

1. Work the correct host — tasks are tagged `(echo)`, `(foxtrot)`, or `(both)`.
2. **Do not scroll to the answer key.** If you're stuck, use `man` — that's the skill being tested.
3. All configuration must survive a reboot unless the task says otherwise.
4. Where a task says "record the answer in `<file>`", the grader checks that file — the command alone isn't credit.
5. Budget ~4 minutes per task. Flag anything over 8 minutes and come back.
6. **Configure repositories first.** Nothing installs until Task 10 is done, and many earlier tasks need packages. Once foxtrot is recovered (Task 1), do Task 10 on echo before the rest, then set up the same repo on foxtrot (the DVD is attached to both as `/dev/sr0`). On the real EX200, do the repo task first too, whatever its number.
7. **Work from a root shell.** Run `sudo -i` as soon as you log in to each host, and stay there unless a task names another user. The answer key's redirects to `/root/` depend on this, because the shell opens the target file before `sudo` runs.

---

## 🚀 PRACTICE EXAM #3 — 35 TASKS

---

### SECTION 1: System Recovery & Boot Management

---

**Task 1 — Recover an Unbootable System** *(foxtrot)*

`rhel10-foxtrot` no longer boots — it drops to an emergency prompt. The root password is also unknown, so the emergency shell's login prompt is useless to you.

1. Gain access to the system
2. Identify why the boot fails (the cause is in a configuration file)
3. Repair it so the system boots unattended
4. Set the root password to `Ex3Recovery!`
5. Ensure SELinux labels remain correct for any file you edited
6. Reboot and confirm a clean multi-user boot with no manual intervention

> **Lab note:** Every lab VM's `linux` line has `console=ttyS0,115200 console=tty0`, in that order. If you edit that line in GRUB, confirm both are there with `console=tty0` last. With `console=ttyS0,115200` last, the shell opens on serial and the graphical console looks hung. If that happens, run `sudo virsh console <vm>` on the host.

---

**Task 2 — One-Shot Boot Into a Different Target** *(foxtrot)*

Without changing the system's default target:

1. Boot `foxtrot` **once** into `rescue.target` using a GRUB kernel argument
2. From that shell, record the output of `systemctl get-default` into `/root/target_check.txt`
3. Reboot normally and confirm the system returns to its usual default target on its own

---

**Task 3 — Manage Kernel Arguments With `grubby`** *(echo)*

Do **not** hand-edit `/etc/default/grub` for this task.

1. List the currently installed kernels and identify the default one
2. Persistently add the kernel arguments `audit=1` and `transparent_hugepage=never` to **all** installed kernels
3. Persistently remove `rhgb` and `quiet` from all installed kernels
4. Reboot and verify with `/proc/cmdline`
5. Record the resulting `/proc/cmdline` in `/root/cmdline.txt`

---

### SECTION 2: Networking & Hostname

---

**Task 4 — Two Connection Profiles and Resolution Order** *(both)*

1. On `echo`, configure the primary connection as a profile named `lab3-static` with the IPv4 address, **IPv6 address**, gateway, and DNS from the environment table; it must autoconnect at boot
2. On `echo`, create a **second** profile named `lab3-dhcp` on the same interface set to DHCP for IPv4 and automatic for IPv6, with autoconnect **disabled**
3. On `echo`, demonstrate switching between the two profiles and switching back to `lab3-static`
4. On `foxtrot`, configure the primary connection as `lab3-static` the same way, using foxtrot's values from the environment table
5. On both hosts, set the hostname from the environment table and add both hosts to `/etc/hosts`
6. On `echo`, explain in `/root/resolution.txt`: which file controls the *order* in which hostname lookups consult files vs DNS, and which line in it applies
7. Verify `foxtrot` resolves and responds by short hostname from `echo`

---

**Task 5 — Firewalld Port Forwarding and Masquerade** *(echo)*

> **Do Task 29 first.** `httpd` can't start on `echo` until that task is finished.

1. Ensure `httpd` is installed, enabled, and serving on port `80`
2. In the default zone, permanently forward incoming TCP port `8888` to local port `80`
3. Enable masquerading permanently in that zone
4. Permanently allow the `http` service
5. Reload and verify with `firewall-cmd --list-all`
6. Confirm from `foxtrot` that `curl http://echo.ex200.net:8888` reaches the web server

---

### SECTION 3: Users, Groups & Permissions

---

**Task 6 — Users With a Customized Skeleton** *(echo)*

1. Add a file `/etc/skel/lab_welcome.txt` containing `Welcome to the EX200 lab` and a directory `/etc/skel/projects/`
2. Create group `research` with GID `7000`
3. Create users `emma` (UID 3100) and `noah` (UID 3101), both with primary group `research`
4. Confirm both received the skeleton content in their home directories
5. Create user `oscar` (UID 3102) whose home directory is `/opt/oscar` and confirm the skeleton content was placed there too
6. Move `noah`'s home directory to `/srv/homes/noah` **with its existing contents**, and verify `noah` can still log in and lands there

---

**Task 7 — sudo Defaults and Logging** *(echo)*

Create `/etc/sudoers.d/lab3_defaults`:

1. The `research` group may run all commands, with a password
2. Set a `Defaults` entry so sudo credentials are cached for `0` minutes (password every time) for the `research` group
3. Set a `Defaults` entry logging all sudo activity to `/var/log/sudo_lab.log`
4. Set a `Defaults` entry adding `/usr/local/lab/bin` to sudo's `secure_path`
5. Validate the file syntax before it takes effect, and verify with `sudo -l -U emma`

---

**Task 8 — ACL Masks and Default Inheritance** *(echo)*

Create `/srv/shared/data`, owned by `emma:research`, mode `2770`:

1. Grant `noah` `rwx` via an access ACL **and** a default ACL
2. Grant group `wheel` `r-x` via an access ACL **and** a default ACL
3. Set the ACL **mask** to `r-x` and record — in `/root/acl_effective.txt` — what `noah`'s *effective* permissions become and why
4. Create a file inside as `emma` and show the default ACL was inherited
5. Restore the mask to `rwx` and confirm `noah`'s effective permissions change back

---

### SECTION 4: SSH & Remote Access

---

**Task 9 — Override a Unit With a systemd Drop-In** *(echo)*

Without editing the vendor-supplied unit file, override `sshd.service`:

1. Add a drop-in so `sshd` restarts automatically 30 seconds after any failure
2. Add a custom `Description` of `SSH Daemon (lab-tuned)`
3. Verify the override is being read and identify the exact path of the file you created
4. Record the output of `systemctl show sshd.service -p Restart -p RestartUSec -p Description` into `/root/sshd_override.txt`
5. Demonstrate how you would discard all overrides for a unit (document the command in the same file — do **not** actually run it)

---

### SECTION 5: Software Management

---

**Task 10 — Repository Setup and Package Queries** *(echo)*

1. Mount the RHEL 10 DVD (attached as `/dev/sr0`) persistently at `/mnt/dvd` (must not block boot if the disc is absent)
2. Create a single repo file `/etc/yum.repos.d/lab3.repo` defining repo IDs `BaseOS` (baseurl `file:///mnt/dvd/BaseOS`) and `AppStream` (baseurl `file:///mnt/dvd/AppStream`), with `gpgcheck=1` using the key `/mnt/dvd/RPM-GPG-KEY-redhat-release`
3. Verify with `dnf repolist`
4. Determine which **package** provides the file `/usr/sbin/semanage` `[/root/q1.txt]`
5. Determine which **package** owns the already-installed file `/etc/chrony.conf` `[/root/q2.txt]`
6. List every file the `chrony` package installs `[/root/q3.txt]`
7. Search for packages whose summary mentions "network manager" `[/root/q4.txt]`

---

**Task 11 — Transaction History and Rollback** *(echo)*

1. Install the `tmux` package
2. Display the transaction history and identify the ID of that installation `[/root/history_id.txt]`
3. Show the detailed contents of that transaction
4. **Undo** that transaction using `dnf`'s history mechanism — do not use `dnf remove`
5. Confirm `tmux` is no longer installed
6. Redo the transaction to reinstall it, again using the history mechanism

---

**Task 12 — RPM-Level Operations** *(echo)*

1. Download — do not install — the `zsh` RPM into `/root/rpms/`
2. Without installing it, list the files the package **would** install `[/root/rpm1.txt]`
3. Without installing it, display the package's scriptlets `[/root/rpm2.txt]`
4. Extract **only** the `zsh` man page from the RPM into `/root/extracted/` without installing the package
5. Verify the package signature
6. Install it, then verify the installed package reports no modifications

---

**Task 13 — Per-User Flatpak From the DVD** *(echo, as user `emma`)*

1. As `root`, ensure `flatpak` is installed. Do **not** add any system-wide remote.
2. As `emma`, with no `sudo`, configure a **per-user** remote named `dvd-user` with the URL `oci+http://127.0.0.1:1` (a placeholder: nothing listens there) and use it to install `org.mozilla.Thunderbird` from the Flatpak OCI images on the DVD at `/mnt/dvd/Flatpaks`. Thunderbird must go into emma's installation only, not the system one.
3. Record the on-disk location of emma's Thunderbird install `[/home/emma/fp_location.txt]`
4. List only the **runtimes** in emma's installation `[/home/emma/fp_runtimes.txt]`
5. As `root`, list the **system-wide** installed apps, showing Thunderbird is not among them `[/root/fp_system.txt]`
6. As `emma`, **disable** `dvd-user` without deleting it. Show that a plain remote listing no longer includes it, then list it with the option that does `[/home/emma/fp_disabled.txt]`
7. Try to **delete** `dvd-user` while Thunderbird is still installed. Decline any prompt and capture the error `[/home/emma/fp_delete_error.txt]`
8. Re-enable `dvd-user` and leave Thunderbird installed for grading

---

### SECTION 6: Storage — Partitions, LVM & Swap

---

**Task 14 — GPT Partitioning and Type Codes With `fdisk`** *(echo, `/dev/vdb`)*

Exam 1 drove `fdisk` interactively and Exam 2 used `parted -s`. This time, use `fdisk` but focus on **partition type codes** and on capturing the layout in a machine-readable form.

1. Create a fresh GPT table on `/dev/vdb`
2. Create `vdb1` = 3 GiB, type **Linux filesystem**
3. Create `vdb2` = 2 GiB, type **Linux LVM** — you must change the type, not accept the default
4. Inform the kernel, then verify with `lsblk` and `fdisk -l`
5. Dump the partition table — including each partition's **type GUID and PARTUUID** — to `/root/gpt_layout.txt`
6. Save a restorable backup of the partition table to `/root/vdb-parttable.bak`, and record in `/root/gpt_layout.txt` the command that would restore it

---

**Task 15 — Shrink a Logical Volume** *(echo, `/dev/vdb2` + `/dev/vdc`)*

1. Create PVs on `/dev/vdb2` and `/dev/vdc`, and VG `vg_ex3` with an 8 MiB PE size
2. Create LV `lv_shrink` of **4 GiB**, formatted **ext4**, mounted persistently at `/mnt/shrink`
3. Write a test file into it and record a checksum of that file
4. Shrink `lv_shrink` — filesystem **and** logical volume — to **2 GiB**
5. Remount it and prove the test file is intact by comparing the checksum
6. Record in `/root/shrink_notes.txt` why this task could not have been done had the filesystem been XFS

---

**Task 16 — Replace Swap Cleanly** *(foxtrot, `/dev/vdb`)*

1. Record the current swap configuration `[/root/swap_before.txt]`
2. Create a 1 GiB partition `/dev/vdb1` and format it as swap with the label `EX3SWAP`
3. Add it to `/etc/fstab` **by LABEL** with priority `5`
4. Activate it and verify both the label and the priority are in effect
5. Deactivate and permanently remove the **original** swap device from the system — it must not return after reboot
6. Reboot and confirm only `EX3SWAP` is active `[/root/swap_after.txt]`

---

### SECTION 7: File Systems & NFS

---

**Task 17 — Mount Options and Live Remount** *(foxtrot)*

1. Create a 2 GiB partition `/dev/vdb2`, format XFS, mount persistently at `/data/vault` with options `noexec,nosuid,nodev`
2. Copy any executable binary into `/data/vault` and demonstrate it will not execute; record the error `[/root/noexec_proof.txt]`
3. Remount `/data/vault` **read-only without unmounting it** and prove writes fail
4. Remount it read-write again, still without unmounting
5. Use `findmnt` to display the active options and save them `[/root/mount_opts.txt]`

---

**Task 18 — Bind Mount in fstab** *(foxtrot)*

1. Create `/srv/appdata` containing a file `payload.txt`
2. Create `/opt/app/data`
3. Configure a **bind mount** in `/etc/fstab` so `/srv/appdata` also appears at `/opt/app/data`
4. Activate it without rebooting and confirm `payload.txt` is visible at both paths
5. Reboot and confirm the bind mount returns automatically

---

**Task 19 — NFS Server With a Diagnostic Step** *(foxtrot)*

1. Install `nfs-utils`, create `/export/team` owned appropriately for group write access
2. Export it read/write to `172.16.40.0/24`
3. Start and enable `nfs-server`, and open the firewall for `nfs`, `mountd`, and `rpc-bind`
4. Deliberately introduce a typo in `/etc/exports` (e.g. a space between the client and its options), re-export, and record what changes about the resulting export `[/root/exports_typo.txt]`
5. Fix the typo, re-export, and verify the correct options with `exportfs -v`
6. Confirm from `echo` that the share can be listed remotely

---

**Task 20 — AutoFS With an Indirect Map** *(echo)*

1. On `foxtrot`, export `/export/team` (from Task 19) to the lab subnet
2. On `echo`, install `autofs` and configure an **indirect** map so `foxtrot:/export/team` mounts on demand at `/shares/team`
3. Set the idle unmount timeout to `45` seconds
4. Enable and start `autofs`
5. Trigger the mount by accessing the path, and confirm it appears in `findmnt`
6. Confirm it unmounts itself after the idle period

---

### SECTION 8: System Services, Logging & Time

---

**Task 21 — Diagnose and Repair a Failed Service** *(echo)*

A service named `labdata.service` is enabled but fails to start.

1. Determine that it failed and capture the reason — save the diagnostic output to `/root/labdata_diag.txt`
2. Identify the specific missing dependency causing the failure
3. Create the missing component so the service starts successfully. It must run continuously and write the current date to `/var/log/labdata.log` once per minute
4. Ensure the service is running and starts automatically at boot
5. Confirm it is active after a reboot

---

**Task 22 — Journal Filtering by Time and Field** *(echo)*

Save each result to the indicated file:

1. All journal entries from the current boot for `sshd` only `[/root/j1.txt]`
2. All entries between `09:00` and `12:00` today `[/root/j2.txt]`
3. All entries since yesterday at priority `err` or worse `[/root/j3.txt]`
4. All entries generated by the `sudo` command, matched by the command field rather than the unit `[/root/j4.txt]`
5. The current on-disk size of the journal `[/root/j5.txt]`
6. Reduce the stored journal so it retains no more than `200M`, and cap it at `200M` permanently in the journald configuration

---

**Task 23 — Persistent Kernel Parameters** *(echo)*

Using a drop-in file — do **not** edit `/etc/sysctl.conf`:

1. Set `net.ipv4.ip_forward = 1`
2. Set `vm.swappiness = 20`
3. Set `kernel.pid_max = 65536`
4. Apply them without rebooting
5. Verify each is live, and record the values in `/root/sysctl_verify.txt`
6. Reboot and confirm all three survived

---

**Task 24 — `at`, Access Control, and `/etc/cron.d`** *(echo)*

1. Ensure `atd` is running. Schedule a job for 10 minutes from now that appends `at job ran` to `/var/log/at3.log`
2. List the queue, then display the **contents** of that queued job `[/root/at_job.txt]`
3. Delete the job and confirm the queue is empty
4. Configure `at` so that **only** user `emma` may submit jobs — no other non-root user
5. Create a job in `/etc/cron.d/labreport` (not a user crontab) that runs `/usr/local/bin/labreport.sh` **as user `emma`** every Monday and Thursday at 05:45. The script does not exist yet; create it so it appends the date to `/tmp/labreport.log`, and make it executable
6. Explain in `/root/crond_note.txt` how a `/etc/cron.d` entry differs in format from a user crontab entry

---

**Task 25 — Time Synchronization** *(both)*

1. On `foxtrot`, configure `chrony` to serve time to `172.16.40.0/24` and open the firewall for NTP
2. On `echo`, configure `chrony` to use **only** `foxtrot` as its time source
3. Verify from `echo` that `foxtrot` is the selected source
4. Set the hardware clock policy so the system uses UTC, and set `echo`'s timezone to `America/Denver`
5. Record `timedatectl` output on `echo` `[/root/time_status.txt]`

---

### SECTION 9: Shell Scripting

---

**Task 26 — Script With Strict Mode and Exit Codes** *(echo)*

Write `/usr/local/bin/diskwatch.sh`:

- Enable strict error handling (`set -euo pipefail`)
- Accepts exactly one argument: a mount point
- Use `[ ]` or `test` for every conditional. Don't use `[[ ]]` or `(( ))`
- If the argument count is not exactly one → usage message to **stderr**, exit `2`
- If the argument is not an existing directory → `"No such directory: <arg>"` to **stderr**, exit `4`
- If the argument is not a currently mounted path → `"Not mounted: <arg>"` to **stderr**, exit `3`
- If usage of that filesystem is at or above 80% → print `CRITICAL: <arg> at NN%`, exit `1`
- Otherwise print `OK: <arg> at NN%`, exit `0`
- Test every path and record each exit code in `/root/diskwatch_tests.txt`

---

**Task 27 — Text Processing Report Script** *(echo)*

Write `/usr/local/bin/userreport.sh` that produces a report at `/var/log/userreport.txt` containing:

- Total number of accounts with a **valid login shell** (not `nologin` or `false`)
- The five highest UIDs on the system with their usernames
- Every group that currently has **no** members listed in `/etc/group`
- A count of accounts whose passwords are locked
- All values must be derived by processing command/file output — no hard-coded numbers
- Run it and confirm the report is populated

---

### SECTION 10: SELinux

---

**Task 28 — SELinux Contexts: `cp` vs `mv`** *(echo)*

1. Create `/root/site_index.html` containing `Context Test`
2. Record its SELinux context in `/root/context_report.txt`
3. **Copy** it to `/var/www/html/copied.html`; record the resulting context
4. **Move** a second identical file to `/var/www/html/moved.html`; record the resulting context
5. Explain in the same report which operation produced the wrong context for httpd and why
6. Fix the incorrect file using the policy-driven tool (not `chcon`)
7. Copy a third file to `/var/www/html/preserved.html` in a way that **deliberately keeps** the source context, and note the option used

---

**Task 29 — Diagnose SELinux Violations From Scratch** *(echo)*

`httpd` is installed and configured to serve `/srv/intranet` on port `8404`, but it does not work. You are **not** told what is wrong.

1. Attempt to start `httpd` and capture the failure `[/root/selinux_diag.txt]`
2. Use the audit tools to identify **every** SELinux denial involved — there is more than one distinct problem
3. Use the tool that explains *why* a denial occurred, and record its explanation in the same file
4. Fix each problem using the correct persistent mechanism for that problem type
5. Start `httpd`, confirm `curl http://localhost:8404/` returns `Echo Intranet OK`
6. Confirm no new denials are generated, and that everything survives a reboot

---

**Task 30 — Build and Install a Local Policy Module** *(echo)*

> Stretch task — beyond typical EX200 depth, but directly in service of "diagnose and address routine SELinux policy violations."

1. Ensure SELinux is `enforcing`
2. Generate a denial: have `httpd` attempt something the policy forbids (for example, reading a file labeled `admin_home_t` placed in its document root)
3. Confirm the denial appears in the audit log
4. Generate a **named local policy module** from that denial called `labhttpd`
5. Install the module and confirm it appears in the module list
6. Verify the action now succeeds
7. Record in `/root/policy_module.txt` why `restorecon` or a boolean would usually be the better fix

---

### SECTION 11: Essential Tools — Redirection, grep, find, Archives & Docs

> Exams 1 and 2 touch these objectives only lightly, mainly in Exam 1 T35 and Exam 2 T35. This section drills them in depth.

---

**Task 31 — Input/Output Redirection** *(echo)*

Working in your home directory:

1. Run `ls /etc /nonexistent` so that **stdout only** goes to `~/redir_out.txt` and **stderr only** goes to `~/redir_err.txt`
2. Run the same command so that stdout **and** stderr both land in `~/redir_both.txt` in a single file
3. Append the current date to `~/redir_out.txt` without truncating it
4. Run `df -h` so the output is written to `~/df_report.txt` **and** displayed on your terminal at the same time
5. Run `find /etc -name '*.conf'` discarding all error messages but keeping the results in `~/conf_list.txt`
6. Use a here-document to create `~/notes.txt` containing three lines of your choice

---

**Task 32 — grep and Regular Expressions** *(echo)*

Save each answer to the file named in brackets:

1. Every line in `/etc/passwd` for a user with a UID of exactly four digits `[/root/g1.txt]`
2. Every line in `/etc/ssh/sshd_config` that is **not** a comment and **not** blank `[/root/g2.txt]`
3. A count (number only) of how many users use `/sbin/nologin` as their shell `[/root/g3.txt]`
4. Every IPv4 address appearing anywhere in `/var/log/`, listed once each, printing **only the address** and not the whole line `[/root/g4.txt]`
5. Every line in `/etc/services` beginning with `http` followed by any character other than `s` `[/root/g5.txt]`
6. All files under `/etc` containing the case-insensitive string `selinux`, showing filename and line number `[/root/g6.txt]`

---

**Task 33 — Locating Files With `find`** *(echo)*

Save results to the indicated files:

1. All files under `/var` larger than 5 MB `[/root/f1.txt]`
2. All files under `/etc` modified in the last 7 days `[/root/f2.txt]`
3. All files anywhere under `/home` and `/srv` owned by user `emma` (create `emma` if needed) `[/root/f3.txt]`
4. All directories under `/etc` with permissions exactly `0700` `[/root/f4.txt]`
5. All `*.log` files under `/var/log` older than 3 days, copied — not moved — into `/root/oldlogs/` in a **single** `find` command
6. All empty files under `/tmp`, deleted in a single command

---

**Task 34 — Archives and Compression** *(echo)*

1. Create a **gzip**-compressed tar archive of `/etc/ssh` at `/root/ssh_backup.tar.gz`
2. Create a **bzip2**-compressed tar archive of the same directory at `/root/ssh_backup.tar.bz2`
3. Compare the two file sizes and record which is smaller in `/root/compression.txt`
4. List the contents of the gzip archive **without extracting it**, saving the listing to `/root/archive_list.txt`
5. Extract **only** `etc/ssh/sshd_config` from the gzip archive into `/root/restore/`
6. Create an archive of `/var/log` at `/root/logs.tar.gz` that **excludes** everything under `/var/log/journal`
7. Extract `/root/ssh_backup.tar.bz2` into `/root/restore_full/`, preserving permissions

---

**Task 35 — Use the System Documentation** *(echo)*

No internet. Answer each using only on-system documentation, writing answers into `/root/docs_answers.txt` (one numbered line each):

1. Which manual **section** documents the `passwd` **file format** (as opposed to the command)?
2. Search all man pages for ones whose description mentions "partition table" — list the command names
3. What `journalctl` option limits output to the current boot? Cite the man page you found it in
4. Name any file under `/usr/share/doc/` that documents `chrony`, giving its full path
5. Using `info`, name the top-level node listing for the `coreutils` documentation
6. Which config file does `man 5 fstab` say is described, and what is the **sixth** field used for?

---

## 📊 Grading Checklist

| #  | Task                                           | Gap-fill | Reboot Test | Done |
| -- | ---------------------------------------------- | :------: | :---------: | :--: |
| 1  | Recover unbootable system (broken fstab)       |    ★    |     ✓     | [ ] |
| 2  | One-shot boot to rescue.target via GRUB        |    ★    |     —     | [ ] |
| 3  | Kernel args via `grubby`                     |    ★    |     ✓     | [ ] |
| 4  | Two nmcli profiles + resolution order          |    ★    |     ✓     | [ ] |
| 5  | Firewalld port forward + masquerade            |    ★    |     ✓     | [ ] |
| 6  | Users w/ custom skel + home relocation         |          |     ✓     | [ ] |
| 7  | sudo Defaults (timeout, logfile, secure_path)  |    ★    |     ✓     | [ ] |
| 8  | ACL mask + default inheritance                 |    ★    |     ✓     | [ ] |
| 9  | systemd drop-in override                       |    ★    |     ✓     | [ ] |
| 10 | Repo w/ GPG + dnf provides/whatprovides/search |    ★    |     ✓     | [ ] |
| 11 | `dnf history` undo / redo                    |    ★    |     —     | [ ] |
| 12 | RPM query uninstalled + rpm2cpio extract       |    ★    |     —     | [ ] |
| 13 | Per-user Flatpak + remote disable/delete guard |    ★    |     ✓     | [ ] |
| 14 | GPT type codes + `sfdisk` dump/backup        |    ★    |     ✓     | [ ] |
| 15 | **Shrink** an ext4 LV                    |    ★    |     ✓     | [ ] |
| 16 | Replace swap + remove original                 |    ★    |     ✓     | [ ] |
| 17 | noexec proof + live remount ro/rw              |    ★    |     ✓     | [ ] |
| 18 | Bind mount in fstab                            |    ★    |     ✓     | [ ] |
| 19 | NFS server + exports diagnostic                |    ★    |     ✓     | [ ] |
| 20 | AutoFS indirect map w/ 45s timeout             |          |     ✓     | [ ] |
| 21 | Diagnose + repair failed service               |    ★    |     ✓     | [ ] |
| 22 | journalctl time/field filtering + vacuum       |    ★    |     ✓     | [ ] |
| 23 | Persistent sysctl drop-in                      |    ★    |     ✓     | [ ] |
| 24 | at + at.allow + /etc/cron.d                    |    ★    |     ✓     | [ ] |
| 25 | Chrony server/client + timezone                |          |     ✓     | [ ] |
| 26 | Script w/ strict mode + exit codes             |    ★    |     —     | [ ] |
| 27 | Text-processing report script                  |    ★    |     —     | [ ] |
| 28 | SELinux context: cp vs mv                      |    ★    |     ✓     | [ ] |
| 29 | **Diagnose** SELinux denials unaided     |    ★    |     ✓     | [ ] |
| 30 | Build/install local policy module              |    ★    |     ✓     | [ ] |
| 31 | I/O redirection (stdout/stderr/tee/heredoc)    |    ★    |     —     | [ ] |
| 32 | grep + regular expressions                     |    ★    |     —     | [ ] |
| 33 | `find` with size/time/owner/perm/-exec       |    ★    |     —     | [ ] |
| 34 | tar + gzip + bzip2, list/extract/exclude       |    ★    |     —     | [ ] |
| 35 | System documentation lookups                   |    ★    |     —     | [ ] |

**Score: ___ / 35**  ·  **Pass: 25 / 35**  ·  ★ = objective or scenario untested by Exams 1 & 2 (**26 of 35**)

---

## ✅ Quick Verification Script

Run on the relevant host **after a reboot**. Checks the objectively-verifiable, persistence-sensitive items only — it is a safety net, not a full grader.

```bash
#!/usr/bin/env bash
# ex3-verify.sh — spot-check Exam 3 persistence. Run with sudo on each host.
pass=0; fail=0
chk() { # chk "label" "command"
  # NOTE: pass=$((pass+1)), not ((pass++)) — the latter returns non-zero on the
  # first increment and would abort the script if anyone adds `set -e`.
  if eval "$2" &>/dev/null; then printf '  \033[32mPASS\033[0m  %s\n' "$1"; pass=$((pass+1))
  else printf '  \033[31mFAIL\033[0m  %s\n' "$1"; fail=$((fail+1)); fi
}

echo "== Host: $(hostname -s) =="

case "$(hostname -s)" in
  *echo*)
    chk "T3  kernel args applied"      "grep -q 'audit=1' /proc/cmdline && ! grep -q ' quiet' /proc/cmdline"
    chk "T4  lab3-static autoconnect"  "nmcli -g connection.autoconnect con show lab3-static | grep -qi yes"
    chk "T4  IPv6 address configured"  "ip -6 addr show | grep -q 'fd10::21'"
    chk "T5  forward port 8888"        "firewall-cmd --list-forward-ports | grep -q 8888"
    chk "T5  masquerade on"            "firewall-cmd --query-masquerade"
    chk "T6  emma uid 3100"            "id -u emma | grep -qx 3100"
    chk "T6  noah home relocated"      "getent passwd noah | grep -q /srv/homes/noah"
    chk "T8  default ACL on share"     "getfacl /srv/shared/data 2>/dev/null | grep -q '^default:user:noah'"
    chk "T9  sshd drop-in present"     "test -f /etc/systemd/system/sshd.service.d/override.conf"
    chk "T9  RestartSec=30"            "systemctl show sshd -p RestartUSec | grep -q 30"
    chk "T10 dvd mounted"              "findmnt /mnt/dvd"
    chk "T10 repos enabled"            "dnf repolist 2>/dev/null | grep -qi appstream"
    chk "T13 Thunderbird per-user"     "test -d /home/emma/.local/share/flatpak/app/org.mozilla.Thunderbird"
    chk "T13 not installed system-wide" "! flatpak --system list --app | grep -q Thunderbird"
    chk "T13 dvd-user remote enabled"  "su - emma -c 'flatpak --user remotes' | grep -q dvd-user"
    chk "T13 delete error captured"    "grep -q 'installed refs' /home/emma/fp_delete_error.txt"
    chk "T14 partition backup saved"   "test -s /root/vdb-parttable.bak"
    chk "T15 lv_shrink is 2G"          "lvs --noheadings -o lv_size vg_ex3/lv_shrink | grep -q '2\\.00g'"
    chk "T15 /mnt/shrink mounted"      "findmnt /mnt/shrink"
    chk "T20 autofs enabled"           "systemctl is-enabled --quiet autofs"
    chk "T21 labdata.service active"   "systemctl is-active --quiet labdata.service"
    chk "T23 ip_forward=1"             "sysctl -n net.ipv4.ip_forward | grep -qx 1"
    chk "T23 swappiness=20"            "sysctl -n vm.swappiness | grep -qx 20"
    chk "T23 pid_max=65536"            "sysctl -n kernel.pid_max | grep -qx 65536"
    chk "T23 drop-in not sysctl.conf"  "ls /etc/sysctl.d/*.conf >/dev/null 2>&1"
    chk "T24 at.allow restricts"       "grep -qx emma /etc/at.allow"
    chk "T24 cron.d job present"       "grep -q emma /etc/cron.d/labreport"
    chk "T29 port 8404 labeled"        "semanage port -l | grep http_port_t | grep -q 8404"
    chk "T29 intranet fcontext"        "ls -Zd /srv/intranet | grep -q httpd_sys_content_t"
    chk "T29 httpd serving"            "curl -sf http://localhost:8404/ | grep -q 'Echo Intranet OK'"
    chk "T30 labhttpd module loaded"   "semodule -l | grep -qx labhttpd"
    ;;
  *foxtrot*)
    chk "T1  boots clean / fstab sane" "mount -a"
    chk "T4  static IPv4 .22"          "ip -4 addr show | grep -q '172.16.40.22'"
    chk "T4  IPv6 address configured"  "ip -6 addr show | grep -q 'fd10::22'"
    chk "T16 EX3SWAP active"           "swapon --show=LABEL --noheadings | grep -q EX3SWAP"
    chk "T16 priority 5"               "swapon --show=PRIO --noheadings | grep -q 5"
    chk "T16 original swap gone"       "test \$(swapon --show --noheadings | wc -l) -eq 1"
    chk "T17 /data/vault noexec"       "findmnt -no OPTIONS /data/vault | grep -q noexec"
    chk "T18 bind mount active"        "findmnt /opt/app/data | grep -q srv/appdata"
    chk "T19 nfs-server running"       "systemctl is-active --quiet nfs-server"
    chk "T19 export present"           "exportfs -v | grep -q /export/team"
    chk "T25 chrony serving subnet"    "grep -qE '^allow +172\\.16\\.40\\.0/24' /etc/chrony.conf"
    ;;
esac

echo "== $pass passed, $fail failed =="
```

---

---

# 🔑 ANSWER KEY

> **Stop.** Do not read this during a timed run. Score yourself from the checklist first, then come back here for the tasks you missed.

---

### Section 1 — System Recovery & Boot Management

**T1 — Recover an unbootable system**

The root password is unknown, so `emergency.target`'s `sulogin` prompt is a dead end. Break in below systemd:

```bash
# At GRUB: press 'e', find the linux line, change ro→rw, append init=/bin/bash, Ctrl-X
mount -o remount,rw /          # if not already rw
vi /etc/fstab                  # delete (or comment) the bogus UUID line
passwd root                    # set Ex3Recovery!
touch /.autorelabel            # SELinux relabel — you edited files without policy loaded
exec /sbin/reboot -f           # or: sync; exec /sbin/init
```

The failing line is the `UUID=deadbeef-...` entry: a nonexistent device with no `nofail`, so `local-fs.target` fails and boot stops. Adding `nofail` is the alternative fix if the mount is meant to stay defined.

**T2 — One-shot boot to rescue.target**

```bash
# At GRUB: 'e', append to the linux line, then Ctrl-X:
systemd.unit=rescue.target
# In the rescue shell:
systemctl get-default > /root/target_check.txt   # still shows multi-user.target
reboot
```

A kernel argument applies to that boot only — `systemctl set-default` is what would make it permanent, and you deliberately did not run it.

**T3 — grubby**

```bash
grubby --info=ALL
grubby --default-kernel
sudo grubby --update-kernel=ALL --args="audit=1 transparent_hugepage=never"
sudo grubby --update-kernel=ALL --remove-args="rhgb quiet"
sudo reboot
cat /proc/cmdline | sudo tee /root/cmdline.txt
```

---

### Section 2 — Networking & Hostname

**T4 — Two profiles**

```bash
nmcli device status                         # find the device name, e.g. enp1s0
nmcli con show                              # find the existing profile name

# 1. Primary profile: rename the existing one to lab3-static, then set one property per command
sudo nmcli con mod "<old profile>" connection.id lab3-static
# IPv4: set the address BEFORE method=manual (manual with no address is rejected)
sudo nmcli con mod lab3-static ipv4.addresses 172.16.40.21/24
sudo nmcli con mod lab3-static ipv4.gateway 172.16.40.1
sudo nmcli con mod lab3-static ipv4.dns "172.16.40.1 1.1.1.1"
sudo nmcli con mod lab3-static ipv4.method manual
# IPv6: same order
sudo nmcli con mod lab3-static ipv6.addresses fd10::21/64
sudo nmcli con mod lab3-static ipv6.method manual
sudo nmcli con mod lab3-static connection.autoconnect yes
sudo nmcli con up lab3-static               # changes don't apply until re-activated

# 2. Second profile: this one has to be NEW, so 'add' a bare profile, then configure it
sudo nmcli con add type ethernet ifname enp1s0 con-name lab3-dhcp
sudo nmcli con mod lab3-dhcp ipv4.method auto
sudo nmcli con mod lab3-dhcp ipv6.method auto
sudo nmcli con mod lab3-dhcp connection.autoconnect no

nmcli -g ipv4.method,ipv4.addresses,connection.autoconnect con show lab3-static
nmcli -g ipv4.method,connection.autoconnect con show lab3-dhcp

# 4. On foxtrot: same primary profile with foxtrot's values (no lab3-dhcp there)
sudo nmcli con mod "<old profile>" connection.id lab3-static
sudo nmcli con mod lab3-static ipv4.addresses 172.16.40.22/24
sudo nmcli con mod lab3-static ipv4.gateway 172.16.40.1
sudo nmcli con mod lab3-static ipv4.dns "172.16.40.1 1.1.1.1"
sudo nmcli con mod lab3-static ipv4.method manual
sudo nmcli con mod lab3-static ipv6.addresses fd10::22/64
sudo nmcli con mod lab3-static ipv6.method manual
sudo nmcli con mod lab3-static connection.autoconnect yes
sudo nmcli con up lab3-static
sudo hostnamectl set-hostname foxtrot.ex200.net
printf '172.16.40.21 echo.ex200.net echo\n172.16.40.22 foxtrot.ex200.net foxtrot\n' \
  | sudo tee -a /etc/hosts

# Back on echo
ip -4 addr show enp1s0
ip -6 addr show enp1s0
ping6 -c2 fd10::22                          # reach foxtrot over IPv6

sudo nmcli con up lab3-dhcp        # switch
sudo nmcli con up lab3-static      # switch back
sudo hostnamectl set-hostname echo.ex200.net

printf '172.16.40.21 echo.ex200.net echo\n172.16.40.22 foxtrot.ex200.net foxtrot\n' \
  | sudo tee -a /etc/hosts

sudo tee /root/resolution.txt > /dev/null <<'EOF'
/etc/nsswitch.conf controls lookup order.
The applicable line is:  hosts: files dns myhostname
"files" = /etc/hosts is consulted before DNS.
EOF
ping -c2 foxtrot
```

Bringing one profile up on a shared interface automatically brings the other down — only one connection can be active per device.

- **`nmcli con add` makes the new profile active right away.** A bare `add` defaults to `autoconnect yes` and may take over `enp1s0` before you set `autoconnect no`. If your static address disappears, run `sudo nmcli con up lab3-static`.
- **Order matters.** `ipv4.method manual` fails with *"ipv4.addresses: this property cannot be empty"* if no address is set yet. Set the address first.
- **Use Tab completion.** `nmcli con mod lab3-static ipv4.<Tab><Tab>` lists every property. `man nmcli-examples` has ready-made static-IP examples.

> **Other ways to do this on RHEL 10.** All of these persist, because they all write NetworkManager keyfiles:
>
> | Tool                                                | How                                                                                                                                           | Exam notes                                                                                                                                                                         |
> | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> | **`nmtui`**                                 | A text menu: *Edit a connection* → fill in the fields → *Activate a connection*. It can also add a second profile and set the hostname. | **Often the fastest and least typo-prone choice under time pressure.** Changing the "Profile name" field renames the profile. Reactivate it afterwards to apply the changes. |
> | **`nmcli con edit lab3-static`**            | An interactive shell: `set ipv4.addresses 172.16.40.21/24`, `set ipv4.method manual`, `print`, `save`, `quit`.                      | Tab completion works, and `describe <property>` gives help on it.                                                                                                                |
> | **`nmcli con add ...` with all properties** | Creates and configures a profile in one long command.                                                                                         | Same result, but long lines invite typos.                                                                                                                                          |
> | **Edit the keyfile directly**                 | Edit `/etc/NetworkManager/system-connections/<name>.nmconnection`, then run `nmcli con reload` and `nmcli con up <name>`.               | No syntax checking. The file must be mode `600`, owned by root, or NetworkManager ignores it.                                                                                    |
> | **Cockpit / GNOME Settings**                  | The web console (`https://host:9090`, needs `cockpit.socket`) or the GUI Network panel.                                                   | Usually not worth the setup time on the exam.                                                                                                                                      |
>
> **Gone or not persistent in RHEL 10:** `ifcfg-*` files and `ifup`/`ifdown` (`network-scripts`) have been removed. `ip addr add` and `ip route add` are lost at reboot. NetworkManager overwrites hand edits to `/etc/resolv.conf`.
>
> **Hostname:** `hostnamectl set-hostname` (or `nmcli general hostname`, or `nmtui`).
>
> **After using any of these, verify** with `nmcli -g ipv4.addresses,ipv4.method con show lab3-static` and `ip -br addr`.

**T5 — Port forwarding**

```bash
sudo dnf install -y httpd
echo "echo web" | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-forward-port=port=8888:proto=tcp:toport=80
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

# From foxtrot:
curl http://echo.ex200.net:8888
```

Masquerade is required when forwarding to a *different* host (`:toaddr=`); for a same-host forward it is harmless but the task asks for it explicitly. Forward ports appear under `forward-ports:` in `--list-all`.

---

### Section 3 — Users, Groups & Permissions

**T6 — Skeleton and home relocation**

```bash
echo "Welcome to the EX200 lab" | sudo tee /etc/skel/lab_welcome.txt
sudo mkdir -p /etc/skel/projects

sudo groupadd -g 7000 research
sudo useradd -u 3100 -g research emma
sudo useradd -u 3101 -g research noah
ls -a /home/emma /home/noah          # skeleton copied at creation time

sudo useradd -u 3102 -d /opt/oscar -m oscar
ls -a /opt/oscar

sudo mkdir -p /srv/homes             # usermod -m does not create parent directories
sudo usermod -d /srv/homes/noah -m noah
getent passwd noah
sudo semanage fcontext -a -e /home /srv/homes   # label /srv/homes like /home, or restorecon sets var_t
sudo restorecon -Rv /srv/homes
ls -Zd /srv/homes/noah               # user_home_dir_t
```

`-m` with `-d` **moves** the existing contents. Skeleton files are copied only at creation — editing `/etc/skel` later does not retroactively update existing users.

**T7 — sudo Defaults**

```bash
sudo visudo -f /etc/sudoers.d/lab3_defaults
```

```
Defaults:%research    timestamp_timeout=0
Defaults              logfile="/var/log/sudo_lab.log"
Defaults              secure_path="/usr/local/lab/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

%research   ALL=(ALL) ALL
```

```bash
sudo visudo -cf /etc/sudoers.d/lab3_defaults
sudo -l -U emma
```

Editing with `visudo -f` is the safe path — it syntax-checks before saving. `Defaults:%group` scopes a default to a group; `timestamp_timeout=0` forces a password on every invocation.

**T8 — ACL mask**

```bash
sudo mkdir -p /srv/shared/data
sudo chown emma:research /srv/shared/data
sudo chmod 2770 /srv/shared/data

sudo setfacl -m u:noah:rwx -m g:wheel:r-x /srv/shared/data
sudo setfacl -d -m u:noah:rwx -d -m g:wheel:r-x /srv/shared/data

sudo setfacl -m m::r-x /srv/shared/data
getfacl /srv/shared/data > /root/acl_effective.txt
echo "noah effective r-x: the r-x mask removes write from the rwx entry" >> /root/acl_effective.txt
```

`getfacl` now shows `user:noah:rwx  #effective:r-x`. The mask is the **ceiling** on every named user, named group, and the owning group — effective permission is the ACL entry ANDed with the mask, so `noah`'s write bit is masked off without his entry changing.

```bash
sudo -u emma touch /srv/shared/data/test.txt
getfacl /srv/shared/data/test.txt      # inherited from the default ACL
sudo setfacl -m m::rwx /srv/shared/data
getfacl /srv/shared/data               # noah effective rwx again
```

---

### Section 4 — SSH & Remote Access

**T9 — Drop-in override**

```bash
sudo systemctl edit sshd.service
```

Creates `/etc/systemd/system/sshd.service.d/override.conf`:

```ini
[Unit]
Description=SSH Daemon (lab-tuned)

[Service]
Restart=on-failure
RestartSec=30
```

```bash
sudo systemctl daemon-reload
systemctl show sshd.service -p Restart -p RestartUSec -p Description > /root/sshd_override.txt
echo "# To discard all overrides: systemctl revert sshd.service" >> /root/sshd_override.txt
systemctl cat sshd.service      # shows vendor unit + drop-in and their paths
```

> Gotcha worth knowing: overriding a **list-valued** directive like `ExecStart=` requires clearing it first with an empty `ExecStart=` line, then setting the new value. Scalar directives like `Restart=` simply replace.

---

### Section 5 — Software Management

**T10 — Repos and queries**

```bash
sudo mkdir -p /mnt/dvd
echo '/dev/sr0  /mnt/dvd  iso9660  ro,nofail  0 0' | sudo tee -a /etc/fstab
sudo mount -a

sudo rpm --import /mnt/dvd/RPM-GPG-KEY-redhat-release

sudo tee /etc/yum.repos.d/lab3.repo >/dev/null <<'EOF'
[BaseOS]
name=RHEL 10 BaseOS (DVD)
baseurl=file:///mnt/dvd/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///mnt/dvd/RPM-GPG-KEY-redhat-release

[AppStream]
name=RHEL 10 AppStream (DVD)
baseurl=file:///mnt/dvd/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///mnt/dvd/RPM-GPG-KEY-redhat-release
EOF

dnf repolist
dnf provides /usr/sbin/semanage  > /root/q1.txt   # policycoreutils-python-utils
rpm -qf /etc/chrony.conf         > /root/q2.txt   # chrony
rpm -ql chrony                   > /root/q3.txt
dnf search "network manager"     > /root/q4.txt
```

`nofail` is what keeps a missing disc from dropping the machine to emergency mode — exactly the Task 1 failure mode. `dnf provides` searches repo metadata (works for uninstalled packages); `rpm -qf` only answers for files already on disk.

**Foxtrot needs the repo too.** The task only names echo, but foxtrot has no other package source and Task 19 needs `nfs-utils`. The DVD is attached to foxtrot as `/dev/sr0`. On foxtrot:

```bash
sudo mkdir -p /mnt/dvd
echo '/dev/sr0  /mnt/dvd  iso9660  ro,nofail  0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /mnt/dvd
sudo rpm --import /mnt/dvd/RPM-GPG-KEY-redhat-release
```

Then, from echo:

```bash
scp /etc/yum.repos.d/lab3.repo foxtrot:/tmp/
ssh -t foxtrot 'sudo mv /tmp/lab3.repo /etc/yum.repos.d/ && sudo restorecon -v /etc/yum.repos.d/lab3.repo && dnf repolist'
```

`mv` keeps the `/tmp` SELinux label, hence the `restorecon` (see Task 28). Or just recreate the file on foxtrot with the same heredoc.

**T11 — History rollback**

```bash
sudo dnf install -y tmux
dnf history list | head
# note the ID of the tmux install, e.g. 14
echo 14 > /root/history_id.txt
dnf history info 14
sudo dnf history undo 14 -y
rpm -q tmux                       # not installed
sudo dnf history redo 14 -y
rpm -q tmux
```

`undo` reverses a transaction (removing what it installed); `redo` re-applies it; `rollback <id>` reverts everything *after* that point.

**T12 — RPM operations**

```bash
sudo dnf download --destdir /root/rpms zsh
cd /root/rpms
rpm -qlp zsh-*.rpm      > /root/rpm1.txt      # -p = query the package FILE
rpm -q --scripts -p zsh-*.rpm > /root/rpm2.txt

mkdir -p /root/extracted && cd /root/extracted
rpm2cpio /root/rpms/zsh-*.rpm | cpio -idmv './usr/share/man/man1/zsh.1*'

rpm -K /root/rpms/zsh-*.rpm       # signature check
sudo rpm -ivh /root/rpms/zsh-*.rpm
rpm -V zsh                        # silence = unmodified
```

`-p` makes any `rpm -q` operate on an uninstalled `.rpm` file. `rpm2cpio | cpio -idmv` extracts without installing; `rpm2archive` is the newer equivalent.

**T13 — Per-user Flatpak, remote disable and delete guard**

```bash
# as root
sudo dnf install -y flatpak
flatpak --system remotes            # empty: leave it that way
```

```bash
# as emma (su - emma), no sudo anywhere
flatpak --user remote-add --if-not-exists --no-gpg-verify dvd-user oci+http://127.0.0.1:1
flatpak --user install -y --sideload-repo=oci:/mnt/dvd/Flatpaks dvd-user org.mozilla.Thunderbird

flatpak --user info --show-location org.mozilla.Thunderbird > ~/fp_location.txt
flatpak --user list --runtime > ~/fp_runtimes.txt

flatpak --user remote-modify --disable dvd-user
flatpak --user remotes                                     # dvd-user is gone from this list
flatpak --user remotes --show-disabled -d > ~/fp_disabled.txt

echo n | flatpak --user remote-delete dvd-user 2> ~/fp_delete_error.txt
cat ~/fp_delete_error.txt   # error: Can't remove remote 'dvd-user' with installed refs

flatpak --user remote-modify --enable dvd-user
```

```bash
# as root
flatpak --system list --app > /root/fp_system.txt         # no Thunderbird
```

- **Installation scope:** `--user` writes to `~/.local/share/flatpak/` and needs no privileges.
  `--system` (the default when run as root) writes to `/var/lib/flatpak/`. The location file
  should show a path under `/home/emma/.local/share/flatpak/app/org.mozilla.Thunderbird/`.
- **Runtime:** `com.redhat.Platform` lands in emma's installation as well, because the system
  installation has no copy to share.
- **Why the dummy remote URL:** the remote only gives flatpak a name to install from.
  `--sideload-repo=oci:/mnt/dvd/Flatpaks` supplies the images. Exam 1 T15 explains why
  `flatpak install oci:...` fails on the DVD's untagged images.
- **Disabled vs deleted:** a disabled remote stays in the config but is hidden from
  `flatpak remotes` until you add `--show-disabled`.
- **Delete guard:** `remote-delete` refuses while refs installed from that remote remain.
  It offers to remove them, `echo n` declines, and `--force` would orphan them.
- **Undo:** `flatpak --user uninstall --all`, then `remote-delete`.

---

### Section 6 — Storage — Partitions, LVM & Swap

**T14 — fdisk, type codes, and a table backup**

```bash
sudo fdisk /dev/vdb
# g          → new empty GPT label
# n          → part 1, default first sector, +3G      (type defaults to Linux filesystem)
# n          → part 2, default first sector, +2G
# t          → change type; select partition 2
#   L        → list type codes, find "Linux LVM"
#   31       → Linux LVM  (see caveat below)
# p          → print to confirm
# w          → write and exit

sudo partprobe /dev/vdb
lsblk /dev/vdb
sudo fdisk -l /dev/vdb
```

Capture the layout with type GUIDs and PARTUUIDs, and take a restorable backup:

```bash
# sfdisk's dump format shows type= (GUID) and uuid= (PARTUUID) per partition
sudo sfdisk -d /dev/vdb | sudo tee /root/gpt_layout.txt
sudo lsblk -o NAME,SIZE,PARTTYPENAME,PARTUUID /dev/vdb | sudo tee -a /root/gpt_layout.txt

# Restorable backup of the partition table
sudo sfdisk -d /dev/vdb | sudo tee /root/vdb-parttable.bak
echo '# Restore with: sudo sfdisk /dev/vdb < /root/vdb-parttable.bak' \
  | sudo tee -a /root/gpt_layout.txt
```

> **Type codes are version-dependent.** In current util-linux, GPT shortcuts are `20` = Linux filesystem, `19` = Linux swap, `31` = Linux LVM — but these numbers have changed between releases, so **press `L` and read the list** rather than memorizing them. `fdisk` also accepts the full type GUID directly (Linux LVM is `E6D6D379-F507-44C2-A23C-238F2A3DF928`), which never changes.
>
> **Why `fdisk` and not `gdisk`:** `fdisk` is part of `util-linux` and is present on every minimal install. `gdisk` ships in a separate package you would have to install first — a dependency you do not want to discover mid-exam on an offline system. `fdisk` has handled GPT natively for years, so there is nothing `gdisk` gives you here that you need.

**T15 — Shrink an ext4 LV**

```bash
sudo pvcreate /dev/vdb2 /dev/vdc
sudo vgcreate -s 8M vg_ex3 /dev/vdb2 /dev/vdc
sudo lvcreate -L 4G -n lv_shrink vg_ex3
sudo mkfs.ext4 /dev/vg_ex3/lv_shrink
sudo mkdir -p /mnt/shrink
echo "UUID=$(sudo blkid -s UUID -o value /dev/vg_ex3/lv_shrink) /mnt/shrink ext4 defaults 0 0" \
  | sudo tee -a /etc/fstab
sudo mount -a

sudo dd if=/dev/urandom of=/mnt/shrink/testfile bs=1M count=50
sudo sha256sum /mnt/shrink/testfile | sudo tee /root/checksum_before.txt

# --- the shrink ---
sudo umount /mnt/shrink                       # ext4 CANNOT shrink while mounted
sudo e2fsck -f /dev/vg_ex3/lv_shrink          # check for a clean file system
sudo lvreduce -L 2G -r /dev/vg_ex3/lv_shrink  # -r drives resize2fs via fsadm
sudo mount -a

sudo sha256sum -c /root/checksum_before.txt
lvs vg_ex3

cat > /root/shrink_notes.txt <<'EOF'
XFS cannot be shrunk at all - the filesystem supports online growth only.
Reducing an XFS-backed LV would destroy the filesystem, so the only route
is backup, lvreduce, mkfs.xfs, restore.
EOF
```

**Reading `e2fsck -f`:** `-f` forces a full check even when the filesystem is marked clean. A clean run prints Pass 1–5 and a summary line (`/dev/vg_ex3/lv_shrink: 12/262144 files ...`) with no prompts, and `echo $?` returns `0`. A `Fix<y>?` prompt means the filesystem is damaged; answer `y` (or rerun with `-y`) until it comes back clean before shrinking. `resize2fs` refuses to shrink an unchecked filesystem (`Please run 'e2fsck -f ...' first`). `lvreduce -r` runs the check itself via fsadm, so the manual step is a safety habit, not a requirement.

Always shrink the **filesystem before** the volume. `-r` does both in the right order; doing `lvreduce` alone on a full-size filesystem silently truncates it.

**T16 — Replace swap**

```bash
swapon --show > /root/swap_before.txt
free -h >> /root/swap_before.txt

sudo fdisk /dev/vdb     # g → n → Enter → Enter → +1G → t → L → 19 (Linux swap) → w
                        # skip g and fdisk silently makes a dos (MBR) label instead of GPT
sudo partprobe /dev/vdb
sudo mkswap -L EX3SWAP /dev/vdb1
echo 'LABEL=EX3SWAP none swap defaults,pri=5 0 0' | sudo tee -a /etc/fstab
sudo swapon -a
swapon --show                            # NAME, LABEL, PRIO 5

# --- Remove the original (LVM) swap ---
sudo cp /etc/fstab /etc/fstab.bak        # ALWAYS, before touching fstab
sudo swapoff /dev/mapper/rhel-swap
sudo vi /etc/fstab                       # delete the old swap line by hand
```

  Edit `/etc/fstab` **by hand**. A scripted delete is where this task bites people — the LABEL line you just added also contains the word `swap`, so a naive `sed '/swap/d'` removes both and you lose the work. If you insist on scripting it, guard the new entry and diff before rebooting:

```bash
sudo sed -i '/[[:space:]]swap[[:space:]]/{/EX3SWAP/!d}' /etc/fstab
diff /etc/fstab.bak /etc/fstab           # confirm EXACTLY one line went away
```

```bash
sudo lvremove -y /dev/rhel/swap          # optional: reclaim the extents
# If you remove the LV, ALSO drop it from the kernel command line, or dracut
# stalls at boot: "Failed to find logical volume "rhel/swap"".
# resume= may be resume=UUID=<old swap UUID> or resume=/dev/mapper/rhel-swap; pass it exactly.
RESUME=$(sudo grubby --info=DEFAULT | grep -o 'resume=[^ "]*')
echo "$RESUME"
sudo grubby --update-kernel=ALL --remove-args="$RESUME rd.lvm.lv=rhel/swap"
sudo grubby --info=DEFAULT | grep args   # confirm both are gone
grep CMDLINE /etc/default/grub           # future kernels: remove them here too if present
sudo mount -a && sudo swapon -a          # PROVE fstab is valid before rebooting
sudo reboot

swapon --show > /root/swap_after.txt
```

`mount -a` before you reboot is the habit worth building — a bad fstab edit here is precisely the Task 1 failure, and you already know how expensive that recovery is. Removing the swap *entry* is what makes it permanent; `swapoff` alone reverts at boot. Deleting the LV goes one step further: the installer put `rd.lvm.lv=rhel/swap` and a `resume=` argument (`resume=UUID=<swap UUID>` or `resume=/dev/mapper/rhel-swap`) on the kernel command line, and `mount -a` won't catch those. Leave `rd.lvm.lv` in and dracut logs `Failed to find logical volume "rhel/swap"`. Leave `resume=` in and boot hangs on `Job dev-disk-by\x2duuid-... (no limit)`, waiting forever for a device that no longer exists. To recover at GRUB, press `e`, delete both arguments, and boot with `Ctrl+x`. Then make the removal permanent with `grubby`. Either skip the `lvremove`, or run the `grubby --remove-args` step with it.

---

### Section 7 — File Systems & NFS

**T17 — Mount options and remount**

```bash
sudo fdisk /dev/vdb                      # GPT: n → Enter → Enter → +2G → w
                                         # MBR (dos): n → p → Enter → Enter → +2G → w
                                         # (MBR asks primary/extended and number first;
                                         #  +2G typed at the wrong prompt = "Value out of range")
sudo partprobe /dev/vdb
sudo mkfs.xfs /dev/vdb2
sudo mkdir -p /data/vault
echo "UUID=$(sudo blkid -s UUID -o value /dev/vdb2) /data/vault xfs defaults,noexec,nosuid,nodev 0 0" \
  | sudo tee -a /etc/fstab
sudo mount -a

sudo cp /bin/ls /data/vault/
/data/vault/ls 2> /root/noexec_proof.txt     # "Permission denied"

sudo mount -o remount,ro /data/vault
sudo touch /data/vault/x 2>> /root/noexec_proof.txt   # "Read-only file system"
sudo mount -o remount,rw /data/vault
findmnt /data/vault > /root/mount_opts.txt
```

`mount -o remount` changes options on a live mount without unmounting — useful when a filesystem is busy.

**T18 — Bind mount**

```bash
sudo mkdir -p /srv/appdata /opt/app/data
echo "bind payload" | sudo tee /srv/appdata/payload.txt
echo '/srv/appdata  /opt/app/data  none  bind  0 0' | sudo tee -a /etc/fstab
sudo mount -a
ls /opt/app/data/payload.txt
findmnt /opt/app/data
sudo reboot
```

Filesystem type is `none` and the option is `bind`. `mount --bind /srv/appdata /opt/app/data` is the ad-hoc equivalent.

**T19 — NFS server with a diagnostic**

```bash
sudo dnf install -y nfs-utils        # needs foxtrot's repo (T10 foxtrot note)
sudo mkdir -p /export/team
sudo chown nobody:nobody /export/team
sudo chmod 2775 /export/team

echo '/export/team 172.16.40.0/24(rw,sync,no_subtree_check)' | sudo tee -a /etc/exports
sudo systemctl enable --now nfs-server
sudo firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind}
sudo firewall-cmd --reload
sudo exportfs -rav
sudo exportfs -v
```

Now the diagnostic step — introduce the space:

```bash
# WRONG:  /export/team 172.16.40.0/24 (rw,sync,no_subtree_check)
sudo exportfs -rav
sudo exportfs -v > /root/exports_typo.txt
```

With a space, `172.16.40.0/24` becomes a client with **default** options (`ro,root_squash`) and the parenthesised list becomes a *second* client entry matching everything — so the share silently goes read-only for the intended clients and world-readable. Remove the space and re-export.

**T20 — AutoFS indirect map**

```bash
# echo
sudo dnf install -y autofs nfs-utils     # nfs-utils provides mount.nfs; without it access fails silently
echo '/shares  /etc/auto.team  --timeout=45' | sudo tee /etc/auto.master.d/team.autofs
echo 'team  -rw  foxtrot.ex200.net:/export/team' | sudo tee /etc/auto.team
sudo systemctl enable --now autofs

ls /shares/team            # access triggers the mount
findmnt /shares/team       # nfs foxtrot.ex200.net:/export/team
sleep 60 && findmnt /shares/team || echo "unmounted"
```

In an indirect map, the master map holds the **parent** directory and the map file holds the **key**, so `/shares` plus key `team` gives `/shares/team`. There's no `mkdir`, because autofs creates `/shares`, and `/shares/team` appears only when something accesses it (`ls /shares` looks empty until then). Avoid `/net` as a parent: RHEL's `/etc/auto.master` already uses it for `/net  -hosts`, which mounts a host's exports at `/net/<host>/<export path>`.

---

### Section 8 — System Services, Logging & Time

**T21 — Failed service**

```bash
systemctl --failed    # lists every failed unit
systemctl status labdata.service | sudo tee /root/labdata_diag.txt
sudo journalctl -xeu labdata.service | sudo tee -a /root/labdata_diag.txt
# status=203/EXEC only says the ExecStart binary could not run. Find which binary, then why:
systemctl cat labdata.service | sudo tee -a /root/labdata_diag.txt        # ExecStart=/usr/local/sbin/labdata-collect --daemon
ls -l /usr/local/sbin/labdata-collect 2>&1 | sudo tee -a /root/labdata_diag.txt
# Reason: "No such file or directory", so the missing dependency is the binary itself

sudo tee /usr/local/sbin/labdata-collect >/dev/null <<'EOF'
#!/bin/bash
while true; do
    date >> /var/log/labdata.log
    sleep 60
done
EOF
sudo chmod +x /usr/local/sbin/labdata-collect
sudo restorecon -v /usr/local/sbin/labdata-collect
sudo systemctl daemon-reload
sudo systemctl enable --now labdata.service
systemctl is-active labdata.service
```

The unit passes `--daemon`; the script ignores unknown arguments, which is fine. `203/EXEC` always means "the binary named in ExecStart could not be executed" — missing, not executable, or bad interpreter.

**T22 — journalctl filtering**

```bash
journalctl -b -u sshd                                   > /root/j1.txt
journalctl --since "09:00" --until "12:00"              > /root/j2.txt
journalctl --since yesterday -p err                     > /root/j3.txt
journalctl _COMM=sudo                                   > /root/j4.txt
journalctl --disk-usage                                 > /root/j5.txt

sudo journalctl --vacuum-size=200M
# RHEL 10: no /etc/systemd/journald.conf by default - use a drop-in
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=200M\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
# Restore standard /etc permissions in case a restrictive umask is in effect
# (sudo combines your umask with its 0022 default, so 007/027 -> 750/640)
sudo chmod 755 /etc/systemd/journald.conf.d
sudo chmod 644 /etc/systemd/journald.conf.d/size.conf
sudo systemctl restart systemd-journald
```

`-u` matches the systemd unit; `_COMM=` matches the process name regardless of unit — different tools for different questions. Time strings accept `yesterday`, `-1h`, and `"YYYY-MM-DD HH:MM:SS"`.

**T23 — Persistent sysctl**

```bash
sudo tee /etc/sysctl.d/99-lab3.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
vm.swappiness = 20
kernel.pid_max = 65536
EOF

sudo sysctl -p /etc/sysctl.d/99-lab3.conf     # or: sudo sysctl --system
sysctl net.ipv4.ip_forward vm.swappiness kernel.pid_max > /root/sysctl_verify.txt
sudo reboot
```

`sysctl --system` reloads every file in the drop-in directories in order; `-p <file>` loads just one. Files in `/etc/sysctl.d/` are read in lexical order, which is why the `99-` prefix wins.

**T24 — at, at.allow, cron.d**

```bash
sudo systemctl enable --now atd
echo 'echo "at job ran" >> /var/log/at3.log' | at now + 10 minutes
atq
at -c <jobnum> > /root/at_job.txt
atrm <jobnum>
atq                                        # empty

echo emma | sudo tee /etc/at.allow         # allow-list: only emma (plus root)
sudo chmod 600 /etc/at.allow

sudo tee /usr/local/bin/labreport.sh >/dev/null <<'EOF'
#!/bin/bash
date >> /tmp/labreport.log
EOF
sudo chmod 755 /usr/local/bin/labreport.sh   # emma must be able to execute it

sudo tee /etc/cron.d/labreport >/dev/null <<'EOF'
45 5 * * 1,4 emma /usr/local/bin/labreport.sh
EOF

cat > /root/crond_note.txt <<'EOF'
A /etc/cron.d file has FIVE time fields, then a USER field, then the command:
  min hr dom mon dow  USER  command
A user crontab (crontab -e) has no user field - it always runs as its owner.
EOF
```

If `/etc/at.allow` exists, only users listed in it may use `at` and `/etc/at.deny` is ignored entirely. `cron.allow`/`cron.deny` work the same way for cron.

**T25 — Chrony**

```bash
# foxtrot (server) - keep its existing pool line; it syncs upstream and serves the subnet
echo 'allow 172.16.40.0/24' | sudo tee -a /etc/chrony.conf
echo 'local stratum 10'     | sudo tee -a /etc/chrony.conf
sudo systemctl enable --now chronyd && sudo systemctl restart chronyd
sudo firewall-cmd --permanent --add-service=ntp && sudo firewall-cmd --reload

# echo (client)
sudo sed -i 's/^pool /#pool /; s/^server /#server /' /etc/chrony.conf
echo 'server foxtrot.ex200.net iburst' | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd
chronyc sources -v                      # foxtrot marked ^* once selected

sudo timedatectl set-local-rtc 0
sudo timedatectl set-timezone America/Denver
timedatectl > /root/time_status.txt
```

Foxtrot keeps its `pool` line, because a server that syncs upstream hands out more accurate time. `local stratum 10` is only a fallback. It lets foxtrot keep serving its own clock when no upstream source is reachable, as in an offline lab or on the exam network. While the pool is reachable, chrony prefers it. Only `echo` has its `pool`/`server` lines commented out, because the task says to use **only** foxtrot.

---

### Section 9 — Shell Scripting

**T26 — diskwatch.sh**

```bash
sudo tee /usr/local/bin/diskwatch.sh >/dev/null <<'EOF'
#!/bin/bash
set -euo pipefail

usage() { echo "Usage: $0 <mountpoint>" >&2; exit 2; }

[ "$#" -eq 1 ] || usage
target="$1"

if [ ! -d "$target" ]; then
    echo "No such directory: $target" >&2
    exit 4
fi

if ! findmnt -n "$target" >/dev/null 2>&1; then
    echo "Not mounted: $target" >&2
    exit 3
fi

pct=$(df --output=pcent "$target" | tail -1 | tr -d ' %')

if test "$pct" -ge 80; then
    echo "CRITICAL: $target at ${pct}%"
    exit 1
fi

echo "OK: $target at ${pct}%"
exit 0
EOF
sudo chmod 755 /usr/local/bin/diskwatch.sh

# Full path: sudo -i's secure_path omits /usr/local/bin on RHEL
D=/usr/local/bin/diskwatch.sh
{
  $D            ; echo "no-arg exit: $?"      # 2
  $D /nope      ; echo "no-dir exit: $?"      # 4
  $D /srv       ; echo "not-mounted exit: $?" # 3 (a directory, but not a mount point)
  $D /          ; echo "root exit: $?"        # 0 or 1
  $D /boot      ; echo "boot exit: $?"        # 0 or 1
} > /root/diskwatch_tests.txt 2>&1
```

To force the CRITICAL path, fill a small mount, for example `fallocate -l 900M /mnt/shrink/fill`, run `$D /mnt/shrink`, and then delete the file.

**`[ ]` / `test` traps.** `[` is a command (the same as `test`), and `]` is its last argument. So:

- Spaces are mandatory: `[ "$#" -eq 1 ]`. `["$#" -eq 1]` fails with `command not found`.
- Quote variables: `[ -d $target ]` with an empty `$target` becomes `[ -d ]`, which is *true*. `[ -d "$target" ]` is correct.
- `-eq -ne -lt -le -gt -ge` compare numbers. `=` and `!=` compare strings. `[ "$pct" > 80 ]` doesn't compare at all: it redirects output to a file named `80`.
- `-z "$v"` is true when the string is empty, and `-n "$v"` when it is non-empty. File tests are `-e` (exists), `-f` (regular file), `-d` (directory), `-r`/`-w`/`-x` (permissions).
- Combine tests with `[ a ] && [ b ]`, not `-a`/`-o` inside one bracket (deprecated and ambiguous).

With `set -e` a non-zero command aborts the script, so the `if ! findmnt` guard must wrap the test — a bare `findmnt` would kill the script before your custom exit code ran.

**T27 — userreport.sh**

```bash
sudo tee /usr/local/bin/userreport.sh >/dev/null <<'EOF'
#!/bin/bash
OUT=/var/log/userreport.txt

{
  echo "=== User Report: $(date) ==="

  echo -n "Accounts with valid login shells: "
  grep -vcE '(/sbin/nologin|/bin/false)$' /etc/passwd

  echo "Top 5 UIDs:"
  sort -t: -k3 -n -r /etc/passwd | head -5 | cut -d: -f1,3

  echo "Groups with no members:"
  awk -F: '$4 == "" {print $1}' /etc/group

  echo -n "Locked accounts: "
  passwd -Sa 2>/dev/null | awk '$2 == "L"' | wc -l
} > "$OUT"
EOF
sudo chmod +x /usr/local/bin/userreport.sh
sudo /usr/local/bin/userreport.sh
cat /var/log/userreport.txt
```

Note the "no members" check reads field 4 of `/etc/group` — users whose *primary* group it is are not listed there, which is the expected behavior for this report.

---

### Section 10 — SELinux

**T28 — cp vs mv contexts**

```bash
echo "Context Test" > /root/site_index.html
cp /root/site_index.html /root/site_index2.html
cp /root/site_index.html /root/site_index3.html

ls -Z /root/site_index.html      > /root/context_report.txt

sudo cp /root/site_index.html /var/www/html/copied.html
ls -Z /var/www/html/copied.html  >> /root/context_report.txt   # httpd_sys_content_t ✔

sudo mv /root/site_index2.html /var/www/html/moved.html
ls -Z /var/www/html/moved.html   >> /root/context_report.txt   # admin_home_t ✘

sudo restorecon -v /var/www/html/moved.html

sudo cp --preserve=context /root/site_index3.html /var/www/html/preserved.html
ls -Z /var/www/html/preserved.html >> /root/context_report.txt
```

**`cp` creates a new inode**, so it inherits the *destination directory's* default context — correct for httpd. **`mv` preserves the inode and its label**, dragging `admin_home_t` along — httpd is denied. This is the single most common SELinux trap on the exam. `restorecon` reapplies the policy default; `chcon` sets a label that a relabel will later undo.

**T29 — Diagnose from scratch**

```bash
sudo systemctl start httpd            # fails
systemctl status httpd                > /root/selinux_diag.txt
sudo journalctl -xeu httpd           >> /root/selinux_diag.txt
sudo ausearch -m AVC -ts recent      >> /root/selinux_diag.txt
sudo ausearch -m AVC -ts recent | audit2why >> /root/selinux_diag.txt
sudo sealert -a /var/log/audit/audit.log | head -50 >> /root/selinux_diag.txt
```

Two distinct problems, each with its own correct fix:

```bash
# 1. Port 8404 is not a labeled http port  → port label
sudo semanage port -a -t http_port_t -p tcp 8404
sudo semanage port -l | grep http_port_t

# httpd died at the bind, before reading /srv/intranet, so the second denial appears only now
sudo systemctl start httpd
curl http://localhost:8404/            # fails: httpd can't read the content
sudo ausearch -m AVC -ts recent        # AVC naming the file under /srv/intranet
ls -Zd /srv/intranet /var/www/html     # compare the labels

# 2. /srv/intranet is not labeled as web content  → file context
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/intranet(/.*)?'
sudo restorecon -Rv /srv/intranet

sudo systemctl enable --now httpd
curl http://localhost:8404/            # Echo Intranet OK
sudo ausearch -m AVC -ts recent        # no new denials
sudo reboot
```

The lesson is matching fix to denial *type*: a `name_bind` denial on a port needs `semanage port`; a `read`/`getattr` denial on a file needs `semanage fcontext` + `restorecon`; a denial the policy already anticipates needs `setsebool -P`. `audit2why` tells you which of those three you're looking at.

**T30 — Local policy module**

```bash
sudo getenforce                        # Enforcing
# Generate a denial httpd genuinely lacks permission for:
# Create the file in /root so it is labeled admin_home_t, then MOVE it.
# A plain cp makes a new inode labeled httpd_sys_content_t, and there is no denial.
echo "top secret" | sudo tee /root/secret.txt >/dev/null
sudo mv /root/secret.txt /srv/intranet/secret.txt
ls -Z /srv/intranet/secret.txt         # must show admin_home_t
curl http://localhost:8404/secret.txt  # 403
sudo ausearch -m AVC -ts recent | audit2why

sudo ausearch -m AVC -ts recent | audit2allow -M labhttpd
cat labhttpd.te                        # ALWAYS read before installing
sudo semodule -i labhttpd.pp
sudo semodule -l | grep labhttpd
curl http://localhost:8404/secret.txt  # may STILL be 403: see below

# Round 2: the first denial was only { getattr }. httpd stops at the first failure,
# so open/read are denied only after getattr is allowed. Regenerate under the same
# name. "recent" covers only 10 minutes, so use "today" to keep the getattr AVC too.
# The new module replaces the old one.
sudo ausearch -m AVC -c httpd -ts today | audit2allow -M labhttpd
cat labhttpd.te                        # getattr, open, read
sudo semodule -i labhttpd.pp
curl http://localhost:8404/secret.txt  # now succeeds

cat > /root/policy_module.txt <<'EOF'
A custom module grants a new permission permanently and system-wide.
Here the file was simply mislabeled (mv kept its admin_home_t label) - restorecon would have fixed it
without weakening policy. Prefer, in order:
  1. restorecon / semanage fcontext  (wrong label)
  2. setsebool -P                    (policy already supports the case)
  3. audit2allow module              (only when nothing else covers it)
EOF
```

> **Leave the module installed.** Task step 5 asks you to confirm it appears in `semodule -l`, and the verification script checks for exactly that — removing it will fail the T30 check. If you want a clean policy afterwards, run `sudo semodule -r labhttpd` **after** you have scored the exam, not before.

Never install an `audit2allow` module without reading the generated `.te` — it grants exactly what was denied, including anything an attacker triggered.

---

### Section 11 — Essential Tools — Redirection, grep, find, Archives & Docs

**T31 — Redirection**

```bash
ls /etc /nonexistent > ~/redir_out.txt 2> ~/redir_err.txt
ls /etc /nonexistent > ~/redir_both.txt 2>&1     # order matters
date >> ~/redir_out.txt
df -h | tee ~/df_report.txt
find /etc -name '*.conf' 2>/dev/null > ~/conf_list.txt
cat > ~/notes.txt <<'EOF'
line one
line two
line three
EOF
```

`> file 2>&1` works; `2>&1 > file` does **not** — the duplication happens before stdout is redirected. `&> file` is the bash shorthand.

**T32 — grep and regex**

```bash
grep -E ':[0-9]{4}:' /etc/passwd > /root/g1.txt
grep -vE '^\s*(#|$)' /etc/ssh/sshd_config > /root/g2.txt
grep -c '/sbin/nologin$' /etc/passwd > /root/g3.txt
grep -rhoE '([0-9]{1,3}\.){3}[0-9]{1,3}' /var/log/ 2>/dev/null | sort -u > /root/g4.txt
grep -E '^http[^s]' /etc/services > /root/g5.txt
grep -rin 'selinux' /etc/ 2>/dev/null > /root/g6.txt
```

Key pieces: `-E` for extended regex, `-o` prints only the match, `-h` suppresses filenames, `-c` counts, `-v` inverts, `-r` recurses, `-n` adds line numbers, `-i` ignores case. `[^s]` is "any character except s".

**T33 — find**

```bash
find /var -type f -size +5M > /root/f1.txt
find /etc -type f -mtime -7 > /root/f2.txt
find /home /srv -user emma > /root/f3.txt
find /etc -type d -perm 0700 > /root/f4.txt

mkdir -p /root/oldlogs
find /var/log -name '*.log' -mtime +3 -exec cp {} /root/oldlogs/ \;
find /tmp -type f -empty -delete
```

`-perm 0700` = exactly those bits; `-perm -0700` = at least those bits; `-perm /0700` = any of them. `-exec ... \;` runs once per file, `-exec ... +` batches (faster, but the batching form puts filenames at the end so it doesn't suit `cp` to a destination without `-t`).

**T34 — Archives**

```bash
tar czf /root/ssh_backup.tar.gz /etc/ssh
tar cjf /root/ssh_backup.tar.bz2 /etc/ssh
ls -l /root/ssh_backup.tar.* > /root/compression.txt   # bzip2 usually wins, but gzip is smaller here: /etc/ssh/moduli is repetitive and fills most of the archive
tar tzf /root/ssh_backup.tar.gz > /root/archive_list.txt

mkdir -p /root/restore
tar xzf /root/ssh_backup.tar.gz -C /root/restore etc/ssh/sshd_config

tar czf /root/logs.tar.gz --exclude='/var/log/journal' /var/log

mkdir -p /root/restore_full
tar xjpf /root/ssh_backup.tar.bz2 -C /root/restore_full
```

`c`=create, `x`=extract, `t`=list, `z`=gzip, `j`=bzip2, `J`=xz, `f`=file, `p`=preserve permissions, `-C`=change to directory. Paths inside the archive are relative (`etc/ssh/...`, no leading `/`) — that's why the single-file extraction omits the leading slash.

**T35 — Documentation**

```bash
man -f passwd                     # 1. lists passwd (1) command and passwd (5) file format
man man                           # 1. section table: 1 = commands, 5 = file formats
man 5 passwd                      # 1. confirm: section 5 (file formats)
man -k "partition table"          # 2. apropos — fdisk, sfdisk, cfdisk, parted, partprobe...
man journalctl | grep -A3 '\-b'   # 3. -b / --boot, from man 1 journalctl
ls /usr/share/doc/chrony/         # 4. e.g. /usr/share/doc/chrony/README
dnf install -y info               # 5. minimal installs lack the info reader; needs the Task 10 repo
info coreutils                    # 5. top node "GNU Coreutils"
man 5 fstab                       # 6. describes /etc/fstab; 6th field = fsck pass order

# The numbers are plain text: write all six lines in one here-document
cat > /root/docs_answers.txt <<'EOF'
1. Section 5 (man 5 passwd)
2. fdisk, sfdisk, cfdisk, parted, partprobe
3. -b / --boot, from man 1 journalctl
4. /usr/share/doc/chrony/README
5. GNU Coreutils
6. /etc/fstab; the sixth field is the fsck pass order
EOF
```

`man -k` is `apropos`; if it returns nothing, run `sudo mandb`. The sixth fstab field is the `fs_passno` — `0` = never check, `1` = root filesystem, `2` = other filesystems.

---

## 📚 What This Exam Adds Over Exams 1 & 2

| Area             | Exams 1 & 2                                                            | Exam 3                                                                               |
| ---------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Boot recovery    | Reset a forgotten password                                             | **Repair an unbootable system** with the password also unknown                 |
| Boot targets     | `set-default`                                                        | **One-shot GRUB target** + `grubby` for kernel args                          |
| Services         | Start/enable working units                                             | **Diagnose a failing unit**; **drop-in overrides**                       |
| Essential tools  | One task each: links/find/tar.bz2 (Ex1), grep/redirection/tar.xz (Ex2) | **Full section: redirection, grep/regex, find, tar/bzip2, man/info**           |
| sudo             | Aliases, NOPASSWD                                                      | **`Defaults`**: timestamps, logfile, secure_path                             |
| ACLs             | Set entries                                                            | **Mask semantics** + effective permissions                                     |
| SELinux contexts | Set and restore                                                        | **`cp` vs `mv`** inheritance, `--preserve=context`                       |
| SELinux fixes    | Told what to fix                                                       | **Diagnose unaided**; `audit2why`, `sealert`, custom module                |
| Networking       | One profile                                                            | **Two profiles**, switching, `nsswitch` order                                |
| Firewall         | Services, ports, zones                                                 | **Port forwarding + masquerade**                                               |
| Packages         | Install/remove/verify                                                  | **`dnf history` undo/redo**, `rpm2cpio`, `-qlp`, `--scripts`           |
| Partitioning     | `fdisk` interactive, `parted -s`                                   | **Type codes** (`t`/`L`), **`sfdisk -d`** dump + restorable backup |
| LVM              | Extend                                                                 | **Shrink ext4** (and why XFS can't)                                            |
| Swap             | Add partition / file                                                   | **Replace and remove** cleanly                                                 |
| Mounts           | fstab by UUID/LABEL                                                    | **Live remount ro/rw**, `noexec` proof, **bind mounts**                |
| NFS              | Configure                                                              | **Diagnose a malformed export**                                                |
| Logging          | Persistent journal                                                     | **Time/field filtering**, vacuum, size caps                                    |
| Kernel tunables  | Via tuned                                                              | **`/etc/sysctl.d/` drop-ins**                                                |
| Scheduling       | at, cron, timers                                                       | **`at.allow`**, `at -c`, **`/etc/cron.d` user field**              |
| Scripting        | if/case/for/while                                                      | **strict mode + meaningful exit codes**, text processing                       |
| Flatpak          | System-wide install from DVD (Ex1) / Flathub (Ex2)                     | **Per-user** install, **disable vs delete** remote, delete guard         |

---

## 🎯 Five-Week Run-Up (Sep 9 → mid-October 2026)

The delayed exam date turns the biggest weakness in this practice set — that Exams 1 and 2 were worked *with their answers visible* — into something you now have time to fix. Use it:

| Week | Dates           | Focus                                                                                                                          |
| ---- | --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1    | Sep 9–15       | Build `echo`/`foxtrot`. Run **Exam 3 cold and timed**. Expect a low score — that is the diagnostic, not a failure   |
| 2    | Sep 16–22      | Re-run **Exams 1 and 2 cold**, with the inline solutions covered or scrolled past. This is the recall-vs-recognition fix |
| 3    | Sep 23–29      | Re-run **Exam 3**; drill only what failed twice across all three                                                         |
| 4    | Sep 30 – Oct 6 | All three back-to-back over a weekend. Target **30/35 each**. Book the real exam once you hit it                         |
| 5    | Oct 7–14       | Light review only. Weak-area drills, no new material. Take EX200                                                               |

**If a week gets eaten** (travel, work, family), collapse to this priority order:

1. **Tasks 1, 21, 29** — recovery and diagnosis. Highest-value, least-practiced, and what turns a bad exam day around.
2. **Section 11 (Tasks 31–35)** — six listed objectives the other exams only touch in a single task. Fast to complete, cheap to fix.
3. **Tasks 15, 16, 18, 28** — the storage and SELinux traps most likely to cost you a whole task.
4. Everything else as reinforcement.

---

*Practice exam #3 created 2026-09-09. Companion to [RHCSA Practice Exam 1 - RHEL 10](<RHCSA%20Practice%20Exam%201%20-%20RHEL%2010.md>) and [RHCSA Practice Exam 2 - RHEL 10](<RHCSA%20Practice%20Exam%202%20-%20RHEL%2010.md>). Lab build instructions extend [README.md](README.md) Phase 0.*
