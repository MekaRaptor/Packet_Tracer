# Adım 4 — VLAN'lar, VTP ve Trunk'lar

Bu adımda 14 switch'te (3 adet 3650, 11 adet 2960):
- **VTP** ile VLAN'lar her yerleşkede tek bir switch'ten dağıtılır,
- switch'ler arası bağlantılar **802.1Q trunk** yapılır, native VLAN **999**'a taşınır,
- uç cihaz portları **doğru VLAN'a** atanır,
- kullanılmayan portlar **VLAN 998'e alınıp kapatılır**,
- Katman 2 switch'lere **yönetim IP'si** (VLAN 99) verilir ve SSH ile ilk uzaktan erişim test edilir.

Komutlar: [`komutlar/04-vlan-ve-trunk/`](../komutlar/04-vlan-ve-trunk/). Dosyalar **uygulanma sırasına göre** numaralandırılmıştır (`01-BSV-DSW1.txt` … `14-MLT-ASW3.txt`).

---

## 4.1 Kavramlar

### VLAN nedir?
Tek bir fiziksel switch'i **birden fazla mantıksal switch'e** bölmektir. VLAN 10'daki bir PC'nin yayın (broadcast) mesajı yalnızca VLAN 10'daki cihazlara gider. Farklı VLAN'lar birbiriyle ancak bir **router** (veya Katman 3 switch) üzerinden konuşabilir (Adım 6).

**Kazanımlar:** daha küçük yayın alanları (performans), birimlerin birbirinden ayrılması (güvenlik — Adım 10'da ACL'lerle güçlenecek), fiziksel yerden bağımsız gruplama.

### Erişim (access) portu ve trunk portu

| | Access port | Trunk port |
|---|---|---|
| Kaç VLAN taşır? | **Bir** | **Birden çok** |
| Nereye bağlanır? | PC, yazıcı, sunucu, AP | Switch ↔ switch, switch ↔ router |
| Çerçeve etiketi | Etiketsiz | **802.1Q etiketi** (4 bayt, içinde VLAN numarası) |
| Komut | `switchport mode access` + `switchport access vlan 10` | `switchport mode trunk` |

### Native VLAN
Trunk üzerinde **etiketsiz** giden VLAN'dır. Varsayılanı VLAN 1'dir. Saldırgan çift etiketli çerçevelerle başka bir VLAN'a sızabilir (**VLAN hopping**). Bunu önlemek için native VLAN'ı hiçbir cihazın kullanmadığı **VLAN 999**'a taşıyoruz. Native VLAN **trunk'ın iki ucunda da aynı** olmalıdır.

### DTP ve `switchport nonegotiate`
Cisco switch'ler **DTP** ile trunk'ı otomatik pazarlık edebilir. Saldırgan kendi cihazını switch gibi tanıtıp trunk kurabilir. Trunk'ları elle `mode trunk` yapıp `nonegotiate` ile DTP'yi kapatıyoruz.

### İzin verilen VLAN'lar (`allowed vlan`)
Trunk varsayılan olarak bütün VLAN'ları taşır. Sadece o yerleşkede gerçekten bulunan VLAN'lara izin vererek gereksiz yayın trafiğini ve saldırı yüzeyini azaltıyoruz. Örn. Beşevler: `10,20,30,50,60,99,999`.

### VTP (VLAN Trunking Protocol)
VLAN'ların **tek bir switch'te oluşturulup** trunk'lar üzerinden diğer switch'lere **otomatik dağıtılmasını** sağlar.

| Mod | VLAN oluşturabilir mi? | Bilgi dağıtır mı? | Projede kim? |
|---|---|---|---|
| **Server** | Evet | Evet | BSV-DSW1, GLB-DSW, MLT-MLS |
| **Client** | Hayır | Öğrenir ve iletir | Diğer bütün switch'ler |
| Transparent | Sadece kendine | Hayır (sadece iletir) | — |

- Her yerleşke **ayrı bir VTP alanıdır** (`GAZI-BSV`, `GAZI-GLB`, `GAZI-MLT`). VTP Katman 3 bağlantılardan (router) geçemez, yerleşkeler zaten router'larla ayrılmıştır.
- **VTP parolası** (`GaziVtp26`) yabancı bir switch'in alana katılıp VLAN veritabanını bozmasını önler.
- ⚠️ **VTP'nin bilinen riski:** Daha yüksek *revision* numaralı bir switch ağa takılırsa bütün VLAN'ları silebilir. Bu yüzden ağa eklenen her yeni switch önce **client** olarak ve doğru parolayla yapılandırılmalıdır. (Sunumda bu riski belirtmek artı puandır.)

