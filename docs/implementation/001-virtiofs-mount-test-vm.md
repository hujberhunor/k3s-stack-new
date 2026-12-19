# 001: VirtioFS mounts on the test VM

- **Date:** 2026-12-19
- **Decision:** [[decisions/001-vm-storage-virtiofs]]
- **Issues:** Not recorded

## Goal and outcome

Goal: prove manually that a Proxmox host directory can be shared into a KVM VM with VirtioFS and mounted in the guest, before automating it with OpenTofu and Ansible.

Outcome: both shares are mounted in the guest `k3s-1`, a file written in the guest appears on the host, and the mounts come back automatically after a guest reboot through `/etc/fstab`.

## Resources

- Proxmox host `globalstarving`
- Test VM 250 `k3s-1` (Debian 13, `global` user, 4 cores, 4096 MiB RAM, 32 GB root disk on `local-lvm`, `vmbr0`, `192.168.1.250/24`). This is a test VM, not one of the final cluster nodes on `vmbr1`.
- Directory mappings: `k3s-data` -> `/mnt/data-store/k3s`, `k3s-nvme` -> `/mnt/nvme-store/k3s`

## Procedure

| # | Run from | Command / action | Result |
|---|---|---|---|
| 1 | `PROXMOX_HOST` (root) | `pveversion` (must be 8.4+) | Not captured |
| 2 | `PROXMOX_HOST` (root) | `mkdir -p /mnt/data-store/k3s /mnt/nvme-store/k3s` | `ls -ld` shows both directories, `drwxr-xr-x root root` |
| 3 | `PROXMOX_HOST` web UI | Datacenter -> Resource Mappings -> Directory -> Add, two mappings | `pvesh get /cluster/mapping/dir` listed `k3s-nvme` and `k3s-hdd`, node `globalstarving` |
| 4 | `PROXMOX_HOST` web UI | Renamed `k3s-hdd` to `k3s-data` for consistency | Done by the user; listing after the rename not captured |
| 5 | `PROXMOX_HOST` (root), target VM 250 | `qm set 250 --virtiofs0 k3s-data` and `qm set 250 --virtiofs1 k3s-nvme` | Output confirmed both devices; `grep virtiofs /etc/pve/qemu-server/250.conf` shows `virtiofs0: k3s-data`, `virtiofs1: k3s-nvme` |
| 6 | `PROXMOX_HOST` (root), target VM 250 | `qm stop 250 && qm start 250` | VM restarted (cloud-init ISO regenerated) |
| 7 | VM `k3s-1` (`global`, sudo) | `sudo mkdir -p /mnt/data-store /mnt/nvme-store` | Not captured |
| 8 | VM `k3s-1` (`global`, sudo) | `sudo mount -t virtiofs k3s-data /mnt/data-store` and `sudo mount -t virtiofs k3s-nvme /mnt/nvme-store` | Success, see Verification |
| 9 | VM `k3s-1` | `echo hello \| sudo tee /mnt/nvme-store/teszt.txt` | `hello` |
| 10 | VM `k3s-1` (sudo) | Add the two `virtiofs` lines to `/etc/fstab` (exact lines under Verification) | Present; the command that added them was Not captured |

## Problem and resolution

**Symptom:** the first `mount -t virtiofs k3s-data ...` and `k3s-nvme ...` failed with `wrong fs type, bad option, bad superblock ... missing codepage or helper program`. The following `echo hello | sudo tee ...` still succeeded and `df` showed `/dev/sda1`.

**Root cause:** the VM config (`/etc/pve/local/qemu-server/250.conf`) had no `virtiofsN` entries, so the guest had no VirtioFS device. The `hello` file went to the guest root disk because the mount had failed.

**Resolution:** attach the mappings with `qm set` (steps 5-6), fully stop and start the VM, then mount again.

## Verification

Guest, after the successful mount:

```text
Filesystem      Size  Used Avail Use% Mounted on
k3s-data        1.8T  1.4T  340G  81% /mnt/data-store
k3s-nvme         98G   25G   69G  27% /mnt/nvme-store
```

Host (`PROXMOX_HOST`): `cat /mnt/nvme-store/k3s/teszt.txt` printed `hello`.

Second write test: `echo ok | sudo tee /mnt/nvme-store/mount-teszt.txt` in the guest, then `cat /mnt/nvme-store/k3s/mount-teszt.txt` on the host printed `ok`.

Guest, `findmnt` (run separately for each mount point):

```text
TARGET          SOURCE   FSTYPE   OPTIONS
/mnt/nvme-store k3s-nvme virtiofs rw,relatime
TARGET          SOURCE   FSTYPE   OPTIONS
/mnt/data-store k3s-data virtiofs rw,relatime
```

Guest, `grep virtiofs /etc/fstab`:

```text
k3s-data /mnt/data-store virtiofs defaults,nofail 0 0
k3s-nvme /mnt/nvme-store virtiofs defaults,nofail 0 0
```

Guest, after a reboot (`uptime -s` printed `2026-12-19 20:31:12` in the guest clock, which appears to be UTC; the reboot command itself was Not captured). From an SSH session from the Proxmox host (`ssh global@192.168.1.250`):

```text
$ findmnt /mnt/nvme-store
/mnt/nvme-store k3s-nvme virtiofs rw,relatime
$ findmnt /mnt/data-store
/mnt/data-store k3s-data virtiofs rw,relatime
$ cat /mnt/nvme-store/mount-teszt.txt
ok
```

Observation: `ls -l /mnt/nvme-store` in the guest showed an empty directory and no `k3s` entry, because the guest mount point is the share root (host `/mnt/nvme-store/k3s`) and the test files had been removed. The other host directories (Nextcloud, Jellyfin data and so on) are not visible in the guest.

Note: the guest path `/mnt/nvme-store/k3s/teszt.txt` does not exist, because the guest mount point is the root of the share (`/mnt/nvme-store` = host `/mnt/nvme-store/k3s`).

## Remaining

- Clean up the test file `/mnt/nvme-store/mount-teszt.txt` (host path `/mnt/nvme-store/k3s/mount-teszt.txt`).
- The share content is `root:root`; a non-root guest user cannot write without `sudo` (`touch` as `global` returned `Permission denied`). Ownership handling for pods is not decided yet.
- Automation: OpenTofu directory mappings and `virtiofs` blocks, and an Ansible mount role.
- `pveversion` output was not captured.
