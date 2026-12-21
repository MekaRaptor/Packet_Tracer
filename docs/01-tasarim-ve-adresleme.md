# Adım 1 — Ağ Tasarımı ve Adres Planı

Bu belge, Packet Tracer'da tek bir cihaz yerleştirmeden önce verilen **tasarım kararlarını** içerir. Gerçek projelerde de sıra böyledir: önce plan yapılır, sonra kurulum. Sonraki bütün adımlar (VLAN, yönlendirme, güvenlik) bu belgedeki tablolara göre yapılır.

---

## 1.1 Senaryo

Gazi Üniversitesi'nin üç yerleşkesi tek bir kurumsal ağda birleştiriliyor:

| Yerleşke | Rolü | İçerdikleri |
|---|---|---|
| **Beşevler (Merkez)** | Ağın merkezi | Rektörlük ve idari birimler, akademik birimler, öğrenci alanları, kütüphane (misafir Wi-Fi), **veri merkezi**, **internet çıkışı** |
| **Gölbaşı** | Uzak yerleşke | İdari ofis, akademik ofisler, öğrenci alanı, misafir Wi-Fi |
| **Maltepe (Mühendislik)** | Uzak yerleşke | Bilgisayar laboratuvarları, öğrenci alanı, akademik ofisler, idari ofis, misafir Wi-Fi |

Bütün yerleşkeler merkezdeki sunucuları (DHCP, DNS, Web, E-posta, FTP, Syslog/NTP, AAA) kullanır. İnternete yalnızca Beşevler'deki kenar yönlendiriciden (NAT ile) çıkılır.

> **Not:** Senaryo eğitim amaçlıdır. Birim adları ve kullanıcı sayıları gerçek Gazi Üniversitesi ağını yansıtmaz.

---

## 1.2 Tasarım ilkeleri ve gerekçeleri

| Karar | Neden? |
|---|---|
| **Hiyerarşik tasarım** (çekirdek / dağıtım / erişim) | Ağ büyüdüğünde her katman ayrı ayrı genişletilebilir, arıza yeri kolay bulunur. Örneklerdeki "switch zinciri" yapısı bunun tam tersidir. |
| **Özel IP bloğu (172.16.0.0/16)** | Kurum içinde public IP kullanılmaz. İnternete çıkışta NAT/PAT yapılır. |
| **Her yerleşkeye bir /20 blok** | Bir yerleşkenin bütün ağları tek satırla özetlenebilir (route summarization). Yönlendirme tabloları küçülür. |
| **VLSM** | Her VLAN'a ihtiyacı kadar adres verilir; 500 kişilik öğrenci ağı ile 10 cihazlık yönetim ağı aynı boyutta olmaz. |
| **Bölüm bazlı VLAN'lar** | Yayın (broadcast) alanları küçülür; misafir kullanıcılar personelden ACL ile ayrılabilir. |
| **Beşevler'de çift dağıtım switch'i + HSRP** | Bir dağıtım switch'i arızalansa bile kullanıcıların ağ geçidi çalışmaya devam eder. |
| **Yerleşkeler arası üçgen WAN** | Beşevler–Gölbaşı veya Beşevler–Maltepe hattı koparsa trafik diğer yerleşke üzerinden dolaşır. |
| **OSPF (çok alanlı)** | RIP'in 15 atlama sınırı ve yavaş yakınsaması yoktur; alanlar sayesinde ölçeklenir. |
| **Üç farklı VLAN'lar arası yönlendirme yöntemi** | Beşevler: HSRP'li çift Katman 3 switch, Gölbaşı: router-on-a-stick, Maltepe: tek Katman 3 switch. Derste anlatılan yöntemlerin üçü de projede görülür. |
| **Merkezi DHCP + relay** | Tek bir DHCP sunucusu bütün yerleşkelere hizmet verir (`ip helper-address`). |

---

## 1.3 Mantıksal topoloji

