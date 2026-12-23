# Adım 12 — Son Testler ve Teslim

Proje **yalnızca `.pkt` dosyası** olarak teslim edilir. Hoca dosyayı açtığında belgeleri görmeyecek; bu yüzden dosyanın **kendini anlatması** ve **açıldığı anda çalışması** gerekir. Bu adım üç bölümden oluşur:

1. Dosyanın içine **bilgi notları** eklenmesi
2. Bütün cihazlarda yapılandırmanın **kaydedilmesi**
3. Dosyanın hocanın açacağı gibi **sıfırdan açılıp** test edilmesi

Dosyalar: [`komutlar/12-teslim/`](../komutlar/12-teslim/)

---

## 12.1 Dosyanın içine notlar

Çalışma alanının boş bir köşesine (örn. İnternet bölgesinin sağına) **Place Note** ile üç not ekle. Metinler hazır; dosyayı açıp kopyala-yapıştır:

| Not | Dosya | İçerik |
|---|---|---|
| 1 | `not-1-proje-bilgisi.txt` | Proje adı, ders, hazırlayan, Packet Tracer sürümü, kullanılan teknolojiler |
| 2 | `not-2-erisim-bilgileri.txt` | Cihaz parolaları, Wi-Fi anahtarı, e-posta ve FTP kullanıcıları |
| 3 | `not-3-test-senaryolari.txt` | Hocanın deneyebileceği 10 test: hangi cihazdan, hangi komutla, ne beklenir |

> Notlar Türkçe karakter içermez; farklı bilgisayarlarda bozuk görünme riskini ortadan kaldırmak için.

Yerleşke notları (IP bloğu ve OSPF alanı) Adım 2'de eklenmişti; yerinde olduklarını kontrol et.

---

## 12.2 Bütün yapılandırmaları kaydet

Packet Tracer `.pkt` dosyasına cihazların **çalışan** yapılandırmasını kaydeder. Yine de bir cihaz yeniden başlarsa (hoca bir cihazın gücünü kapatıp açarsa) **startup-config** yüklenir. Bu yüzden 18 IOS cihazının hepsinde son durumu kalıcı belleğe yaz:

```
copy running-config startup-config
```

(`ortak-kaydet.txt` — 4 router + 14 switch.)

---

## 12.3 Sıfırdan açılış testi

Hocanın bilgisayarında olacakları birebir tekrarla:

1. Packet Tracer'da **Ctrl+S** ile kaydet ve programı **tamamen kapat**.
2. Dosyayı yeniden aç.
3. Alt kısımdaki **Fast Forward Time**'a 4–5 kez bas (STP, OSPF ve HSRP'nin yakınsaması için).
4. Aşağıdaki kontrolleri yap:

| # | Kontrol | Nerede | Beklenen |
|---|---|---|---|
| 1 | EtherChannel | BSV-DSW1 → `show etherchannel summary` | `Po1(SU) - Gig1/0/1(P) Gig1/0/2(P)` |
| 2 | HSRP | BSV-DSW1 → `show standby brief` | 10/30/50/99 Active, 20/60 Standby |
| 3 | OSPF | BSV-EDGE → `show ip ospf neighbor` | 4 komşu, hepsi FULL |
| 4 | Özet rotalar | BSV-EDGE → `show ip route ospf` | `O IA 172.16.16.0`, `O IA 172.16.32.0` |
| 5 | Topoloji ışıkları | Görsel | PC ve sunucu portları yeşil |

Ardından **`not-3-test-senaryolari.txt`'teki 10 testin hepsini** dene. Bu, hocanın büyük ihtimalle yapacağı şeydir.

> **Kablosuz cihazlar ve DHCP:** Dosya yeniden açıldığında PC'ler ve kablosuz cihazlar adreslerini yeniden isteyebilir. Bir cihazda IP görünmüyorsa *Static → DHCP* ile yenile.

---

## 12.4 Teslim edilecek dosya

| Öğe | Öneri |
|---|---|
| Dosya adı | `AlperAgirman_GaziKampusAgi.pkt` (Türkçe karakter ve boşluk içermesin) |
| Sürüm | Packet Tracer 9.0.1 (hocanın istediği sürüm) |
| Son kayıt | 12.3'teki testlerin hepsi geçtikten sonra |

---

## 12.5 Test özeti (rapor ve sunum için)

| Adım | Test | Sonuç |
|---|---|---|
| 3 | Komşu cihazlar arası ping (8 bağlantı) | ✅ |
| 4 | VTP ile VLAN dağıtımı; ADMIN-PC → switch'lere SSH | ✅ |
| 5 | EtherChannel; VLAN bazında yük dengeleme (Rapid-PVST+) | ✅ |
| 6 | Üç yöntemle VLAN'lar arası yönlendirme; HSRP rol paylaşımı | ✅ |
| 7 | Yerleşkeler arası ping/tracert; uzak yerleşkeye SSH; yedek WAN (4 paket kayıp); HSRP + OSPF (2 paket kayıp) | ✅ |
| 8 | Merkezi DHCP (relay); DNS; Web; E-posta; FTP; Syslog | ✅ |
| 9 | İçeriden internete (PAT); dışarıdan web sitesine (statik PAT); iç adresler dışarıdan gizli | ✅ |
| 10 | Öğrenci → idari ❌; VTY ACL; port security ihlali; DHCP snooping ile DHCP çalışıyor | ✅ |
| 11 | WPA2 misafir ağları; misafir → internet ✅, misafir → kurum içi ❌ | ✅ |

