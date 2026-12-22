# Adım 8 — Sunucular ve Merkezi DHCP

Bu adımda Beşevler veri merkezindeki sunuculara IP adresleri verilir ve servisleri kurulur. Ardından üç yerleşkedeki bütün PC'ler IP adreslerini **merkezdeki tek bir DHCP sunucusundan** otomatik alır.

Bu adımın büyük kısmı Packet Tracer'ın **grafik arayüzünde** (sunucu → *Services* sekmesi) yapılır. CLI'a yalnızca Syslog/NTP için girilir.

Dosyalar: [`komutlar/08-sunucular-ve-dhcp/`](../komutlar/08-sunucular-ve-dhcp/)
- `ortak-syslog-ntp.txt`: bütün ağ cihazlarına aynen yapıştırılacak komutlar
- `WEB-SRV-index.html`: web sunucusunun ana sayfası

---

## 8.1 Kavramlar

### Neden merkezi sunucular?
Her yerleşkeye ayrı sunucu koymak yerine bütün servisler **tek bir veri merkezinde** toplanır. Yönetim, yedekleme ve güvenlik tek noktadan yapılır. Uzak yerleşkeler bu servislere Adım 7'de kurulan OSPF omurgası üzerinden erişir.

### DHCP nasıl çalışır? (DORA)

| # | Mesaj | Yön | Tür |
|---|---|---|---|
| 1 | **D**iscover — "Bir DHCP sunucusu var mı?" | PC → herkes | Yayın (broadcast) |
| 2 | **O**ffer — "Sana 172.16.16.11'i önerebilirim" | Sunucu → PC | |
| 3 | **R**equest — "Bu adresi istiyorum" | PC → herkes | Yayın |
| 4 | **A**ck — "Tamam, adres senin" | Sunucu → PC | |

### Uzak yerleşkedeki PC sunucuya nasıl ulaşır? (DHCP relay)

PC'nin henüz IP adresi yoktur, bu yüzden *Discover* mesajını **yayın** olarak gönderir. Yayınlar router'ları geçemez. Adım 6'da ağ geçitlerine eklenen **`ip helper-address 172.16.4.132`** burada devreye girer:

```
GLB-OGRENCI-PC1 ──yayın──► GLB-R (G0/0/0.30, 172.16.16.1)
                              │  ip helper-address: yayını yakala,
                              │  içine "giaddr = 172.16.16.1" yaz,
                              ▼  tek hedefli paket olarak gönder
                  OSPF omurgası (seri hat → BSV-EDGE → DSW)
                              ▼
                     DHCP-SRV (172.16.4.132)
                       giaddr 172.16.16.1 → "GLB-OGRENCI havuzundan ver"
```

Sunucu, paketteki **giaddr** (relay agent adresi) alanına bakarak isteğin **hangi ağdan** geldiğini anlar ve doğru havuzdan adres verir. 13 havuzlu tek bir sunucu böylece 3 yerleşkeye hizmet eder.

### DNS
Kullanıcılar IP adresi ezberlemez. DNS, `www.gazi.local` gibi adları IP adreslerine çevirir. DHCP her PC'ye DNS sunucusunun adresini de (172.16.4.133) otomatik verir.

### Syslog ve NTP
- **Syslog:** Bütün ağ cihazları olay kayıtlarını (arayüz koptu, biri giriş yaptı…) **tek bir sunucuya** gönderir. Bir arızayı incelerken 18 cihaza tek tek bağlanmak gerekmez.
- **NTP:** Bütün cihazların saati aynı kaynaktan ayarlanır. Saatler aynı olmazsa farklı cihazlardaki kayıtlar karşılaştırılamaz.

---

## 8.2 Sunucuların IP ayarları

Her sunucu: **Desktop → IP Configuration → Static**

| Sunucu | IPv4 Address | Subnet Mask | Default Gateway | DNS Server |
|---|---|---|---|---|
| DHCP-SRV | 172.16.4.132 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |
| DNS-SRV | 172.16.4.133 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |
| WEB-SRV | 172.16.4.134 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |
| MAIL-SRV | 172.16.4.135 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |
| FTP-SRV | 172.16.4.136 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |
| SYSLOG-NTP | 172.16.4.137 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |
| AAA-SRV | 172.16.4.138 | 255.255.255.224 | 172.16.4.129 | 172.16.4.133 |

