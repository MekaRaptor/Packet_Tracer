# Adım 10 — Güvenlik

Ağ tamamen çalışıyor. Ama şu an **herkes her yere** erişebiliyor: misafir Wi-Fi kullanıcısı idari bilgisayarlara, öğrenci switch'lere, bir duvar prizine takılan yabancı bir cihaz ağa bağlanabiliyor. Bu adımda dört katmanlı bir güvenlik yapısı kurulur:

| # | Bölüm | Neyi önler? | Cihazlar |
|---|---|---|---|
| 1 | **ACL'ler** | Misafirlerin kurum ağlarına, öğrencilerin idari/yönetim ağlarına erişmesini | BSV-DSW1/2, GLB-R, MLT-MLS |
| 2 | **Yönetim erişimi kısıtlama** | ADMIN-PC dışındaki cihazlardan SSH ile ağ cihazlarına bağlanılmasını | 17 cihaz |
| 3 | **Port security + DHCP snooping** | İzinsiz cihaz takılmasını, sahte DHCP sunucusunu | 10 erişim switch'i |
| 4 | **AAA (RADIUS)** | Her cihazda ayrı yerel parola tutulmasını; merkezi kimlik doğrulama | AAA-SRV + BSV-DSW1 (Packet Tracer sınırlamaları belgelendi) |

Komutlar: [`komutlar/10-guvenlik/`](../komutlar/10-guvenlik/) — dört alt klasör, bölüm sırasıyla.

> Bölümleri **sırayla** uygula ve **her bölümden sonra test et**. Bir sorun çıkarsa hangi bölümün neden olduğu hemen anlaşılır.

---

## Bölüm 1 — ACL'ler (Erişim Kontrol Listeleri)

### Kavramlar

**ACL**, bir arayüzden geçen paketleri kurallara göre **izin verir** (`permit`) veya **reddeder** (`deny`).

| | Standard ACL | Extended ACL |
|---|---|---|
| Neye bakar? | Yalnızca **kaynak** IP | Kaynak + **hedef** IP, **protokol**, **port** |
| Nereye uygulanır? | Hedefe yakın | **Kaynağa yakın** (gereksiz trafik ağda dolaşmasın) |
| Projede | Yönetim erişimi (Bölüm 2) | Misafir ve öğrenci kısıtlamaları |

**Çalışma kuralları:**
1. Kurallar **yukarıdan aşağıya** okunur; **ilk eşleşen** kural uygulanır, gerisine bakılmaz.
2. Her ACL'in sonunda görünmez bir **`deny any`** vardır. Hiçbir kurala uymayan paket reddedilir.
3. Bu yüzden **özel kurallar önce, genel kurallar sonra** yazılır.
4. **Wildcard maske:** Alt ağ maskesinin tersi. /25 → `0.0.0.127`, /27 → `0.0.0.31`.

### ACL 1 — MISAFIR-KISITLA (VLAN 50'ye gelen trafik)

Misafirler **internete** çıkabilir, **kurumun web sitesine** girebilir; kurum içindeki başka hiçbir yere erişemez.

