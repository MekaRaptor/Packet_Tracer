# Adım 5 — EtherChannel ve Rapid-PVST+

Bu adımda:
- BSV-DSW1 ile BSV-DSW2 arasındaki iki kablo **EtherChannel** ile tek mantıksal bağlantıya (`Port-channel1`) dönüştürülür (önce LACP ile kuruldu, Packet Tracer'daki kararsızlık nedeniyle **statik moda** alındı — bkz. 5.5),
- bütün switch'lerde STP **Rapid-PVST+**'ya geçirilir,
- **kök köprüler elle seçilir** ve Beşevler'de VLAN'lar iki dağıtım switch'ine paylaştırılır (yük dengeleme),
- uç cihaz portlarına **PortFast** ve **BPDU Guard** eklenir.

Komutlar: [`komutlar/05-etherchannel-stp/`](../komutlar/05-etherchannel-stp/) — uygulama sırasına göre numaralı.

---

## 5.1 Kavramlar

### STP'yi hatırlayalım
Yedekli bağlantılar döngü oluşturur. Ethernet çerçevelerinde TTL olmadığı için döngüdeki bir yayın mesajı sonsuza kadar dolaşır ve ağı çökertir (**broadcast storm**). STP her VLAN için bir **kök köprü** seçer, köke en iyi yolları açık tutar ve döngü oluşturan portları **bloklar**.

**Kök seçimi:** En küçük **Bridge ID** kazanır. Bridge ID = **öncelik** (varsayılan 32768 + VLAN numarası) + **MAC adresi**. Öncelikler eşitse en küçük MAC kazanır.

Adım 4'te gördüğümüz gibi, varsayılan ayarlarda kök **şans eseri** BSV-DSW1 olmuştu (MAC'i en küçük olduğu için). Bu güvenilir değil: MAC adresi daha küçük bir switch eklenince kök kayar ve trafik akışı tamamen değişir.

### Neden Rapid-PVST+?

| | PVST+ (varsayılan, 802.1D) | Rapid-PVST+ (802.1w) |
|---|---|---|
| Arızadan sonra yeniden yakınsama | 30–50 saniye | **1–2 saniye** |
| Port durumları | Blocking → Listening → Learning → Forwarding | Discarding → Learning → Forwarding |
| Yedek yol | Arıza sonrası hesaplanır | **Alternate port** önceden hazırdır |
| Her VLAN için ayrı ağaç | Evet | Evet |

### Kök köprü tasarımı ve yük dengeleme

Beşevler'de iki dağıtım switch'i var. Bütün VLAN'ların kökü aynı switch olsaydı diğeri sadece yedekte bekler, uplink'lerin yarısı hiç kullanılmazdı. Bu yüzden VLAN'ları paylaştırıyoruz:

| VLAN'lar | Kök (öncelik 4096) | Yedek kök (öncelik 8192) |
|---|---|---|
| 10, 30, 50, 99, 999 | **BSV-DSW1** | BSV-DSW2 |
| 20, 60 | **BSV-DSW2** | BSV-DSW1 |

Sonuç: Erişim switch'leri **VLAN 10'un** trafiğini Gi0/1 (DSW1) üzerinden, **VLAN 20'nin** trafiğini Gi0/2 (DSW2) üzerinden gönderir. İki uplink de aktif olarak kullanılır.

> **Adım 6 ile bağlantı:** Bu dağılım bilerek seçildi. HSRP'de her VLAN'ın **aktif ağ geçidi**, o VLAN'ın **STP kökü** olan switch olacak. Böylece trafik en kısa yoldan ağ geçidine ulaşır.

Gölbaşı'nda GLB-DSW, Maltepe'de MLT-MLS bütün VLAN'lar için kök yapılır (4096). Bu yerleşkelerde döngü yok, ama kökün merkezdeki switch olması iyi bir alışkanlıktır.

> Öncelik değerleri **4096'nın katları** olmak zorundadır (0, 4096, 8192 … 61440), çünkü öncelik alanının alt 12 biti VLAN numarası (*sys-id-ext*) için ayrılmıştır.

### EtherChannel ve LACP

DSW1–DSW2 arasında iki kablo var. EtherChannel olmadan STP bu ikisini döngü olarak görür ve **birini bloklar**: 2 Gbps yerine 1 Gbps kalır. EtherChannel, birden çok fiziksel portu **tek mantıksal port** (`Port-channel1`) olarak birleştirir:
- STP tek bağlantı görür, **hiçbir kabloyu bloklamaz** → toplam bant genişliği 2 Gbps.
- Kablolardan biri koparsa trafik **kesintisiz** diğerinden devam eder.

