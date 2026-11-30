---
title: RHCSA Practice Exam - Environment Setup & Usage Guide
tags: [certifications, rhcsa, rhel10, lab, kvm, libvirt, practice, setup]
created: 2026-07-08
covers: [RHCSA Practice Exam 1, RHCSA Practice Exam 2, RHCSA Practice Exam 3]
note: Golden image build lives here; RHCA lab guide references it downstream.
---
# 🧪 RHCSA Practice Exam — Environment Setup & Usage Guide

> **Purpose:** Build, seed, run, and reset the lab environments for **RHCSA Practice Exam 1** (alpha/bravo), **RHCSA Practice Exam 2** (charlie/delta), and **RHCSA Practice Exam 3** (echo/foxtrot).
>
> **Platform:** libvirt/KVM on your existing RHEL host.
>
> **Ordering note:** RHCSA comes first in your cert journey, so the **golden image build lives in this guide**. The later *RHCA Practice Lab - Node Setup Guide* (Obsidian vault note) reuses the same image and simply references Phase 0 here.
>
> **Key principle:** Each exam has deliberate pre-conditions (broken passwords, extra disks, wrong boot target). Set those up before starting the timer, then snapshot-revert to retake cleanly.

---

## 📊 Exam-at-a-Glance

| Attribute         | Exam 1                                                     | Exam 2                                                        | Exam 3                                                                                                |
| ----------------- | ---------------------------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| VMs               | `rhel10-alpha`, `rhel10-bravo`                         | `rhel10-charlie`, `rhel10-delta`                          | `rhel10-echo`, `rhel10-foxtrot`                                                                   |
| Subnet            | `192.168.100.0/24`                                       | `10.20.30.0/24`                                             | `172.16.40.0/24`                                                                                    |
| Node IPs          | alpha`.10`, bravo `.20`                                | charlie`.11`, delta `.12`                                 | echo`.21`, foxtrot `.22` (also has IPv6 `fd10::/64`)                                            |
| Break-in target   | bravo (init=/bin/bash method)                              | charlie (init=/bin/bash method)                               | foxtrot (broken fstab + scrambled root, Task 1)                                                       |
| Special boot      | none                                                       | delta boots to`rescue.target`                               | none — but echo has a pre-broken`labdata.service` (Task 4) and seeded SELinux violations (Task 33) |
| Extra disks       | alpha +10G; bravo +10G, +5G                                | charlie +8G, +6G, +4G; delta +8G                              | echo +8G, +6G; foxtrot +8G                                                                            |
| Local repo source | DVD ISO attached to`alpha` and `bravo` as `/dev/sr0` | DVD ISO attached to `charlie` and `delta` as `/dev/sr0` | DVD ISO attached to `echo` and `foxtrot` as `/dev/sr0`                                          |
| Tasks             | 35                                                         | 35                                                            | 35 (gap-fill: covers objectives Exams 1–2 didn't touch)                                              |
| Time limit        | 2.5 hrs                                                    | 2.5 hrs                                                       | **4 hrs** (or two sittings)                                                                     |
| Pass mark         | 25 / 35                                                    | 25 / 35                                                       | 25 / 35                                                                                               |

---

## 🧱 PHASE 0 — Build the RHEL 10 Golden Image (do this ONCE)

Everything downstream — both RHCSA exams and later the entire RHCA lab — clones from a single `rhel10-golden` image. Build it once, snapshot it, never touch it again.

> **Storage note:** The default libvirt pool under `/var/lib/libvirt/images` is on the root filesystem and too small for a multi-VM lab. We use the dedicated pool created on `/home` (which has the free space):
>
> - **Disk images pool:** `/home/libvirt/images` (libvirt pool name: `home-lab`)
> - **ISO storage:** `/home/libvirt/iso`

### 0.1 — Install the virtualization stack on the KVM host

```bash
sudo dnf group install -y "Virtualization Host"
sudo dnf install -y qemu-kvm libvirt virt-install virt-manager \
                    cockpit-machines libguestfs-tools virt-viewer \
                    guestfs-tools
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt "$USER"
newgrp libvirt
```

### 0.2 — Verify (or create) the storage pools on /home

The image pool was created yesterday. Confirm it's present and active:

```bash
sudo virsh pool-list --all
sudo virsh pool-info homepool
```

If for any reason it needs to be (re)defined, here are the exact steps for both the image pool and an ISO pool:

```bash
# Image pool (skip if 'homepool' already exists and is active)
sudo mkdir -p /home/libvirt/images
sudo virsh pool-define-as homepool dir - - - - "/home/libvirt/images"
sudo virsh pool-build homepool
sudo virsh pool-start homepool
sudo virsh pool-autostart homepool

# ISO pool for install media
sudo mkdir -p /home/libvirt/iso
sudo virsh pool-define-as isopool dir - - - - "/home/libvirt/iso"
sudo virsh pool-build isopool
sudo virsh pool-start isopool
sudo virsh pool-autostart isopool
```

> **SELinux note (important on /home):** libvirt's default image label context is expected under `/var/lib/libvirt/images`. When storing images under `/home`, make sure the qemu processes can access them. Either confirm the pool set the right contexts, or apply them explicitly:
>
> ```bash
> # Persistent SELinux fcontext for the custom pool paths
> sudo semanage fcontext -a -t virt_image_t '/home/libvirt/images(/.*)?'
> sudo semanage fcontext -a -t virt_content_t '/home/libvirt/iso(/.*)?'
> sudo restorecon -Rv /home/libvirt
> ```
>
> If you use `virt-install`/`virsh` with `security_driver = "selinux"` and hit permission denials, also verify `/home` itself is traversable by qemu (mode `0711` on the parent dirs) and that `dynamic_ownership` in `/etc/libvirt/qemu.conf` is behaving as expected.

### 0.3 / 0.4 — Install the Golden VM (choose ONE path)

> **Why two paths:** The **Boot ISO** contains only the installer — no package trees. A fully headless kickstart with `%packages` therefore **cannot** install from the Boot ISO alone; it needs either a network repo or the full media. The **DVD ISO** carries `BaseOS`/`AppStream`, so `file:///run/install/repo` resolves and the install runs unattended.
>
> | Path        | Media            | Interaction                   | Package source                          | Best when                                                          |
> | ----------- | ---------------- | ----------------------------- | --------------------------------------- | ------------------------------------------------------------------ |
> | **A** | Boot ISO (~1 GB) | Manual, via graphical console | Red Hat CDN (registered) or network URL | You want a small download and don't mind clicking through Anaconda |
> | **B** | DVD ISO (~8 GB)  | Zero-touch kickstart          | DVD (`file:///run/install/repo`)      | You want a repeatable, hands-off build                             |

---

#### 🅰️ PATH A — Manual GUI Install from the Boot ISO

Uses the graphical Anaconda installer driven through the **Cockpit VM console (VNC)** — no local GUI needed, just a browser.

**A.1 — Stage the Boot ISO**

```bash
# Boot ISO in the ISO pool
ls -lh /home/libvirt/iso/rhel-10.1-x86_64-boot.iso
sudo virsh pool-refresh isopool
```

**A.2 — Launch the installer with a graphical console**

```bash
sudo virt-install \
  --name rhel10-golden \
  --memory 2048 --vcpus 2 \
  --disk pool=homepool,size=20,format=qcow2 \
  --location /home/libvirt/iso/rhel-10.1-x86_64-boot.iso \
  --os-variant rhel10.0 \
  --network network=default \
  --graphics vnc,listen=0.0.0.0 \
  --noautoconsole
```

> `--graphics vnc` (instead of `--graphics none`) is the key change — it exposes a graphical console you can open from **Cockpit → Virtual Machines → rhel10-golden → Console**, or with `virt-viewer --connect qemu+ssh://<host>/system rhel10-golden`.

**A.3 — Work through Anaconda manually**

Set these to match what the kickstart would have done:

- **Installation Source:** the Boot ISO has no packages, so either:
  - **Connect to Red Hat** (Installation Source → *Red Hat CDN*) using your Developer subscription — pulls BaseOS/AppStream over the network, **or**
  - Set a **network install source URL** (e.g. a mirror/satellite) if you have one.
- **Software Selection:** *Minimal Install* + *Standard* (add `vim-enhanced`, `tmux`, `bind-utils`, `chrony`, `policycoreutils-python-utils` after first boot if not offered).
- **Installation Destination:** auto/LVM on the single 20 GB disk.
- **Network & Hostname:** `rhel10-golden`, DHCP.
- **root password:** `RootLab_2026`; **create user** `student` (add to `wheel`).
- **Time & Date:** `America/New_York`, enable NTP (chrony).

**A.4 — Post-install parity with the kickstart**

Once it reboots, log in as `student` and reproduce the kickstart's `%post`:

```bash
echo 'student ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/student
sudo chmod 0440 /etc/sudoers.d/student
sudo systemctl enable --now cockpit.socket
sudo dnf clean all
```

Then continue to **0.5** (update + guest agent).

---

#### 🅱️ PATH B — Headless Kickstart Install from the DVD ISO

Fully automated, no console interaction. Requires the **DVD ISO** — download it first via **Phase 2.5** (the Boot ISO will *not* work here).

> **Ordering note:** Path B depends on the DVD ISO, so run **Phase 2.5** *before* Phase 0 if you choose this path. (Phase 2.5 is otherwise positioned for the Task 13 repo work, but the same file serves both purposes — one download, two uses.)

**B.1 — Stage the DVD ISO and write the kickstart**

```bash
ls -lh /home/libvirt/iso/rhel-10.2-x86_64-dvd.iso   # from Phase 2.5
sudo mkdir -p /home/libvirt/images/ks
sudo vim /home/libvirt/images/ks/rhel10-golden.ks
```

Kickstart contents (unchanged logic — the `file:///run/install/repo` lines now resolve because the **DVD** is the install source):

```text
#version=RHEL10
text
reboot
lang en_US.UTF-8
keyboard us
timezone America/New_York --utc
rootpw --plaintext RootLab_2026
user --name=student --password=student --plaintext --groups=wheel
firewall --enabled --ssh
selinux --enforcing
services --enabled=chronyd,sshd
network --bootproto=dhcp --device=link --activate --hostname=rhel10-golden

ignoredisk --only-use=vda
zerombr
clearpart --all --initlabel --drives=vda
autopart --type=lvm

# Resolves against the mounted DVD (has BaseOS + AppStream); NOT valid with the Boot ISO
url --url="file:///run/install/repo"
repo --name="AppStream" --baseurl="file:///run/install/repo/AppStream"

%packages
@^Minimal Install
@standard
vim-enhanced
tmux
bind-utils
firewalld
chrony
policycoreutils-python-utils
%end

%post --erroronfail
echo 'student ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/student
chmod 0440 /etc/sudoers.d/student
mkdir -p /home/student/.ssh
chmod 700 /home/student/.ssh
chown student:student /home/student/.ssh
systemctl enable --now cockpit.socket
dnf clean all
%end
```

**B.2 — Install the golden VM (headless, DVD as source)**

```bash
sudo virt-install \
  --name rhel10-golden \
  --memory 2048 --vcpus 2 \
  --disk pool=homepool,size=20,format=qcow2 \
  --location /home/libvirt/iso/rhel-10.2-x86_64-dvd.iso \
  --initrd-inject /home/libvirt/images/ks/rhel10-golden.ks \
  --extra-args "inst.ks=file:/rhel10-golden.ks console=ttyS0,115200" \
  --os-variant rhel10.0 \
  --network network=default \
  --graphics none \
  --console pty,target_type=serial \
  --noautoconsole
```

> The `--location` pointing at the **DVD** ISO instead of the Boot ISO. That's what makes `file:///run/install/repo` (and the whole `%packages` block) actually work unattended.

**B.3 — Watch the install**

```bash
sudo virsh console rhel10-golden
```

It reboots itself on completion (`reboot` directive).

```

### 0.5 — Update and install the guest agent

```bash
sudo dnf upgrade -y
sudo dnf install -y qemu-guest-agent
sudo shutdown -h now
```

### 0.6 — Sysprep and snapshot

```bash
sudo virt-sysprep -d rhel10-golden \
  --operations defaults,-ssh-userdir,-ssh-hostkeys,-net-nmconn \
  --hostname localhost.localdomain

sudo virsh snapshot-create-as rhel10-golden clean-baseline \
  "Clean sysprepped RHEL 10 baseline"

sudo virsh snapshot-list rhel10-golden
```

> **Keep `-net-nmconn`.** That sysprep operation is on by default and deletes every NetworkManager profile in `/etc/NetworkManager/system-connections/`. RHEL doesn't auto-create a profile for an unconfigured NIC, so the clones would then boot with no network: no DHCP lease, no SSH, and nothing for the exam network tasks to `nmcli con mod`. Keeping the profile gives every clone the same starting point as a fresh install: one DHCP profile named `enp1s0`.

You now have a reusable base. Every exam VM is a clone of this.

### 0.7 — Updating the Golden Image Later (Periodic Maintenance)

> **Why this matters:** `virt-clone --file` makes a full copy of the golden disk, not a linked clone. Updating `rhel10-golden` alone does **not** change alpha/bravo/charlie/delta — they must be torn down and re-cloned from the updated golden to pick up the change. A `snapshot-revert` on an exam VM only restores *that VM's own* old `examN-ready` state; it never pulls in golden's updates. See **REBUILDING EXAM VMS FROM AN UPDATED GOLDEN IMAGE** below for the propagation step.

**Update the golden VM:**

```bash
sudo virsh start rhel10-golden
virt-viewer --connect qemu:///system rhel10-golden
```

> Use `virt-viewer` (or Cockpit → Virtual Machines → rhel10-golden → Console), not `virsh console`. Golden has no serial console: `vm-serial-console.sh` is applied only to the clones during the rebuild, so `virsh console rhel10-golden` connects to a silent `ttyS0`.

Inside the VM. Golden is not registered and has no repos, so `dnf upgrade` alone fails with `There are no enabled repositories`. Register only for the upgrade, then unregister, so the clones stay unregistered like the exam:

```bash
sudo subscription-manager register --username <your-redhat-login>   # prompts for the password
sudo dnf upgrade -y
sudo subscription-manager unregister
sudo subscription-manager clean
sudo shutdown -h now
```

> A free Red Hat Developer account works. The DVD ISO is no substitute here: it only holds its own release's packages, so it can't upgrade anything.

> **Known gotcha:** if this golden VM was previously sysprepped, `virt-sysprep`'s `dhcp-client-state` cleanup means the interface can come up **without** a DHCP lease on the next boot. If `ping`/`subscription-manager` reports "Network is unreachable," check `ip a` for a missing `inet` address and bring it up manually:
>
> ```bash
> sudo nmcli device connect <interface-name>
> ```
>
> If that doesn't fix it, confirm the host's `default` libvirt network is actually active: `sudo virsh net-list --all`.

**Re-sysprep and refresh the baseline snapshot:**

```bash
sudo virt-sysprep -d rhel10-golden \
  --operations defaults,-ssh-userdir,-ssh-hostkeys,-net-nmconn \
  --hostname localhost.localdomain

sudo virsh snapshot-delete rhel10-golden clean-baseline
sudo virsh snapshot-create-as rhel10-golden clean-baseline \
  "Clean sysprepped RHEL 10 baseline ($(date +%F))"
```

**Verify the network profile survived** (offline, golden shut off). Without it every clone boots with no network:

```bash
sudo virt-ls -d rhel10-golden /etc/NetworkManager/system-connections/
# expect enp1s0.nmconnection (or similar)
sudo virt-cat -d rhel10-golden /etc/NetworkManager/system-connections/enp1s0.nmconnection
# expect: interface-name=enp1s0, [ipv4] method=auto, and NO mac-address= line
```

If the directory is empty, a sysprep ran without `-net-nmconn`. Boot golden and re-create the profile:

```bash
sudo nmcli con add type ethernet ifname enp1s0 con-name enp1s0 ipv4.method auto ipv6.method auto
```

Then shut golden down and re-run the sysprep above. If the profile has a `mac-address=` line, remove it with `sudo nmcli con modify enp1s0 802-3-ethernet.mac-address ""`, because clones get new MACs and won't match it. `rebuild-rhcsa-labs.sh` runs the same check and stops before tearing anything down if it fails.

> **Naming convention:** always use `rhel10-{host}` for domain names and `rhel10-{host}.qcow2` for disk files (`rhel10-golden`, `rhel10-alpha`, `rhel10-bravo`, `rhel10-charlie`, `rhel10-delta`) — every clone/rebuild command in this guide already follows this. Stray naming (e.g. an old `rhhost-*` disk from outside this guide) leaves orphaned volumes behind once its domain is undefined — periodically check `sudo virsh vol-list homepool` for anything that doesn't match the pattern.

---

## 🌐 PHASE 1 — Build the Three Isolated Networks

All three exams use different subnets on purpose (Exam 2 warns about stale ARP and host-key clashes; Exam 3 adds IPv6 addressing on top). Define all three libvirt networks once.

```bash
cat > /tmp/rhcsa-net1.xml <<'EOF'
<network>
  <name>rhcsa-net1</name>
  <forward mode='nat'/>
  <bridge name='virbr-rhcsa1' stp='on' delay='0'/>
  <domain name='lab.local'/>
  <ip address='192.168.100.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.100.100' end='192.168.100.199'/>
    </dhcp>
  </ip>
</network>
EOF

cat > /tmp/rhcsa-net2.xml <<'EOF'
<network>
  <name>rhcsa-net2</name>
  <forward mode='nat'/>
  <bridge name='virbr-rhcsa2' stp='on' delay='0'/>
  <domain name='ex200.lab'/>
  <ip address='10.20.30.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.20.30.100' end='10.20.30.199'/>
    </dhcp>
  </ip>
</network>
EOF

cat > /tmp/rhcsa-net3.xml <<'EOF'
<network>
  <name>rhcsa-net3</name>
  <forward mode='nat'/>
  <bridge name='virbr-rhcsa3' stp='on' delay='0'/>
  <domain name='ex200.net'/>
  <ip address='172.16.40.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='172.16.40.100' end='172.16.40.199'/>
    </dhcp>
  </ip>
</network>
EOF

for n in 1 2 3; do
  sudo virsh net-define /tmp/rhcsa-net${n}.xml
  sudo virsh net-autostart rhcsa-net${n}
  sudo virsh net-start rhcsa-net${n}
done

sudo virsh net-list --all
```

> Static IPs are assigned as exam tasks (Task 4 in Exams 1–2, Task 15 in Exam 3). DHCP here is only for initial console access before you complete the networking task. Exam 3's `rhcsa-net3` is IPv4-only at the libvirt level — the IPv6 addressing (`fd10::/64`) is configured manually inside the guests as part of the task itself, same as the static IPv4.

---

## 🔧 PHASE 2 — Helper Script: Attach Extra Disks

All three exams need multiple raw disks attached unpartitioned. The helper ships with this repo in the `RHCSA-Lab-Scripts/` folder next to this note (`add-disk.sh`, along with `rebuild-rhcsa-labs.sh`, `vm-serial-console.sh`, `ex2-seed-t24.sh`, `ex3-seed-echo.sh`, `rhel10-dvd-download.sh` and the `exN-verify.sh` graders). Point `RHCSA_SCRIPTS` at that folder once per shell — every phase below calls the script through it, so it works wherever you cloned the repo:

```bash
# adjust to wherever you cloned the repo
export RHCSA_SCRIPTS="$HOME/Work_Environments/RHCSA_Study/RHCSA_RHEL_10/RHCSA-Lab-Scripts"
chmod +x "$RHCSA_SCRIPTS"/*.sh
```

For reference, `add-disk.sh` contains:

```bash
#!/usr/bin/env bash
set -euo pipefail
VM="${1:?usage: add-disk.sh <vm> <target-dev> <size-GB>}"
DEV="${2:?e.g. sdb}"
SIZE="${3:?e.g. 10}"

IMG="/home/libvirt/images/${VM}-${DEV}.qcow2"
echo "Creating ${SIZE}G disk for ${VM} as ${DEV}"
sudo qemu-img create -f qcow2 "${IMG}" "${SIZE}G"
sudo virsh attach-disk "${VM}" "${IMG}" "${DEV}" \
  --persistent --subdriver qcow2 --targetbus virtio
echo "Attached. Inside the VM it appears as /dev/${DEV}."
```

---

## 💿 PHASE 2.5 — Stage the RHEL 10 DVD ISO (Repository Tasks / Task 13)

> **Why:** Task 13 in Exams 1–2 (Task 17 in Exam 3) builds a **local YUM/DNF repo from the RHEL 10 installation ISO**. The lightweight **Boot ISO** used to build the golden image in Phase 0 does **not** contain the `BaseOS`/`AppStream` package trees — only the full **DVD ISO** does. This phase downloads the DVD ISO once (headless, CLI-only) and attaches it to the relevant exam VM as a virtual CD-ROM (`/dev/sr0`), matching how the real EX200 presents install media.
> **One-time cost:** ~8 GB download. Do it once; it lives in the ISO pool and is reused on every retake.
> **Note:** If building the golden image via Path B (headless kickstart), run this phase first; the DVD ISO it downloads is reused by both Phase 0.4-B and Task 13."

### 2.5.1 — Prep the ISO pool for non-root download

The ISO pool (`/home/libvirt/iso`) is owned by `root`. To download into it as your regular user **without** changing ownership (which would break libvirt/qemu access), grant yourself access with an **additive ACL** — it layers on top of the existing owner/group/mode, breaking nothing:

```bash
# Additive: does NOT change owner, group, or existing mode bits
sudo setfacl -m u:"$USER":rwx /home/libvirt/iso
sudo setfacl -d -m u:"$USER":rwX /home/libvirt/iso   # capital X: dirs get +x, files don't
getfacl /home/libvirt/iso                            # confirm: user:<you>:rwx present
```

> SELinux context for this path (`virt_content_t`) is already handled by the Phase 0.2 pool setup. If you skipped it, re-run the `semanage fcontext … virt_content_t` + `restorecon` lines from Phase 0.2.

### 2.5.2 — Generate a Red Hat offline API token (one-time, from any browser)

Headless download uses the Red Hat API, so grab a token from a browser on your **laptop** (not the KVM host):

1. Visit **https://access.redhat.com/management/api** → **Generate Token**.
2. Copy the long `eyJ…` string; store it in your password manager.

> The token never expires as long as it's used at least once every 30 days. Treat it like a password — never commit it in plaintext to this shared note.

### 2.5.3 — Download the DVD ISO via CLI (on the KVM host)

> The same steps are packaged as `RHCSA-Lab-Scripts/rhel10-dvd-download.sh` (its `offline_token` is a scrambled placeholder — use your own, ideally via the `RH_OFFLINE_TOKEN` env var the script reads).

```bash
sudo dnf install -y jq curl

# --- fill in ---
offline_token="PASTE_OFFLINE_TOKEN"
# DVD iso SHA-256 from https://developers.redhat.com/products/rhel/download (10.2 release row)
checksum="PASTE_RHEL_10.2_DVD_SHA256"
dest="/home/libvirt/iso"
# ---------------

cd "$dest" || exit 1

# 1) offline token -> short-lived access token
access_token=$(curl -s \
  https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/token \
  -d grant_type=refresh_token -d client_id=rhsm-api \
  -d refresh_token="$offline_token" | jq -r '.access_token')

# 2) resolve signed URL + filename by checksum
image=$(curl -s -H "Authorization: Bearer $access_token" \
  "https://api.access.redhat.com/management/v1/images/$checksum/download")
filename=$(echo "$image" | jq -r '.body.filename')
url=$(echo "$image" | jq -r '.body.href')

# 3) download (resumable if interrupted)
curl --output "$filename" "$url" --continue-at -
```

### 2.5.4 — Verify integrity and register with the pool

```bash
sha256sum rhel-10.2-x86_64-dvd.iso     # compare against the download-page checksum
sudo virsh pool-refresh isopool         # make libvirt aware of the new volume
sudo virsh vol-list isopool
```

> **Do not** rename the file to a Boot-ISO path — keep DVD and Boot ISOs as distinct files so Phase 0 (Boot) and Phase 2.5 (DVD) never collide.

---

## 🅰️ PHASE 3 — Exam 1 Setup (alpha & bravo)

### 3.1 — Clone the VMs

```bash
sudo virt-clone --original rhel10-golden --name rhel10-alpha \
  --file /home/libvirt/images/rhel10-alpha.qcow2

sudo virt-clone --original rhel10-golden --name rhel10-bravo \
  --file /home/libvirt/images/rhel10-bravo.qcow2
```

### 3.2 — Put the Exam 1 VMs on rhcsa-net1

```bash
# Move the cloned NIC (enp1s0) off 'default' onto rhcsa-net1. --edit keeps the MAC and PCI
# slot, so the guest still names it enp1s0. Detach + attach would create a new NIC.
for vm in rhel10-alpha rhel10-bravo; do
  sudo virt-xml "${vm}" --edit --network network=rhcsa-net1
done
```

### 3.3 — Set hostnames, memory, and CPU

```bash
for vm in rhel10-alpha rhel10-bravo; do
  sudo virsh setmaxmem "${vm}" 2048M --config
  sudo virsh setmem    "${vm}" 2048M --config
  sudo virsh setvcpus  "${vm}" 2 --config --maximum
  sudo virsh setvcpus  "${vm}" 2 --config
done

for vm in rhel10-alpha rhel10-bravo; do
  sudo virt-customize -d "${vm}" --hostname "${vm}" \
    --run "$RHCSA_SCRIPTS/vm-serial-console.sh" \
    --ssh-inject "student:file:$HOME/.ssh/id_ed25519.pub"
done
```

> **Console + SSH access.** `vm-serial-console.sh` adds `console=ttyS0,115200 console=tty0` to the kernel command line, puts the GRUB menu on serial, and enables `serial-getty@ttyS0`. After that, `sudo virsh console <vm>` shows the GRUB menu, boot messages and a login prompt. `console=tty0` is last, so `/dev/console` is the graphical console. Break-in, emergency and rescue shells land there, as they would on the exam. `--ssh-inject` adds your host key to `student`'s `authorized_keys`, so `ssh student@<ip>` works without a password. Both happen before the exam-ready snapshot, so they survive every `snapshot-revert`. Exam 4.3 and 5.3 use the same loop.

### 3.4 — Attach extra disks

```bash
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-alpha vdb 10
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-bravo vdb 10
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-bravo vdc 5
```

> Storage tasks (16–20) target bravo `/dev/vdb` and `/dev/vdc`. Alpha's extra disk is optional. Leave all disks unpartitioned.

### 3.5 — Seed the break-in condition on bravo

Task 1 requires bravo's root password to be unknown. Scramble it and discard the value:

```bash
sudo virt-customize -d rhel10-bravo \
  --root-password "password:$(openssl rand -base64 24)"
echo "bravo root password scrambled — break in via init=/bin/bash (Task 1)."
```

Leave alpha's root password at the known golden value (`RootLab_2026`).

Task 24 needs permission faults on alpha to diagnose. `/srv/webcontent` is used instead of `/var/www/html` because `httpd-filesystem` owns that directory, and installing httpd during the exam would reset its permissions:

```bash
sudo virt-customize -d rhel10-alpha \
  --run-command 'mkdir -p /srv/webcontent && chown nobody:nobody /srv/webcontent && chmod 777 /srv/webcontent' \
  --run-command 'install -m 777 /dev/null /tmp/badperms'
```

### 3.5b — Attach the DVD ISO to alpha and bravo (Task 13 repo source)

> **Note:** the sda disk is created by deffault as the VMs CD-ROM drive and cannot be removed.  Modify it to insert the .iso as source repo.  If VM is off, remove the `--live` parameter.

```bash
for vm in rhel10-alpha rhel10-bravo; do
  sudo virsh change-media "$vm" sda /home/libvirt/iso/rhel-10.2-x86_64-dvd.iso --insert --config --live
  sudo virsh domblklist "$vm"   # confirm the cdrom shows up
done
```

> Inside each VM it appears as `/dev/sr0`. Students mount it at `/mnt/rhel10iso` and point the `.repo` file at `BaseOS`/`AppStream` (Task 13). Bravo has no internet either, so it needs the same local repo for `nfs-utils` (Task 21). Attach **before** the 3.6 snapshot so `exam1-ready` retains the media across reverts.

### 3.6 — Start and snapshot

```bash
sudo virsh start rhel10-alpha
sudo virsh start rhel10-bravo

for vm in rhel10-alpha rhel10-bravo; do
  sudo virsh snapshot-create-as "${vm}" exam1-ready \
    "Exam 1 pristine start: disks attached, bravo root scrambled"
done
```

---

## 🅱️ PHASE 4 — Exam 2 Setup (charlie & delta)

### 4.1 — Clone the VMs

```bash
sudo virt-clone --original rhel10-golden --name rhel10-charlie \
  --file /home/libvirt/images/rhel10-charlie.qcow2

sudo virt-clone --original rhel10-golden --name rhel10-delta \
  --file /home/libvirt/images/rhel10-delta.qcow2
```

### 4.2 — Put the Exam 2 VMs on rhcsa-net2

```bash
# Move the cloned NIC (enp1s0) off 'default' onto rhcsa-net2. --edit keeps the MAC and PCI
# slot, so the guest still names it enp1s0. Detach + attach would create a new NIC.
for vm in rhel10-charlie rhel10-delta; do
  sudo virt-xml "${vm}" --edit --network network=rhcsa-net2
done
```

### 4.3 — Set hostnames, memory, and CPU

```bash
for vm in rhel10-charlie rhel10-delta; do
  sudo virsh setmaxmem "${vm}" 2048M --config
  sudo virsh setmem    "${vm}" 2048M --config
  sudo virsh setvcpus  "${vm}" 2 --config --maximum
  sudo virsh setvcpus  "${vm}" 2 --config
done

for vm in rhel10-charlie rhel10-delta; do
  sudo virt-customize -d "${vm}" --hostname "${vm}" \
    --run "$RHCSA_SCRIPTS/vm-serial-console.sh" \
    --ssh-inject "student:file:$HOME/.ssh/id_ed25519.pub"
done
```

### 4.4 — Attach extra disks

```bash
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-charlie sdb 8
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-charlie sdc 6
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-charlie sdd 4
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-delta   sdb 8
```

### 4.5 — Seed the break-in condition on charlie

```bash
sudo virt-customize -d rhel10-charlie \
  --root-password "password:$(openssl rand -base64 24)"
echo "charlie root password scrambled — break in via init=/bin/bash (Task 1)."
```

### 4.5b — Seed the Task 24 permission faults on charlie

Builds `/opt/finance` with every item wrong (`000`, `root:root`, no SGID/SUID). The script is safe to re-run on a live VM to redo the task: `ssh student@<charlie-ip> 'sudo bash -s' < "$RHCSA_SCRIPTS/ex2-seed-t24.sh"`.

```bash
sudo virt-customize -d rhel10-charlie --run "$RHCSA_SCRIPTS/ex2-seed-t24.sh"
```

### 4.6 — Seed the rescue.target condition on delta

```bash
sudo virt-customize -d rhel10-delta \
  --run-command 'systemctl set-default rescue.target'
echo "delta default target set to rescue.target (Task 2 changes it to graphical)."
```

> `rescue.target` prompts for the root password. Keep delta's root password at the known golden value so you can enter the rescue shell — only charlie's password is scrambled.

### 4.6b — Attach the DVD ISO to charlie and delta (local repo source)

> **Note:** the sda disk is created by deffault as the VMs CD-ROM drive and cannot be removed.  Modify it to insert the .iso as source repo.  If VM is off, remove the `--live` parameter.

```bash
for vm in rhel10-charlie rhel10-delta; do
  sudo virsh change-media "$vm" sda /home/libvirt/iso/rhel-10.2-x86_64-dvd.iso --insert --config --live
  sudo virsh domblklist "$vm"   # confirm the cdrom shows up
done
```

> Appears as `/dev/sr0` inside each VM. Task 13 builds the repo on charlie. Delta has no internet either, and it needs packages for Task 2 (the "Server with GUI" group) and Task 21 (`nfs-utils`), so it gets the same media and the same repo files. Attach **before** the 4.7 snapshot so `exam2-ready` keeps the media.

### 4.7 — Start and snapshot

```bash
sudo virsh start rhel10-charlie
sudo virsh start rhel10-delta

for vm in rhel10-charlie rhel10-delta; do
  sudo virsh snapshot-create-as "${vm}" exam2-ready \
    "Exam 2 pristine start: charlie root scrambled, delta rescue.target"
done
```

---

## 🔤 PHASE 5 — Exam 3 Setup (echo & foxtrot)

> Exam 3 is the "gap-fill" paper — it deliberately seeds a broken boot, a broken service, and pre-existing SELinux violations rather than a single break-in condition. See [RHCSA Practice Exam 3 - RHEL 10](<RHCSA%20Practice%20Exam%203%20-%20RHEL%2010.md>) for the full task list; this phase only covers building and seeding the VMs.

### 5.1 — Clone the VMs

```bash
sudo virt-clone --original rhel10-golden --name rhel10-echo \
  --file /home/libvirt/images/rhel10-echo.qcow2

sudo virt-clone --original rhel10-golden --name rhel10-foxtrot \
  --file /home/libvirt/images/rhel10-foxtrot.qcow2
```

### 5.2 — Put the Exam 3 VMs on rhcsa-net3

```bash
# Move the cloned NIC (enp1s0) off 'default' onto rhcsa-net3. --edit keeps the MAC and PCI
# slot, so the guest still names it enp1s0. Detach + attach would create a new NIC.
for vm in rhel10-echo rhel10-foxtrot; do
  sudo virt-xml "${vm}" --edit --network network=rhcsa-net3
done
```

### 5.3 — Set hostnames, memory, and CPU

```bash
for vm in rhel10-echo rhel10-foxtrot; do
  sudo virsh setmaxmem "${vm}" 2048M --config
  sudo virsh setmem    "${vm}" 2048M --config
  sudo virsh setvcpus  "${vm}" 2 --config --maximum
  sudo virsh setvcpus  "${vm}" 2 --config
done

for vm in rhel10-echo rhel10-foxtrot; do
  sudo virt-customize -d "${vm}" --hostname "${vm}" \
    --run "$RHCSA_SCRIPTS/vm-serial-console.sh" \
    --ssh-inject "student:file:$HOME/.ssh/id_ed25519.pub"
done
```

### 5.4 — Attach extra disks

```bash
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-echo    vdb 8
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-echo    vdc 6
sudo "$RHCSA_SCRIPTS/add-disk.sh" rhel10-foxtrot vdb 8
```

> Unlike Exams 1–2, Exam 3 tasks reference `/dev/vdX` (Task 20's `fdisk` work, Task 21's LVM shrink, Task 22's swap replacement, Task 23–24's mounts) — `add-disk.sh` already attaches with `--targetbus virtio`, so this is automatic.

### 5.5 — Attach the DVD ISO to echo and foxtrot (local repo source)

```bash
for vm in rhel10-echo rhel10-foxtrot; do
  sudo virsh change-media "$vm" sda /home/libvirt/iso/rhel-10.2-x86_64-dvd.iso --insert --config
  sudo virsh domblklist "$vm"   # confirm the cdrom shows up
done
```

> Appears as `/dev/sr0` inside each VM. Task 17 builds the repo on echo. Foxtrot needs the same repo for Task 25 (`nfs-utils`). Attach it **before** seeding, because 5.5b installs echo's packages from it, and before the 5.6 snapshot so `exam3-ready` keeps the media across reverts.

### 5.5b — Seed the broken conditions (do this BEFORE the exam-ready snapshot)

**On `rhel10-foxtrot`, break the boot (Task 1).** This is done offline, so foxtrot doesn't need to boot:

```bash
# Bogus UUID with no nofail → boot drops to emergency
# Scrambled root → emergency.target's sulogin prompt is useless
sudo virt-customize -d rhel10-foxtrot \
  --append-line '/etc/fstab:UUID=deadbeef-0000-0000-0000-000000000000 /mnt/archive xfs defaults 0 0' \
  --root-password "password:$(openssl rand -base64 24)"
```

**On `rhel10-echo`, break a service (Task 4) and seed SELinux violations (Task 33).** This needs `dnf`, so boot echo and run `ex3-seed-echo.sh` over SSH. The script installs httpd from the DVD through a temporary repo, so it needs no subscription and leaves no `.repo` file behind for Task 17:

```bash
sudo virsh start rhel10-echo
sudo virsh domifaddr rhel10-echo                 # wait for the DHCP lease (172.16.40.1xx)
ECHO_IP=172.16.40.1xx                            # ← the address shown
ssh student@"$ECHO_IP" 'sudo bash -s' < "$RHCSA_SCRIPTS/ex3-seed-echo.sh"
ssh student@"$ECHO_IP" 'sudo systemctl poweroff'
```

> `ex3-seed-echo.sh` writes the failing `labdata.service` and enables it. It also installs `httpd`, `policycoreutils-python-utils` and `setroubleshoot-server`, then configures `/srv/intranet` on port 8404 without labelling the directory or the port. Finally it enables httpd and opens 8404/tcp in the firewall. Read the script to see exactly what gets seeded.

### 5.6 — Start and snapshot

```bash
sudo virsh start rhel10-echo
sudo virsh start rhel10-foxtrot

for vm in rhel10-echo rhel10-foxtrot; do
  sudo virsh snapshot-create-as "${vm}" exam3-ready \
    "Exam 3 pristine: foxtrot fstab broken + root scrambled, echo labdata + SELinux seeded"
done
```

---

## ▶️ RUNNING A PRACTICE EXAM

### Pre-flight

```bash
sudo virsh list --all
sudo virsh snapshot-list rhel10-alpha
```

Access the VMs. Every exam VM has a serial console and key-based SSH for `student` (set in Phase 3.3 / 4.3 / 5.3, or by `rebuild-rhcsa-labs.sh`):

```bash
# SSH: use the DHCP lease until the exam's network task, then the static IP
sudo virsh domifaddr rhel10-alpha                # 192.168.100.1xx before Task 4
ssh student@192.168.100.1xx

# Serial console: GRUB menu, boot messages, login prompt
sudo virsh console rhel10-alpha                  # press Enter if the screen is blank; Ctrl+] to leave

# Graphical console: GRUB menu, plus break-in, emergency and rescue shells
virt-viewer --connect qemu:///system rhel10-alpha
```

Use the graphical console for the GRUB break-in tasks (bravo, charlie), delta's `rescue.target` and foxtrot's emergency mode. Use the serial console for a static-IP mistake or anything else that needs a login while the network is broken. Use SSH for everything else. It gives you scrollback and copy/paste of output, and you can open several sessions.

Or use the Cockpit Virtual Machines UI in a browser at `https://<kvm-host>:9090`.

### Exam-day rules

1. Start a real 150-minute timer for Exams 1–2. **Exam 3 is a 4-hour paper** — either run it in one sitting or split into two timed sittings (Sections 1–6, then 7–11) as its own file recommends.
2. No internet — only `man`, `info`, `/usr/share/doc`.
3. Type every command; no copy-paste from the exam file.
4. Work the correct host — tasks are tagged `(alpha)`, `(bravo)`, `(both)` in Exam 1; `(charlie)`, `(delta)`, `(both)` in Exam 2; `(echo)`, `(foxtrot)`, `(both)` in Exam 3.
5. Reboot-test critical tasks as you go — a broken `fstab` can block boot.
6. Budget roughly 4.3 minutes per task; flag anything over 8 minutes and move on.

### Suggested pacing

| Phase                 | Time budget | Tasks                     |
| --------------------- | ----------- | ------------------------- |
| Read-through          | 5 min       | Skim all 35               |
| Boot/recovery + net   | 25 min      | 1–5                      |
| Users/perms/SSH       | 25 min      | 6–12                     |
| Software management   | 15 min      | 13–15                    |
| Storage (heaviest)    | 35 min      | 16–24                    |
| Services/logging/time | 20 min      | 25–29                    |
| Scripting             | 10 min      | 30–32                    |
| SELinux + Section 11  | 10 min      | 33–35                    |
| Reserve / verify      | 5 min       | Final reboot + spot-check |

---

## ✅ GRADING & VERIFICATION

### The reboot test

RHCSA is graded after a reboot. Most tasks are marked reboot-sensitive. Before scoring:

```bash
sudo virsh reboot rhel10-alpha
sudo virsh reboot rhel10-bravo
```

Wait for both to return, then verify each persistence-marked task.

### Self-grading workflow

1. Reboot both VMs (see above) and wait for them to come back.
2. Run the exam's `exN-verify.sh` on **each** VM (next section) and note the PASS/FAIL counts.
3. Walk the Grading Checklist table in the exam file for the tasks the script does not cover — it is a persistence spot-check, not a full 35-task grader.
4. Mark a task done only if it persisted through reboot where applicable.
5. Tally the score. Pass is 25/35.
6. Log the result in your weekly review note.

### Automated grader — `exN-verify.sh`

`RHCSA-Lab-Scripts/` ships one verifier per exam: `ex1-verify.sh`, `ex2-verify.sh`, `ex3-verify.sh`. Each script prints `PASS`/`FAIL` per check and a summary line (`== N passed, M failed ==`). It reads `hostname -s` and runs only the block for the host it is on (`*alpha*`/`*bravo*`, `*charlie*`/`*delta*`, `*echo*`/`*foxtrot*`), so **copy the same script to both VMs of the exam** and run it on each.

| Exam | Script            | Copy to (VM → IP after the network task)                                      |
| ---- | ----------------- | ------------------------------------------------------------------------------ |
| 1    | `ex1-verify.sh` | `rhel10-alpha` → `192.168.100.10`, `rhel10-bravo` → `192.168.100.20` |
| 2    | `ex2-verify.sh` | `rhel10-charlie` → `10.20.30.11`, `rhel10-delta` → `10.20.30.12`     |
| 3    | `ex3-verify.sh` | `rhel10-echo` → `172.16.40.21`, `rhel10-foxtrot` → `172.16.40.22`    |

#### 1. Find each VM's IP

The static addresses in the table above **only exist after you complete the exam's network task** (Task 4). Until then each VM holds a DHCP lease from `.100–.199`, so scp to that address instead. Both `virsh` commands below return nothing if the VM is shut off, so confirm with `sudo virsh list --all` first. After the network task, use the table (each host bridge is `.1` on the exam subnet, so the VMs are directly reachable):

```bash
sudo virsh domifaddr rhel10-alpha                      # DHCP lease / ARP view
sudo virsh domifaddr rhel10-alpha --source agent       # also works with static IPs (needs qemu-guest-agent)
```

**Optional — pin a predictable DHCP address (pre-Task 4).** Reserve an IP for each VM's MAC in the libvirt network so you always know where to scp, without hunting for a lease. Pick addresses outside the exam's static targets (`.10`/`.20`) so the reservation never collides with the answer:

```bash
sudo virsh domiflist rhel10-alpha                      # note the MAC in the last column
sudo virsh net-update rhcsa-net1 add ip-dhcp-host \
  "<host mac='52:54:00:AA:BB:CC' name='alpha' ip='192.168.100.110'/>" --live --config
# repeat for bravo, e.g. ip='192.168.100.120' with bravo's MAC
```

Then make the VM renew its lease (reboot it, or inside the VM run `sudo nmcli device reapply <iface>` or `sudo nmcli con up "<connection-name>"`). Use `rhcsa-net2` / `rhcsa-net3` for Exams 2 and 3. The reservation lives in the network definition, so it survives `snapshot-revert`, but a fresh `virt-clone` rebuild gets new MACs and needs it re-added. Remove one with the same command using `delete` instead of `add`.

#### 2. SCP the script from the host into the VMs

> **Already there after a rebuild.** `rebuild-rhcsa-labs.sh` copies each exam's grader to `/home/student/exN-verify.sh` (mode 755) offline, before the exam-ready snapshot. Every VM has it, including delta and foxtrot, which have no SSH at the start. It survives `snapshot-revert`, so skip to step 3. Use the `scp` commands below only after you edit a grader, or on VMs built before this change.

Run this **on the KVM host**, from any directory. `RHCSA_SCRIPTS` is the variable you exported in Phase 2; the `student` account from the golden image is the login user.

```bash
# Exam 1 — copy to alpha and bravo
for ip in 192.168.100.10 192.168.100.20; do
  scp "$RHCSA_SCRIPTS/ex1-verify.sh" student@"$ip":~/
done
```

Exams 2 and 3, one VM at a time:

```bash
scp "$RHCSA_SCRIPTS/ex2-verify.sh" student@10.20.30.11:~/     # charlie
scp "$RHCSA_SCRIPTS/ex2-verify.sh" student@10.20.30.12:~/     # delta
scp "$RHCSA_SCRIPTS/ex3-verify.sh" student@172.16.40.21:~/    # echo
scp "$RHCSA_SCRIPTS/ex3-verify.sh" student@172.16.40.22:~/    # foxtrot
```

Tips:

- Accept the host key on first connect, or add `-o StrictHostKeyChecking=accept-new`. The VMs share golden-image host keys but change IP after the network task, so `known_hosts` prompts are normal. Add `-o UserKnownHostsFile=/dev/null` if you would rather not keep the entries.
- Your host key is injected into `student`'s `authorized_keys` before the exam-ready snapshot (Phase 3.3 / 4.3 / 5.3), so no password prompt appears, even after a `snapshot-revert`. VMs built before this change don't have it: run `ssh-copy-id student@<ip>` once, and re-run it after each revert, or rebuild them.
- The destination `~/` is `/home/student`. Copying to `/root` needs root SSH, which the exams may lock down — stay with `student`.

#### 3. Run it inside each VM

The checks read root-only state (`lvs`, `semanage`, `firewall-cmd`, `visudo`, other users' crontabs), so run as root. The file was copied without the execute bit, so call it through `bash`:

```bash
# from the host, without opening an interactive login
ssh -t student@192.168.100.10 'sudo bash ~/ex1-verify.sh'    # alpha
ssh -t student@192.168.100.20 'sudo bash ~/ex1-verify.sh'    # bravo
```

Or log in and run it there:

```bash
ssh student@192.168.100.10
sudo bash ~/ex1-verify.sh
```

Grade both VMs in one pass, keeping a log:

```bash
EXAM=1; IPS=(192.168.100.10 192.168.100.20)      # Exam 2: 10.20.30.11 10.20.30.12 — Exam 3: 172.16.40.21 172.16.40.22
for ip in "${IPS[@]}"; do
  scp -q "$RHCSA_SCRIPTS/ex${EXAM}-verify.sh" student@"$ip":~/
  ssh -t student@"$ip" "sudo bash ~/ex${EXAM}-verify.sh"
done | tee "$HOME/rhcsa-ex${EXAM}-$(date +%F_%H%M).log"
```

Expected output per host:

```text
== Host: alpha ==
  PASS  T3  GRUB_TIMEOUT=10
  FAIL  T4  static IPv4 .10
  ...
== 31 passed, 4 failed ==
```

Grading is a snapshot of the exam state, so do not fix anything yet. Record the failures against the task numbers, then use the exam's answer key.

#### When SSH is not available

The verifiers only work over the network, so some hosts need a workaround during or right after the exam:

| Situation                                                             | What to do                                                                                                                                                                                                                  |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exam 2**delta** — Task 11 sets `AllowUsers root emma frank`  | `student` can no longer log in over SSH. The rebuild already put the grader in `/home/student`, so log in as root on `virsh console` and run `bash /home/student/ex2-verify.sh`. |
| Exam 2**delta** boots to `rescue.target` (pre-condition)      | sshd is not running until Task 2 is done — scp only after the target is fixed.                                                                                                                                             |
| Exam 3**foxtrot** — broken `fstab` / scrambled root (Task 1) | No sshd until Task 1 is fixed. Grade via the graphical console, or after the repair.                                                                                                                                        |
| Static IP task done wrongly (bad address/gateway)                     | The VM is unreachable on its expected IP. Use`sudo virsh console <vm>` and fix networking first — that check will show `FAIL` anyway.                                                                                  |
| The VM was never renamed (Task 4 skipped)                             | The script matches on`hostname -s`; with `rhel10-alpha` it still matches `*alpha*`, so it works — the `T4 hostname` check will simply fail.                                                                        |

> The exam files also embed the same script under their Grading Checklist, if you would rather paste it into a `virsh console` session than copy it over SSH.

---

## 🔄 RESETTING FOR A RETAKE

```bash
# Exam 1 reset
for vm in rhel10-alpha rhel10-bravo; do
  sudo virsh destroy "${vm}" 2>/dev/null || true
  sudo virsh snapshot-revert "${vm}" exam1-ready
  sudo virsh start "${vm}"
done
echo "Exam 1 reset to pristine."
```

```bash
# Exam 2 reset
for vm in rhel10-charlie rhel10-delta; do
  sudo virsh destroy "${vm}" 2>/dev/null || true
  sudo virsh snapshot-revert "${vm}" exam2-ready
  sudo virsh start "${vm}"
done
echo "Exam 2 reset to pristine."
```

```bash
# Exam 3 reset
for vm in rhel10-echo rhel10-foxtrot; do
  sudo virsh destroy "${vm}" 2>/dev/null || true
  sudo virsh snapshot-revert "${vm}" exam3-ready
  sudo virsh start "${vm}"
done
echo "Exam 3 reset to pristine."
```

> Reverting takes about 2 seconds versus roughly 20 minutes to rebuild. This is the single biggest time-saver in your practice loop.

---

## 🔄🧱 REBUILDING EXAM VMS FROM AN UPDATED GOLDEN IMAGE

> Use this instead of **RESETTING FOR A RETAKE** whenever the golden image itself changed (see Phase 0.7). A `snapshot-revert` only restores an exam VM's *own* prior state — it never pulls in golden's updates. Only a fresh `virt-clone` does that, which is why this is a full teardown + reclone, not a quick revert.

### Exam 1 (alpha & bravo)

```bash
# Tear down
for vm in rhel10-alpha rhel10-bravo; do
  sudo virsh destroy "${vm}" 2>/dev/null || true
  # Eject the DVD first: --remove-all-storage deletes every file the domain uses, the shared ISO included
  sudo virsh change-media "${vm}" sda --eject --config 2>/dev/null || true
  sudo virsh undefine "${vm}" --remove-all-storage --snapshots-metadata 2>/dev/null || true
done

# Re-clone from the updated golden
sudo virt-clone --original rhel10-golden --name rhel10-alpha \
  --file /home/libvirt/images/rhel10-alpha.qcow2
sudo virt-clone --original rhel10-golden --name rhel10-bravo \
  --file /home/libvirt/images/rhel10-bravo.qcow2

# Then repeat Phase 3.2 – 3.6: network, hostname/mem/vcpus, extra disks,
# bravo's scrambled root password, DVD ISO on alpha + bravo, start + exam1-ready snapshot.
```

### Exam 2 (charlie & delta)

```bash
# Tear down
for vm in rhel10-charlie rhel10-delta; do
  sudo virsh destroy "${vm}" 2>/dev/null || true
  # Eject the DVD first: --remove-all-storage deletes every file the domain uses, the shared ISO included
  sudo virsh change-media "${vm}" sda --eject --config 2>/dev/null || true
  sudo virsh undefine "${vm}" --remove-all-storage --snapshots-metadata 2>/dev/null || true
done

# Re-clone from the updated golden
sudo virt-clone --original rhel10-golden --name rhel10-charlie \
  --file /home/libvirt/images/rhel10-charlie.qcow2
sudo virt-clone --original rhel10-golden --name rhel10-delta \
  --file /home/libvirt/images/rhel10-delta.qcow2

# Then repeat Phase 4.2 – 4.7: network, hostname/mem/vcpus, extra disks,
# charlie's scrambled root password, delta's rescue.target, DVD ISO on charlie + delta,
# start + exam2-ready snapshot.
```

### Exam 3 (echo & foxtrot)

```bash
# Tear down
for vm in rhel10-echo rhel10-foxtrot; do
  sudo virsh destroy "${vm}" 2>/dev/null || true
  # Eject the DVD first: --remove-all-storage deletes every file the domain uses, the shared ISO included
  sudo virsh change-media "${vm}" sda --eject --config 2>/dev/null || true
  sudo virsh undefine "${vm}" --remove-all-storage --snapshots-metadata 2>/dev/null || true
done

# Re-clone from the updated golden
sudo virt-clone --original rhel10-golden --name rhel10-echo \
  --file /home/libvirt/images/rhel10-echo.qcow2
sudo virt-clone --original rhel10-golden --name rhel10-foxtrot \
  --file /home/libvirt/images/rhel10-foxtrot.qcow2

# Then repeat Phase 5.2 – 5.6: network, hostname/serial console/SSH key/mem/vcpus,
# extra disks, DVD ISO on echo + foxtrot, foxtrot's broken fstab + scrambled root,
# echo's labdata.service + SELinux seeding over SSH, start + exam3-ready snapshot.
```

> **Verify no orphans were left behind:** `sudo virsh vol-list homepool` should show only `rhel10-{host}.qcow2` names. Anything else (e.g. a stray `rhhost-*.qcow2`) is leftover from outside this naming convention — confirm no domain still references it (`sudo virsh dumpxml <domain> | grep qcow2`) before reclaiming the space with `sudo virsh vol-delete --pool homepool <file>`.

---

## 🧰 QUICK-REFERENCE: FULL REBUILD IN ONE BLOCK

For rebuilding everything from scratch after a golden-image update:

> Also shipped as `RHCSA-Lab-Scripts/rebuild-rhcsa-labs.sh`. It finds its sibling scripts (`add-disk.sh`, `vm-serial-console.sh`, `ex3-seed-echo.sh`) beside itself, so no `RHCSA_SCRIPTS` is needed. Run it as your normal user, not with `sudo`: it calls `sudo` itself, and it needs your SSH key pair (`~/.ssh/id_ed25519`, or set `SSH_PUBKEY=/path/to/key.pub`).

> **Fully unattended, all three exams.** Exam 1/2 pre-conditions and foxtrot's broken `fstab` + scrambled root are set offline with `virt-customize`. Echo's Exam 3 seeding (`labdata.service`, the httpd SELinux violations) needs `dnf`, so the script boots echo, waits for SSH, pipes `ex3-seed-echo.sh` into `sudo bash`, and powers it off before the snapshot. Packages come from the attached DVD through a temporary repo, so no subscription is needed and no `.repo` file is left behind for Task 17.

```bash
#!/usr/bin/env bash
# rebuild-rhcsa-labs.sh — full teardown + rebuild of all three exam environments
# Run as your normal user (it calls sudo itself) so SSH_PUBKEY resolves to YOUR key.
set -euo pipefail

POOL=/home/libvirt/images
DVD_ISO=/home/libvirt/iso/rhel-10.2-x86_64-dvd.iso    # README Phase 2.5
SCRIPTS="$(dirname "$(readlink -f "$0")")"              # sibling scripts, wherever the repo is cloned
ADDDISK="${SCRIPTS}/add-disk.sh"
SSH_PUBKEY="${SSH_PUBKEY:-$HOME/.ssh/id_ed25519.pub}"   # injected for 'student' on every exam VM
SSH_KEY="${SSH_PUBKEY%.pub}"
SSH_OPTS=(-i "${SSH_KEY}" -o BatchMode=yes -o ConnectTimeout=5
          -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR)
ALL_VMS=(rhel10-alpha rhel10-bravo rhel10-charlie rhel10-delta rhel10-echo rhel10-foxtrot)

[[ -f ${DVD_ISO} ]] || {
  echo "DVD ISO not found: ${DVD_ISO}. Download it first (README Phase 2.5, rhel10-dvd-download.sh)." >&2
  exit 1
}

[[ -r ${SSH_PUBKEY} && -r ${SSH_KEY} ]] || {
  echo "SSH key pair not found: ${SSH_KEY}{,.pub}. Create one (ssh-keygen -t ed25519) or set SSH_PUBKEY." >&2
  exit 1
}

# Golden must carry an NM keyfile profile that is not pinned to golden's MAC, or every
# clone boots with no network (virt-sysprep's net-nmconn op deletes them; see README 0.7).
check_golden_network() {
  local dir=/etc/NetworkManager/system-connections f ok=0
  for f in $(sudo virt-ls -d rhel10-golden "${dir}" 2>/dev/null | grep '\.nmconnection$'); do
    if sudo virt-cat -d rhel10-golden "${dir}/${f}" | grep -q '^mac-address='; then
      echo "golden: ${f} is pinned to a MAC address; clones will not match it" >&2
    else
      echo "golden: network profile ${f} OK"
      ok=1
    fi
  done
  (( ok )) || {
    echo "golden has no usable NM profile in ${dir}. Re-add one (README 0.7) and re-sysprep with -net-nmconn before rebuilding." >&2
    exit 1
  }
}

teardown() {
  for vm in "$@"; do
    sudo virsh destroy "${vm}" 2>/dev/null || true
    # Eject the DVD first: --remove-all-storage deletes every file the domain uses, the shared ISO included
    sudo virsh change-media "${vm}" sda --eject --config 2>/dev/null || true
    sudo virsh undefine "${vm}" --remove-all-storage --snapshots-metadata 2>/dev/null || true
  done
}

# Wait for a DHCP lease and a working SSH login as student; prints the IP
wait_for_ssh() {
  local vm=$1 ip=""
  for _ in $(seq 60); do
    ip=$(sudo virsh domifaddr "${vm}" 2>/dev/null | awk '/ipv4/ {sub(/\/.*/, "", $4); print $4; exit}')
    if [[ -n ${ip} ]] && ssh "${SSH_OPTS[@]}" student@"${ip}" true 2>/dev/null; then
      echo "${ip}"
      return 0
    fi
    sleep 5
  done
  echo "${vm}: no SSH after 5 minutes (try: sudo virsh console ${vm})" >&2
  return 1
}

