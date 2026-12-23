# Adım 11 — Kablosuz Ağlar

Her yerleşkede bir **misafir kablosuz ağı** kurulur. Erişim noktalarına **WPA2** güvenliği verilir, laptop ve telefonlar bağlanır ve Adım 10'da yazılan **MISAFIR-KISITLA** ACL'i gerçek misafir cihazlarıyla test edilir.

Bu adım tamamen Packet Tracer'ın **grafik arayüzünde** yapılır; CLI komutu yoktur.

---

## 11.1 Kavramlar

### Erişim noktası (AP) ne yapar?
Kablosuz cihazları kablolu ağa bağlayan bir **köprüdür**. Projedeki AP'ler (AccessPoint-PT) Katman 2 cihazıdır: kendi IP adresleri yoktur, bağlı oldukları switch portunun VLAN'ına (50 — MISAFIR) köprü kurarlar. Kablosuz cihazlar IP adreslerini **o VLAN'ın DHCP havuzundan** alır.

```
Laptop ))) AP ─── erişim switch'i (access port, VLAN 50) ─── ağ geçidi (Vlan50 + MISAFIR-KISITLA ACL)
```

### SSID
Kablosuz ağın **adı**. Her yerleşkeye ayrı bir SSID verilir:

| Yerleşke | AP | SSID | Kanal |
|---|---|---|---|
| Beşevler | BSV-AP | `GAZI-MISAFIR-BSV` | 1 |
| Gölbaşı | GLB-AP | `GAZI-MISAFIR-GLB` | 6 |
| Maltepe | MLT-AP | `GAZI-MISAFIR-MLT` | 10 * |

**Neden ayrı SSID'ler?** Packet Tracer'da bütün cihazlar fiziksel olarak aynı yerde kabul edilir. SSID'ler aynı olsaydı Beşevler'deki bir laptop Gölbaşı'ndaki AP'ye bağlanıp Gölbaşı'nın havuzundan adres alabilirdi. Gerçek bir kampüste ise yerleşkeler kilometrelerce uzakta olduğu için aynı SSID kullanılabilir.

### Kanallar: 1, 6, 11
2,4 GHz bandında birbiriyle **çakışmayan** yalnızca üç kanal vardır: 1, 6 ve 11. Komşu AP'ler bu kanallara dağıtılırsa birbirlerinin sinyalini bozmaz. Yerleşkeler birbirinden uzak olduğu için burada gerekli değil; ancak iyi bir alışkanlık ve sunumda anlatılabilecek bir tasarım ilkesidir.

\* Packet Tracer'daki AccessPoint-PT'nin kanal listesi 10'da bitiyor; bu yüzden Maltepe'de 11 yerine **10** kullanıldı. Kanal 10, kanal 6 ile kısmen çakışır; ama yerleşkeler kilometrelerce uzakta olduğu için pratikte bir etkisi yoktur.

### Kablosuz güvenlik

| Yöntem | Durum |
|---|---|
| Açık (şifresiz) | Trafik herkes tarafından dinlenebilir |
| WEP | Dakikalar içinde kırılabilir, **kullanılmamalı** |
| WPA (TKIP) | Eski, zayıf |
| **WPA2-PSK (AES)** | Ortak bir parola (pre-shared key) ile güçlü şifreleme. **Projede kullanılan** |
| WPA2/WPA3-Enterprise (802.1X) | Her kullanıcı kendi kullanıcı adı/parolasıyla, bir **RADIUS** sunucusu üzerinden doğrulanır. Kurum personeli için doğru seçim |

> Misafir ağında herkesin bildiği tek bir parola (PSK) yeterlidir. Personel için kurumsal bir kablosuz ağ kurulsaydı, Adım 10'daki AAA-SRV ile **WPA2-Enterprise** kullanılırdı.

### Misafir ağı neden ayrı?
Misafirlerin cihazları kurumun kontrolünde değildir: virüslü olabilir, kötü niyetli olabilir. Bu yüzden ayrı bir VLAN'da (50) tutulurlar ve ACL ile yalnızca **internete**, **DNS'e** ve **kurumun web sitesine** erişebilirler (Adım 10, Bölüm 1).