| Protokol / Mod | Açıklama |
|---|---|
| **LACP (802.3ad)** — `active` / `passive` | Açık standart. `active` pazarlık başlatır. İlk kurulumda kullanıldı |
| PAgP — `desirable` / `auto` | Cisco'ya özel |
| `on` (statik) | Pazarlık yok. Yanlış yapılandırmada döngüye yol açabilir. **Projede: iki uçta `on`** (bkz. 5.5) |

**Kural:** Kanal üyesi portların hızı, dupleksi, modu (trunk/access), native VLAN'ı ve izin verilen VLAN listesi **birebir aynı** olmalıdır. Bu yüzden komut dosyası önce üye portları kapatır, kanalı kurar, `Port-channel1` arayüzünü yapılandırır, sonra portları açar.

### PortFast ve BPDU Guard

| Özellik | Ne yapar? | Neden? |
|---|---|---|
| **PortFast** | Uç cihaz portu, STP aşamalarını atlayıp **hemen** forwarding olur | PC açılınca 30 sn beklemez; DHCP isteği zaman aşımına uğramaz |
| **BPDU Guard** | PortFast portuna BPDU (switch mesajı) gelirse portu **err-disabled** yapıp kapatır | Biri duvar prizine izinsiz switch takarsa STP bozulmaz / döngü oluşmaz |

PortFast **yalnızca uç cihaz portlarına** uygulanır. Trunk'lara uygulanırsa döngü riski doğar.

---

## 5.2 Uygulama

1. **EtherChannel üç dosyayla, bu sırayla kurulur:**
   - `01-BSV-DSW1.txt`: DSW1'de kanalı kurar, üye portları **kapalı bırakır**.
   - `02-BSV-DSW2.txt`: DSW2'de kanalı kurar ve portları açar.
   - `02b-BSV-DSW1-portlari-ac.txt`: DSW1'in portlarını açar.

   Böylece kanal kurulurken iki taraf hiçbir an uyumsuz kalmaz (bkz. 5.5). Bu sırada trafik erişim switch'leri üzerinden dolaşır, kesinti olmaz.
2. Ardından kalan dosyalar sırayla (03–14). Bunlar kısa dosyalardır.
3. Normal mesajlar:

| Mesaj | Neden? |
|---|---|
| `%LINK-5-CHANGED: Interface Port-channel1, changed state to up` | EtherChannel kuruldu ✅ |
| `%Warning: portfast should only be enabled on ports connected to a single host...` | IOS'un standart PortFast uyarısı. Bu portlara zaten tek cihaz bağlı |
| 3650'de `switchport trunk encapsulation dot1q` için hata | Zararsız (Adım 4'teki gibi) |

---

## 5.3 Doğrulama

### 1) EtherChannel (BSV-DSW1 ve BSV-DSW2)

```
show etherchannel summary
```

Beklenen:

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           -      Gig1/0/1(P) Gig1/0/2(P)
```

*Protocol* sütunundaki `-`, statik kanalda pazarlık protokolü olmadığını gösterir.

| İşaret | Anlamı |
|---|---|
| **S** | Katman 2 kanal |
| **U** | Kanal kullanımda (up) |
| **P** | Port kanala dahil (bundled) |
| D / s / I | Down / suspended / bağımsız. Sorun var demektir |

### 2) STP modu ve kökler

```
show spanning-tree summary
```

İlk satır: `Switch is in rapid-pvst mode`.

| Nerede | Komut | Beklenen |
|---|---|---|
| BSV-DSW1 | `show spanning-tree vlan 10` | **This bridge is the root**, öncelik 4106 (4096 + 10) |
| BSV-DSW2 | `show spanning-tree vlan 20` | **This bridge is the root**, öncelik 4116 (4096 + 20) |
| BSV-DSW2 | `show spanning-tree vlan 10` | Root port **Po1** (iki kablo tek port olarak görünür) |

### 3) Yük dengelemenin kanıtı

Herhangi bir Beşevler erişim switch'inde (örn. BSV-ASW3):

```
show spanning-tree vlan 10
show spanning-tree vlan 20
```

| VLAN | Gi0/1 (→ DSW1) | Gi0/2 (→ DSW2) |
|---|---|---|
| 10 | **Root FWD** | Altn BLK |
| 20 | Altn BLK | **Root FWD** |

Aynı switch, aynı iki kablo: VLAN 10 için bir yolu, VLAN 20 için diğer yolu kullanıyor. **Bu tabloyu sunumda göster.**

### 4) PortFast / BPDU Guard

```
show running-config interface FastEthernet0/1
```

`spanning-tree portfast` ve `spanning-tree bpduguard enable` satırları görünmeli.

**Gözlem:** Bir PC'nin kablosunu silip yeniden bağla. Işık turuncudan geçmeden **hemen yeşil** olmalı (PortFast).

---

## 5.4 Arıza testleri

### Test 1 — EtherChannel'da kablo kopması

BSV-DSW1'de:

```
configure terminal
interface GigabitEthernet1/0/1
 shutdown