Ağ geçidi 172.16.4.129, VLAN 60'ın HSRP sanal adresidir (aktif: BSV-DSW2).

**Hemen test et:** ADMIN-PC'den `ping 172.16.4.132` … `ping 172.16.4.138`.

---

## 8.3 Servisler

### DHCP-SRV — 13 havuz

**Services → DHCP** → **Service: On**. Her satır için alanları doldurup **Add**'e bas.

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| BSV-IDARI | 172.16.4.1 | 172.16.4.133 | 172.16.4.11 | 255.255.255.128 | 116 |
| BSV-AKADEMIK | 172.16.2.1 | 172.16.4.133 | 172.16.2.11 | 255.255.255.0 | 244 |
| BSV-OGRENCI | 172.16.0.1 | 172.16.4.133 | 172.16.0.11 | 255.255.254.0 | 500 |
| BSV-MISAFIR | 172.16.3.1 | 172.16.4.133 | 172.16.3.11 | 255.255.255.0 | 244 |
| GLB-IDARI | 172.16.17.193 | 172.16.4.133 | 172.16.17.203 | 255.255.255.224 | 20 |
| GLB-AKADEMIK | 172.16.17.129 | 172.16.4.133 | 172.16.17.139 | 255.255.255.192 | 52 |
| GLB-OGRENCI | 172.16.16.1 | 172.16.4.133 | 172.16.16.11 | 255.255.255.0 | 244 |
| GLB-MISAFIR | 172.16.17.1 | 172.16.4.133 | 172.16.17.11 | 255.255.255.128 | 116 |
| MLT-IDARI | 172.16.36.1 | 172.16.4.133 | 172.16.36.11 | 255.255.255.224 | 20 |
| MLT-AKADEMIK | 172.16.35.1 | 172.16.4.133 | 172.16.35.11 | 255.255.255.128 | 116 |
| MLT-OGRENCI | 172.16.34.1 | 172.16.4.133 | 172.16.34.11 | 255.255.255.0 | 244 |
| MLT-LAB | 172.16.32.1 | 172.16.4.133 | 172.16.32.11 | 255.255.254.0 | 500 |
| MLT-MISAFIR | 172.16.35.129 | 172.16.4.133 | 172.16.35.139 | 255.255.255.128 | 116 |

- Her havuz ilk 10 adresi atlar (Adım 1, bölüm 1.5): ağ geçidi, HSRP ve yazıcılar için ayrılmıştır.
- *Maximum Number of Users*, başlangıç adresinden alt ağın son kullanılabilir adresine kadar olan adres sayısıdır. Sunucu bu sınırın dışına adres dağıtmaz.
- Listede baştan var olan **serverPool** silinemez. Ona dokunma: VLAN 60'ta DHCP istemcisi ve helper-address olmadığı için hiç kullanılmaz.

### DNS-SRV — `gazi.local` kayıtları

**Services → DNS** → **DNS Service: On**. Her kayıt için *Name*, *Type: A Record*, *Address* → **Add**.

| Name | Type | Address |
|---|---|---|
| www.gazi.local | A Record | 172.16.4.134 |
| mail.gazi.local | A Record | 172.16.4.135 |
| ftp.gazi.local | A Record | 172.16.4.136 |
| dns.gazi.local | A Record | 172.16.4.133 |
| syslog.gazi.local | A Record | 172.16.4.137 |
| www.internet.com | A Record | 203.0.113.10 |

> Son kayıt, Adım 9'da internetteki sunucuya **adla** erişmeyi test etmek içindir.

### WEB-SRV — `www.gazi.local`

**Services → HTTP**: HTTP ve HTTPS **On**. `index.html` satırında **(edit)** → içeriği tamamen sil → `WEB-SRV-index.html` dosyasının içeriğini yapıştır → **Save**.

### MAIL-SRV — `mail.gazi.local`

**Services → EMAIL**: SMTP Service **On**, POP3 Service **On**. **Domain Name:** `gazi.edu` → **Set**.

> **Neden `gazi.local` değil?** Packet Tracer'ın e-posta istemcisi `ogrenci1@gazi.local` adresini *"Invalid email address entered"* hatasıyla reddetti; adreste yazım hatası yoktu. `ogrenci1@gazi.edu` kabul edildi. Packet Tracer'ın adres doğrulaması `.local` uzantısını tanımıyor. Bu yüzden e-posta alan adı `gazi.edu` seçildi. Mail **sunucusunun adı** (`mail.gazi.local`) değişmedi: sunucu adı ile e-posta adreslerinin alan adı birbirinden bağımsızdır. Sunucudaki *Domain Name* ayarı yalnızca adreslerdeki `@` işaretinden sonraki kısımla eşleşmelidir.