wait_for_shutoff() {
  local vm=$1
  for _ in $(seq 60); do
    [[ $(sudo virsh domstate "${vm}") == "shut off" ]] && return 0
    sleep 2
  done
  echo "${vm}: still running after 2 minutes" >&2
  return 1
}

echo "== Checking golden network profile =="
[[ $(sudo virsh domstate rhel10-golden) == "shut off" ]] || {
  echo "rhel10-golden is running; shut it down before rebuilding" >&2
  exit 1
}
check_golden_network

echo "== Tearing down existing exam VMs =="
teardown "${ALL_VMS[@]}"

echo "== Cloning Exam 1 VMs =="
sudo virt-clone --original rhel10-golden --name rhel10-alpha --file ${POOL}/rhel10-alpha.qcow2
sudo virt-clone --original rhel10-golden --name rhel10-bravo --file ${POOL}/rhel10-bravo.qcow2

echo "== Cloning Exam 2 VMs =="
sudo virt-clone --original rhel10-golden --name rhel10-charlie --file ${POOL}/rhel10-charlie.qcow2
sudo virt-clone --original rhel10-golden --name rhel10-delta   --file ${POOL}/rhel10-delta.qcow2

echo "== Cloning Exam 3 VMs =="
sudo virt-clone --original rhel10-golden --name rhel10-echo    --file ${POOL}/rhel10-echo.qcow2
sudo virt-clone --original rhel10-golden --name rhel10-foxtrot --file ${POOL}/rhel10-foxtrot.qcow2