### Yönetim VLAN'ı ve SVI
Katman 2 switch'e IP adresi bir **porta değil**, sanal bir VLAN arayüzüne (**SVI**: `interface vlan 99`) verilir. `ip default-gateway`, switch'in kendi trafiğini (örn. başka yerleşkeden gelen SSH) hangi router'a göndereceğini belirtir.

### Kullanılmayan portlar
Boşta duran açık bir port, odaya giren herkesin ağa bağlanabileceği anlamına gelir. Kullanılmayan bütün portlar **VLAN 998'e alınır ve kapatılır**. Biri kablo taksa bile hiçbir şeye erişemez.

---

## 4.2 Portların VLAN dağılımı

### Beşevler (VTP alanı: GAZI-BSV — server: BSV-DSW1)

| Switch | Trunk portlar | Erişim portları | Kapatılan portlar | Yönetim IP |
|---|---|---|---|---|
| BSV-DSW1 | G1/0/1-7 | — | G1/0/8-23, G1/1/1-4 | (Adım 6) |
| BSV-DSW2 | G1/0/1-7 | — | G1/0/8-23, G1/1/1-4 | (Adım 6) |
| BSV-ASW1 | Gi0/1-2 | Fa0/1-4 → **10**, Fa0/24 → **99** | Fa0/5-23 | 172.16.4.164 |
| BSV-ASW2 | Gi0/1-2 | Fa0/1-4 → **20** | Fa0/5-24 | 172.16.4.165 |
| BSV-ASW3 | Gi0/1-2 | Fa0/1-4 → **30** | Fa0/5-24 | 172.16.4.166 |
| BSV-ASW4 | Gi0/1-2 | Fa0/1 → **50** | Fa0/2-24 | 172.16.4.167 |
| BSV-DC-SW | Gi0/1-2 | Fa0/1-7 → **60** | Fa0/8-24 | 172.16.4.168 |

### Gölbaşı (VTP alanı: GAZI-GLB — server: GLB-DSW)

| Switch | Trunk portlar | Erişim portları | Kapatılan portlar | Yönetim IP |
|---|---|---|---|---|
| GLB-DSW | Gi0/1 (→ GLB-R), Fa0/1-2 | — | Fa0/3-24, Gi0/2 | 172.16.17.226 |
| GLB-ASW1 | Gi0/1 | Fa0/1-2 → **10**, Fa0/3-4 → **20** | Fa0/5-24, Gi0/2 | 172.16.17.227 |
| GLB-ASW2 | Gi0/1 | Fa0/1-3 → **30**, Fa0/24 → **50** | Fa0/4-23, Gi0/2 | 172.16.17.228 |

### Maltepe (VTP alanı: GAZI-MLT — server: MLT-MLS)

| Switch | Trunk portlar | Erişim portları | Kapatılan portlar | Yönetim IP |
|---|---|---|---|---|
| MLT-MLS | G1/0/1-3 | — | G1/0/4-23, G1/1/1-4 | (Adım 6) |
| MLT-ASW1 | Gi0/1 | Fa0/1-4 → **40** | Fa0/5-24, Gi0/2 | 172.16.36.34 |
| MLT-ASW2 | Gi0/1 | Fa0/1-3 → **30**, Fa0/4-5 → **20** | Fa0/6-24, Gi0/2 | 172.16.36.35 |
| MLT-ASW3 | Gi0/1 | Fa0/1-2 → **10**, Fa0/24 → **50** | Fa0/3-23, Gi0/2 | 172.16.36.36 |

> Router'a (BSV-EDGE, MLT-R) bağlı `G1/0/24` portları Adım 3'te `no switchport` ile router portu yapıldığı için bu adımda değişmez.

---

## 4.3 Uygulama