```mermaid
flowchart TB
    INET["🌐 INTERNET-SRV<br/>203.0.113.10"] --- ISP["ISP<br/>(İnternet Servis Sağlayıcı)"]
    ISP ---|"198.51.100.0/30"| EDGE

    subgraph BSV["Beşevler (Merkez) — 172.16.0.0/20 — OSPF Alan 0"]
        EDGE["BSV-EDGE<br/>NAT / Kenar"]
        DSW1["BSV-DSW1<br/>L3 Switch"]
        DSW2["BSV-DSW2<br/>L3 Switch"]
        EDGE --- DSW1
        EDGE --- DSW2
        DSW1 <-->|"EtherChannel"| DSW2
        DSW1 --- ASW["BSV-ASW1..4<br/>Erişim switch'leri"]
        DSW2 --- ASW
        DSW1 --- DC["BSV-DC-SW<br/>Veri merkezi"]
        DSW2 --- DC
    end

    subgraph GLB["Gölbaşı — 172.16.16.0/20 — OSPF Alan 1"]
        GLBR["GLB-R<br/>Router-on-a-stick"] --- GDSW["GLB-DSW"] --- GASW["GLB-ASW1..2"]
    end

    subgraph MLT["Maltepe — 172.16.32.0/20 — OSPF Alan 2"]
        MLTR["MLT-R"] --- MLS["MLT-MLS<br/>L3 Switch"] --- MASW["MLT-ASW1..3"]
    end

    EDGE ---|"Seri 172.16.255.0/30"| GLBR
    EDGE ---|"Seri 172.16.255.4/30"| MLTR
    GLBR -.-|"Yedek seri 172.16.255.8/30"| MLTR
```

---

## 1.4 VLAN tablosu

VLAN numaraları **bütün yerleşkelerde aynıdır**. Böylece "VLAN 30 = öğrenci" kuralı her yerde geçerlidir.

| VLAN | Ad | Kullanım | Yerleşkeler |
|---|---|---|---|
| 10 | IDARI | Rektörlük, idari personel | Hepsi |
| 20 | AKADEMIK | Akademik personel | Hepsi |
| 30 | OGRENCI | Öğrenci bilgisayarları | Hepsi |
| 40 | LAB | Bilgisayar laboratuvarları | Maltepe |
| 50 | MISAFIR | Misafir kablosuz ağ | Hepsi |
| 60 | SUNUCU | Veri merkezi sunucuları | Beşevler |
| 99 | YONETIM | Switch/AP yönetim adresleri (SSH) | Hepsi |
| 998 | KULLANILMAYAN | Kullanılmayan portlar buraya alınıp kapatılır | Hepsi |
| 999 | NATIVE | Trunk'larda native VLAN (hiçbir cihaz kullanmaz) | Hepsi |

> **Neden native VLAN 999?** Varsayılan native VLAN 1'dir ve "VLAN hopping" saldırılarında kullanılır. Native VLAN'ı kimsenin kullanmadığı bir VLAN'a taşımak bu riski azaltır.

---

## 1.5 VLSM adres planı

**Yöntem:** Her yerleşkenin /20 bloğu, **en büyük ihtiyaçtan en küçüğe** doğru bölünür. Gereken prefix: `32 − ⌈log₂(kullanıcı + 2)⌉`. Buradaki +2, ağ adresi ve yayın adresi içindir.

Örnek: 500 öğrenci → 502 adres gerekir → 2⁹ = 512 → /23 (510 kullanılabilir).

### Beşevler (Merkez) — 172.16.0.0/20

| VLAN | Ad | İhtiyaç | Ağ | Maske | Ağ geçidi (HSRP VIP) | DSW1 | DSW2 | Yayın |
|---|---|---|---|---|---|---|---|---|
| 30 | OGRENCI | 500 | 172.16.0.0/23 | 255.255.254.0 | 172.16.0.1 | .0.2 | .0.3 | 172.16.1.255 |
| 20 | AKADEMIK | 200 | 172.16.2.0/24 | 255.255.255.0 | 172.16.2.1 | .2.2 | .2.3 | 172.16.2.255 |
| 50 | MISAFIR | 200 | 172.16.3.0/24 | 255.255.255.0 | 172.16.3.1 | .3.2 | .3.3 | 172.16.3.255 |
| 10 | IDARI | 100 | 172.16.4.0/25 | 255.255.255.128 | 172.16.4.1 | .4.2 | .4.3 | 172.16.4.127 |
| 60 | SUNUCU | 30 | 172.16.4.128/27 | 255.255.255.224 | 172.16.4.129 | .4.130 | .4.131 | 172.16.4.159 |
| 99 | YONETIM | 20 | 172.16.4.160/27 | 255.255.255.224 | 172.16.4.161 | .4.162 | .4.163 | 172.16.4.191 |