echo "== Networking =="
# Move golden's single NIC (enp1s0) from 'default' onto the exam network. --edit keeps its
# MAC and PCI slot, so the guest still sees enp1s0 and its DHCP profile still applies.
declare -A NET_OF=([rhel10-alpha]=rhcsa-net1 [rhel10-bravo]=rhcsa-net1 [rhel10-charlie]=rhcsa-net2
                   [rhel10-delta]=rhcsa-net2 [rhel10-echo]=rhcsa-net3 [rhel10-foxtrot]=rhcsa-net3)
for vm in "${ALL_VMS[@]}"; do
  sudo virt-xml "${vm}" --edit --network network="${NET_OF[${vm}]}"
done

echo "== Hostnames, serial console, student SSH key, grader script =="
# Grader is copied offline: delta (rescue.target) and foxtrot (broken fstab) have no sshd yet
declare -A EXAM_OF=([rhel10-alpha]=1 [rhel10-bravo]=1 [rhel10-charlie]=2
                    [rhel10-delta]=2 [rhel10-echo]=3 [rhel10-foxtrot]=3)
for vm in "${ALL_VMS[@]}"; do
  grader="ex${EXAM_OF[${vm}]}-verify.sh"
  sudo virt-customize -d "${vm}" --hostname "${vm}" \
    --run "${SCRIPTS}/vm-serial-console.sh" \
    --ssh-inject "student:file:${SSH_PUBKEY}" \
    --upload "${SCRIPTS}/${grader}:/home/student/${grader}" \
    --run-command "chown student:student /home/student/${grader} && chmod 755 /home/student/${grader}"
