# Adım 6 — VLAN'lar Arası Yönlendirme ve HSRP

Adım 4'te VLAN'lar birbirinden ayrıldı. Bu adımda aralarına **kontrollü geçitler** açılır: her VLAN'a bir **ağ geçidi** (default gateway) verilir ve farklı VLAN'lardaki cihazlar birbiriyle konuşabilir hâle gelir. Projede üç yerleşkede **üç farklı yöntem** kullanılır:

| Yerleşke | Yöntem | Cihaz |
|---|---|---|
| Beşevler | Katman 3 switch SVI'ları + **HSRP** (yedekli ağ geçidi) | BSV-DSW1, BSV-DSW2 |
| Gölbaşı | **Router-on-a-stick** (alt arayüzler) | GLB-R |
| Maltepe | Katman 3 switch SVI'ları | MLT-MLS |

Komutlar: [`komutlar/06-vlanlar-arasi-yonlendirme/`](../komutlar/06-vlanlar-arasi-yonlendirme/) — 4 dosya.

---

## 6.1 Kavramlar

### Neden yönlendirme gerekir?
Her VLAN ayrı bir IP ağıdır (örn. VLAN 30 = 172.16.0.0/23, VLAN 99 = 172.16.4.160/27). Bir PC kendi ağı dışındaki bir adrese paket göndermek istediğinde paketi **ağ geçidine** verir. Ağ geçidi paketi doğru VLAN'a yönlendirir. Ağ geçidi olmadan VLAN'lar tamamen izole kalır.

### Yöntem 1 — Router-on-a-stick (Gölbaşı)

Router tek bir fiziksel portla (G0/0/0) switch'in trunk portuna bağlanır. Port, her VLAN için bir **alt arayüze** (subinterface) bölünür:

```
interface GigabitEthernet0/0/0.30      ← VLAN 30 için mantıksal arayüz
 encapsulation dot1Q 30                ← bu alt arayüz VLAN 30 etiketli çerçeveleri işler
 ip address 172.16.16.1 255.255.255.0  ← VLAN 30'un ağ geçidi
```

- **Avantaj:** Ucuz; ayrı bir Katman 3 switch gerekmez.
- **Dezavantaj:** VLAN'lar arası bütün trafik tek kablodan iki kez geçer (gidiş + dönüş). Router ve o kablo darboğaz olur. Küçük yerleşkeler için uygundur.
- `encapsulation dot1Q 999 native`: Router'ın trunk üzerindeki native VLAN'ını switch'le eşleştirir. Adım 4'te GLB-DSW'de görülen `NATIVE_VLAN_MISMATCH` mesajları bu satırla kesilir.

### Yöntem 2 — Katman 3 switch ve SVI (Maltepe, Beşevler)

Katman 3 switch hem switch hem router gibi çalışır. Her VLAN için sanal bir arayüz (**SVI**, `interface vlan 30`) oluşturulur ve ağ geçidi IP'si buna verilir.

- `ip routing`: Switch'in yönlendirme özelliğini açar. **Bu komut olmadan SVI'lar arasında yönlendirme yapılmaz.**
- **Avantaj:** Yönlendirme donanımda (ASIC), tel hızında yapılır; darboğaz yoktur. Büyük yerleşkeler için standart çözüm.

### HSRP — Yedekli ağ geçidi (Beşevler)

Beşevler'de iki dağıtım switch'i var. PC'lere iki ayrı ağ geçidi verilemez; PC'de yalnızca **tek** bir default gateway alanı vardır. **HSRP** (Hot Standby Router Protocol, Cisco) iki switch'i tek bir **sanal ağ geçidi** gibi gösterir:

| | BSV-DSW1 | BSV-DSW2 | PC'nin gördüğü |
|---|---|---|---|
| VLAN 30 IP | 172.16.0.2 | 172.16.0.3 | **172.16.0.1** (sanal IP) |
| HSRP rolü | **Active** (öncelik 110) | Standby (öncelik 100) | Sanal MAC (`0000.0C9F.F01E`) |

- Active switch sanal IP'ye ve sanal MAC'e cevap verir. Standby, Active'i **hello** mesajlarıyla izler.
- Active arızalanırsa Standby **birkaç saniye içinde** sanal IP'yi devralır. PC'lerin hiçbir ayarı değişmez, çünkü ağ geçidi adresi aynıdır.
- `preempt`: Önceliği yüksek switch arızadan dönünce Active rolünü **geri alır**.
- `standby version 2`: Daha geniş grup numaraları ve milisaniyelik zamanlayıcılar. Grup numarası = VLAN numarası (okunabilirlik için).

**STP ile uyum:** Her VLAN'da HSRP Active switch, Adım 5'te o VLAN için **STP kökü** yapılan switch'tir.

