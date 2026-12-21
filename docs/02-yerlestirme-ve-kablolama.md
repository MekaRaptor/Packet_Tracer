# Adım 2 — Cihazların Yerleştirilmesi ve Kablolama

Bu adımda [Adım 1](01-tasarim-ve-adresleme.md)'deki envanter Packet Tracer'a aktarılır. **Henüz hiçbir yapılandırma (IP, VLAN, yönlendirme) yapılmaz.** Amaç fiziksel katmanı eksiksiz ve tabloya birebir uygun kurmaktır. Sonraki adımlar bu port numaralarına göre yazılacak.

---

## 2.1 Önce bilinmesi gerekenler

### Hangi kablo nerede?

| Bağlantı | Kablo (Packet Tracer adı) | Neden? |
|---|---|---|
| Switch ↔ Switch | Copper Cross-Over | Aynı türden cihazlar: gönderme/alma pinleri çaprazlanmalı |
| Router ↔ Router (Ethernet) | Copper Cross-Over | Aynı türden cihazlar |
| Router ↔ Sunucu/PC (doğrudan) | Copper Cross-Over | Router ve uç cihaz pin dizilimi aynıdır |
| Switch ↔ Router / PC / Sunucu / Yazıcı / AP | Copper Straight-Through | Farklı türden cihazlar |
| Router ↔ Router (seri) | Serial DCE | WAN hattı; DCE ucu saat sinyalini (clock rate) üretir |

> Modern cihazlarda **Auto-MDIX** sayesinde yanlış kablo da çoğu zaman çalışır. Yine de doğru kabloyu seçmek hem sınavda hem gerçek hayatta beklenen davranıştır. Packet Tracer'daki "otomatik bağlantı" (şimşek simgesi) kablosunu **kullanmayın**; port seçimini kendiniz yapın.

### DCE / DTE

Seri kabloda **ilk tıkladığınız cihaz DCE ucu olur.** Tablodaki DCE sütununa göre kabloyu **her zaman DCE cihazından başlatın**. Kablonun DCE ucunda küçük bir saat simgesi görünür.

### Modül takma kuralı

Modül takmadan önce cihazın **gücü kapatılmalıdır**. Physical sekmesi → güç düğmesi → modülü sürükle → gücü aç.

| Cihaz | Takılacak modül | Yuva |
|---|---|---|
| BSV-EDGE, GLB-R, MLT-R (ISR4331) | **NIM-2T** | NIM 0/1 yuvası → portlar `Serial0/1/0` ve `Serial0/1/1` olur |
| BSV-DSW1, BSV-DSW2, MLT-MLS (3650-24PS) | **AC-POWER-SUPPLY** | Arka güç yuvası. **Takılmazsa switch hiç açılmaz!** |
| Misafir laptop'ları (Laptop-PT) | **WPC300N** | Önce mevcut `PT-LAPTOP-NM-1CFE` kartı çıkarılır, yerine kablosuz kart takılır |

---

## 2.2 Çalışma alanının düzeni

Packet Tracer'ın **Logical** görünümünde çalışın ve alanı üç bölgeye ayırın:

```
┌──────────────── İNTERNET ────────────────┐
│        INTERNET-SRV ── ISP               │
└──────────────────────────────────────────┘
┌──────────── BEŞEVLER (MERKEZ) ───────────┐
│              BSV-EDGE                    │
│         BSV-DSW1 ═══ BSV-DSW2            │
│  ASW1  ASW2  ASW3  ASW4      DC-SW       │
│  (uç cihazlar)          (7 sunucu)       │
└──────────────────────────────────────────┘
┌──────── GÖLBAŞI ────────┐ ┌──────── MALTEPE ────────┐
│        GLB-R            │ │         MLT-R           │
│        GLB-DSW          │ │         MLT-MLS         │
│   GLB-ASW1  GLB-ASW2    │ │  ASW1   ASW2   ASW3     │
└─────────────────────────┘ └─────────────────────────┘
```

- Üst araç çubuğundaki **Draw Rectangle** ile her yerleşkenin etrafına farklı renkte bir dikdörtgen çizin.
- **Place Note** ile her dikdörtgene yerleşke adını ve IP bloğunu yazın (ör. *"Gölbaşı — 172.16.16.0/20 — OSPF Alan 1"*).
- Cihaz adlarını **Config → Display Name** alanından tablodaki adlarla değiştirin. Cihazın içindeki `hostname` Adım 3'te verilecek.

---

## 2.3 Kablolama tabloları

### İnternet ve WAN

| # | Cihaz A | Port A | Cihaz B | Port B | Kablo | Not |
|---|---|---|---|---|---|---|
| 1 | ISP | G0/0/0 | BSV-EDGE | G0/0/0 | Cross-Over | İnternet çıkışı |
| 2 | ISP | G0/0/1 | INTERNET-SRV | Fa0 | Cross-Over | |
| 3 | **BSV-EDGE** | S0/1/0 | GLB-R | S0/1/0 | Serial DCE | **DCE: BSV-EDGE** |
| 4 | **BSV-EDGE** | S0/1/1 | MLT-R | S0/1/0 | Serial DCE | **DCE: BSV-EDGE** |
| 5 | **GLB-R** | S0/1/1 | MLT-R | S0/1/1 | Serial DCE | **DCE: GLB-R** — yedek hat |