end
show etherchannel summary
```

`Po1(SU)` **hâlâ up** olmalı. Gig1/0/1 `(D)`, Gig1/0/2 `(P)`. Bağlantı tek kabloyla devam ediyor. Sonra geri aç:

```
configure terminal
interface GigabitEthernet1/0/1
 no shutdown
end
```

### Test 2 — Rapid-PVST+ ile hızlı yakınsama

1. **ADMIN-PC → Command Prompt:** `ping -t 172.16.4.166` (sürekli ping; durdurmak için **Ctrl+C**).
2. **BSV-ASW3'te** kök yolunu kes:
   ```
   configure terminal
   interface GigabitEthernet0/1
    shutdown
   ```
3. ADMIN-PC'de **en fazla bir-iki** "Request timed out" görüp ping'in devam etmesi gerekir. Trafik artık ADMIN-PC → BSV-ASW1 → DSW1 → **Po1** → DSW2 → BSV-ASW3 (Gi0/2) yolundan gidiyor.
4. BSV-ASW3'te `show spanning-tree vlan 99` → Gi0/2 artık **Root FWD**.
5. Portu geri aç: `no shutdown`, sonra `end`.

> Eski STP (802.1D) ile aynı test 30–50 saniye kesinti verirdi.

### Test 3 (isteğe bağlı) — BPDU Guard

Boş bir 2960 switch'i çalışma alanına koy ve BSV-ASW3'ün **Fa0/4** portuna (PC'nin yerine) bağla. Port **err-disabled** olup kapanmalı (`show interfaces status`). Deneme sonrası test switch'ini sil, PC'yi geri bağla ve portu kurtar:

```
configure terminal
interface FastEthernet0/4
 shutdown
 no shutdown