done

echo "== Disks =="
sudo "${ADDDISK}" rhel10-alpha   sdb 10
sudo "${ADDDISK}" rhel10-bravo   sdb 10
sudo "${ADDDISK}" rhel10-bravo   sdc 5
sudo "${ADDDISK}" rhel10-charlie sdb 8
sudo "${ADDDISK}" rhel10-charlie sdc 6
sudo "${ADDDISK}" rhel10-charlie sdd 4
sudo "${ADDDISK}" rhel10-delta   sdb 8
sudo "${ADDDISK}" rhel10-echo    vdb 8
sudo "${ADDDISK}" rhel10-echo    vdc 6
sudo "${ADDDISK}" rhel10-foxtrot vdb 8

echo "== Attaching DVD ISO to every exam VM (local repo source for all nodes) =="
# sda is the golden image's built-in CD-ROM drive, so insert media rather than attach a new disk
for vm in "${ALL_VMS[@]}"; do
  sudo virsh change-media "${vm}" sda \
    "${DVD_ISO}" --insert --config
done

echo "== Seeding Exam 1/2 pre-conditions (offline, no boot needed) =="
# alpha T24: faults to diagnose. /srv/webcontent is owned by no package, so no rpm install resets it
sudo virt-customize -d rhel10-alpha \
  --run-command 'mkdir -p /srv/webcontent && chown nobody:nobody /srv/webcontent && chmod 777 /srv/webcontent' \
  --run-command 'install -m 777 /dev/null /tmp/badperms'
