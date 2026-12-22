# Adım 7 — Çok Alanlı OSPF

Şu ana kadar her yerleşke yalnızca kendi ağlarını biliyor. Bu adımda 6 Katman 3 cihaz (3 router, 3 L3 switch) **OSPF** ile birbirine ağlarını duyurur. Yerleşkeler ilk kez birbirine ulaşır, WAN'daki yedek hat devreye girer ve internete giden varsayılan rota bütün ağa dağıtılır.

Komutlar: [`komutlar/07-ospf/`](../komutlar/07-ospf/) — 6 dosya.

---

## 7.1 Kavramlar

### Statik yönlendirme mi, dinamik yönlendirme mi?
Bu ağda 3 yerleşke, 17 kullanıcı ağı ve 9 bağlantı ağı var. Statik rotalarla her cihaza her ağı elle yazmak gerekirdi: yüzlerce satır, hataya açık ve **bir hat koptuğunda kendiliğinden yön değiştiremeyen** bir yapı. Dinamik yönlendirme protokolü ağları otomatik öğrenir ve arızada yeni yolu kendisi hesaplar.

### Neden OSPF? (Örneklerdeki RIP ile karşılaştırma)

| | RIP | **OSPF** |
|---|---|---|
| Tür | Uzaklık vektörü | **Bağlantı durumu** (link-state) |
| Yol seçimi | Atlama sayısı (hız önemsiz) | **Maliyet** (bant genişliğine göre) |
| En fazla atlama | 15 | Sınır yok |
| Yakınsama | Dakikalar | **Saniyeler** |
| Hiyerarşi | Yok | **Alanlar** (areas) |
| Standart | Açık | Açık (her üreticide çalışır) |

RIP, 1,5 Mbps'lik bir seri hattı da 10 Gbps'lik bir fiber hattı da "1 atlama" sayar. OSPF ise hızlı yolu tercih eder.

### OSPF nasıl çalışır? (kısaca)
1. **Komşuluk:** Router'lar bağlı oldukları arayüzlerden *Hello* paketleri gönderir ve komşularını bulur.
2. **Veritabanı:** Komşular bildikleri bütün bağlantıları (LSA) birbirine gönderir. Bir alandaki her router **aynı haritaya** sahip olur.
3. **Hesaplama:** Her router bu haritada **Dijkstra (SPF)** algoritmasıyla her ağa en düşük maliyetli yolu hesaplar.
4. Bir bağlantı koparsa yalnızca o değişiklik duyurulur ve yollar yeniden hesaplanır.

### Alanlar (areas) ve rota özetleme

```
            ┌──────────── Alan 0 (omurga) ────────────┐
            │  BSV-EDGE, BSV-DSW1/2, WAN hatları      │
            │  Beşevler ağları (172.16.0.0/21)        │
            └───────┬─────────────────────────┬───────┘
               GLB-R (ABR)               MLT-R (ABR)
            ┌───────┴───────┐         ┌───────┴───────┐
            │    Alan 1     │         │    Alan 2     │
            │ Gölbaşı ağları│         │ MLT-MLS +     │
            │172.16.16.0/20 │         │ Maltepe ağları│
            └───────────────┘         │172.16.32.0/20 │
                                      └───────────────┘
```

- **Alan 0 (omurga):** Bütün alanlar omurgaya bağlanmak zorundadır.
- **ABR (Area Border Router):** İki alana birden üye olan router. Projede GLB-R ve MLT-R.
- **Rota özetleme:** ABR'ler kendi alanlarındaki bütün ağları **tek satırla** omurgaya duyurur:
  - GLB-R: 5 Gölbaşı ağı → `172.16.16.0/20`
  - MLT-R: 6 Maltepe ağı → `172.16.32.0/20`. (MLT-R ↔ MLT-MLS bağlantı ağı 172.16.255.20/30 ve MLT-MLS'nin loopback'i bu bloğun dışında olduğu için ayrıca `O IA` olarak görünür.)

  Adım 1'de her yerleşkeye bir /20 blok vermemizin nedeni tam olarak buydu. Beşevler'deki bir router'ın yönlendirme tablosunda Gölbaşı için 5 satır yerine **1 satır** bulunur. Ayrıca Gölbaşı'ndaki bir VLAN çöküp geri gelse bile özet değişmediği için omurgadaki router'lar yeniden hesaplama yapmaz.

### Komutların açıklaması