### Teslim öncesi sıfırdan açılış testi (son durum)

Dosya kaydedilip Packet Tracer tamamen kapatıldı ve yeniden açıldı:

| Kontrol | Sonuç |
|---|---|
| EtherChannel `Po1(SU) - (P)(P)` | ✅ (statik mod üç ayrı açılışta da kararlı) |
| HSRP rolleri (DSW1: 10/30/50/99, DSW2: 20/60) | ✅ |
| OSPF: BSV-EDGE'in 4 komşusu FULL; Gölbaşı ve Maltepe birer /20 özet | ✅ (yeniden açılışta DSW'ler DR oldu: aynı anda başlayan cihazlarda router-ID'si büyük olan kazanır) |
| 10 test senaryosunun hepsi | ✅ 10/10 |
| Yedek WAN (S0/1/0 kapatıldı) | Trafik Gölbaşı → MLT-R → BSV-EDGE yolundan devam etti |
| HSRP (DSW1 Vlan30 kapatıldı) | DSW2 devraldı; **sıfır paket kaybı** (tek bir paket ~2 sn gecikti). Adım 6'da bağlantı kopmuş, Adım 7'de 2 paket kaybolmuştu |

### Karşılaşılan sorunlar (her biri ilgili belgede ayrıntılı)

| Adım | Sorun | Çözüm |
|---|---|---|
| 5 | EtherChannel portları askıda (boş Port-channel arayüzü) | Kanal arayüzü açıkça yapılandırıldı |
| 5/10 | Dosya yeniden açılınca LACP kararsızlığı, VLAN 20'ye erişim kaybı | Statik EtherChannel (`mode on`) |
| 6 | HSRP devralmasına rağmen dönüş paketlerinin kaybolması | OSPF ile çözüldü (Adım 7'de doğrulandı) |
| 8 | Packet Tracer'ın `.local` e-posta adreslerini reddetmesi | E-posta alan adı `gazi.edu` |
| 8 | `logging source-interface` desteklenmiyor | Belgelendi |
| 9 | İnternet sunucusunun ağ geçidi eksikliği | Ağ geçidi eklendi |
| 10 | 2960/3650'de RADIUS desteğinin eksik olması | AAA sunucu tarafı hazır; sınırlama belgelendi |
| 11 | Gölbaşı misafirlerinin IP alamaması (ACL + relay) | ACL yeniden uygulandı |

---

## 12.6 Sunum için öneriler

**Gösterim sırası (10 dakika):**
1. Topolojinin genel görünümü ve tasarım ilkeleri (hiyerarşi, VLSM, yedeklilik) — 2 dk
2. Canlı test: Gölbaşı'ndan `http://www.gazi.local` → DHCP + DNS + OSPF + HSRP birlikte çalışıyor — 1 dk
3. Canlı test: Yedek WAN hattı (ping akarken hattı kes) — 2 dk
4. Güvenlik: misafir laptop'tan izin verilen / engellenen testler — 2 dk
5. Karşılaşılan sorunlardan biri (önerim: LACP / EtherChannel) — 2 dk
6. Sorular — 1 dk

**Hocanın sorabileceği sorular:**

| Soru | Kısa cevap |
|---|---|
| Neden RIP değil de OSPF? | Maliyet bant genişliğine göre, hızlı yakınsama, alanlar ve özetleme, 15 atlama sınırı yok |
| Native VLAN'ı neden 999 yaptınız? | VLAN hopping saldırısına karşı; varsayılan VLAN 1 kullanılmıyor |
| Router-on-a-stick'in dezavantajı? | Bütün VLAN'lar arası trafik tek kablodan iki kez geçer; darboğaz |
| HSRP ile STP kökü neden aynı switch? | Trafik en kısa yoldan aktif ağ geçidine ulaşsın, EtherChannel üzerinden gereksiz tur atılmasın |
| ACL'ler neden kaynağa yakın? | Yasak trafik ağa girmeden durdurulsun |
| PAT ile kaç cihaz internete çıkabilir? | Tek public adres; bağlantılar port numarasıyla ayrılır (binlerce eş zamanlı bağlantı) |
| `no ip dhcp snooping information option` ne işe yarıyor? | Snooping'in eklediği Option 82 bilgisinin relay tarafından reddedilmesini önler |
| Gerçek ağda neden statik EtherChannel kullanmazdınız? | LACP yanlış yapılandırmayı algılar ve döngüyü önler; statik mod bunu yapamaz |