sudo virt-customize -d rhel10-bravo   --root-password "password:$(openssl rand -base64 24)"
sudo virt-customize -d rhel10-charlie --root-password "password:$(openssl rand -base64 24)" \
  --run "${SCRIPTS}/ex2-seed-t24.sh"         # Task 24: broken /opt/finance permissions
sudo virt-customize -d rhel10-delta   --run-command 'systemctl set-default rescue.target'

echo "== Seeding Exam 3 foxtrot (offline): bogus fstab entry + scrambled root =="
sudo virt-customize -d rhel10-foxtrot \
  --append-line '/etc/fstab:UUID=deadbeef-0000-0000-0000-000000000000 /mnt/archive xfs defaults 0 0' \
  --root-password "password:$(openssl rand -base64 24)"

echo "== Seeding Exam 3 echo (over SSH): labdata.service + SELinux violations =="
sudo virsh start rhel10-echo
ECHO_IP=$(wait_for_ssh rhel10-echo)
ssh "${SSH_OPTS[@]}" student@"${ECHO_IP}" 'sudo bash -s' < "${SCRIPTS}/ex3-seed-echo.sh"
ssh "${SSH_OPTS[@]}" student@"${ECHO_IP}" 'sudo systemctl poweroff' || true
wait_for_shutoff rhel10-echo