end
```

---

## 5.5 Karşılaşılan sorun ve çözümü

**Belirti:** İlk denemede iki switch'te de `show etherchannel summary` çıktısı `Po1(SD) LACP Gig1/0/1(s) Gig1/0/2(s)` oldu. Kanal **down**, üye portlar **suspended** (askıda) durumdaydı. DSW2, köke (DSW1) doğrudan kablo yerine bir erişim switch'inin üzerinden ulaşıyordu (STP maliyeti 4 yerine 8).

**Teşhis adımları:**

| # | Komut | Bulgu |
|---|---|---|
| 1 | `show cdp neighbors` (DSW1) | Kablolama doğru: Gig1/0/1 ve 1/0/2 → BSV-DSW2 Gig1/0/1 ve 1/0/2. Fiziksel sorun yok |
| 2 | `show running-config` (DSW1) | Po1 ile üye portların ayarları aynı |
| 3 | `show running-config` (DSW2) | **`interface Port-channel1` bloğu boş.** Üye portlar trunk, kanal ise varsayılan (access) modda |

**Kök neden:** EtherChannel'da kanal arayüzü ile üye portların ayarları (mod, native VLAN, izin verilen VLAN'lar) birebir aynı olmalıdır. Uyuşmazlıkta IOS portları askıya alır. Ayrıca Packet Tracer, `no interface Port-channel1` ile silinip yeniden oluşturulan kanala üye portların ayarlarını **devretmedi**. Kanalı kurarken iki tarafın bir süre farklı ayarlarda kalması da portların askıda takılı kalmasına yol açtı.

**Çözüm:**
1. İki tarafta da üye portlar kapatıldı, eski kanal silindi.
2. `Port-channel1` **açıkça** trunk olarak yapılandırıldı; üye portlar aynı ayarlarla kanala eklendi.
3. Packet Tracer'da tutarsızlığa yol açabilen `switchport nonegotiate` bu bağlantıdan kaldırıldı. Trunk modu zaten elle (`mode trunk`) sabitlendiği için güvenlik açısından önemli bir kayıp yoktur.
4. Portlar **ancak iki taraf da hazır olduktan sonra** açıldı.

**Sonuç:** `Po1(SU) LACP Gig1/0/1(P) Gig1/0/2(P)`.

**Ek sorun — STP'nin kanalı görmemesi:** Kanal kurulduktan sonra BSV-DSW2 VLAN 10'un köküne hâlâ bir erişim switch'i üzerinden (Gi1/0/4, maliyet 8) gidiyor, Po1 ise `Desg` görünüyordu. `show interfaces trunk` Po1'in düzgün bir trunk olduğunu gösterdi. Yani yapılandırma doğruydu, Packet Tracer'ın STP'si kanal birkaç kez silinip yeniden kurulduğu için eski durumda takılı kalmıştı. Dosya kaydedilip yeniden açılınca bütün cihazlar yeniden başladı ve STP sıfırdan hesaplandı. Sonuç: DSW2'nin kök portu **Po1**, maliyet **3** (2 Gbps'lik kanal).

**Çıkarılan ders:** EtherChannel'da kanal arayüzü her zaman açıkça yapılandırılmalı ve iki uç portlar kapalıyken hazırlanmalıdır.

**Ek sorun 2 — Dosya yeniden açılınca LACP'nin bozulması (Adım 10 sırasında fark edildi):** Packet Tracer dosyası bir sonraki oturumda yeniden açıldığında:
- ADMIN-PC, VLAN 20'deki cihazlara (akademik PC'ler, yazıcı) ulaşamadı; ağ geçidine ise ulaşabiliyordu.
- `show etherchannel summary`: `Po1(SU) LACP Gig1/0/1(I) Gig1/0/2(P)` → bir kablo kanala dahil, diğeri **bağımsız port (I)** olarak çalışıyordu.
- Po1 birkaç saniyede bir düşüp kalkıyor, HSRP VLAN 50'de roller değişiyor, Packet Tracer belirgin şekilde yavaşlıyordu.

**Teşhis:** Kanalın bir üyesi kanaldan kopup ayrı port olarak çalışınca DSW1–DSW2 arasında kararsız bir Katman 2 yapısı oluştu. Po1'in sürekli düşüp kalkması STP'nin durmadan yeniden hesaplama yapmasına, MAC tablolarının bozulmasına ve yayın trafiğinin artmasına yol açtı (Packet Tracer'ın yavaşlaması bunun belirtisiydi). Kök neden, LACP pazarlığının Packet Tracer'da dosya yeniden yüklendiğinde kararsız çalışmasıydı.

**Çözüm:**
1. İki tarafta üye portlar kapatıldı → kararsızlık hemen durdu (trafik erişim switch'leri üzerinden dolaşmaya devam etti; yedekli tasarım sayesinde kesinti olmadı).
2. Üyeler kanaldan çıkarılıp `channel-group 1 mode on` ile **statik** kanala eklendi; Port-channel1 yeniden açıkça yapılandırıldı.
3. Portlar açıldı. Sonuç: `Po1(SU) - Gig1/0/1(P) Gig1/0/2(P)`, VLAN 20'ye ping %100.

**Not:** Packet Tracer, mod değiştirildikten sonra bir süre *Protocol* sütununda hâlâ `LACP` gösterdi; `show running-config` ise iki tarafta `mode on` olduğunu doğruladı. Gösterim, dosya yeniden açıldıktan sonra `-` olarak güncellendi.

**Çıkarılan ders:** Gerçek ağlarda LACP, yanlış yapılandırmayı algılayıp döngüyü önlediği için statik moddan **daha güvenlidir** ve tercih edilir. Bu projede statik moda geçilmesinin tek nedeni Packet Tracer'daki LACP kararsızlığıdır.

---

## Kontrol listesi

- [ ] 14 switch'te komutlar uygulandı ve kaydedildi
- [ ] `show etherchannel summary` → Po1(SU), iki port (P)
- [ ] Bütün switch'ler rapid-pvst modunda
- [ ] VLAN 10 kökü BSV-DSW1, VLAN 20 kökü BSV-DSW2
- [ ] Erişim switch'inde VLAN 10 ve VLAN 20 farklı uplink'leri kullanıyor
- [ ] Arıza Test 1 ve Test 2 başarılı
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 6 — VLAN'lar arası yönlendirme ve HSRP:** Beşevler'de iki 3650'ye SVI'lar ve HSRP (sanal ağ geçidi), Gölbaşı'nda GLB-R'ye alt arayüzler (router-on-a-stick), Maltepe'de MLT-MLS'ye SVI'lar. Farklı VLAN'lardaki cihazlar ilk kez birbiriyle konuşacak.
