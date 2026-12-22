# Adım 9 — NAT/PAT ve İnternet Çıkışı

Kampüsteki bütün cihazlar özel (private) adres kullanıyor: 172.16.x.x. Bu adresler internette yönlendirilmez. Bu adımda BSV-EDGE'de **PAT** yapılandırılır: kampüsteki bütün cihazlar internete **tek bir public adresle** (198.51.100.2) çıkar. Ayrıca **statik NAT (port yönlendirme)** ile kurumun web sitesi internetten erişilebilir hâle getirilir.

Yalnızca **BSV-EDGE** yapılandırılır. Dosyalar: [`komutlar/09-nat/`](../komutlar/09-nat/)
- `BSV-EDGE.txt`: NAT komutları
- `INTERNET-SRV-index.html`: "internetteki" sunucunun sayfası

---

## 9.1 Kavramlar

### Özel ve public adresler

| | Özel (private) — RFC 1918 | Public |
|---|---|---|
| Bloklar | 10.0.0.0/8, **172.16.0.0/12**, 192.168.0.0/16 | Geri kalan adresler |
| İnternette yönlendirilir mi? | **Hayır** — ISP bu adreslere giden paketleri atar | Evet |
| Kim kullanır? | Kurum içi ağlar (serbestçe) | İSS'den kiralanır, sayısı kısıtlıdır |

IPv4'te yaklaşık 4,3 milyar adres var ve bunlar çoktan tükendi. Bir kurumun her cihazına public adres vermesi mümkün değildir. Çözüm: içeride özel adresler, sınırda **adres çevirisi (NAT)**.

### Adım 7'deki sorun

Adım 7'de içeriden INTERNET-SRV'ye (203.0.113.10) ping atıldığında paket ISP'ye **ulaşıyordu**, ama kaynak adresi 172.16.x.x olduğu için ISP **cevabı geri gönderemiyordu**: özel adreslere giden bir rotası yoktu ve olamazdı. NAT bu sorunu çözer.

### NAT türleri

| Tür | Eşleme | Projede |
|---|---|---|
| **Statik NAT** | 1 özel adres ↔ 1 public adres (kalıcı) | — |
| **Statik PAT (port yönlendirme)** | public adres:port → özel adres:port | **WEB-SRV yayını:** 198.51.100.2:80 → 172.16.4.134:80 |
| Dinamik NAT | Özel adresler ↔ bir public adres havuzu | — |
| **PAT (overload)** | **Çok** özel adres → **tek** public adres; bağlantılar **port numarasıyla** ayrılır | **Kampüsün internet çıkışı** |

### PAT nasıl çalışır?

```
BSV-OGRENCI-PC1                  BSV-EDGE (NAT)                     INTERNET-SRV
172.16.0.11:1025  ──────►  çevir: 198.51.100.2:1025  ──────►  203.0.113.10:80
                           (tabloya yaz)
                  ◄──────  geri çevir: 172.16.0.11:1025 ◄────  198.51.100.2:1025
```

BSV-EDGE her bağlantı için bir **çeviri tablosu** satırı tutar. Aynı anda iki PC aynı kaynak portunu kullanırsa router birine farklı bir port verir. Böylece tek bir public adres arkasında **binlerce** bağlantı aynı anda çalışabilir.

### NAT terimleri (`show ip nat translations` çıktısında)

| Terim | Anlamı | Örnek |
|---|---|---|
| **Inside local** | İç cihazın gerçek (özel) adresi | 172.16.0.11 |
| **Inside global** | İç cihazın dışarıdan görünen adresi | 198.51.100.2 |
| **Outside local / global** | Dış cihazın adresi | 203.0.113.10 |

### Komutların açıklaması

| Komut | Ne yapar? |
|---|---|
| `ip access-list standard NAT-IC-AGLAR` + `permit 172.16.0.0 0.0.255.255` | **Hangi** adreslerin çevrileceğini belirler: kurumun bütün blokları |
| `ip nat outside` (G0/0/0) | İnternete bakan arayüz |
| `ip nat inside` (G0/0/1, G0/0/2, S0/1/0, S0/1/1) | Kampüse bakan arayüzler. Gölbaşı ve Maltepe trafiği seri hatlardan geldiği için onlar da *inside* olmalıdır |
| `ip nat inside source list NAT-IC-AGLAR interface G0/0/0 overload` | Listedeki adresleri G0/0/0'ın adresine çevir. **`overload`** = PAT (port numarasıyla çoğullama) |
| `ip nat inside source static tcp 172.16.4.134 80 198.51.100.2 80` | İnternetten **198.51.100.2:80**'e gelen istekleri **WEB-SRV:80**'e yönlendir |

### NAT bir güvenlik duvarı mıdır?
**Hayır**, ama yan etkisi olarak iç adresleri gizler: dışarıdan bakan biri bütün kampüsü tek bir adres olarak görür ve içeriden başlatılmamış bir bağlantı (statik yönlendirme dışında) içeri giremez. Asıl filtreleme Adım 10'da ACL'lerle yapılacak.