| Komut | Ne yapar? |
|---|---|
| `router ospf 1` | OSPF sürecini başlatır (1 = yerel süreç numarası) |
| `router-id 172.16.254.1` | Router'ın OSPF kimliği. Loopback adresiyle aynı seçildi; kolay tanınır, hiç değişmez |
| `network 172.16.255.0 0.0.0.3 area 0` | Bu aralıktaki arayüzlerde OSPF'yi açar ve onları Alan 0'a koyar. `0.0.0.3` bir **wildcard maske**dir (alt ağ maskesinin tersi: /30 → 0.0.0.3) |
| `passive-interface Vlan30` | Bu ağ duyurulur, ama bu arayüzden Hello gönderilmez. Kullanıcı VLAN'larında komşu router yoktur; Hello göndermek gereksiz trafik ve **güvenlik riski**dir (sahte bir router komşu olmaya çalışabilir) |
| `auto-cost reference-bandwidth 10000` | Maliyet = referans ÷ bant genişliği. Varsayılan referans (100 Mbps) ile 100 Mbps ve 1 Gbps'nin maliyeti aynı (1) çıkar. Referansı 10 Gbps yapınca hızlar ayırt edilebilir. **Bütün OSPF router'larında aynı olmalı** |
| `area 1 range 172.16.16.0 255.255.240.0` | ABR'de alan 1'in ağlarını tek bir /20 rota olarak özetler |
| `ip route 0.0.0.0 0.0.0.0 198.51.100.1` | BSV-EDGE'de varsayılan rota: bilinmeyen her hedefi ISP'ye gönder |
| `default-information originate` | Bu varsayılan rotayı OSPF ile **bütün ağa** duyurur. Böylece Maltepe'deki bir switch de internete giden yolun Beşevler'den geçtiğini öğrenir |
| `ip ospf authentication message-digest` + `ip ospf message-digest-key 1 md5 GaziOspf26` | WAN hatlarında **MD5 kimlik doğrulama**. Parolası farklı bir router komşu olamaz ve sahte rota duyuramaz. Hattın iki ucunda da aynı olmalı |

---

## 7.2 OSPF tasarımı

| Cihaz | Router-ID | Alan 0 | Alan 1 | Alan 2 | Pasif arayüzler | Kimlik doğrulama |
|---|---|---|---|---|---|---|
| BSV-EDGE | 172.16.254.1 | Lo0, S0/1/0, S0/1/1, G0/0/1, G0/0/2 | — | — | — | S0/1/0, S0/1/1 |
| GLB-R (ABR) | 172.16.254.2 | Lo0, S0/1/0, S0/1/1 | G0/0/0.10–.99 | — | G0/0/0.10–.99 | S0/1/0, S0/1/1 |
| MLT-R (ABR) | 172.16.254.3 | Lo0, S0/1/0, S0/1/1 | — | G0/0/0 | — | S0/1/0, S0/1/1 |
| BSV-DSW1 | 172.16.254.4 | Lo0, G1/0/24, bütün SVI'lar | — | — | Bütün SVI'lar | — |
| BSV-DSW2 | 172.16.254.5 | Lo0, G1/0/24, bütün SVI'lar | — | — | Bütün SVI'lar | — |
| MLT-MLS | 172.16.254.6 | — | — | Lo0, G1/0/24, bütün SVI'lar | Bütün SVI'lar | — |

**Beklenen OSPF komşulukları (toplam 6):**

| Bağlantı | Alan |
|---|---|
| BSV-EDGE ↔ GLB-R (seri) | 0 |
| BSV-EDGE ↔ MLT-R (seri) | 0 |
| GLB-R ↔ MLT-R (yedek seri) | 0 |
| BSV-EDGE ↔ BSV-DSW1 | 0 |
| BSV-EDGE ↔ BSV-DSW2 | 0 |
| MLT-R ↔ MLT-MLS | 2 |

---

## 7.3 Uygulama

| Sıra | Dosya | Cihaz |
|---|---|---|
| 1 | `01-BSV-EDGE.txt` | BSV-EDGE |
| 2 | `02-GLB-R.txt` | GLB-R |
| 3 | `03-MLT-R.txt` | MLT-R |
| 4 | `04-BSV-DSW1.txt` | BSV-DSW1 |
| 5 | `05-BSV-DSW2.txt` | BSV-DSW2 |
| 6 | `06-MLT-MLS.txt` | MLT-MLS |

**Normal mesajlar:** Her komşuluk kurulduğunda şuna benzer bir satır görülür:

```
%OSPF-5-ADJCHG: Process 1, Nbr 172.16.254.2 on Serial0/1/0 from LOADING to FULL, Loading Done
```

**FULL** = komşular veritabanlarını tamamen eşitledi.

---

## 7.4 Doğrulama

### 1) Komşuluklar

```
show ip ospf neighbor
```

| Cihaz | Beklenen komşular (hepsi FULL) |
|---|---|
| BSV-EDGE | 172.16.254.2 (GLB-R), .3 (MLT-R), .4 (DSW1), .5 (DSW2) |
| GLB-R | .1 (BSV-EDGE), .3 (MLT-R) |
| MLT-R | .1 (BSV-EDGE), .2 (GLB-R), .6 (MLT-MLS) |

> Seri hatlarda *State* sütununda `FULL/  -` görünür: noktadan noktaya hatlarda DR/BDR seçimi yapılmaz. Ethernet bağlantılarında `FULL/DR` veya `FULL/BDR` görünür.

### 2) Yönlendirme tablosu

BSV-EDGE'de:

```
show ip route ospf
```

| Kod | Anlamı | Beklenen satır örnekleri |
|---|---|---|
| `O` | Aynı alandan öğrenilen ağ | Beşevler VLAN ağları (DSW1 ve DSW2 üzerinden, eşit maliyetli **iki yol**) |
| `O IA` | Başka alandan (inter-area) öğrenilen ağ | **172.16.16.0/20** (Gölbaşı özeti), **172.16.32.0/20** (Maltepe özeti) |