Kullanıcılar (*User* / *Password* → **+**):

| Kullanıcı | Parola |
|---|---|
| ogrenci1 | Ogrenci26 |
| akademik1 | Akademik26 |

### FTP-SRV — `ftp.gazi.local`

**Services → FTP**: **On**. Yeni kullanıcı: *Username* `personel`, *Password* `Personel26`, izinlerin hepsi işaretli (Write, Read, Delete, Rename, List) → **Add**.

> **Güvenlik:** Listede varsayılan olarak bulunan **cisco / cisco** kullanıcısını seçip **Remove** ile sil. Herkesin bildiği varsayılan hesaplar gerçek ağlarda saldırganların denediği ilk şeydir.

### SYSLOG-NTP

**Services → SYSLOG**: **On**.
**Services → NTP**: **On** (Authentication kapalı kalabilir).

### AAA-SRV

Şimdilik yalnızca IP adresi verilir. RADIUS yapılandırması güvenlik adımında (**Adım 10**) yapılacak.

### Sunucu sertleştirme (önerilir)

Packet Tracer'da her sunucuda bazı servisler varsayılan olarak açık gelir. Her sunucuda **yalnızca kendi görevi olan servisi** açık bırak. Örneğin DHCP-SRV'de HTTP/HTTPS'yi kapat (Services → HTTP → Off). Gereksiz açık servis, gereksiz saldırı yüzeyi demektir.

---

## 8.4 Ağ cihazlarında Syslog ve NTP

`ortak-syslog-ntp.txt` bütün cihazlar için **aynıdır**. 17 Gazi cihazına (ISP hariç: 3 router, 3 L3 switch, 11 L2 switch) yapıştır:

| Komut | Ne yapar? |
|---|---|
| `service timestamps log datetime msec` | Her kayda tarih ve milisaniyeli saat ekler |
| `clock timezone TRT 3` | Saat dilimi: Türkiye (UTC+3) |
| `ntp server 172.16.4.137` | Saati SYSLOG-NTP sunucusundan al |
| `logging host 172.16.4.137` | Kayıtların bir kopyasını Syslog sunucusuna gönder |

> Zaman kısıtlıysa en azından **router'lara ve L3 switch'lere** (6 cihaz) uygula.

**Gözlem — kayıtların kaynak adresi:** Syslog sunucusunda cihazlar adlarıyla değil, kaydı gönderdikleri **çıkış arayüzünün IP'siyle** görünür. BSV-EDGE'in sunuculara iki eşit maliyetli yolu (DSW1 ve DSW2) olduğu için kayıtları bazen 172.16.255.13'ten, bazen 172.16.255.17'den gelir ve tek cihaz iki farklı cihaz gibi görünür. Gerçek IOS'ta bunun çözümü `logging source-interface Loopback0` komutudur: kayıtlar her zaman cihazın sabit loopback adresinden (172.16.254.x) çıkar. **Packet Tracer bu komutu desteklemediği için** projede uygulanamadı; gerçek bir ağda önerilir.

---

## 8.5 PC'leri DHCP'ye almak

**Her PC:** Desktop → IP Configuration → **DHCP** seçeneğini işaretle. Birkaç saniye içinde *"DHCP request successful"* mesajı görünmeli ve alanlar kendiliğinden dolmalıdır.

| Yerleşke | PC'ler |
|---|---|
| Beşevler | BSV-IDARI-PC1…3, BSV-AKADEMIK-PC1…3, BSV-OGRENCI-PC1…4 |
| Gölbaşı | GLB-IDARI-PC1, 2, GLB-AKADEMIK-PC1, 2, GLB-OGRENCI-PC1…3 |
| Maltepe | MLT-LAB-PC1…4, MLT-OGRENCI-PC1…3, MLT-AKADEMIK-PC1, 2, MLT-IDARI-PC1, 2 |

Adım 6'da geçici sabit IP verilen üç PC (BSV-OGRENCI-PC1, GLB-OGRENCI-PC1, MLT-LAB-PC1) de DHCP'ye alınır.