| Sıra | Kural | Neden? |
|---|---|---|
| 1 | `permit udp any any eq bootps` | DHCP ile IP alabilsinler (DHCP isteği UDP 67'ye gider) |
| 2 | `permit udp any host 172.16.4.133 eq domain` | DNS ile ad çözebilsinler (UDP 53) |
| 3 | `permit tcp any host 172.16.4.134 eq www` | Kurumun web sitesine girebilsinler (TCP 80) |
| 4 | `deny ip any 172.16.0.0 0.0.255.255` | **Kurum içi diğer bütün ağlar yasak** |
| 5 | `permit ip any any` | Geri kalan her şey (internet) serbest |

Sıralama kritik: 4. kural 1–3'ten önce yazılsaydı DNS ve web istekleri de reddedilirdi.

### ACL 2 — OGRENCI-KISITLA (VLAN 30 ve 40'a gelen trafik)

Öğrenciler ve laboratuvarlar her yere erişebilir; **idari ağlara** ve **yönetim ağlarına** (switch'ler, ADMIN-PC) erişemez.

| Kural | Hedef |
|---|---|
| `deny ip any 172.16.4.0 0.0.0.127` | Beşevler İDARİ |
| `deny ip any 172.16.17.192 0.0.0.31` | Gölbaşı İDARİ |
| `deny ip any 172.16.36.0 0.0.0.31` | Maltepe İDARİ |
| `deny ip any 172.16.4.160 0.0.0.31` | Beşevler YÖNETİM |
| `deny ip any 172.16.17.224 0.0.0.15` | Gölbaşı YÖNETİM |
| `deny ip any 172.16.36.32 0.0.0.15` | Maltepe YÖNETİM |
| `permit ip any any` | Geri kalan her şey |

### Nereye uygulanıyor?

ACL'ler **kaynağa en yakın** noktaya, yani ilgili VLAN'ın ağ geçidine, **gelen yönde** (`in`) uygulanır. Yasak trafik daha ağa girmeden durdurulur.

| Cihaz | Arayüz | ACL |
|---|---|---|
| BSV-DSW1, BSV-DSW2 | Vlan50 / Vlan30 | MISAFIR-KISITLA / OGRENCI-KISITLA |
| GLB-R | G0/0/0.50 / G0/0/0.30 | MISAFIR-KISITLA / OGRENCI-KISITLA |
| MLT-MLS | Vlan50 / Vlan30, Vlan40 | MISAFIR-KISITLA / OGRENCI-KISITLA |

> Beşevler'de ACL **iki DSW'ye de** uygulanır. HSRP'de hangisi aktif ağ geçidi olursa olsun (arıza durumunda dahil) kural geçerli kalır.

### Önemli bir ayrıntı: ACL'ler durumsuzdur (stateless)

OGRENCI-KISITLA yalnızca öğrenci VLAN'ından **çıkan** paketlere bakar. Bir idari PC öğrenci PC'sine ping atarsa istek gider, ama öğrencinin **cevabı** idari ağa yönelik olduğu için reddedilir. Yani bu kural iki yönlü iletişimi de engeller. Gerçek ağlarda "içeriden başlatılan bağlantının cevabına izin ver" davranışı için durum takipli güvenlik duvarları (stateful firewall) kullanılır.

### Uygulama ve test

`1-acl/` klasöründeki 4 dosyayı ilgili cihazlara yapıştır.

| Nereden | Komut | Beklenen |
|---|---|---|
| BSV-OGRENCI-PC1 | `ping 172.16.4.12` (BSV-IDARI-PC1) | ❌ *Destination host unreachable* (DSW'den) |
| BSV-OGRENCI-PC1 | `ping 172.16.4.170` (ADMIN-PC) | ❌ |
| BSV-OGRENCI-PC1 | `ping 172.16.2.10` (Akademik yazıcı) | ✅ |
| BSV-OGRENCI-PC1 | Web Browser → `http://www.gazi.local` | ✅ |
| BSV-OGRENCI-PC1 | Web Browser → `http://www.internet.com` | ✅ |
| MLT-LAB-PC1 | `ping 172.16.36.11` civarı (MLT-IDARI PC'si) | ❌ |
| BSV-DSW1 | `show access-lists` | Kuralların yanında eşleşme sayaçları (`(n match(es))`) |

> **MISAFIR-KISITLA** Adım 11'de kablosuz misafir cihazlarıyla test edilecek; şu an VLAN 50'de yalnızca erişim noktaları var.

---

## Bölüm 2 — Yönetim erişimini kısıtlama

### Kavram

Adım 3'te SSH'yi açtık; şu an kullanıcı adı ve parolayı bilen **her cihazdan** ağ cihazlarına bağlanılabilir. **VTY ACL** ile uzaktan erişim yalnızca **ADMIN-PC**'ye (172.16.4.170) açılır. Parola çalınsa bile saldırgan ADMIN-PC dışındaki bir cihazdan giriş yapamaz (*derinlemesine savunma*).

```
ip access-list standard YONETIM-ERISIM
 permit host 172.16.4.170
line vty 0 15
 access-class YONETIM-ERISIM in      ← "ip access-group" değil, "access-class"
```

### Uygulama

| Dosya | Cihazlar |
|---|---|
| `2-yonetim-erisimi/router-icin.txt` | BSV-EDGE, GLB-R, MLT-R (VTY 0–4) |
| `2-yonetim-erisimi/switch-icin.txt` | 14 switch (VTY 0–15) |

### Test

| Nereden | Komut | Beklenen |
|---|---|---|
| ADMIN-PC | `ssh -l admin 172.16.4.166` | ✅ Bağlanır |
| BSV-AKADEMIK-PC1 | `ssh -l admin 172.16.4.166` | ❌ *Connection refused* — parola bile sorulmaz |

---

## Bölüm 3 — Port security ve DHCP snooping

### Port security

Bir erişim portuna **yalnızca izin verilen MAC adresli** cihazın bağlanmasını sağlar.

| Komut | Ne yapar? |
|---|---|
| `switchport port-security` | Özelliği açar |
| `maximum 1` | Porta en fazla 1 MAC adresi |
| `mac-address sticky` | Porttaki mevcut cihazın MAC'ini **otomatik öğrenip** yapılandırmaya yazar |
| `violation shutdown` | Başka bir MAC görülürse portu **kapatır** (err-disabled) |

**Uygulanmayan portlar:** Erişim noktalarına bağlı portlar (BSV-ASW4 Fa0/1, GLB-ASW2 Fa0/24, MLT-ASW3 Fa0/24). Bir AP'nin arkasında **çok sayıda** kablosuz cihaz bulunur; `maximum 1` bu portları kapatırdı.

### DHCP snooping

Biri ağa kendi DHCP sunucusunu (veya DHCP açık bir ev modemini) takarsa, PC'lere **sahte ağ geçidi** dağıtıp bütün trafiği kendi üzerinden geçirebilir (*ortadaki adam* saldırısı). DHCP snooping, DHCP **cevaplarının** yalnızca **güvenilir** (trusted) portlardan gelmesine izin verir.

| Port türü | Ayar | Neden? |
|---|---|---|
| Uplink'ler (Gi0/1, Gi0/2) | `ip dhcp snooping trust` | Gerçek DHCP cevapları ağ geçidi (relay) üzerinden bu portlardan gelir |
| Kullanıcı portları | Güvenilmez (varsayılan) + `limit rate 10` | Buradan DHCP **cevabı** gelirse atılır; saniyede 10'dan fazla DHCP mesajı (saldırı) da engellenir |

**`no ip dhcp snooping information option` neden var?** DHCP snooping varsayılan olarak isteklere *Option 82* bilgisi ekler. Bizim ağımızda DHCP istekleri bir relay'den (helper-address) geçiyor ve bu ek bilgi relay'in isteği reddetmesine yol açabiliyor. Sonuç: PC'ler IP alamaz. Bu satır olmadan DHCP snooping ağımızda **DHCP'yi bozar**.

**BSV-DC-SW'de DHCP snooping yok:** Sunucular sabit IP kullanıyor ve gerçek DHCP sunucusu bu switch'in bir kullanıcı portunda duruyor; snooping açılırsa onun cevapları da engellenirdi. Bu switch'te yalnızca port security uygulanır.

### Uygulama

`3-port-security-dhcp-snooping/` klasöründeki 10 dosya (01–10), ilgili erişim switch'lerine.

### Test

**1) DHCP hâlâ çalışıyor mu?** (En önemli test.) Her yerleşkeden bir PC'de IP Configuration → **Static** → tekrar **DHCP**. *"DHCP request successful"* görünmeli.

**2) Durum komutları** (örn. BSV-ASW3):

```
show port-security
show port-security address
show ip dhcp snooping
```

`show port-security address` her portta **Sticky** olarak öğrenilmiş bir MAC göstermeli. Bir port listede yoksa, o PC'den bir kez ping at (switch MAC'i trafik görünce öğrenir).

**3) Port security ihlali:**
1. BSV-OGRENCI-PC4 → **Config → FastEthernet0** → **MAC Address** alanındaki değeri bir yere not et, son karakterini değiştir (örn. `...AB` → `...AC`).
2. PC'den herhangi bir yere ping at.
3. BSV-ASW3'te `show port-security interface FastEthernet0/4` → **Port Status: Secure-shutdown**, *Security Violation Count: 1*. Topolojide o portun ışığı kırmızı olur.
4. **Kurtarma:** PC'nin MAC adresini **eski değerine** geri yaz. BSV-ASW3'te:
   ```
   configure terminal
   interface FastEthernet0/4
    shutdown
    no shutdown
   end
   ```