### Beşevler (Merkez)

**Çekirdek / dağıtım:**

| # | Cihaz A | Port A | Cihaz B | Port B | Kablo | Not |
|---|---|---|---|---|---|---|
| 6 | BSV-EDGE | G0/0/1 | BSV-DSW1 | G1/0/24 | Straight | Routed bağlantı |
| 7 | BSV-EDGE | G0/0/2 | BSV-DSW2 | G1/0/24 | Straight | Routed bağlantı |
| 8 | BSV-DSW1 | G1/0/1 | BSV-DSW2 | G1/0/1 | Cross-Over | EtherChannel Po1 (1. üye) |
| 9 | BSV-DSW1 | G1/0/2 | BSV-DSW2 | G1/0/2 | Cross-Over | EtherChannel Po1 (2. üye) |

**Erişim switch'lerinin uplink'leri** (her erişim switch'i iki dağıtım switch'ine de bağlanır):

| # | Erişim switch'i | Port | Dağıtım switch'i | Port | Kablo |
|---|---|---|---|---|---|
| 10 | BSV-ASW1 | Gi0/1 | BSV-DSW1 | G1/0/3 | Cross-Over |
| 11 | BSV-ASW1 | Gi0/2 | BSV-DSW2 | G1/0/3 | Cross-Over |
| 12 | BSV-ASW2 | Gi0/1 | BSV-DSW1 | G1/0/4 | Cross-Over |
| 13 | BSV-ASW2 | Gi0/2 | BSV-DSW2 | G1/0/4 | Cross-Over |
| 14 | BSV-ASW3 | Gi0/1 | BSV-DSW1 | G1/0/5 | Cross-Over |
| 15 | BSV-ASW3 | Gi0/2 | BSV-DSW2 | G1/0/5 | Cross-Over |
| 16 | BSV-ASW4 | Gi0/1 | BSV-DSW1 | G1/0/6 | Cross-Over |
| 17 | BSV-ASW4 | Gi0/2 | BSV-DSW2 | G1/0/6 | Cross-Over |
| 18 | BSV-DC-SW | Gi0/1 | BSV-DSW1 | G1/0/7 | Cross-Over |
| 19 | BSV-DC-SW | Gi0/2 | BSV-DSW2 | G1/0/7 | Cross-Over |

> **Neden çift uplink?** Bir dağıtım switch'i veya kablo arızalanırsa erişim switch'i diğer yoldan çalışmaya devam eder. Bu iki yol bir döngü (loop) oluşturur. Döngüyü Adım 5'te Rapid-PVST+ engelleyecek.

**Uç cihazlar** (hepsi Straight-Through, uç cihaz tarafı `FastEthernet0`):

| Erişim switch'i | Port | Cihaz | VLAN (Adım 4'te) |
|---|---|---|---|
| BSV-ASW1 | Fa0/1 – Fa0/3 | BSV-IDARI-PC1 … PC3 | 10 |
| BSV-ASW1 | Fa0/4 | BSV-IDARI-YAZICI | 10 |
| BSV-ASW1 | Fa0/24 | ADMIN-PC | 99 |
| BSV-ASW2 | Fa0/1 – Fa0/3 | BSV-AKADEMIK-PC1 … PC3 | 20 |
| BSV-ASW2 | Fa0/4 | BSV-AKADEMIK-YAZICI | 20 |
| BSV-ASW3 | Fa0/1 – Fa0/4 | BSV-OGRENCI-PC1 … PC4 | 30 |
| BSV-ASW4 | Fa0/1 | BSV-AP (Port 0) | 50 |
| BSV-DC-SW | Fa0/1 | DHCP-SRV | 60 |
| BSV-DC-SW | Fa0/2 | DNS-SRV | 60 |
| BSV-DC-SW | Fa0/3 | WEB-SRV | 60 |
| BSV-DC-SW | Fa0/4 | MAIL-SRV | 60 |
| BSV-DC-SW | Fa0/5 | FTP-SRV | 60 |
| BSV-DC-SW | Fa0/6 | SYSLOG-NTP | 60 |
| BSV-DC-SW | Fa0/7 | AAA-SRV | 60 |

### Gölbaşı

| # | Cihaz A | Port A | Cihaz B | Port B | Kablo | Not |
|---|---|---|---|---|---|---|
| 20 | GLB-R | G0/0/0 | GLB-DSW | Gi0/1 | Straight | Trunk (router-on-a-stick) |
| 21 | GLB-DSW | Fa0/1 | GLB-ASW1 | Gi0/1 | Cross-Over | Trunk |
| 22 | GLB-DSW | Fa0/2 | GLB-ASW2 | Gi0/1 | Cross-Over | Trunk |