echo "== Confirming all exam VMs are shut off =="
for vm in "${ALL_VMS[@]}"; do
  wait_for_shutoff "${vm}"
done

echo "== Snapshotting exam-ready states (VMs shut off; a revert also leaves them off) =="
sudo virsh snapshot-create-as rhel10-alpha   exam1-ready "Exam 1 pristine"
sudo virsh snapshot-create-as rhel10-bravo   exam1-ready "Exam 1 pristine"
sudo virsh snapshot-create-as rhel10-charlie exam2-ready "Exam 2 pristine"
sudo virsh snapshot-create-as rhel10-delta   exam2-ready "Exam 2 pristine"
sudo virsh snapshot-create-as rhel10-echo    exam3-ready \
  "Exam 3 pristine: echo labdata + SELinux seeded"
sudo virsh snapshot-create-as rhel10-foxtrot exam3-ready \
  "Exam 3 pristine: foxtrot fstab broken + root scrambled"

echo "== DONE. All six VMs are built, seeded, snapshotted and shut off. =="
echo "==   Start:   sudo virsh start <vm> =="
echo "==   Console: sudo virsh console <vm>   (GRUB menu, boot messages and login on serial) =="
echo "==   SSH:     ssh student@<ip>           (key-based; find the IP with: sudo virsh domifaddr <vm>) =="
```

---

## 🚨 TROUBLESHOOTING

| Symptom                                                                               | Cause / Fix                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Disks show as`/dev/vdb` not `/dev/sdb`                                            | Used virtio bus. Re-attach with SATA bus, or adapt the task text                                                                                                                                                                                                                                                                                                           |
| delta boots to multi-user, not rescue                                                 | `set-default rescue.target` did not apply — re-run the virt-customize step                                                                                                                                                                                                                                                                                              |
| Cannot break into bravo/charlie                                                       | Password was not scrambled — re-run with a fresh`openssl rand`                                                                                                                                                                                                                                                                                                          |
| Two exams' VMs see each other                                                         | Wrong network — alpha/bravo on`rhcsa-net1`, charlie/delta on `rhcsa-net2`, echo/foxtrot on `rhcsa-net3`                                                                                                                                                                                                                                                             |
| `snapshot-revert` fails: domain running                                             | Run`virsh destroy <vm>` first, then revert                                                                                                                                                                                                                                                                                                                               |
| Static IP task breaks SSH access                                                      | Expected — use`virsh console` until the network task is done                                                                                                                                                                                                                                                                                                            |
| `virsh console` connects but stays blank                                            | Press Enter, since the VM may still be booting. If it stays blank, the VM was built without `vm-serial-console.sh` (no `console=ttyS0`). Get in with SSH or Cockpit and run the script's commands by hand with sudo, or shut the VM off and run `sudo virt-customize -d <vm> --run "$RHCSA_SCRIPTS/vm-serial-console.sh"`. Then re-take the `examN-ready` snapshot |
| `ssh student@<ip>` asks for a password                                              | The VM predates `--ssh-inject`. Run `ssh-copy-id student@<ip>`, or rebuild with `rebuild-rhcsa-labs.sh`                                                                                                                                                                                                                                                              |
| Reboot test wipes a completed task                                                    | The task was not made persistent — redo it correctly                                                                                                                                                                                                                                                                                                                      |
| GRUB edit will not accept the break-in args                                           | Press`e` at the boot menu, edit the `linux` line, then `Ctrl+X`                                                                                                                                                                                                                                                                                                      |
| Extra disks missing after revert                                                      | Snapshot was taken before disks attached — re-take the exam-ready snapshot                                                                                                                                                                                                                                                                                                |
| `dnf repolist` shows no `BaseOS`/`AppStream`                                    | DVD not attached or not mounted — check`virsh domblklist <vm>`, then `mount /dev/sr0 /mnt/rhel10iso` and `dnf clean all`                                                                                                                                                                                                                                            |
| DVD ISO gone after`snapshot-revert`                                                 | Media was attached*after* the exam-ready snapshot — re-attach, then re-take the `examN-ready` snapshot                                                                                                                                                                                                                                                                |
| Boot into emergency mode after adding ISO to`/etc/fstab`                            | Hardcoded`/dev/sr0` mount with no disc present — add `nofail` to the fstab options                                                                                                                                                                                                                                                                                    |
| EPEL step (Task 13 "if connected") fails offline                                      | Expected — EPEL is an internet-only Fedora repo and is**not** on the DVD; skip it in offline runs                                                                                                                                                                                                                                                                   |
| `curl`/API download returns null `href`                                           | Access token expired (15-min life) or wrong checksum — re-run the token step and re-copy the**DVD** SHA-256                                                                                                                                                                                                                                                         |
| Kickstart install hangs /`%packages` fails with "cannot find repo"                  | Used the**Boot ISO** with a kickstart — Boot ISO has no packages. Use the **DVD ISO** (`--location …-dvd.iso`) or switch to Path A                                                                                                                                                                                                                         |
| Path A: "Error setting up base repository"                                            | Boot ISO can't reach packages — register via*Connect to Red Hat* or set a valid network Installation Source                                                                                                                                                                                                                                                             |
| `subscription-manager register` / `ping` fails "Network is unreachable" on golden | `virt-sysprep`'s `dhcp-client-state` cleanup left the interface without a lease on this boot — check `ip a`, then `sudo nmcli device connect <iface>`. If that fails, confirm the host's `default` libvirt network is active (`sudo virsh net-list --all`)                                                                                                    |
| DVD ISO vanished from `/home/libvirt/iso`; rebuild fails with `Cannot access storage file '...-dvd.iso'` | An older teardown ran `virsh undefine --remove-all-storage` while the DVD was still inserted, which deletes the ISO too. The teardown now ejects `sda` first. Re-download the DVD (Phase 2.5) and re-run the rebuild |
| Orphaned`.qcow2` files remain after `virsh undefine --remove-all-storage`         | Domain's disk didn't follow the`rhel10-{host}` naming convention (e.g. an old `rhhost-*` file) — confirm no domain references it (`sudo virsh dumpxml <domain> \| grep qcow2`), then `sudo virsh vol-delete --pool homepool <file>`                                                                                                                                |

---

## 🔍 HANDY VIRSH & VIRT-* COMMANDS (Investigative Toolkit)

> A grab-bag of `virsh`/`virt-*`/`qemu-img` commands beyond what the workflows above already use — for diagnosing a stuck VM, inspecting a disk without booting it, or finding an IP without logging in.

### Listing existing VMs (start here — most commands below need a name)

```bash
sudo virsh list                  # running VMs only
sudo virsh list --all            # running + shut off — the one you'll use most
sudo virsh list --all --name     # bare names only, no state/ID columns — good for scripting/copy-paste
sudo virsh list --autostart      # which VMs are set to start on host boot
```

> **Why `sudo` matters here:** these VMs were built with `sudo virt-install`/`sudo virt-clone`, so they live under the **system** libvirt instance (`qemu:///system`). Running `virsh list` as a plain user connects to your own separate, empty **session** instance (`qemu:///session`) by default and silently returns zero VMs — not an error, just the wrong scope. Always prefix `sudo`, or set `export LIBVIRT_DEFAULT_URI="qemu:///system"` in your shell profile to make plain `virsh` target the right instance.