---

## Bölüm 4 — AAA ve RADIUS (merkezi kimlik doğrulama)

### Kavram

Şu an her cihazda ayrı bir yerel kullanıcı (`admin`) var. 17 cihazda bir parolayı değiştirmek 17 ayrı işlem demek; işten ayrılan bir yöneticinin hesabını kapatmak için de 17 cihaza girmek gerekir. **AAA**, kimlik doğrulamayı **merkezi bir sunucuya** taşır:

| A | Anlamı |
|---|---|
| **Authentication** | Kimsin? (kimlik doğrulama) |
| Authorization | Ne yapabilirsin? (yetkilendirme) |
| Accounting | Ne yaptın? (kayıt tutma) |

**RADIUS** açık standart bir AAA protokolüdür; Cisco'nun kendi protokolü TACACS+ komut bazlı yetkilendirmede daha yeteneklidir. Hedeflenen yapı:

```
aaa new-model
<RADIUS sunucusu: 172.16.4.138, ortak anahtar GaziRadius26>
aaa authentication login default group radius local   ← önce RADIUS'a sor; sunucuya ulaşılamazsa yerel kullanıcıya düş
```

`local` yedeği önemlidir: RADIUS sunucusu çökerse yöneticiler cihazlara kilitlenmez.

### Yapılanlar

**1) AAA-SRV (RADIUS sunucusu) — tamamlandı.** *Services → AAA*: Service **On**, Radius Port **1645**.

