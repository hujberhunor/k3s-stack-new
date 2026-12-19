# ADR-0001: Tartós tárolás a K3s VM-eknek (VirtioFS)

- **Dátum:** 2026-12-19
- **Státusz:** Elfogadva. A kézi PoC kész a `k3s-1` teszt VM-en (VM 250, Debian 13).

## Mi készült el

- A PVE hoston két directory mapping létezik: `k3s-data` és `k3s-nvme`.
- A teszt VM-hez mindkettő csatolva van (`virtiofs0`, `virtiofs1`).
- A guestben a két mount működik: egy fájl, amit a guestben írtam, megjelent a hoston.
- Az fstab sorok megvannak (lásd a setupot), a reboot utáni ellenőrzés még hátravan.

Ami még **nincs** kész: a K3s, az OpenTofu és az Ansible automatizálás, a statikus PV-k.

## Kiinduló probléma

A K3s node-ok eldobható KVM VM-ek, de az adatnak túl kell élnie az újraépítésüket (a fő thesis-mérés: `make up` után az adat kézi lépés nélkül visszajön). Az adatnak ezért a PVE hoston kell élnie (HDD és NVMe), a VM-ek csak csatolják.

Az eredeti terv hibája: az LXC bind mount (`lxc.mount.entry`) VM-nél nem működik, mert a VM külön kernelt használ.

## Lehetőségek, előnyök és hátrányok

| Megoldás | Előny | Hátrány |
|---|---|---|
| Virtuális blokk disk | Natív sebesség | Az adat a VM-hez kötött, node-ok között nem osztható |
| NFS a hoston | Elterjedt, később külön gépre mozgatható | Hálózati réteg, tűzfalszabály a `vmbr1`-ről, UID- és zárolási kérdések DB-nél |
| **VirtioFS** | Nincs hálózati függés, közel natív sebesség, OpenTofuból kezelhető, az adat a VM-től függetlenül él | PVE 8.4+ kell, nincs live migration, nincs UID-fordítás, nincs kvóta |
| Longhorn / Ceph | Replikáció | Túl nagy RAM-igény egy 6 GiB-os, 3 node-os klaszterhez |

## Miért a VirtioFS

- Az adat a VM-ektől függetlenül túlél, ez közvetlenül a rebuild-mérést szolgálja.
- Nincs hálózati függés, az izolált `vmbr1` modell érintetlen marad.
- Kódban leírható (OpenTofu `proxmox_virtual_environment_hardware_mapping_dir` és `virtiofs` blokk).
- A hátrányok nem számítanak: egy hoszt van (nem kell live migration), a klaszter eldobható (nem kell backup).

Csak a `k3s/` alkönyvtárakat osztjuk meg, hogy a Nextcloud/Jellyfin adatok ne legyenek elérhetők a podoknak:

- `k3s-data` → host `/mnt/data-store/k3s` (HDD)
- `k3s-nvme` → host `/mnt/nvme-store/k3s` (NVMe)

## Hogyan kell felsetupolni

**1. Host: előfeltétel és könyvtárak**

```bash
pveversion                       # >= 8.4
mkdir -p /mnt/data-store/k3s /mnt/nvme-store/k3s
```

**2. Directory mapping** (Datacenter → Resource Mappings → Directory → Add)

| ID | Path |
|---|---|
| `k3s-data` | `/mnt/data-store/k3s` |
| `k3s-nvme` | `/mnt/nvme-store/k3s` |

```bash
pvesh get /cluster/mapping/dir   # két bejegyzés
```

**3. Csatolás a VM-hez**

```bash
qm set 250 --virtiofs0 k3s-data
qm set 250 --virtiofs1 k3s-nvme
qm stop 250 && qm start 250      # hot-plug nem megy, teljes stop + start kell
```

**4. Mount a guestben**

```bash
sudo mkdir -p /mnt/data-store /mnt/nvme-store
sudo mount -t virtiofs k3s-data /mnt/data-store
sudo mount -t virtiofs k3s-nvme /mnt/nvme-store
```

**5. Ellenőrzés**

```bash
# guest
df -h /mnt/data-store /mnt/nvme-store    # fájlrendszer: k3s-data, k3s-nvme
echo hello | sudo tee /mnt/nvme-store/teszt.txt
```

```bash
# host
cat /mnt/nvme-store/k3s/teszt.txt        # hello
```

**6. Tartós mount (guest)**

```bash
echo 'k3s-data /mnt/data-store virtiofs defaults,nofail 0 0' | sudo tee -a /etc/fstab
echo 'k3s-nvme /mnt/nvme-store virtiofs defaults,nofail 0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

A `nofail` miatt a VM megosztás nélkül is felbootol.

## Amit megtanultunk

- A guestben a megosztás gyökere maga a `k3s/` könyvtár: guest `/mnt/nvme-store/x` = host `/mnt/nvme-store/k3s/x`.
- Ha a mount `wrong fs type` hibát ad, a VM konfigjából hiányzik a `virtiofsN` sor.
- A `df` mérete a host fájlrendszerét mutatja, nincs VM-enkénti kvóta.
- A megosztás tartalma `root:root`, a nem-root guest felhasználó `sudo` nélkül nem tud írni.

## Következő lépés

1. Reboot-teszt a guestben: újraindítás után a `df -h` mutassa a két mountot.
2. Jogosultságok tisztázása (podok UID-kezelése).
3. Ansible mount role és OpenTofu `virtiofs` blokk, hogy a fenti lépések kódban is megvalósuljanak.