| Erişim switch'i | Port | Cihaz | VLAN |
|---|---|---|---|
| GLB-ASW1 | Fa0/1 – Fa0/2 | GLB-IDARI-PC1, PC2 | 10 |
| GLB-ASW1 | Fa0/3 – Fa0/4 | GLB-AKADEMIK-PC1, PC2 | 20 |
| GLB-ASW2 | Fa0/1 – Fa0/3 | GLB-OGRENCI-PC1 … PC3 | 30 |
| GLB-ASW2 | Fa0/24 | GLB-AP (Port 0) | 50 |

### Maltepe (Mühendislik)

| # | Cihaz A | Port A | Cihaz B | Port B | Kablo | Not |
|---|---|---|---|---|---|---|
| 23 | MLT-R | G0/0/0 | MLT-MLS | G1/0/24 | Straight | Routed bağlantı |
| 24 | MLT-MLS | G1/0/1 | MLT-ASW1 | Gi0/1 | Cross-Over | Trunk |
| 25 | MLT-MLS | G1/0/2 | MLT-ASW2 | Gi0/1 | Cross-Over | Trunk |
| 26 | MLT-MLS | G1/0/3 | MLT-ASW3 | Gi0/1 | Cross-Over | Trunk |

| Erişim switch'i | Port | Cihaz | VLAN |
|---|---|---|---|
| MLT-ASW1 | Fa0/1 – Fa0/4 | MLT-LAB-PC1 … PC4 | 40 |
| MLT-ASW2 | Fa0/1 – Fa0/3 | MLT-OGRENCI-PC1 … PC3 | 30 |
| MLT-ASW2 | Fa0/4 – Fa0/5 | MLT-AKADEMIK-PC1, PC2 | 20 |
| MLT-ASW3 | Fa0/1 – Fa0/2 | MLT-IDARI-PC1, PC2 | 10 |
| MLT-ASW3 | Fa0/24 | MLT-AP (Port 0) | 50 |

### Kablosuz cihazlar (şimdilik sadece yerleştirilir)

| Yerleşke | Cihazlar | Not |
|---|---|---|
| Beşevler | BSV-MISAFIR-LAPTOP1, LAPTOP2, BSV-MISAFIR-TEL | Laptop'lara WPC300N takılır |
| Gölbaşı | GLB-MISAFIR-LAPTOP1, GLB-MISAFIR-TEL | |
| Maltepe | MLT-MISAFIR-LAPTOP1, MLT-MISAFIR-TEL | |

Kablosuz bağlantı (SSID, WPA2) Adım 11'de yapılacak.

**Toplam kablo sayısı:** 26 altyapı bağlantısı + 41 erişim bağlantısı (31 PC/yazıcı, 7 sunucu, 3 AP) = **67 kablo**. 7 kablosuz cihaz kablo kullanmaz.

---

## 2.4 Bu adımın sonunda beklenen görünüm

| Gözlem | Normal mi? | Açıklama |
|---|---|---|
| Router portlarında **kırmızı** üçgen | ✅ Normal | Router arayüzleri varsayılan olarak `shutdown` durumundadır. Adım 3'te açılacak. |
| Switch–PC bağlantılarında önce **turuncu**, ~30 sn sonra **yeşil** | ✅ Normal | STP portu dinleme/öğrenme aşamalarından geçiriyor. |
| Beşevler'deki bazı switch–switch bağlantılarında **turuncu** kalan uç | ✅ Normal | STP döngüyü engellemek için o portu **blokluyor**. Bu, çift uplink'in kanıtı. |
| 3650 switch'in bütün portları **kırmızı** | ❌ Hata | AC-POWER-SUPPLY takılmamış. |
| Seri kabloda saat simgesi yanlış uçta | ❌ Hata | Kabloyu silin ve DCE cihazından başlayarak yeniden çekin. |

> **Hızlandırma ipucu:** Alt kısımdaki **Fast Forward Time** düğmesi STP beklemesini birkaç saniyeye indirir.

### Kontrol listesi

- [ ] 67 cihaz yerleştirildi ve Display Name'leri tabloya uygun
- [ ] 3 router'a NIM-2T, 3 adet 3650'ye AC-POWER-SUPPLY takıldı
- [ ] 67 kablo tablodaki portlara birebir bağlandı (fareyi kablonun üzerinde tutunca port adları görünür)
- [ ] Seri hatlarda DCE uçları doğru: BSV-EDGE (×2), GLB-R (×1)
- [ ] Yerleşkeler dikdörtgen ve notlarla etiketlendi
- [ ] Dosya `topology/gazi-kampus.pkt` olarak kaydedildi
- [ ] Topolojinin ekran görüntüsü `screenshots/02-topoloji.png` olarak kaydedildi

---

## Sonraki adım

**Adım 3 — Temel cihaz yapılandırması:** Bütün router ve switch'lere hostname, şifreli parolalar, banner, SSH ve konsol güvenliği verilir; router arayüzleri açılır.