| VLAN | STP kökü | HSRP Active |
|---|---|---|
| 10, 30, 50, 99 | BSV-DSW1 | **BSV-DSW1** |
| 20, 60 | BSV-DSW2 | **BSV-DSW2** |

Böylece erişim switch'inden çıkan trafik, STP'nin açık bıraktığı uplink üzerinden **doğrudan** aktif ağ geçidine ulaşır. Uyum olmasaydı trafik önce bir dağıtım switch'ine, oradan EtherChannel üzerinden diğerine gidip gereksiz bir tur atardı.

### `ip helper-address` — DHCP relay

PC'ler IP adresi almak için **yayın** (broadcast) ile DHCP isteği gönderir. Router'lar ve L3 switch'ler yayınları başka ağlara geçirmez. Bu yüzden Gölbaşı'ndaki bir PC'nin isteği, Beşevler'deki DHCP sunucusuna kendiliğinden ulaşamaz.

`ip helper-address 172.16.4.132` ağ geçidine şunu söyler: *"Bu VLAN'dan gelen DHCP yayınlarını yakala ve DHCP sunucusuna **tek hedefli (unicast)** paket olarak ilet."* Sunucu Adım 8'de kurulacak. Helper adresleri şimdiden kullanıcı VLAN'larına (10, 20, 30, 40, 50) eklenir. Sunucu ve yönetim VLAN'larında (60, 99) cihazlar sabit IP kullandığı için eklenmez.

---

## 6.2 Ağ geçidi adresleri

| Yerleşke | VLAN | Ağ geçidi | Gerçek arayüz(ler) |
|---|---|---|---|
| Beşevler | 10 IDARI | 172.16.4.1 (VIP) | DSW1 .2 / DSW2 .3 |
| Beşevler | 20 AKADEMIK | 172.16.2.1 (VIP) | DSW1 .2 / DSW2 .3 |
| Beşevler | 30 OGRENCI | 172.16.0.1 (VIP) | DSW1 .0.2 / DSW2 .0.3 |
| Beşevler | 50 MISAFIR | 172.16.3.1 (VIP) | DSW1 .2 / DSW2 .3 |
| Beşevler | 60 SUNUCU | 172.16.4.129 (VIP) | DSW1 .130 / DSW2 .131 |
| Beşevler | 99 YONETIM | 172.16.4.161 (VIP) | DSW1 .162 / DSW2 .163 |
| Gölbaşı | 10 / 20 / 30 / 50 / 99 | .193 / .129 / 16.1 / 17.1 / .225 | GLB-R G0/0/0.10 … .99 |
| Maltepe | 10 / 20 / 30 / 40 / 50 / 99 | 36.1 / 35.1 / 34.1 / 32.1 / 35.129 / 36.33 | MLT-MLS SVI'ları |

---

## 6.3 Uygulama

| Sıra | Dosya | Cihaz |
|---|---|---|
| 1 | `01-BSV-DSW1.txt` | BSV-DSW1 |
| 2 | `02-BSV-DSW2.txt` | BSV-DSW2 |
| 3 | `03-GLB-R.txt` | GLB-R |
| 4 | `04-MLT-MLS.txt` | MLT-MLS |

**Normal mesajlar:** `%HSRP-6-STATECHANGE: Vlan30 Grp 30 state Standby -> Active` gibi satırlar HSRP'nin roller üzerinde anlaştığını gösterir. DSW1'i yapılandırırken DSW2 henüz yoksa DSW1 bütün gruplarda Active olur. DSW2 gelince VLAN 20 ve 60'ı devralır.

---

## 6.4 Doğrulama

### 1) HSRP

BSV-DSW1'de ve BSV-DSW2'de:

```
show standby brief
```

BSV-DSW1'de beklenen:

```
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   110 P Active   local           172.16.4.3      172.16.4.1
Vl20        20   100 P Standby  172.16.2.3      local           172.16.2.1
Vl30        30   110 P Active   local           172.16.0.3      172.16.0.1
Vl50        50   110 P Active   local           172.16.3.3      172.16.3.1
Vl60        60   100 P Standby  172.16.4.131    local           172.16.4.129
Vl99        99   110 P Active   local           172.16.4.163    172.16.4.161
```

BSV-DSW2'de roller tam tersi olmalıdır.

### 2) Arayüzler

| Cihaz | Komut | Beklenen |
|---|---|---|
| BSV-DSW1/2, MLT-MLS | `show ip interface brief` | Bütün `Vlan` arayüzleri **up/up** |
| GLB-R | `show ip interface brief` | `G0/0/0.10` … `.99` **up/up** |
| GLB-DSW | (birkaç saniye izle) | `NATIVE_VLAN_MISMATCH` mesajları kesildi |

### 3) VLAN'lar arası ping — geçici sabit IP'lerle

PC'ler Adım 8'de DHCP ile IP alacak. Şimdilik her yerleşkeden **bir** PC'ye geçici sabit IP verip test ediyoruz (Desktop → IP Configuration → Static):

