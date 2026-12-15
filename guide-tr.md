<div align="center">

# 🟣 Monad Testnet Full Node & Validator Kurulum Rehberi

**Sıfırdan tam bir Monad testnet full node ve validator kurulumu**  
*RAID yönetimi, TrieDB hazırlığı, snapshot import, servis başlatma ve validator kaydı — adım adım.*

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04+-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Monad](https://img.shields.io/badge/Monad-Testnet-836EF9?style=flat-square)](https://monad.xyz)
[![Version](https://img.shields.io/badge/Node%20Version-v0.17.0-brightgreen?style=flat-square)](https://github.com/category-labs/monad-bft/releases/tag/v0.17.0)
[![monad-services](https://img.shields.io/badge/monad--services-v0.1.0-brightgreen?style=flat-square)](https://github.com/category-labs/monad-services/releases/tag/v0.1.0)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-10143-blue?style=flat-square)](https://docs.monad.xyz/developer-essentials/testnet)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[hazennetworksolutions.com](https://hazennetworksolutions.com)

</div>

---

> **Yazar:** Hazen Network Solutions  
> **Ağ:** Monad Testnet (Chain ID: 10143)  
> **Versiyon:** `monad` v0.17.0 + `monad-services` v0.1.0  
> **Son Güncelleme:** 15 Aralık 2026  
> **Resmi Dokümantasyon:** [docs.monad.xyz/node-ops](https://docs.monad.xyz/node-ops)

---

## İçindekiler

- [Neler Değişti (v0.14.3 → v0.17.0)](#neler-değişti-v0143--v0170)
- [Donanım Gereksinimleri](#donanım-gereksinimleri)
- [Adım 1 — Sistem Kontrolü](#adım-1--sistem-kontrolü)
- [Adım 2 — Sistem Güncellemesi ve Bağımlılıklar](#adım-2--sistem-güncellemesi-ve-bağımlılıklar)
- [Adım 3 — Kernel Versiyonu Doğrulama](#adım-3--kernel-versiyonu-doğrulama)
- [Adım 4 — SMT (HyperThreading) Kapatma](#adım-4--smt-hyperthreading-kapatma)
- [Adım 5 — CPU Performance Modu ve File Descriptor Limitleri](#adım-5--cpu-performance-modu-ve-file-descriptor-limitleri)
- [Adım 6 — TrieDB Diskini Hazırlama](#adım-6--triedb-diskini-hazırlama)
- [Adım 7 — Monad Paketlerini Kurma](#adım-7--monad-paketlerini-kurma)
- [Adım 8 — Kullanıcı ve Dizin Yapısı](#adım-8--kullanıcı-ve-dizin-yapısı)
- [Adım 9 — Konfigürasyon Dosyalarını İndirme](#adım-9--konfigürasyon-dosyalarını-i̇ndirme)
- [Adım 10 — Keystore Şifresi Oluşturma](#adım-10--keystore-şifresi-oluşturma)
- [Adım 11 — BLS ve SECP Anahtarları Oluşturma](#adım-11--bls-ve-secp-anahtarları-oluşturma)
- [Adım 12 — node.toml Yapılandırması](#adım-12--nodetoml-yapılandırması)
- [Adım 13 — Remote Config URL'leri](#adım-13--remote-config-urleri)
- [Adım 14 — Firewall Ayarları](#adım-14--firewall-ayarları)
- [Adım 15 — Dosya İzinleri](#adım-15--dosya-i̇zinleri)
- [Adım 16 — TrieDB Formatlama](#adım-16--triedb-formatlama)
- [Adım 17 — Snapshot ile Başlangıç](#adım-17--snapshot-ile-başlangıç-hard-reset)
- [Adım 18 — Servisleri Başlatma](#adım-18--servisleri-başlatma)
- [Adım 19 — Validator Kaydı](#adım-19--validator-kaydı)
- [Adım 20 — node.toml Validator Güncellemesi](#adım-20--nodetoml-validator-güncellemesi)
- [Adım 21 — validator-info PR](#adım-21--validator-info-pr)
- [Adım 22 — Monad Foundation için Metrikler](#adım-22--monad-foundation-için-metrikler)
- [Node İzleme](#node-i̇zleme)
- [Güncel Kalmak](#güncel-kalmak)

---

## Neler Değişti (v0.14.3 → v0.17.0)

| Konu | Önce (v0.14.3 rehberi) | Şimdi (v0.17.0) |
|---|---|---|
| Paketler | Sadece `monad` | `monad` **+** `monad-services` (RPC artık `monad-services` paketinde, binary `/usr/bin/monad-rpc`) |
| APT imza anahtarı | `pkg.category.xyz/keys/public-key.asc` | `bucket.monadinfra.com/config/category-labs-apt-key.asc` (v0.16.6'da yenilendi) |
| Sürüm sabitleme | `apt install -y monad` | `apt install -y monad=0.17.0 monad-services=0.1.0` + `apt-mark hold` |
| Name record | `--address IP:8000` | `--ip`, `--tcp-port 8000`, `--authenticated-udp-port 8001` (`[peer_discovery]` altında 5 alan) |
| UDP | UDP 8000 + 8001 | **Sadece authenticated UDP** — UDP 8001 açık olmalı, UDP 8000 artık dinlenmiyor |
| TrieDB format | `systemctl start monad-mpt` | `monad-mpt --storage /dev/triedb --truncate --state-machine monad --yes` |
| Depolama düzeni | Slot-encoded | Page-encoded (MIP-8 / `MONAD_TEN`, testnet'te 12 Ağustos 2026'dan beri aktif) |
| Metrikler | OTEL collector push | `9143/TCP` üzerinde yerleşik Prometheus endpoint'i (v0.16.0'dan beri varsayılan açık); OTEL collector deprecated |
| `node.toml` | — | `deterministic_raptorcast_rollout` anahtarı **olmamalı** (yoksa node başlamaz) |

> Eski sürümde çalışan bir node mu var? Yükseltmeden önce [Operasyon Rehberi](operation-guide-TR.md)'ndeki Bölüm 2'ye bakın.

---

## Donanım Gereksinimleri

Validator ve full node için gereksinimler bant genişliği hariç aynıdır ([resmi sayfa](https://docs.monad.xyz/node-ops/hardware-requirements)).

| Bileşen | Minimum |
|---|---|
| İşletim Sistemi | Ubuntu 24.04+ (bare-metal; VM / bulut sunucu DEĞİL) |
| CPU | 16 çekirdek @ 4.5 GHz+ base clock (ör. AMD Ryzen 9950X / 7950X, AMD EPYC 4584PX) |
| RAM | 32 GB+ |
| Disk 1 | 2 TB TrieDB'ye ayrılmış NVMe (dosya sistemi yok, RAID yok) |
| Disk 2 | 500 GB NVMe (MonadBFT / OS) |
| Disk tipi | İki disk için de PCIe Gen4x4 NVMe SSD veya üstü |
| Bant genişliği | 300 Mbit/s (validator) / 100 Mbit/s (full node) |

> ⚠️ SMT/HyperThreading kapatılmalıdır.  
> ⚠️ TrieDB diski mount edilmemiş ve RAID yapılandırması olmayan ayrı bir disk olmalıdır.  
> ℹ️ Resmi iç testlerde Samsung 980/990 Pro ve Samsung PM9A1 en üstte; Nextorage SSD'ler güvenilmez olarak listeleniyor.

---

## Adım 1 — Sistem Kontrolü

Sunucuya SSH ile bağlandıktan sonra aşağıdaki komutlarla sistemi doğrulayın:

```bash
lsb_release -a          # Ubuntu 24.04 veya üstü olmalı
uname -r                # Çalışan kernel
lscpu | grep -E "Model name|CPU\(s\)|Thread|Socket|Core"
free -h                 # Minimum 32GB RAM
nvme list
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
```

---

## Adım 2 — Sistem Güncellemesi ve Bağımlılıklar

```bash
apt update && apt upgrade -y
apt install -y curl nvme-cli aria2 jq rsync parted cpufrequtils mdadm
```

> `curl nvme-cli aria2 jq` resmi bağımlılıklardır (`aria2` snapshot script'i için gerekli). `rsync parted cpufrequtils mdadm` bu rehberdeki ek adımlar için kullanılır.

Güncelleme `Pending kernel upgrade!` yazdırırsa yeniden başlatın:

```bash
reboot
```

---

## Adım 3 — Kernel Versiyonu Doğrulama

```bash
uname -r
```

`apt upgrade` ile kurulan en güncel kernel'in çalıştığından emin olun (resmi dokümanlar artık belirli bir minimum kernel sürümü vermiyor; rehberin önceki sürümünde `6.8.0-60` veya üstü yazıyordu).

---

## Adım 4 — SMT (HyperThreading) Kapatma

Monad, SMT'nin kapalı olmasını zorunlu tutar. Resmi öneri **BIOS**'tan kapatmaktır. BIOS erişiminiz yoksa (bazı dedicated sunucu sağlayıcıları) `nosmt` kernel parametresini kullanabilirsiniz:

```bash
sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="\(.*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 nosmt"/' /etc/default/grub
update-grub
reboot
```

Reboot sonrası doğrulayın:

```bash
cat /sys/devices/system/cpu/smt/active   # 0 çıkmalı
nproc                                    # 16 çıkmalı (Ryzen 7950X/9950X için)
```

---

## Adım 5 — CPU Performance Modu ve File Descriptor Limitleri

```bash
echo 'GOVERNOR="performance"' > /etc/default/cpufrequtils
systemctl restart cpufrequtils

echo "* soft nofile 65536" >> /etc/security/limits.conf
echo "* hard nofile 65536" >> /etc/security/limits.conf
```

---

## Adım 6 — TrieDB Diskini Hazırlama

> ⚠️ Yanlış diski formatlarsanız işletim sisteminizi kaybedersiniz! Dikkatli olun.

### Mevcut diskleri listeleyin:

```bash
nvme list
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
```

**Mount noktası olmayan** diski bulun (OS diskinde `/`, `/boot` veya swap görünür) ve `TRIEDB_DRIVE` olarak ayarlayın:

```bash
TRIEDB_DRIVE=/dev/nvme1n1   # KENDİ NVME DİSKİNİZLE DEĞİŞTİRİN
```

### Eğer disk RAID1 array'inin parçasıysa önce çıkarın:

```bash
# RAID durumunu kontrol edin
cat /proc/mdstat

# Diski array'lerden çıkarın (nvme1n1 örneği)
mdadm /dev/md2 --fail /dev/nvme1n1p4 && mdadm /dev/md2 --remove /dev/nvme1n1p4
mdadm /dev/md0 --fail /dev/nvme1n1p2 && mdadm /dev/md0 --remove /dev/nvme1n1p2
mdadm /dev/md1 --fail /dev/nvme1n1p3 && mdadm /dev/md1 --remove /dev/nvme1n1p3

# Root partition meşgulse reboot gerekebilir
reboot

# RAID metadata'sını silin
mdadm --zero-superblock /dev/nvme1n1p2
mdadm --zero-superblock /dev/nvme1n1p3
mdadm --zero-superblock /dev/nvme1n1p4

# Diski tamamen sıfırlayın
wipefs -a /dev/nvme1n1
```

> Reboot sonrası devam etmeden önce `TRIEDB_DRIVE` değişkenini tekrar ayarlayın.

### Partition oluşturun:

```bash
parted $TRIEDB_DRIVE mklabel gpt
parted $TRIEDB_DRIVE mkpart triedb 0% 100%
```

### udev rule oluşturun (Monad /dev/triedb symlink'ini kullanır):

```bash
PARTUUID=$(lsblk -o PARTUUID $TRIEDB_DRIVE | tail -n 1)
echo "Disk PartUUID: ${PARTUUID}"

echo "ENV{ID_PART_ENTRY_UUID}==\"$PARTUUID\", MODE=\"0666\", SYMLINK+=\"triedb\"" \
  | tee /etc/udev/rules.d/99-triedb.rules

udevadm trigger
udevadm control --reload
udevadm settle

ls -l /dev/triedb   # nvme1n1p1'e işaret etmeli
```

### LBA formatını doğrulayın (512 byte olmalı):

```bash
nvme id-ns -H $TRIEDB_DRIVE | grep 'LBA Format' | grep 'in use'
```

Beklenen çıktı: `Data Size: 512 bytes ... (in use)`  
Değilse düzeltin ve tekrar kontrol edin:

```bash
nvme format --lbaf=0 $TRIEDB_DRIVE
nvme id-ns -H $TRIEDB_DRIVE | grep 'LBA Format' | grep 'in use'
```

---

## Adım 7 — Monad Paketlerini Kurma

APT repository'yi yapılandırın (imza anahtarı **v0.16.6'da yenilendi** ve artık `bucket.monadinfra.com` üzerinden dağıtılıyor):

```bash
mkdir -p /etc/apt/keyrings

cat <<EOF > /etc/apt/sources.list.d/category-labs.sources
Types: deb
URIs: https://pkg.category.xyz/
Suites: noble
Components: main
Signed-By: /etc/apt/keyrings/category-labs.gpg
EOF

curl -fsSL https://bucket.monadinfra.com/config/category-labs-apt-key.asc \
  | gpg --dearmor --yes -o /etc/apt/keyrings/category-labs.gpg
```

Anahtarı doğrulayın:

```bash
gpg --show-keys --with-fingerprint /etc/apt/keyrings/category-labs.gpg
```

Beklenen: `Category Labs APT Archive Signing Key (2026)`, parmak izi `7C42 CFAB 84AB B23B 5040  082C DE2D ABCA 749E 2B10`.

`monad` ve `monad-services` paketlerini kurun (v0.17.0'dan itibaren RPC sunucusu `monad-services` içinde) ve sabitleyin:

```bash
apt update
apt install -y monad=0.17.0 monad-services=0.1.0
apt-mark hold monad monad-services
```

> `apt-mark hold`, otomatik `apt upgrade`'in ağ için duyurulmamış bir sürümü kurmasını engeller.

Kurulumu doğrulayın:

```bash
dpkg-query -W monad monad-services   # Beklenen: monad 0.17.0, monad-services 0.1.0
readlink -f /usr/local/bin/monad-rpc # Beklenen: /usr/bin/monad-rpc
```

> ℹ️ `monad-services` kurulunca `monad-rpc` servisi etkinleşir ve başlar. RPC **sunmayacak** bir node'da (çoğu validator) `systemctl disable --now monad-rpc` çalıştırın.

---

## Adım 8 — Kullanıcı ve Dizin Yapısı

```bash
useradd -m -s /bin/bash monad

mkdir -p /home/monad/monad-bft/config \
         /home/monad/monad-bft/ledger \
         /home/monad/monad-bft/config/forkpoint \
         /home/monad/monad-bft/config/validators
```

---

## Adım 9 — Konfigürasyon Dosyalarını İndirme

**Full node:**

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -o /home/monad/.env $MF_BUCKET/config/testnet/latest/.env.example
curl -o /home/monad/monad-bft/config/node.toml $MF_BUCKET/config/testnet/latest/full-node-node.toml
```

**Validator** (validator şablonunu kullanın):

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -o /home/monad/.env $MF_BUCKET/config/testnet/latest/.env.example
curl -o /home/monad/monad-bft/config/node.toml $MF_BUCKET/config/testnet/latest/node.toml
```

---

## Adım 10 — Keystore Şifresi Oluşturma

```bash
sed -i "s|^KEYSTORE_PASSWORD=$|KEYSTORE_PASSWORD='$(openssl rand -base64 32)'|" /home/monad/.env
source /home/monad/.env

mkdir -p /opt/monad/backup/
echo "Keystore password: ${KEYSTORE_PASSWORD}" > /opt/monad/backup/keystore-password-backup
```

---

## Adım 11 — BLS ve SECP Anahtarları Oluşturma

```bash
bash <<'EOF'
set -e

source /home/monad/.env

if [[ -z "$KEYSTORE_PASSWORD" || \
      -f /home/monad/monad-bft/config/id-secp || \
      -f /home/monad/monad-bft/config/id-bls ]]; then
  echo "Skipping: missing KEYSTORE_PASSWORD or keys already exist."
  exit 1
fi

monad-keystore create \
  --key-type secp \
  --keystore-path /home/monad/monad-bft/config/id-secp \
  --password "${KEYSTORE_PASSWORD}" > /opt/monad/backup/secp-backup

monad-keystore create \
  --key-type bls \
  --keystore-path /home/monad/monad-bft/config/id-bls \
  --password "${KEYSTORE_PASSWORD}" > /opt/monad/backup/bls-backup

grep "public key" /opt/monad/backup/secp-backup /opt/monad/backup/bls-backup \
  | tee /home/monad/pubkey-secp-bls

echo "Success: New keystores generated"
EOF
```

> 🔐 **KRİTİK:** Bu dosyalar node'unuzun private key'lerini içerir — erişen herkes node kimliğinizi ele geçirebilir. Sunucu dışında güvenli bir yere yedekleyin (şifre yöneticisi, secrets vault, şifreli çevrimdışı disk). Bunlar olmadan node kimliğinizi kurtaramaz, validator'ınızı taşıyamazsınız.
>
> | Dosya | Konum | Açıklama |
> |---|---|---|
> | `id-secp` | `/home/monad/monad-bft/config/id-secp` | Node kimliği (SECP keystore) |
> | `id-bls` | `/home/monad/monad-bft/config/id-bls` | Validator imzalama (BLS keystore) |
> | `node.toml` | `/home/monad/monad-bft/config/node.toml` | Node konfigürasyonu |
> | `keystore-password-backup` | `/opt/monad/backup/keystore-password-backup` | Keystore şifresi |
> | `secp-backup` | `/opt/monad/backup/secp-backup` | SECP key yedeği (IKM dahil) |
> | `bls-backup` | `/opt/monad/backup/bls-backup` | BLS key yedeği (IKM dahil) |
>
> Mac/PC'ye indirmek için:
> ```bash
> scp root@SUNUCU_IP:/home/monad/monad-bft/config/id-secp ./
> scp root@SUNUCU_IP:/home/monad/monad-bft/config/id-bls ./
> scp root@SUNUCU_IP:/home/monad/monad-bft/config/node.toml ./
> scp root@SUNUCU_IP:/opt/monad/backup/keystore-password-backup ./
> scp root@SUNUCU_IP:/opt/monad/backup/secp-backup ./
> scp root@SUNUCU_IP:/opt/monad/backup/bls-backup ./
> ```
>
> ⚠️ Aynı anahtarları asla aynı anda iki makinede çalıştırmayın.

---

## Adım 12 — node.toml Yapılandırması

```bash
nano /home/monad/monad-bft/config/node.toml
```

Aşağıdaki alanları düzenleyin:

| Alan | Değer |
|---|---|
| `beneficiary` | `"0x0000000000000000000000000000000000000000"` (full node için burn adresi) |
| `node_name` | `"full_<SAGLAYICI>-<OPSIYONEL_EK>"` (birden fazla node varsa benzersiz olmalı) |

Ayrıca kontrol edin:
- `[fullnode_raptorcast]` altında `enable_client = true`
- `[statesync]` altında `expand_to_group = true`
- Public full node'larda `[blocksync_override]` peer listesi **boş** kalmalı
- `deterministic_raptorcast_rollout` anahtarı **olmamalı** (v0.17.0 bunu reddeder, node başlamaz):

```bash
grep -n deterministic_raptorcast_rollout /home/monad/monad-bft/config/node.toml   # hiçbir şey yazdırmamalı
```

### Name Record İmzalama

Name record, node'un ağ adresini içeren ve peer discovery'de kullanılan imzalı kayıttır. İmzayı oluşturun (`--address IP:PORT` bayrağı v0.15.2'de kaldırıldı):

```bash
source /home/monad/.env
monad-sign-name-record \
  --ip $(curl -s4 ifconfig.me) \
  --tcp-port 8000 \
  --authenticated-udp-port 8001 \
  --keystore-path /home/monad/monad-bft/config/id-secp \
  --password "${KEYSTORE_PASSWORD}" \
  --self-record-seq-num 1
```

Komut beş satır yazdırır. Bunları `node.toml` içindeki `[peer_discovery]` bölümüne yazın:

```toml
[peer_discovery]
self_address = "<SUNUCU_IP>"
self_tcp_port = 8000
self_record_seq_num = 1
self_auth_port = 8001
self_name_record_sig = "<ÇIKTI_İMZA>"
```

> Node her yeni IP'ye/sunucuya taşındığında `--self-record-seq-num` değerini 1 artırın.

---

## Adım 13 — Remote Config URL'leri

v0.12.1'den beri node, açılışta `forkpoint.toml` ve `validators.toml` dosyalarını otomatik çeker. Güncel `.env.example` bu satırları zaten içeriyor — kontrol edin, yalnızca eksikse ekleyin:

```bash
grep -q REMOTE_VALIDATORS_URL /home/monad/.env || cat >> /home/monad/.env << 'EOF'
REMOTE_VALIDATORS_URL='https://bucket.monadinfra.com/validators/testnet/validators.toml'
REMOTE_FORKPOINT_URL='https://bucket.monadinfra.com/forkpoint/testnet/forkpoint.toml'
EOF
grep REMOTE_ /home/monad/.env
```

---

## Adım 14 — Firewall Ayarları

| Port | Protokol | Amaç |
|---|---|---|
| 8000 | TCP | Node'lar arası TCP trafiği |
| 8001 | UDP | Authenticated UDP (raptorcast) — **v0.17.0'dan beri zorunlu** |
| 8080 | TCP | `monad-rpc` (RPC sunmuyorsanız dışarı açmayın) |
| 9143 | TCP | `monad-bft` Prometheus metrikleri (herkese açmayın) |

```bash
ufw allow ssh
ufw allow 8000
ufw allow 8001
ufw enable
ufw status
```

> ℹ️ v0.17.0'dan itibaren node UDP 8000'i dinlemiyor (raptorcast sadece authenticated UDP 8001 kullanıyor); bu yüzden eski spam kuralı `iptables -I INPUT -p udp --dport 8000 -m length --length 0:1400 -j DROP` testnet'te artık etkisiz. Sadece v0.17.0 öncesi sürüm çalıştıran node'lar için anlamlı.

---

## Adım 15 — Dosya İzinleri

```bash
chown -R monad:monad /home/monad/
```

---

## Adım 16 — TrieDB Formatlama

```bash
monad-mpt --storage /dev/triedb --truncate --state-machine monad --yes
```

Beklenen çıktı (kısaltılmış):

```
MPT database on storages:
          Capacity           Used      %  Path
           1.75 Tb      256.03 Mb  0.01%  "/dev/nvme1n1p1"
...
Active timelines:
     Primary:
        State machine kind: monad
        History: empty (no roots written yet)
```

> `State machine kind: monad` = page-encoded (MIP-8 sonrası) veritabanı; testnet bunu kullanıyor.

---

## Adım 17 — Snapshot ile Başlangıç (Hard Reset)

Reboot sonrası otomatik açılmaları için önce servisleri etkinleştirin:

```bash
systemctl enable monad-bft monad-execution monad-rpc
```

Servisleri durdurup çalışma verisini temizleyin:

```bash
bash /opt/monad/scripts/reset-workspace.sh
```

Son snapshot'ı indirip import edin (Monad Foundation sağlayıcısı):

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -sSL $MF_BUCKET/scripts/testnet/restore-from-snapshot.sh | bash
```

Alternatif sağlayıcı (Category Labs):

```bash
CL_BUCKET=https://pub-b0d0d7272c994851b4c8af22a766f571.r2.dev
curl -sSL $CL_BUCKET/scripts/testnet/restore_from_snapshot.sh | bash
```

Testnet'te ~5 dakikanın altında sürer (zincir büyüdükçe uzar). Şunu görünce tamamdır:
```
Snapshot imported at block ID: XXXXXXXX
```

> ⚠️ Snapshot import bitmeden servisleri başlatmayın.

---

## Adım 18 — Servisleri Başlatma

```bash
systemctl start monad-bft monad-execution monad-rpc
```

> Bu node RPC sunmayacaksa: `systemctl disable --now monad-rpc` ve sadece `monad-bft monad-execution` başlatın.

Durumu kontrol edin:

```bash
systemctl status monad-bft monad-execution monad-rpc --no-pager -l
```

Başlatılan tüm servisler `active (running)` olmalıdır. Authenticated UDP'nin dinlendiğini kontrol edin:

```bash
ss -uln | grep -E ':800[01] '   # Sadece 8001 görünmeli
```

---

## Node İzleme

### Canlı blok takibi:

```bash
journalctl -u monad-bft -f --no-pager | grep "committed block"
```

### RPC üzerinden blok yüksekliği (RPC, statesync bitince 8080'de dinlemeye başlar):

```bash
curl -s http://localhost:8080/ -X POST -H "Content-Type: application/json" \
  --data '{"method":"eth_blockNumber","params":[],"id":1,"jsonrpc":"2.0"}' \
  | jq -r '.result' | xargs printf "%d\n"
```

### `monad-status` ile node durumu:

```bash
curl -sSL https://bucket.monadinfra.com/scripts/monad-status.sh -o /usr/local/bin/monad-status
chmod +x /usr/local/bin/monad-status
monad-status
```

### Tüm loglar:

```bash
journalctl -u monad-bft -f --no-pager
journalctl -u monad-execution -f --no-pager
journalctl -u monad-rpc -f --no-pager
```

### Servis yönetimi:

```bash
# Yeniden başlat
systemctl restart monad-bft monad-execution monad-rpc

# Durdur
systemctl stop monad-bft monad-execution monad-rpc

# Servis durumu
systemctl status monad-bft monad-execution monad-rpc
```

---

## Güncel Kalmak

- Telegram: [Monad Node Announcements](https://t.me/MonadNodeAnnouncements)
- Discord: [Monad Developer Discord](https://discord.gg/monaddev) — `#mainnet-fullnode-announcements` (full node), `#mainnet-validator-announcements` (validator)
- E-posta: validator kaydındaki adrese gönderilir
- Monad Foundation duyuruları **GPG imzalıdır** — [monad-crypto/mf-nodeops-comms](https://github.com/monad-crypto/mf-nodeops-comms) içindeki anahtarlarla doğrulayın
- Yükseltme talimatları: [docs.monad.xyz/node-ops/upgrade-instructions](https://docs.monad.xyz/node-ops/upgrade-instructions)
- Güncel ağ sürümleri (JSON): [docs.monad.xyz/networks.json](https://docs.monad.xyz/networks.json)

> ⚠️ Yeni bir sürüme, ağınız için resmi duyuru gelmeden geçmeyin.

---

## Adım 19 — Validator Kaydı

> Validator kaydı izinsizdir (permissionless). Foundation delegasyonu ayrı olarak [Validator Delegation Program (VDP)](https://monad.xyz/validators/program) üzerinden yürür; VDP, Monad Testnet'te geçmiş performans ister (güncel testnet çalıştırma şartı için program sayfasına bakın).

### Gereksinimler
- Full node çalışıyor ve **ağın ucuna (tip) sync olmuş** olmalı
- Fonlanmış adreste self-stake için en az **100,000 MON** (`MIN_VALIDATE_STAKE`) + gas
- **Aktif** olmak için ayrıca toplam stake en az **10,000,000 MON** (`ACTIVE_VALIDATOR_STAKE`) olmalı ve stake'e göre ilk **200** içinde olunmalı (`ACTIVE_VALSET_SIZE`). Tüm şartlar sağlanınca validator bir sonraki epoch'ta aktif olur.

### staking-sdk-cli Kurulumu

```bash
apt install -y python3-venv git
git clone https://github.com/monad-developers/staking-sdk-cli.git
cd staking-sdk-cli
python3 -m venv cli-venv
source cli-venv/bin/activate
pip install .
cp staking-cli/config.toml.example config.toml
```

### config.toml Düzenleme

Örnek config zaten testnet'e ayarlı (`chain_id = 10143`, `rpc_url = "https://rpc-testnet.monadinfra.com"`).

```bash
nano config.toml
```

Bir imzalama yöntemi seçin:
- **Önerilen:** Ledger donanım cüzdanı (`type = "ledger"`, Ethereum uygulamasında blind signing açık)
- Ya da key'i diske yazmak yerine ortam değişkeni olarak verin: `export FUNDED_ADDRESS_PRIVATE_KEY=...`
- Ya da `config.toml` içindeki `funded_address_private_key` alanı — resmi örneğe göre `0x` **olmadan**

> ⚠️ `config.toml`'u gizli tutun, asla commit etmeyin; kayıttan sonra key'i diskten silin.

### Node Private Key'lerini Çıkar

> ⚠️ Backup dosyalarındaki key'leri KULLANMAYIN — keystore formatı yükseltmelerde değişti. Keystore'dan çıkarın ve türetilen public key'leri doğrulayın:

```bash
source /home/monad/.env
monad-keystore recover --password "$KEYSTORE_PASSWORD" \
  --keystore-path /home/monad/monad-bft/config/id-secp --key-type secp

monad-keystore recover --password "$KEYSTORE_PASSWORD" \
  --keystore-path /home/monad/monad-bft/config/id-bls --key-type bls
```

### add-validator İşlemi

**TUI modu:**

```bash
python staking-cli/main.py tui
```

1. Menüden `1` (Add Validator) seçin
2. SECP private key, BLS private key, miktar (`100000`) ve authorized address değerlerini girin
3. Ekrandaki **derived public key**'lerin kendi key'lerinizle (`/home/monad/pubkey-secp-bls`) eşleştiğini doğrulayın
4. `y` ile onaylayın

**CLI modu:**

```bash
python staking-cli/main.py add-validator \
  --secp-privkey "${SECP_PRIVATE_KEY}" \
  --bls-privkey "${BLS_PRIVATE_KEY}" \
  --auth-address "${AUTH_ADDRESS}" \
  --amount 100_000
```

> **Authorized address** zincir üstünde validator işlemlerini yönetir ve fonlanan adresten farklı olabilir. VDP, authorized address'in soğuk cüzdan (ya da en az 2/3 multisig) olmasını şart koşar; sıcak cüzdanlar kabul edilmez.

Başarılı çıktı:
```
Tx status: 1
Validator Created! ID: <VALIDATOR_ID>
```

`Tx status: 0` işlemin başarısız olduğunu gösterir — [onboarding sorun giderme](https://github.com/monad-developers/staking-sdk-cli/blob/main/docs/validator-onboarding.md#troubleshooting) bölümüne bakın.

### Doğrulama

```bash
python staking-cli/main.py query validator-set --type execution --config-path config.toml | grep <SECP_PUBLIC_KEY>
python staking-cli/main.py query validator --validator-id <VALIDATOR_ID> --config-path config.toml
```

---

## Adım 20 — node.toml Validator Güncellemesi

Node'un **validator** `node.toml` şablonunu (Adım 9) kullandığından emin olun. Sonra:

```bash
nano /home/monad/monad-bft/config/node.toml
```

```toml
beneficiary = "0x<VALIDATOR_ODUL_ADRESI>"
node_name = "<SAGLAYICI>-<OPSIYONEL_EK>"   # opsiyonel: full_ önekini kaldırın, benzersiz tutun
```

Kaydedip servisleri yeniden başlatın:

```bash
systemctl restart monad-bft monad-execution
```

> Validator'lar genellikle public RPC sunmaz: `systemctl disable --now monad-rpc`. VDP kuralları da validator'dan harici RPC (köprüler vb.) sunulmasını yasaklar — bunun için ayrı bir full node kullanın.

---

## Adım 21 — validator-info PR

Validator bilgilerinizi [monad-developers/validator-info](https://github.com/monad-developers/validator-info) reposunda yayınlayın:

1. Repoyu **fork** edin ve `main` üzerine rebase edin
2. `testnet/<SECP_PUBLIC_KEY>.json` dosyasını oluşturun (dosya adı `secp` alanıyla aynı olmalı):

```json
{
  "id": <VALIDATOR_ID>,
  "name": "<NODE_ADINIZ>",
  "secp": "<SECP_PUBLIC_KEY>",
  "bls": "<BLS_PUBLIC_KEY>",
  "website": "https://web-siteniz.com",
  "description": "Açıklamanızı buraya yazın",
  "logo": "https://raw.githubusercontent.com/repo/logo/main/logo.png",
  "x": "https://x.com/x_hesabiniz",
  "registration_date": "YYYY-AA-GG",
  "decommissioned": false,
  "vdp": false
}
```

> Zorunlu alanlar: `id`, `name`, `secp`, `bls`, `website`, `description`, `x`, `registration_date` (`YYYY-MM-DD` biçiminde), `decommissioned`, `vdp`. Opsiyonel: `logo`, `metrics_address`, `metrics_port` (metrik endpoint'iniz keşfedilen IP / 9143 portunda değilse).

3. Commit edin, PR açın ve GitHub kontrollerinin geçtiğinden emin olun
4. PR linkini belirlenen Discord kanalında paylaşın

> ⚠️ Discord'da paylaşılmayan PR'lar incelenmez.

---

## Adım 22 — Monad Foundation için Metrikler

Monad Foundation mainnet ve testnet'teki tüm validator'ları izler ve sonuçları yayınlar: [testnet.json](https://bucket.monadinfra.com/validator-data/testnet.json).

- v0.16.0'dan beri `monad-bft`, `9143/TCP` üzerinde **yerleşik Prometheus endpoint'i** sunar (`node.toml` içinde `[metrics]` bölümü, varsayılan açık):

```bash
curl -s http://127.0.0.1:9143/metrics | head
```

- Metriklerin **OTEL collector ile toplanması deprecated**. `9143`'ü herkese açmayın; sadece Monad Foundation izleme sunucusunun kaynak IP'sine izin verin. Ayrıntılar resmi [Prometheus Metrics Migration](https://docs.monad.xyz/node-ops/upgrade-instructions/prometheus-metrics-migration) sayfasında — Foundation duyurduğunda uygulayın:

```bash
ufw insert 1 allow proto tcp from <MF_IZLEME_IP> to any port 9143 comment 'Monad Foundation monitoring'
ufw deny 9143 comment 'Block public access to metrics port'
ufw status numbered
```

> Node'unuz eski OTEL push script'iyle (`otel-validator-setup.sh`) kurulduysa yerleşik endpoint'e geçmeyi planlayın; resmi dokümanlar OTEL collector yolunu deprecated olarak işaretliyor.

---

## Yazar Hakkında

Bu rehber **Hazen Network Solutions** tarafından hazırlanmıştır.  
🌐 [hazennetworksolutions.com](https://hazennetworksolutions.com)