| Client Name | Client IP | Secret | Neden bu IP? |
|---|---|---|---|
| BSV-DSW1 | 172.16.4.130 | GaziRadius26 | Sunucuya VLAN 60 arayüzünden ulaşır |
| BSV-DSW2 | 172.16.4.131 | GaziRadius26 | 〃 |
| BSV-ASW1 … ASW4 | 172.16.4.164 – .167 | GaziRadius26 | Yönetim (VLAN 99) adresleri |
| BSV-DC-SW | 172.16.4.168 | GaziRadius26 | 〃 |

Kullanıcı: `netadmin` / `NetAdmin26`.

**2) Ağ cihazları — Packet Tracer sınırlamalarıyla karşılaşıldı.**

| Cihaz / Komut | Packet Tracer'ın tepkisi |
|---|---|
| **2960** (IOS 12.2): `aaa new-model`, `radius-server host …` | `% Invalid input` — AAA komutları bu IOS sürümünde **hiç yok** |
| **3650** (IOS-XE 16.3): `aaa new-model`, `aaa authentication login …` | ✅ Kabul edildi |
| **3650**: `radius-server host 172.16.4.138 key …` (eski yazım) | `% Invalid input` — IOS-XE'de bu yazım kaldırılmış; yerine `radius server <ad>` bloğu kullanılıyor |
| **3650**: `radius server GAZI-RADIUS` → `address ipv4 172.16.4.138 auth-port 1645 acct-port 1646` | `acct-port` kısmı reddedildi; `auth-port 1645` ile kabul edildi |
| **3650**: RADIUS ile giriş (`ssh -l netadmin 172.16.4.162`) | ❌ Başarısız. Switch RADIUS'tan cevap alamayıp yerel kullanıcıya düştü (`admin` çalıştı, `netadmin` çalışmadı) |

**Teşhis:** Sunucudaki istemci kaydı (IP 172.16.4.130, anahtar, port 1645, kullanıcı), switch'teki yapılandırma ve switch → sunucu erişimi (ping) doğrulandı. Davranış (*RADIUS cevap vermiyor → yerel yedeğe düşülüyor*) Packet Tracer'ın bu cihazlardaki RADIUS desteğinin eksik olmasıyla tutarlıdır.

**3) Son durum.** BSV-DSW1'de AAA çerçevesi açık bırakıldı, kimlik doğrulama **yerel kullanıcı veritabanına** yönlendirildi (`BSV-DSW1-uygulanan.txt`):

```
aaa new-model
aaa authentication login default local
```

Gerçek bir ağda merkezi kimlik doğrulamaya geçmek için yalnızca RADIUS sunucusunu tanımlayıp `local` yerine `group radius local` yazmak yeterlidir. Gerçek cihazlar için doğru yapılandırma `gercek-ag-icin-radius-ornegi.txt` dosyasında verilmiştir.

**Çıkarılan ders:** Simülasyon araçları gerçek cihazların bütün özelliklerini desteklemez. Bir özellik çalışmadığında yapılandırma, erişim ve sunucu tarafı tek tek doğrulanmalı; sorunun yapılandırmada mı yoksa araçta mı olduğu bu şekilde ayırt edilmelidir.

---

## Laboratuvar parolaları (güncel)

| Amaç | Kullanıcı | Parola |
|---|---|---|
| RADIUS sunucusundaki kullanıcı (AAA-SRV) | `netadmin` | `NetAdmin26` |
| Bütün ağ cihazları (yerel) | `admin` | `GaziAdmin26` |
| enable | — | `GaziEnable26` |
| RADIUS ortak anahtarı | — | `GaziRadius26` |

---

## Kontrol listesi

- [ ] **Bölüm 1:** 4 cihazda ACL'ler uygulandı; öğrenci → idari/yönetim ❌, öğrenci → web/internet ✅
- [ ] **Bölüm 2:** 17 cihazda VTY ACL; ADMIN-PC'den SSH ✅, başka PC'den ❌
- [ ] **Bölüm 3:** 10 erişim switch'inde port security ve DHCP snooping; DHCP yenileme ✅; ihlal testi yapıldı ve port kurtarıldı
- [ ] **Bölüm 4:** AAA-SRV'de 7 istemci + `netadmin`; cihaz tarafındaki Packet Tracer sınırlamaları belgelendi; BSV-DSW1'de `aaa new-model` + yerel kimlik doğrulama
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 11 — Kablosuz ağlar:** Üç yerleşkedeki misafir erişim noktalarına WPA2 güvenliği verilir, laptop ve telefonlar bağlanır; Bölüm 1'deki MISAFIR-KISITLA ACL'i bu cihazlarla test edilir.