1. **Sıra önemlidir:** Dosyaları numara sırasıyla uygula. Her yerleşkede önce **VTP server** (VLAN'ları oluşturan switch), sonra client'lar.
2. Her switch'te: CLI → `admin` / `GaziAdmin26` ile giriş → istemin **doğru cihaz adı** olduğunu kontrol et → dosyayı yapıştır.
3. **Yapıştırma sırasında görülebilecek normal mesajlar:**

| Mesaj | Neden? |
|---|---|
| `% Access VLAN does not exist` | Client switch VLAN'ı henüz server'dan öğrenmedi. Birkaç saniye içinde öğrenince port kendiliğinden çalışır. |
| `%CDP-4-NATIVE_VLAN_MISMATCH` | Trunk'ın bir ucu 999'a geçti, diğer ucu henüz geçmedi. Karşı uç yapılandırılınca durur. |
| GLB-DSW'de GLB-R ile native VLAN uyumsuzluğu | Router tarafı Adım 6'da yapılandırılacak. Şimdilik görmezden gel. |
| 3650'lerde `switchport trunk encapsulation dot1q` için hata | Bazı modeller yalnızca 802.1Q destekler ve bu komutu istemez. Zararsızdır. |

4. **ADMIN-PC'ye sabit IP ver** (Desktop → IP Configuration → Static):

| Alan | Değer |
|---|---|
| IPv4 Address | 172.16.4.170 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 172.16.4.161 |
| DNS Server | 172.16.4.133 |

> Diğer PC'lere IP vermiyoruz. Onlar Adım 8'de merkezi DHCP sunucusundan otomatik IP alacak.

---

## 4.4 Doğrulama

### 1) VTP

VTP server'da ve bir client'ta:

```
show vtp status
```

Kontrol: **VTP Domain Name** doğru, **VTP Operating Mode** server/client, client'taki **Configuration Revision** server ile aynı.

### 2) VLAN'lar

```
show vlan brief
```

Client switch'te (örn. BSV-ASW3) VLAN'lar **elle oluşturulmadığı halde** görünmeli (VTP ile öğrenildi), ve erişim portları doğru VLAN'ın satırında olmalı:

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   IDARI                            active
20   AKADEMIK                         active
30   OGRENCI                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
...
998  KULLANILMAYAN                    active    Fa0/5, Fa0/6, ... Fa0/24
999  NATIVE                           active
```

> Trunk portları `show vlan brief` çıktısında **görünmez**. Bu normaldir; onlar `show interfaces trunk` ile görülür.

### 3) Trunk'lar

```
show interfaces trunk
```

Her trunk portu için kontrol: **Mode** `on`, **Encapsulation** `802.1q`, **Native vlan** `999`, izin verilen VLAN listesi doğru.

### 4) Kapatılan portlar

```
show interfaces status
```

Kullanılmayan portlar **disabled** görünmeli.

### 5) Yönetim ağı ve SSH — ilk uzaktan erişim 🎉

**ADMIN-PC → Desktop → Command Prompt:**

```
ping 172.16.4.164
ping 172.16.4.165
ping 172.16.4.166
ping 172.16.4.167
ping 172.16.4.168
```

Hepsi başarılı olmalı. ADMIN-PC'nin paketi BSV-ASW1 → DSW → diğer erişim switch'ine **VLAN 99 etiketiyle trunk'lardan** geçerek gidiyor.

Ardından SSH ile bir switch'e uzaktan bağlan:

```
ssh -l admin 172.16.4.166
```

Parola: `GaziAdmin26`. İstem `BSV-ASW3#` olarak gelirse, Adım 3'te kurulan SSH ve bu adımdaki yönetim VLAN'ı birlikte çalışıyor demektir.

**Gölbaşı ve Maltepe** (switch CLI'ından):

| Nereden | Komut | Beklenen |
|---|---|---|
| GLB-ASW1 | `ping 172.16.17.226` ve `ping 172.16.17.228` | ✅ |
| MLT-ASW1 | `ping 172.16.36.35` ve `ping 172.16.36.36` | ✅ |

> Farklı yerleşkeler arasında yönetim ping'i henüz çalışmaz; ağ geçitleri (Adım 6) ve OSPF (Adım 7) gerekir.

---

## Kontrol listesi

- [ ] 14 switch'te komutlar uygulandı ve kaydedildi
- [ ] 3 VTP server'da `show vtp status` doğru; client'lar VLAN'ları öğrendi
- [ ] `show vlan brief` çıktılarında portlar tablodaki VLAN'larda
- [ ] `show interfaces trunk`: native VLAN her yerde 999
- [ ] Kullanılmayan portlar disabled
- [ ] ADMIN-PC'den 5 Beşevler switch'ine ping ve SSH başarılı
- [ ] Gölbaşı ve Maltepe içi yönetim ping'leri başarılı
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 5 — EtherChannel ve Rapid-PVST+:** BSV-DSW1 ile BSV-DSW2 arasındaki iki kablo tek bir mantıksal bağlantıya (LACP) dönüştürülür; STP Rapid-PVST+'ya geçirilir ve kök köprüler (root bridge) yük dengelemesi yapacak şekilde seçilir; erişim portlarına PortFast ve BPDU Guard eklenir.
