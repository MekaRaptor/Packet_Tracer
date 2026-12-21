# Adım 3 — Temel Cihaz Yapılandırması

Bu adımda 18 IOS cihazına (4 router, 3 Katman 3 switch, 11 Katman 2 switch) **kimlik, güvenlik ve uzaktan erişim** ayarları yapılır. Router'ların ve Katman 3 switch'lerin **noktadan noktaya bağlantılarına IP adresleri** verilir ve arayüzleri açılır. Bu adımın sonunda kırmızı ışıklar yeşile döner ve komşu cihazlar birbirine ping atabilir.

Her cihazın komutları [`komutlar/03-temel-yapilandirma/`](../komutlar/03-temel-yapilandirma/) klasöründe ayrı bir dosya olarak bulunur.

---

## 3.1 CLI modları — önce bunu öğren

Cisco IOS'ta komutlar **moda göre** çalışır. Komut satırının sonundaki işaret hangi modda olduğunu gösterir:

| Mod | İşaret | Girmek için | Ne yapılır? |
|---|---|---|---|
| Kullanıcı (User EXEC) | `Router>` | Cihaza ilk bağlanınca | Sadece bakma (`ping`, sınırlı `show`) |
| Ayrıcalıklı (Privileged EXEC) | `Router#` | `enable` | Bütün `show` komutları, kaydetme, yeniden başlatma |
| Genel yapılandırma | `Router(config)#` | `configure terminal` | Cihazın geneline ait ayarlar |
| Arayüz yapılandırma | `Router(config-if)#` | `interface G0/0/0` | O porta ait ayarlar |
| Hat yapılandırma | `Router(config-line)#` | `line console 0` | Konsol / uzaktan erişim hatları |

- `exit` bir üst moda çıkar. `end` (veya **Ctrl+Z**) doğrudan `#` moduna döner.
- **Tab** komutu tamamlar (`conf` + Tab → `configure`). **?** o noktada yazılabilecek komutları listeler.
- Komutlar kısaltılabilir: `conf t` = `configure terminal`, `int g0/0/0` = `interface GigabitEthernet0/0/0`, `sh ip int br` = `show ip interface brief`.

---

## 3.2 Komutlar ne işe yarıyor?

### Bütün cihazlarda ortak

| Komut | Ne yapar? | Neden? |
|---|---|---|
| `hostname BSV-EDGE` | Cihaza ad verir | Komut satırında hangi cihazda olduğunu görürsün; SSH anahtarı için de gerekir |
| `no ip domain-lookup` | Yanlış yazılan komutun DNS'te aranmasını kapatır | Kapatılmazsa her yazım hatasında cihaz ~30 sn donar |
| `ip domain-name gazi.local` | Alan adı tanımlar | SSH anahtarı üretmek için **hostname + domain-name** şarttır |
| `service password-encryption` | Düz metin parolaları yapılandırmada şifreli gösterir | `show run` çıktısına bakan biri parolaları okuyamaz |
| `enable secret GaziEnable26` | `#` moduna geçiş parolası | `secret` güçlü özetleme (hash) kullanır; eski `enable password`'dan güvenlidir |
| `username admin privilege 15 secret GaziAdmin26` | Yerel kullanıcı hesabı | Konsol ve SSH girişi kullanıcı adı + parola ile yapılır |
| `banner motd # ... #` | Giriş uyarı mesajı | Yasal uyarı: yetkisiz erişimin yasak olduğu bildirilir |
| `line console 0` → `login local` | Konsol girişinde kullanıcı adı/parola sorar | Fiziksel erişimi olan herkes cihaza giremesin |
| `exec-timeout 10 0` | 10 dk işlem olmazsa oturumu kapatır | Açık unutulan oturumlar kötüye kullanılamasın |
| `logging synchronous` | Sistem mesajlarının yazdığın komutu bölmesini engeller | Konfor ayarı |
| `line vty 0 4` / `0 15` → `transport input ssh` | Uzaktan erişimde **yalnızca SSH**'a izin verir | Telnet parolaları ağda düz metin gider; SSH şifreler |
| `crypto key generate rsa general-keys modulus 1024` | SSH için RSA anahtar çifti üretir | Anahtar olmadan SSH çalışmaz |
| `ip ssh version 2` | Yalnızca SSH sürüm 2'yi kabul eder | SSHv1'in bilinen açıkları var |
| `copy running-config startup-config` | Ayarları kalıcı belleğe kaydeder | Kaydedilmezse cihaz yeniden başlayınca her şey silinir |

