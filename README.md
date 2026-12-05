# FLOP Testnet Node Kurulum Rehberi

Resmi [validator prep kit](https://docs.flop.network/testnet-validator-prep/) temel alınarak hazırlanmış topluluk rehberi (5 Aralık 2026). Resmi bir FLOP Labs dokümanı değildir.

> [!WARNING]
> Bu adımlar **anahtarsız observer node** kurar. Koltuk onayı gelmeden session key üretme. `validators.register` işlemini kendin çalıştırma; hesap sponsorlu yoldan kilitlenir. Testnet puanlanmıyor, test FLOP'un parasal değeri yok.

## Gereksinimler

| Kaynak | Production referansı |
|---|---|
| CPU | 8 fiziksel çekirdek, 3.4 GHz+ |
| RAM | 32 GB ECC (64 GB önerilen) |
| Disk | 4 TB enterprise NVMe |
| Ağ | 1 Gbps simetrik |
| Yazılım | Linux amd64, Docker Engine 28+, Docker Compose, Node.js 24+, `flock` |

| Port | Kullanım | Erişim |
|---|---|---|
| 30333 | P2P | açık |
| 7001 | filtrelenmiş DA (join sonrası) | açık |
| 9944 | RPC | yalnızca localhost |
| 9615 | metrics | kapalı |
| 7000 | ham DA | kapalı |

## 1. Başvuru

[Operator kayıt formu](https://github.com/flop-labs/network/issues/new?template=operator-application.yml): **testnet** + **validator candidate**.

## 2. Sunucu kontrolü

```bash
uname -m
nproc; free -h; df -h /
ss -lntp | grep -E ':(30333|7000|7001|9944|9615)\b'   # boş çıkmalı
docker --version; docker compose version; node -v
```

## 3. Paketler

Docker 28+ kuruluysa Docker satırını atla; yeniden kurulum çalışan container'ları yeniden başlatabilir.

```bash
apt update && apt install -y git curl jq netcat-openbsd util-linux
curl -fsSL https://get.docker.com | sh
curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
apt install -y nodejs
ufw allow 30333/tcp
```

## 4. Observer'ı başlat

```bash
git clone https://github.com/<KULLANICI>/<REPO>.git
cd <REPO>
bash scripts/start-observer.sh
docker logs -f --tail 50 flop-testnet-observer
```

Script chain spec'i indirir, SHA-256 doğrular ve node'u başlatır. İndirme 404 verirse dosyayı [release sayfasından](https://github.com/flop-labs/network/releases/tag/testnet/v0.1.0-early.1) alıp repo köküne `chain.raw.json` adıyla koy.

## 5. Doğrulama

Senkron bittikten sonra (`isSyncing: false`):

```bash
bash scripts/check.sh
docker restart flop-testnet-observer && sleep 60
bash scripts/check.sh     # peer id aynı, blok daha yüksek, MATCH
```

Başka bir ağdan: `nc -vz <GENEL_IPV4> 30333`

Başvuru issue'suna image digest, genesis, iki yükseklik/hash çifti (UTC), restart öncesi ve sonrası peer ID, erişilebilirlik sonucu, sağlayıcı ve bölge yazılır. Seed, keystore veya node-key paylaşma.

## 6. Koltuk onayından sonra

1. `docker rm -f flop-testnet-observer`
2. Release sayfasından `validator-public-testnet-0.5.0-testnet.4.tar.gz` ve `.sha256` indir, doğrula, repo dışında bir klasöre aç.
3. `npm i -g @flop-labs/cli@0.10.4 && ufw allow 7001/tcp`
4. Paketteki `JOIN.md` dosyasını oku:
   ```bash
   flop validator join --network testnet --bundle <klasör> --public-ip <IPv4> --application flop-labs/network#<issue-no> --background
   ```
5. Sponsorluk talebini `sponsor-request.mjs` ile önce dry run yaparak gönder.
6. Finalized session'da aktif üyelik ve eşleşen BABE / Aleph anahtarlarını doğrula.
7. Join senkron olunca: `docker volume rm flop-testnet-data`

Sürümler sık değişiyor; join öncesi güncel paket ve CLI sürümünü kontrol et.

## Sorun giderme

Senkron sırasında memory / WASM hatasıyla sürekli restart: bir operatör bunu v0.1.577 image'ında bildirdi ve aşağıdaki ayardan sonra tekrarlamadı ([#2853](https://github.com/flop-labs/network/issues/2853)). Nedeni doğrulanmış değil.

```bash
sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' > /etc/sysctl.d/99-flop.conf
docker restart flop-testnet-observer
```