Gölbaşı ve Maltepe ağlarının tek tek değil, **birer /20 özet** olarak göründüğünü kontrol et.

MLT-MLS'de (veya GLB-R'de):

```
show ip route
```

`O*E2 0.0.0.0/0` satırı görünmeli: internete giden varsayılan rota BSV-EDGE'den OSPF ile öğrenildi. `Gateway of last resort` satırında da bu rota yazar.

### 3) Yerleşkeler arası ping 🎉

Adım 6'da geçici IP verdiğimiz PC'ler:

| Nereden | Hedef | Komut |
|---|---|---|
| BSV-OGRENCI-PC1 | GLB-OGRENCI-PC1 | `ping 172.16.16.50` |
| BSV-OGRENCI-PC1 | MLT-LAB-PC1 | `ping 172.16.32.50` |
| GLB-OGRENCI-PC1 | MLT-LAB-PC1 | `ping 172.16.32.50` |

Ardından BSV-OGRENCI-PC1'de `tracert 172.16.32.50`. Beklenen yol: DSW1 → BSV-EDGE → MLT-R → MLT-MLS → hedef PC.

### 4) Merkezden uzak yerleşkeye SSH

ADMIN-PC (Beşevler) → Gölbaşı ve Maltepe'deki switch'ler:

```
ssh -l admin 172.16.17.227
ssh -l admin 172.16.36.35
```

Bu, ağ yöneticisinin bütün kampüsü **tek bir PC'den** yönetebildiği anlamına gelir.

---

## 7.5 Arıza testleri

### Test 1 — WAN yedek hattı

1. GLB-OGRENCI-PC1 → `ping -t 172.16.4.170` (ADMIN-PC)
2. BSV-EDGE'de Gölbaşı hattını kes:
   ```
   configure terminal
   interface Serial0/1/0
    shutdown
   ```
3. Birkaç paket kaybından sonra ping **devam etmeli**. Trafik artık Gölbaşı → **yedek hat** → Maltepe → Beşevler yolundan gidiyor.
4. GLB-OGRENCI-PC1'de `tracert 172.16.4.170` ile yeni yolu gör: GLB-R → **MLT-R** → BSV-EDGE → …
5. Hattı geri aç: `no shutdown`, `end`.

### Test 2 — Adım 6'daki HSRP testinin tekrarı

Adım 6'da BSV-DSW1'in VLAN 30 arayüzü kapatıldığında DSW2 ağ geçidi rolünü devralmış, ama **dönüş paketleri** DSW1'de kaybolmuştu (bkz. 6.5). Şimdi aynı testi tekrarla:

1. BSV-OGRENCI-PC1 → `ping -t 172.16.4.170`
2. BSV-DSW1 → `interface vlan 30` → `shutdown`
3. Bu sefer ping'in **birkaç paket kaybından sonra devam etmesi** beklenir. DSW1, VLAN 30'a giden yolu artık OSPF'ten öğreniyor (BSV-EDGE → DSW2 üzerinden).
4. BSV-DSW1'de `show ip route 172.16.0.0` → rota artık `O` (OSPF) olarak görünmeli; sonraki atlama BSV-EDGE (172.16.255.13), oradan DSW2'ye gidiliyor.
5. `no shutdown` ile geri aç.

> **Rapor için:** Adım 6 ile Adım 7'deki bu iki testin ekran görüntülerini yan yana koy. Yedekli ağ geçidinin tek başına yetmediğini, dinamik yönlendirmeyle birlikte çalışması gerektiğini gösterir.

---

## 7.6 Henüz çalışmayanlar (beklenen)

| Test | Neden? | Ne zaman? |
|---|---|---|
| İçeriden INTERNET-SRV'ye (203.0.113.10) ping | Paket ISP'ye ulaşır, ama ISP özel adreslere (172.16.x.x) cevap dönemez | Adım 9 (NAT) |
| PC'lerin otomatik IP alması | DHCP sunucusu yok | Adım 8 |

---

## Kontrol listesi

- [ ] 6 cihazda komutlar uygulandı ve kaydedildi
- [ ] 6 komşuluk FULL durumda
- [ ] BSV-EDGE'de Gölbaşı ve Maltepe birer /20 özet olarak görünüyor
- [ ] Uzak yerleşkelerde `O*E2 0.0.0.0/0` varsayılan rotası var
- [ ] Yerleşkeler arası ping'ler ve SSH başarılı
- [ ] WAN yedek hat testi başarılı
- [ ] HSRP testi tekrarlandı ve kesinti kısaldı
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 8 — Sunucular ve merkezi DHCP:** Veri merkezindeki 7 sunucuya IP ve servisler (DHCP, DNS, Web, E-posta, FTP, Syslog/NTP, AAA) yapılandırılır. Üç yerleşkedeki bütün PC'ler IP adreslerini merkezdeki DHCP sunucusundan otomatik alır.