### Sadece router'larda

| Komut | Ne yapar? |
|---|---|
| `security passwords min-length 8` | 8 karakterden kısa parola kabul edilmez |
| `login block-for 120 attempts 3 within 60` | 60 saniyede 3 hatalı girişte, girişleri 120 saniye kilitler (kaba kuvvet saldırısına karşı) |
| `interface Loopback0` | Hiç kapanmayan sanal arayüz. OSPF router-ID'si olarak kullanılacak (Adım 7) |
| `clock rate 128000` | Seri hattın **DCE** ucunda saat hızını belirler. DCE ucunda olmazsa hat çalışmaz |

### Sadece Katman 3 switch'lerde (3650)

| Komut | Ne yapar? |
|---|---|
| `no switchport` | Portu switch portu olmaktan çıkarıp **router portu** yapar. Ancak bundan sonra IP adresi verilebilir |

---

## 3.3 Uygulama yöntemi

1. **İlk cihazı (BSV-EDGE) elle yaz.** Her komutu yazarken yukarıdaki tablodan ne yaptığını oku. Böylece sunumda her satırı açıklayabilirsin.
2. **Diğer cihazlarda kopyala-yapıştır kullan:**
   - Cihaza tıkla → **CLI** sekmesi → istem gelene kadar **Enter**'a bas (`Switch>` / `Router>`).
   - Cihazın `.txt` dosyasını aç, **tamamını** kopyala.
   - CLI penceresine sağ tıkla → **Paste** (veya Ctrl+V).
   - Sonda `Destination filename [startup-config]?` sorusu gelirse **Enter**'a bas.
3. **Router'larda ilk açılış sorusu:** CLI'da *"Would you like to enter the initial configuration dialog? [yes/no]"* gelirse **`no`** yaz.
4. **Uyarılar:** Parola veya `login block-for` için bir uyarı görürsen komutların çoğu yine uygulanır. Sonunda `show running-config` ile kontrol et.

### Önerilen sıra