**Sabit IP'de kalanlar:**

| Cihaz | IP | Maske | Ağ geçidi | DNS |
|---|---|---|---|---|
| ADMIN-PC | 172.16.4.170 | 255.255.255.224 | 172.16.4.161 | 172.16.4.133 |
| BSV-IDARI-YAZICI | 172.16.4.10 | 255.255.255.128 | 172.16.4.1 | 172.16.4.133 |
| BSV-AKADEMIK-YAZICI | 172.16.2.10 | 255.255.255.0 | 172.16.2.1 | 172.16.4.133 |

> Yazıcılar sabit IP alır: kullanıcılar yazıcıya hep aynı adresten ulaşmalıdır. Adresler, DHCP havuzunun dışında bırakılan ilk 10 adresten seçildi.

Kablosuz cihazlar Adım 11'de bağlanacak.

---

## 8.6 Doğrulama

### 1) DHCP

Her yerleşkeden en az bir PC'de **Command Prompt → `ipconfig /all`**:

| PC | Beklenen IP | Ağ geçidi | DNS |
|---|---|---|---|
| BSV-OGRENCI-PC1 | 172.16.0.11+ | 172.16.0.1 | 172.16.4.133 |
| GLB-IDARI-PC1 | 172.16.17.203+ | 172.16.17.193 | 172.16.4.133 |
| MLT-LAB-PC1 | 172.16.32.11+ | 172.16.32.1 | 172.16.4.133 |

Gölbaşı ve Maltepe'deki PC'lerin, Beşevler'deki sunucudan **doğru havuzdan** adres alması DHCP relay'in çalıştığını kanıtlar.

### 2) DNS ve Web

Gölbaşı'ndaki bir PC'de:
- **Command Prompt:** `nslookup www.gazi.local` → 172.16.4.134
- **Desktop → Web Browser:** `http://www.gazi.local` → Gazi Üniversitesi sayfası açılmalı.

### 3) E-posta

İki PC'de **Desktop → Email → Configure Mail**:

| Alan | PC 1 (ör. MLT-OGRENCI-PC1) | PC 2 (ör. BSV-AKADEMIK-PC1) |
|---|---|---|
| Your Name | Ogrenci | Akademik |
| Email Address | ogrenci1@gazi.edu | akademik1@gazi.edu |
| Incoming / Outgoing Mail Server | mail.gazi.local | mail.gazi.local |
| User Name / Password | ogrenci1 / Ogrenci26 | akademik1 / Akademik26 |

PC 1'den `akademik1@gazi.edu` adresine bir e-posta gönder, PC 2'de **Receive** ile al.

### 4) FTP

Herhangi bir PC → Command Prompt:

```
ftp ftp.gazi.local
```

Kullanıcı `personel`, parola `Personel26`. Bağlanınca `dir` ile sunucudaki dosyaları listele, `quit` ile çık.

### 5) Syslog ve NTP

- Bir router'da arayüz kapatıp aç (örn. BSV-EDGE → `interface Loopback0` → `shutdown` → `no shutdown`).
- **SYSLOG-NTP → Services → SYSLOG**: Kayıtlar listede, hangi cihazdan geldikleriyle birlikte görünmeli.
- Herhangi bir cihazda `show ntp status` → *Clock is synchronized* (Packet Tracer'da eşitlenme birkaç dakika sürebilir).

---

## Kontrol listesi

- [ ] 7 sunucuya statik IP verildi, ADMIN-PC'den hepsine ping başarılı
- [ ] DHCP-SRV'de 13 havuz oluşturuldu
- [ ] DNS kayıtları, web sayfası, e-posta ve FTP kullanıcıları hazır
- [ ] Varsayılan FTP kullanıcısı (cisco) silindi
- [ ] Syslog/NTP komutları ağ cihazlarına uygulandı
- [ ] 28 PC DHCP'den doğru havuzdan IP aldı; yazıcılar sabit IP'de
- [ ] Gölbaşı'ndan `http://www.gazi.local` açılıyor
- [ ] E-posta gönderme/alma ve FTP girişi başarılı
- [ ] Syslog sunucusunda kayıtlar görünüyor
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 9 — NAT/PAT ve internet çıkışı:** BSV-EDGE'de PAT yapılandırılır. Bütün kampüs tek bir public adresle (198.51.100.2) internete çıkar ve `http://www.internet.com` açılır.