### Domain inspection

```bash
sudo virsh dumpxml <vm>          # full XML config — network, disks, boot order, everything
sudo virsh domstate <vm>         # just the state (running / shut off / paused)
sudo virsh domstats <vm>         # live CPU/memory/block/net stats
sudo virsh domuuid <vm>
sudo virsh nodeinfo              # the HOST's own CPU/memory capacity
sudo virsh edit <vm>             # safely edit a domain's XML — validates before applying
```

### Finding an IP without logging in

```bash
sudo virsh net-dhcp-leases rhcsa-net1        # current DHCP leases on that network
sudo virsh domifaddr <vm>                    # IP as seen via ARP/lease table
sudo virsh domifaddr <vm> --source agent     # more reliable, works with static IPs too — needs qemu-guest-agent running
```

### Sending input without a working console/network

```bash
sudo virsh console <vm>                                         # attach to serial console (Ctrl+] to exit)
sudo virsh send-key <vm> KEY_CTRL KEY_ALT KEY_F2                 # send a raw key combo — handy if a console looks frozen
sudo virsh qemu-agent-command <vm> '{"execute":"guest-info"}'    # query the guest OS via the agent
```

### Snapshots (beyond create / revert / list)

```bash
sudo virsh snapshot-current <vm>                        # which snapshot is currently active
sudo virsh snapshot-dumpxml <vm> <snapshot>             # inspect a snapshot's metadata
sudo virsh snapshot-list <vm> --tree                    # see parent/child snapshot relationships
sudo virsh snapshot-delete <vm> <snapshot> --children   # delete a snapshot and everything descended from it
```