Boş kalan alan: 172.16.4.192 – 172.16.15.255 (ileride büyüme için).

### Gölbaşı — 172.16.16.0/20

| VLAN | Ad | İhtiyaç | Ağ | Maske | Ağ geçidi (GLB-R alt arayüzü) | Yayın |
|---|---|---|---|---|---|---|
| 30 | OGRENCI | 250 | 172.16.16.0/24 | 255.255.255.0 | 172.16.16.1 | 172.16.16.255 |
| 50 | MISAFIR | 100 | 172.16.17.0/25 | 255.255.255.128 | 172.16.17.1 | 172.16.17.127 |
| 20 | AKADEMIK | 60 | 172.16.17.128/26 | 255.255.255.192 | 172.16.17.129 | 172.16.17.191 |
| 10 | IDARI | 25 | 172.16.17.192/27 | 255.255.255.224 | 172.16.17.193 | 172.16.17.223 |
| 99 | YONETIM | 10 | 172.16.17.224/28 | 255.255.255.240 | 172.16.17.225 | 172.16.17.239 |

Boş kalan alan: 172.16.17.240 – 172.16.31.255.

### Maltepe (Mühendislik) — 172.16.32.0/20

| VLAN | Ad | İhtiyaç | Ağ | Maske | Ağ geçidi (MLT-MLS SVI) | Yayın |
|---|---|---|---|---|---|---|
| 40 | LAB | 300 | 172.16.32.0/23 | 255.255.254.0 | 172.16.32.1 | 172.16.33.255 |
| 30 | OGRENCI | 250 | 172.16.34.0/24 | 255.255.255.0 | 172.16.34.1 | 172.16.34.255 |
| 20 | AKADEMIK | 120 | 172.16.35.0/25 | 255.255.255.128 | 172.16.35.1 | 172.16.35.127 |
| 50 | MISAFIR | 100 | 172.16.35.128/25 | 255.255.255.128 | 172.16.35.129 | 172.16.35.255 |
| 10 | IDARI | 20 | 172.16.36.0/27 | 255.255.255.224 | 172.16.36.1 | 172.16.36.31 |
| 99 | YONETIM | 10 | 172.16.36.32/28 | 255.255.255.240 | 172.16.36.33 | 172.16.36.47 |

Boş kalan alan: 172.16.36.48 – 172.16.47.255.

### Adres dağıtım kuralı (bütün kullanıcı VLAN'larında)

| Aralık | Kullanım |
|---|---|
| İlk 10 adres | Ağ geçidi, HSRP, yazıcı gibi **sabit** adresler |
| Kalan adresler | DHCP havuzu |

Örnek: Beşevler AKADEMIK'te 172.16.2.1–.10 sabit, 172.16.2.11–.254 DHCP'dir. Sunucu ve yönetim VLAN'larında DHCP kullanılmaz, bütün adresler elle verilir.

---

## 1.6 Noktadan noktaya bağlantılar ve loopback'ler

Bağlantılar için ayrı bir blok ayrıldı: **172.16.255.0/24**. Her bağlantı /30'dur (2 kullanılabilir adres; tam yetecek kadar).

| Bağlantı | Ağ | A ucu | B ucu | Tür | OSPF alanı |
|---|---|---|---|---|---|
| BSV-EDGE ↔ GLB-R | 172.16.255.0/30 | BSV-EDGE .1 (DCE) | GLB-R .2 | Seri | 0 |
| BSV-EDGE ↔ MLT-R | 172.16.255.4/30 | BSV-EDGE .5 (DCE) | MLT-R .6 | Seri | 0 |
| GLB-R ↔ MLT-R (yedek) | 172.16.255.8/30 | GLB-R .9 (DCE) | MLT-R .10 | Seri | 0 |
| BSV-EDGE ↔ BSV-DSW1 | 172.16.255.12/30 | BSV-EDGE .13 | BSV-DSW1 .14 | Gigabit (routed) | 0 |
| BSV-EDGE ↔ BSV-DSW2 | 172.16.255.16/30 | BSV-EDGE .17 | BSV-DSW2 .18 | Gigabit (routed) | 0 |
| MLT-R ↔ MLT-MLS | 172.16.255.20/30 | MLT-R .21 | MLT-MLS .22 | Gigabit (routed) | 2 |
| BSV-EDGE ↔ ISP | 198.51.100.0/30 | ISP .1 | BSV-EDGE .2 | Gigabit | — (OSPF dışı) |
| ISP ↔ INTERNET-SRV | 203.0.113.0/24 | ISP .1 | INTERNET-SRV .10 | Gigabit | — |