---

## 11.2 Erişim noktalarının yapılandırılması

Her AP: **Config → INTERFACE → Port 1** (kablosuz arayüz)

| Alan | BSV-AP | GLB-AP | MLT-AP |
|---|---|---|---|
| Port Status | On | On | On |
| SSID | `GAZI-MISAFIR-BSV` | `GAZI-MISAFIR-GLB` | `GAZI-MISAFIR-MLT` |
| 2.4 GHz Channel | 1 | 6 | 10 |
| Authentication | **WPA2-PSK** | WPA2-PSK | WPA2-PSK |
| PSK Pass Phrase | `GaziMisafir26` | `GaziMisafir26` | `GaziMisafir26` |
| Encryption Type | **AES** | AES | AES |

---

## 11.3 Kablosuz cihazlar

### Laptop'lara kablosuz kart takmak

Laptop-PT varsayılan olarak kablolu ağ kartıyla gelir. Her laptop için:

1. **Physical** sekmesi → laptop'un **güç düğmesine** basıp kapat.
2. Laptop'un yanındaki mevcut kartı (**PT-LAPTOP-NM-1CFE**) sürükleyip soldaki **MODULES** listesine bırak (kart çıkar).
3. Listeden **WPC300N**'yi seçip boşalan yuvaya sürükle.
4. Güç düğmesine basıp aç.

Akıllı telefonlarda (Smartphone-PT) kablosuz kart hazır gelir; bu adım gerekmez.

### Cihazları bağlamak

Her cihaz: **Config → INTERFACE → Wireless0**

| Alan | Değer |
|---|---|
| SSID | Cihazın yerleşkesindeki SSID |
| Authentication | WPA2-PSK |
| PSK Pass Phrase | `GaziMisafir26` |
| Encryption Type | AES |
| IP Configuration | **DHCP** |

Bağlantı kurulunca topolojide cihaz ile AP arasında **kablosuz bağlantı çizgileri** (dalgalı çizgi) belirir.

| Yerleşke | Cihazlar | SSID | Beklenen IP aralığı |
|---|---|---|---|
| Beşevler | BSV-MISAFIR-LAPTOP1, BSV-MISAFIR-LAPTOP2, BSV-MISAFIR-TEL | GAZI-MISAFIR-BSV | 172.16.3.11 – .254 |
| Gölbaşı | GLB-MISAFIR-LAPTOP1, GLB-MISAFIR-TEL | GAZI-MISAFIR-GLB | 172.16.17.11 – .126 |
| Maltepe | MLT-MISAFIR-LAPTOP1, MLT-MISAFIR-TEL | GAZI-MISAFIR-MLT | 172.16.35.139 – .254 |

---

## 11.4 Doğrulama

### 1) Bağlantı ve IP

Her kablosuz cihazda **Desktop → Command Prompt → `ipconfig`**: IP adresi o yerleşkenin MISAFIR havuzundan, ağ geçidi .1 (Beşevler: 172.16.3.1, Gölbaşı: 172.16.17.1, Maltepe: 172.16.35.129) olmalı.

### 2) Misafir ACL'i — izin verilenler ✅

Bir misafir cihazından (örn. BSV-MISAFIR-LAPTOP1):

| Test | Beklenen | Hangi ACL kuralı? |
|---|---|---|
| Web Browser → `http://www.internet.com` | ✅ Açılır | `permit ip any any` (internet) |
| Web Browser → `http://www.gazi.local` | ✅ Açılır | `permit tcp any host 172.16.4.134 eq www` |
| `nslookup www.gazi.local` | ✅ 172.16.4.134 | `permit udp any host 172.16.4.133 eq domain` |
| IP alabilmesi (DHCP) | ✅ | `permit udp any any eq bootps` |

### 3) Misafir ACL'i — engellenenler ❌