### Disk inspection without booting the VM

These come from `libguestfs-tools` (already installed per Phase 0.1) and read a qcow2 disk directly off the filesystem — no VM boot required:

```bash
sudo qemu-img info /home/libvirt/images/rhel10-alpha.qcow2    # virtual size, actual size, backing file, format
sudo qemu-img check /home/libvirt/images/rhel10-alpha.qcow2   # verify image integrity / corruption check

sudo virt-filesystems --all -l -d rhel10-alpha    # list partitions/LVs/filesystems inside a powered-off disk
sudo virt-df -d rhel10-alpha                      # disk usage inside a powered-off VM — like `df` without booting
sudo virt-cat -d rhel10-alpha /etc/fstab          # read a file straight off an offline disk
sudo virt-edit -d rhel10-alpha /etc/fstab         # edit a file on an offline disk
sudo guestfish --ro -a rhel10-alpha.qcow2 -i      # interactive read-only shell into the disk for deeper poking
```

> This is exactly what saves you when a bad `/etc/fstab` edit drops a VM into emergency mode — fix it with `virt-edit` instead of fighting an emergency shell or a rescue boot.

### Storage pools & volumes

```bash
sudo virsh pool-list --details                     # pools with capacity/allocation/available, not just names
sudo virsh vol-info --pool homepool rhel10-alpha.qcow2
sudo virsh vol-clone --pool homepool rhel10-golden.qcow2 rhel10-test.qcow2   # clone a raw volume (bypasses virt-clone's domain-aware MAC/UUID handling)
```

### Bulk operations / scripting

```bash
sudo virsh list --all --name             # bare names only — good for looping
for vm in $(sudo virsh list --all --name); do echo "== $vm =="; sudo virsh dominfo "$vm"; done
```

### Performance monitoring

```bash
sudo virt-top               # top-like live view across all running VMs
sudo virsh dommemstat <vm>  # memory ballooning stats
sudo virsh cpu-stats <vm>   # per-vCPU usage time
```

### When a VM won't start — where to actually look

```bash
sudo journalctl -u libvirtd -e               # libvirtd's own errors (permissions, storage, XML validation)
sudo tail -f /var/log/libvirt/qemu/<vm>.log  # the VM's own qemu process log — usually has the real reason
```

### Backing up / restoring a domain definition

```bash
sudo virsh dumpxml <vm> > /home/libvirt/backups/<vm>.xml    # back up just the domain config (not the disk)
sudo virsh define /home/libvirt/backups/<vm>.xml            # re-register a domain from that XML backup
```

> Only useful if the domain was undefined **without** `--remove-all-storage` — with that flag the disk is gone too, so there's nothing left to reattach.

---

## 📅 HOW THIS FITS THE CERT TIMELINE

Per *RHCA in Ansible - Certification Path Timeline* (Obsidian vault note):

- RHCSA (EX200) is the prerequisite.
- Use Exam 1 first (foundational methods: init=/bin/bash, fdisk, simple LVM).
- Use Exam 2 second (advanced variants: parted, striped LVM, ACLs, rich rules).
- Use Exam 3 third — a gap-fill paper covering the ~26 of 35 EX200 objectives Exams 1–2 never touched (I/O redirection, grep/regex, tar, unaided SELinux/service diagnosis, `grubby`, LV shrink, bind mounts, `/etc/cron.d`, and more). Expect a low first score (15–20/35) — that's the diagnostic working, not a failure.
- Aim to pass all three practice exams at 25–30/35 or better before booking the real EX200.
- The `rhel10-golden` image built in Phase 0 is reused by the RHCA lab — the RHCA guide references it rather than rebuilding.

### Recommended drill sequence

Measured in study time, not calendar dates. A full exam run is 3 hours, the length of the real EX200. Hours are rough; move to the next stage when you hit its target, not when the hours run out.

| Stage | Study time | Activity                                                  | Move on when                        |
| ----- | ---------- | --------------------------------------------------------- | ----------------------------------- |
| 1     | ~6 h       | Exam 1 with the answer key open; read every explanation   | Each task makes sense               |
| 2     | ~3 h       | Revert; Exam 1 timed, `man` pages only; self-grade      | Weak sections noted                 |
| 3     | ~3 h       | Revert; redo only the failed Exam 1 tasks                 | 25/35 or better                     |
| 4     | ~6 h       | Exam 2 with the answer key open                           | Each task makes sense               |
| 5     | ~6 h       | Exam 2 timed and `man`-only, then redo failed tasks     | 25/35 or better                     |
| 6     | ~8 h       | Exam 3 with the answer key open (gap-fill, densest paper) | Each task makes sense               |
| 7     | ~6 h       | Exam 3 timed and `man`-only, then redo failed tasks     | 25/35 or better                     |
| 8     | ~9 h       | All three back-to-back, timed and `man`-only            | 30/35+ on each; book the real EX200 |
| 9     | ~2 h       | Light review of weak tasks only                           | Take the real EX200                 |

---

## 🔗 Related Notes

- 📄 [RHCSA Practice Exam 1 - RHEL 10](<RHCSA%20Practice%20Exam%201%20-%20RHEL%2010.md>) — 35 tasks, alpha/bravo
- 📄 [RHCSA Practice Exam 2 - RHEL 10](<RHCSA%20Practice%20Exam%202%20-%20RHEL%2010.md>) — 35 tasks, charlie/delta
- 📄 [RHCSA Practice Exam 3 - RHEL 10](<RHCSA%20Practice%20Exam%203%20-%20RHEL%2010.md>) — 35 tasks (gap-fill), echo/foxtrot
- 📄 *RHCA Practice Lab - Node Setup Guide* (Obsidian vault note) — reuses the golden image from Phase 0 here
- 📄 *RHCA in Ansible - Certification Path Timeline* (Obsidian vault note) — where RHCSA fits in the RHCA journey

---

*Setup and usage guide created 2026-07-08, updated 2026-09-22 to add Exam 3. Golden image build lives here; RHCA lab work builds on it. Covers RHCSA Practice Exam 1 (alpha/bravo), Exam 2 (charlie/delta), and Exam 3 (echo/foxtrot) on RHEL 10.*