> **Neden 198.51.100.0 ve 203.0.113.0?** Bu bloklar RFC 5737 ile dokümantasyon ve örnek için ayrılmıştır. Gerçek bir kurumun adresini kullanmamak için "internet" tarafında bunları kullanıyoruz.

**Loopback'ler (OSPF router-ID olarak da kullanılır):**

| Cihaz | Loopback0 | OSPF Router-ID |
|---|---|---|
| BSV-EDGE | 172.16.254.1/32 | 172.16.254.1 |
| GLB-R | 172.16.254.2/32 | 172.16.254.2 |
| MLT-R | 172.16.254.3/32 | 172.16.254.3 |
| BSV-DSW1 | 172.16.254.4/32 | 172.16.254.4 |
| BSV-DSW2 | 172.16.254.5/32 | 172.16.254.5 |
| MLT-MLS | 172.16.254.6/32 | 172.16.254.6 |

**OSPF alan tasarımı:**
- **Alan 0 (omurga):** WAN hatları, Beşevler LAN'ları, loopback'ler.
- **Alan 1:** Gölbaşı LAN'ları. ABR, GLB-R'dir ve `area 1 range 172.16.16.0 255.255.240.0` ile özetler.
- **Alan 2:** Maltepe LAN'ları ve MLT-R ↔ MLT-MLS bağlantısı. ABR, MLT-R'dir ve `area 2 range 172.16.32.0 255.255.240.0` ile özetler.
- BSV-EDGE ISP'ye statik varsayılan rota tanımlar ve bunu `default-information originate` ile bütün ağa dağıtır.

---

## 1.7 Sunucular (Beşevler veri merkezi — VLAN 60)

| Sunucu | IP | Görev |
|---|---|---|
| DHCP-SRV | 172.16.4.132 | Bütün yerleşkelerin bütün kullanıcı VLAN'ları için DHCP havuzları |
| DNS-SRV | 172.16.4.133 | `gazi.local` alanı (www, mail, ftp kayıtları) |
| WEB-SRV | 172.16.4.134 | HTTP/HTTPS — `www.gazi.local` |
| MAIL-SRV | 172.16.4.135 | SMTP/POP3 — `mail.gazi.local` |
| FTP-SRV | 172.16.4.136 | Dosya paylaşımı — `ftp.gazi.local` |
| SYSLOG-NTP | 172.16.4.137 | Merkezi kayıt (Syslog) ve saat (NTP) |
| AAA-SRV | 172.16.4.138 | RADIUS: ağ cihazlarına kullanıcı adı/parola ile giriş |
| INTERNET-SRV | 203.0.113.10 | "İnternetteki" web sitesi (NAT testi için) |

Bütün sunucuların ağ geçidi 172.16.4.129, DNS'i 172.16.4.133'tür.

---

## 1.8 Yönetim adresleri (VLAN 99)

| Yerleşke | Cihaz | IP | Ağ geçidi |
|---|---|---|---|
| Beşevler | BSV-DSW1 / BSV-DSW2 | 172.16.4.162 / .163 (VIP .161) | — |
| Beşevler | BSV-ASW1 … BSV-ASW4 | 172.16.4.164 – .167 | 172.16.4.161 |
| Beşevler | BSV-DC-SW | 172.16.4.168 | 172.16.4.161 |
| Beşevler | ADMIN-PC | 172.16.4.170 | 172.16.4.161 |
| Gölbaşı | GLB-DSW | 172.16.17.226 | 172.16.17.225 |
| Gölbaşı | GLB-ASW1 / GLB-ASW2 | 172.16.17.227 / .228 | 172.16.17.225 |
| Maltepe | MLT-ASW1 … MLT-ASW3 | 172.16.36.34 – .36 | 172.16.36.33 |