| Sıra | Cihazlar | Neden bu sıra? |
|---|---|---|
| 1 | ISP | En basiti; internet tarafı hazır olsun |
| 2 | BSV-EDGE | Merkez router; WAN'ların DCE ucu burada |
| 3 | GLB-R, MLT-R | WAN'ların diğer uçları |
| 4 | BSV-DSW1, BSV-DSW2, MLT-MLS | Router'a giden routed portlar |
| 5 | 11 adet 2960 | Sadece temel ayarlar (IP yönetimi Adım 4'te) |

### INTERNET-SRV (elle, GUI'den)

INTERNET-SRV'ye tıkla → **Desktop → IP Configuration** → **Static**:

| Alan | Değer |
|---|---|
| IPv4 Address | 203.0.113.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 203.0.113.1 |

---

## 3.4 Bu adımda verilen IP adresleri

| Cihaz | Arayüz | IP / Maske | Karşı uç |
|---|---|---|---|
| ISP | G0/0/0 | 198.51.100.1/30 | BSV-EDGE |
| ISP | G0/0/1 | 203.0.113.1/24 | INTERNET-SRV (.10) |
| BSV-EDGE | G0/0/0 | 198.51.100.2/30 | ISP |
| BSV-EDGE | G0/0/1 | 172.16.255.13/30 | BSV-DSW1 (.14) |
| BSV-EDGE | G0/0/2 | 172.16.255.17/30 | BSV-DSW2 (.18) |
| BSV-EDGE | S0/1/0 (DCE) | 172.16.255.1/30 | GLB-R (.2) |
| BSV-EDGE | S0/1/1 (DCE) | 172.16.255.5/30 | MLT-R (.6) |
| GLB-R | S0/1/1 (DCE) | 172.16.255.9/30 | MLT-R (.10) |
| MLT-R | G0/0/0 | 172.16.255.21/30 | MLT-MLS (.22) |
| Bütün router ve L3 switch'ler | Loopback0 | 172.16.254.1 – .6 /32 | — |

GLB-R'nin G0/0/0 portu açılır ama IP almaz; Adım 6'da VLAN alt arayüzlerine bölünecek.

---

## 3.5 Doğrulama

### 1) Arayüzlerin durumu

Her router'da ve L3 switch'te:

```
show ip interface brief
```

Kullanılan arayüzlerde iki sütun da **up/up** olmalı:

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   198.51.100.2    YES manual up                    up
Serial0/1/0            172.16.255.1    YES manual up                    up
...
```

| Status / Protocol | Anlamı | Ne yapmalı? |
|---|---|---|
| up / up | Çalışıyor | — |
| administratively down / down | `no shutdown` unutulmuş | Arayüze girip `no shutdown` |
| up / down | Fiziksel bağlantı var ama protokol yok | Seri hatta: DCE ucunda `clock rate` eksik |
| down / down | Kablo yok veya karşı uç kapalı | Kabloyu ve karşı cihazı kontrol et |

### 2) DCE kontrolü (seri hatlar)

```
show controllers Serial0/1/0
```

BSV-EDGE'de çıktıda **DCE** ve saat hızı görünmeli.

### 3) Komşulara ping

| Nereden | Komut | Beklenen |
|---|---|---|
| BSV-EDGE | `ping 198.51.100.1` | ISP ✅ |
| BSV-EDGE | `ping 172.16.255.2` | GLB-R ✅ |
| BSV-EDGE | `ping 172.16.255.6` | MLT-R ✅ |
| BSV-EDGE | `ping 172.16.255.14` | BSV-DSW1 ✅ |
| BSV-EDGE | `ping 172.16.255.18` | BSV-DSW2 ✅ |
| GLB-R | `ping 172.16.255.10` | MLT-R (yedek hat) ✅ |
| MLT-R | `ping 172.16.255.22` | MLT-MLS ✅ |
| ISP | `ping 203.0.113.10` | INTERNET-SRV ✅ |

> **İlk ping'de `.!!!!` görmek normaldir.** İlk paket, karşı tarafın MAC adresi ARP ile öğrenilirken düşer.

> **BSV-EDGE'den INTERNET-SRV'ye ping atılamaz. Bu da normal.** Bu adımda sadece doğrudan bağlı komşular birbirini görür. Uzak ağlara erişim yönlendirme (Adım 7) ve NAT (Adım 9) ile gelecek.

### 4) Güvenlik kontrolü

- CLI penceresini kapatıp tekrar aç. Banner görünmeli, **kullanıcı adı ve parola** sorulmalı.
- `enable` yazınca **enable secret** sorulmalı.
- `show running-config` çıktısında parolalar şifreli (`secret 5 ...` / `password 7 ...`) görünmeli.
- SSH'yi switch'lere yönetim IP'si verince Adım 4'te, router'lara yönlendirme kurulunca Adım 7'de test edeceğiz.

---

## 3.6 Laboratuvar parolaları

| Amaç | Kullanıcı | Parola |
|---|---|---|
| Konsol / SSH girişi | `admin` | `GaziAdmin26` |
| enable (Gazi cihazları) | — | `GaziEnable26` |
| enable (ISP) | — | `IspEnable26` |

> Bu parolalar yalnızca bu eğitim projesi içindir ve depoda açıkça paylaşılmıştır. Gerçek bir ağda parolalar asla bir depoda tutulmaz.

---

## Kontrol listesi

- [ ] 18 cihazın hostname'i Display Name ile aynı
- [ ] Bütün router ve L3 switch'lerde `show ip interface brief` → kullanılan arayüzler up/up
- [ ] Bölüm 3.5'teki 8 ping başarılı
- [ ] Konsolda banner ve kullanıcı adı/parola soruluyor
- [ ] Bütün cihazlarda `copy running-config startup-config` yapıldı
- [ ] Packet Tracer dosyası kaydedildi (Ctrl+S)

---

## Sonraki adım

**Adım 4 — VLAN'lar ve trunk'lar:** Bütün switch'lerde VLAN'lar oluşturulur, erişim portları VLAN'lara atanır, switch'ler arası bağlantılar trunk yapılır, native VLAN 999'a taşınır, kullanılmayan portlar kapatılır ve switch'lere yönetim IP'si verilir.