| PC | IP | Maske | Ağ geçidi | Hedef (farklı VLAN) | Komut |
|---|---|---|---|---|---|
| BSV-OGRENCI-PC1 (VLAN 30) | 172.16.0.50 | 255.255.254.0 | 172.16.0.1 | ADMIN-PC (VLAN 99) | `ping 172.16.4.170` |
| GLB-OGRENCI-PC1 (VLAN 30) | 172.16.16.50 | 255.255.255.0 | 172.16.16.1 | GLB-DSW (VLAN 99) | `ping 172.16.17.226` |
| MLT-LAB-PC1 (VLAN 40) | 172.16.32.50 | 255.255.254.0 | 172.16.32.1 | MLT-ASW1 (VLAN 99) | `ping 172.16.36.34` |

Ardından BSV-OGRENCI-PC1'de:

```
tracert 172.16.4.170
```

İlk atlama **172.16.0.2** (BSV-DSW1'in gerçek IP'si) olmalı. PC sanal IP'ye (172.16.0.1) gönderir, cevabı veren ise Active switch'tir.

> Adım 8'de bu üç PC tekrar **DHCP**'ye alınacak.

### 4) Dağıtım switch'lerine SSH

Artık BSV-DSW1 ve BSV-DSW2'nin de yönetim IP'si var. ADMIN-PC'den:

```
ssh -l admin 172.16.4.162
```

---

## 6.5 HSRP arıza testi

1. **BSV-OGRENCI-PC1 → Command Prompt:** `ping -t 172.16.4.170` (ADMIN-PC, VLAN 99)
2. **BSV-DSW1'de** VLAN 30'un ağ geçidini kapat:
   ```
   configure terminal
   interface vlan 30
    shutdown
   ```
3. **BSV-DSW2'de** `show standby brief` → Vl30 artık **Active**.
4. BSV-DSW1'de geri aç: `no shutdown`, `end`. `preempt` sayesinde DSW1 Active rolünü **geri alır**.

### Gözlenen sonuç (OSPF'ten önce)

HSRP doğru çalıştı: DSW2 sanal ağ geçidini (172.16.0.1) devraldı. Buna rağmen ping, DSW1'in arayüzü geri açılana kadar **kesildi**. Nedeni **asimetrik yol**:

| Yön | Yol | Durum |
|---|---|---|
| Gidiş (VLAN 30 → VLAN 99) | Öğrenci PC → **DSW2** (yeni Active) → ADMIN-PC | ✅ |
| Dönüş (VLAN 99 → VLAN 30) | ADMIN-PC → kendi ağ geçidi **DSW1** (VLAN 99'un Active'i) → VLAN 30'a… | ❌ DSW1'in VLAN 30 arayüzü kapalı |

DSW1, cevabı VLAN 30'a iletemedi ve VLAN 30'a DSW2 üzerinden ulaşılabileceğini de bilmiyordu, çünkü aralarında henüz bir **yönlendirme protokolü** yoktu.

**Çıkarılan ders:** Yedekli ağ geçidi (HSRP) tek başına yetmez; ağ geçitlerinin arıza durumunda birbirine alternatif yol gösterebilmesi için dinamik yönlendirme (OSPF) gerekir. Test **Adım 7'den sonra tekrarlanır** ve kesintinin birkaç pakete indiği gösterilir.

---

## 6.6 Henüz çalışmayanlar (beklenen)

| Test | Neden çalışmıyor? | Ne zaman? |
|---|---|---|
| Beşevler'den Gölbaşı'ndaki bir cihaza ping | Yerleşkeler birbirinin ağlarını bilmiyor | Adım 7 (OSPF) |
| PC'lerin otomatik IP alması | DHCP sunucusu yok | Adım 8 |
| İnternete erişim | NAT yok | Adım 9 |

---

## Kontrol listesi

- [ ] 4 cihazda komutlar uygulandı ve kaydedildi
- [ ] `show standby brief`: DSW1 → 10/30/50/99 Active, DSW2 → 20/60 Active
- [ ] Bütün SVI'lar ve alt arayüzler up/up
- [ ] GLB-DSW'de native VLAN uyumsuzluğu mesajları kesildi
- [ ] Üç yerleşkede VLAN'lar arası ping başarılı
- [ ] HSRP arıza testi yapıldı (tam başarı Adım 7'den sonra beklenir)
- [ ] Packet Tracer kaydedildi, commit atıldı

---

## Sonraki adım

**Adım 7 — Çok alanlı OSPF:** Router'lar ve L3 switch'ler birbirine kendi ağlarını duyurur. Gölbaşı ve Maltepe ağları alan sınırında özetlenir, internete giden varsayılan rota bütün ağa dağıtılır. Yerleşkeler ilk kez birbirine ulaşır.