| Test | Beklenen | Neden? |
|---|---|---|
| `ping 172.16.4.12` (idari PC) | ❌ *Destination host unreachable* | Kurum içi ağlar yasak |
| `ping 172.16.0.11` civarı (öğrenci PC'si) | ❌ | 〃 |
| `ping 172.16.4.133` (DNS sunucusu) | ❌ | DNS sunucusuna **yalnızca DNS sorgusu** (UDP 53) serbest; ping (ICMP) değil |
| `ftp ftp.gazi.local` | ❌ Bağlanamaz | FTP sunucusu kurum içinde; yalnızca web sitesine izin var |

> **En ilginç test:** Aynı DNS sunucusuna `nslookup` çalışırken `ping` çalışmaz. Extended ACL'in **protokol ve port** düzeyinde filtreleme yaptığının kanıtıdır.

### 4) ACL sayaçları

BSV-DSW1'de (VLAN 50'nin aktif ağ geçidi):

```
show access-lists MISAFIR-KISITLA
```

Testlerden sonra kuralların yanındaki `(n match(es))` sayaçları artmış olmalı, özellikle `deny ip any 172.16.0.0 0.0.255.255` satırı.

---

## 11.5 Karşılaşılan sorun ve çözümü

**Belirti:** Beşevler ve Maltepe'deki misafir cihazları IP aldı; Gölbaşı'ndaki laptop ve telefon **0.0.0.0**'da kaldı.

**Teşhis:**

| Kontrol | Bulgu |
|---|---|
| Laptop ve GLB-AP ayarları (SSID, WPA2-PSK, anahtar, AES) | Birebir aynı ✅ |
| Topolojide kablosuz bağlantı çizgisi | Var → cihazlar AP'ye **bağlanmış**; sorun DHCP'de |
| GLB-R → `show access-lists MISAFIR-KISITLA` | `permit udp any any eq bootps` sayacı her denemede artıyor → istekler **router'a ulaşıyor** |
| GLB-R → G0/0/0.50 yapılandırması | `ip helper-address 172.16.4.132` yerinde ✅ |
| ACL geçici olarak kaldırıldı | İki cihaz da **hemen IP aldı** → sorun ACL ile DHCP relay'in etkileşiminde |

Gölbaşı, misafir ACL'inin bir **router alt arayüzüne** uygulandığı tek yerleşkedir (Beşevler ve Maltepe'de L3 switch SVI'larına uygulanmıştı).

**Çözüm:** ACL alt arayüzden kaldırılıp yeniden uygulandı. Ek önlem olarak DHCP istemci portu için bir kural eklendi:

```
ip access-list extended MISAFIR-KISITLA
 15 permit udp any any eq bootpc
interface GigabitEthernet0/0/0.50
 ip access-group MISAFIR-KISITLA in
```

ACL yeniden uygulandıktan sonra cihazlar IP adreslerini bırakıp (Static) yeniden istediklerinde (DHCP) adres aldılar. Eklenen 15 numaralı kuralın eşleşme sayacı sıfır kaldı; yani sorunu çözen kural değil, ACL'in **yeniden uygulanması** oldu. Packet Tracer'da ACL ile relay'in durumu takılı kalmıştı. Kural zararsız olduğu için yerinde bırakıldı.

**Çıkarılan ders:** Bir değişikliğin sorunu çözdüğünü varsaymadan önce sayaçlarla doğrulamak gerekir. Burada eklenen kural "işe yaramış gibi" görünse de sayaçlar gerçek nedenin başka olduğunu gösterdi.

---

## Kontrol listesi

- [ ] 3 AP'ye SSID, kanal ve WPA2-PSK/AES verildi
- [ ] Laptop'lara WPC300N takıldı
- [ ] 7 kablosuz cihaz bağlandı ve kendi yerleşkesinin MISAFIR havuzundan IP aldı
- [ ] Misafir: internet, kurum web sitesi ve DNS ✅
- [ ] Misafir: idari/öğrenci PC'leri, DNS sunucusuna ping ve FTP ❌
- [ ] `show access-lists` sayaçları arttı
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 12 — Testler ve sonuç raporu:** Bütün testler tek bir tabloda toplanır, cihazların son yapılandırmaları dışa aktarılır, README son hâline getirilir.