---

## 9.2 Uygulama

### 1) BSV-EDGE

`BSV-EDGE.txt`'i yapıştır.

### 2) INTERNET-SRV'nin sayfası (isteğe bağlı ama önerilir)

**INTERNET-SRV → Services → HTTP**: HTTP **On**. `index.html` → **(edit)** → içeriği `INTERNET-SRV-index.html` ile değiştir → **Save**. Böylece hangi sitenin açıldığı ekranda net görünür.

---

## 9.3 Doğrulama

### 1) İçeriden internete

Herhangi bir PC (her yerleşkeden birer tane dene):

```
ping 203.0.113.10
```

**Desktop → Web Browser:** `http://www.internet.com` → *"www.internet.com"* sayfası açılmalı. (Ad, Adım 8'de DNS-SRV'ye eklenen kayıtla çözülür.)

### 2) Çeviri tablosu

Ping veya web isteğinden hemen sonra **BSV-EDGE**'de:

```
show ip nat translations
```

Beklenen örnek:

```
Pro  Inside global       Inside local        Outside local      Outside global
icmp 198.51.100.2:1      172.16.16.11:1      203.0.113.10:1     203.0.113.10:1
tcp  198.51.100.2:1025   172.16.0.11:1025    203.0.113.10:80    203.0.113.10:80
tcp  198.51.100.2:80     172.16.4.134:80     ---                ---
```

- Farklı yerleşkelerdeki PC'lerin **inside local** adresleri farklı, **inside global** adresleri **aynı** (198.51.100.2) olmalı. PAT'ın kanıtı budur.
- `172.16.4.134:80 ↔ 198.51.100.2:80` satırı statik yönlendirmedir ve kalıcıdır.

```
show ip nat statistics
```

İçeride (*Inside interfaces*) dört, dışarıda (*Outside interfaces*) bir arayüz ve çeviri sayaçları görünür.

### 3) Dışarıdan kurumun web sitesine (statik PAT)

**INTERNET-SRV → Desktop → Web Browser:** `http://198.51.100.2` → **Gazi Üniversitesi** sayfası açılmalı.

İnternetteki sunucu, kurumun yalnızca public adresini biliyor; BSV-EDGE 80 numaralı porta gelen isteği içerideki WEB-SRV'ye yönlendiriyor.

### 4) Özel adresler hâlâ dışarıdan görünmez

**INTERNET-SRV → Command Prompt:** `ping 172.16.4.134` → **başarısız** olmalı (*Destination host unreachable*, ISP'den). İç adresler internetten doğrudan erişilemez; yalnızca açıkça yönlendirilen servis (web, port 80) erişilebilir.

---

## 9.4 Karşılaşılan sorun ve çözümü

**Belirti:** NAT yapılandırıldıktan sonra Gölbaşı'ndaki bir PC'den `ping 203.0.113.10` %100 zaman aşımına uğradı.

**Teşhis:**

| Komut (BSV-EDGE) | Bulgu |
|---|---|
| `show ip nat statistics` | `Expired translations: 4` → PC'nin paketleri **çevrilmişti**; NAT çalışıyordu |
| `ping 203.0.113.10` | BSV-EDGE'in **kendisi** de ulaşamıyordu. Router kendi public adresinden ping attığı için NAT devreye girmez → sorun NAT'ta değil, BSV-EDGE → ISP → sunucu yolunda |

**Kök neden:** INTERNET-SRV'de **Default Gateway** tanımlı değildi. Sunucu, kendi ağı (203.0.113.0/24) dışındaki 198.51.100.2'ye cevap gönderemiyordu. Adım 3'teki ISP → sunucu testi aynı ağ içinde kaldığı için bu eksiklik o zaman fark edilmemişti.

**Çözüm:** INTERNET-SRV'nin ağ geçidi 203.0.113.1 olarak ayarlandı. Ardından PC'den ping %100 başarılı oldu, `http://www.internet.com` açıldı.

**Çıkarılan ders:** Bir testin başarılı olması, test edilmeyen yolların da çalıştığı anlamına gelmez. Aynı ağ içindeki bir ping, ağ geçidi eksikliğini ortaya çıkarmaz.

---

## Kontrol listesi

- [ ] BSV-EDGE'de NAT komutları uygulandı ve kaydedildi
- [ ] Üç yerleşkeden `ping 203.0.113.10` başarılı
- [ ] `http://www.internet.com` içeriden açılıyor
- [ ] `show ip nat translations` → farklı iç adresler, aynı dış adres
- [ ] INTERNET-SRV'den `http://198.51.100.2` → Gazi sayfası
- [ ] INTERNET-SRV'den iç adreslere ping başarısız
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 10 — Güvenlik:** ACL'lerle misafir ağının kurum ağlarından ayrılması, cihaz yönetiminin yalnızca yönetim ağından yapılabilmesi, port security, DHCP snooping ve AAA (RADIUS) ile merkezi kimlik doğrulama.