---

## 1.9 Cihaz envanteri (Packet Tracer 9.x)

### Ağ cihazları

| Cihaz adı | Model | Ek modül | Görev |
|---|---|---|---|
| ISP | ISR4331 | — | İnternet servis sağlayıcı |
| BSV-EDGE | ISR4331 | NIM-2T (2 seri port) | Kenar yönlendirici, NAT, WAN merkezi |
| GLB-R | ISR4331 | NIM-2T | Gölbaşı yönlendirici, router-on-a-stick, ABR |
| MLT-R | ISR4331 | NIM-2T | Maltepe yönlendirici, ABR |
| BSV-DSW1, BSV-DSW2 | 3650-24PS | AC-POWER-SUPPLY | Beşevler dağıtım/çekirdek, HSRP |
| MLT-MLS | 3650-24PS | AC-POWER-SUPPLY | Maltepe Katman 3 switch |
| BSV-ASW1 | 2960-24TT | — | Erişim: IDARI + ADMIN-PC |
| BSV-ASW2 | 2960-24TT | — | Erişim: AKADEMIK |
| BSV-ASW3 | 2960-24TT | — | Erişim: OGRENCI |
| BSV-ASW4 | 2960-24TT | — | Erişim: Kütüphane misafir AP |
| BSV-DC-SW | 2960-24TT | — | Veri merkezi |
| GLB-DSW | 2960-24TT | — | Gölbaşı toplama switch'i (trunk → GLB-R) |
| GLB-ASW1 | 2960-24TT | — | Erişim: IDARI + AKADEMIK |
| GLB-ASW2 | 2960-24TT | — | Erişim: OGRENCI + misafir AP |
| MLT-ASW1 | 2960-24TT | — | Erişim: LAB |
| MLT-ASW2 | 2960-24TT | — | Erişim: OGRENCI + AKADEMIK |
| MLT-ASW3 | 2960-24TT | — | Erişim: IDARI + misafir AP |
| BSV-AP, GLB-AP, MLT-AP | AccessPoint-PT | — | Misafir Wi-Fi (WPA2) |

### Uç cihazlar

| Yerleşke | Cihazlar |
|---|---|
| Beşevler | IDARI: 3 PC + 1 yazıcı · AKADEMIK: 3 PC + 1 yazıcı · OGRENCI: 4 PC · MISAFIR: 2 laptop + 1 akıllı telefon (kablosuz) · ADMIN-PC · 7 sunucu |
| Gölbaşı | IDARI: 2 PC · AKADEMIK: 2 PC · OGRENCI: 3 PC · MISAFIR: 2 kablosuz cihaz |
| Maltepe | LAB: 4 PC · OGRENCI: 3 PC · AKADEMIK: 2 PC · IDARI: 2 PC · MISAFIR: 2 kablosuz cihaz |
| İnternet | INTERNET-SRV |

### Toplam

| Tür | Adet |
|---|---|
| Yönlendirici | 4 |
| Katman 3 switch | 3 |
| Katman 2 switch | 11 |
| Kablosuz erişim noktası | 3 |
| Sunucu | 8 |
| PC / laptop / telefon / yazıcı | 38 |
| **Toplam** | **67 cihaz** |

---

## 1.10 İsimlendirme kuralı

`<YERLEŞKE>-<GÖREV><NO>` — örnek: `BSV-ASW3` = Beşevler, erişim switch'i, 3 numara.

| Kısaltma | Anlam |
|---|---|
| BSV / GLB / MLT | Beşevler / Gölbaşı / Maltepe |
| EDGE | Kenar yönlendirici |
| R | Yönlendirici |
| DSW | Dağıtım switch'i |
| MLS | Katman 3 (multilayer) switch |
| ASW | Erişim switch'i |
| DC-SW | Veri merkezi switch'i |
| AP | Kablosuz erişim noktası |

PC adları VLAN'ı gösterir: `BSV-IDARI-PC1`, `MLT-LAB-PC3` gibi.

---

## Sonraki adım

**Adım 2 — Cihazların yerleştirilmesi ve kablolama:** Bu envanterdeki cihazlar Packet Tracer'a yerleştirilir, modüller takılır, port bazında kablolama tablosu çıkarılır ve kablolar bağlanır.
