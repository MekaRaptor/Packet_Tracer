# Gazi Üniversitesi Çok Yerleşkeli Kurumsal Ağ Projesi

**Ders:** Açık Sistem Mimarisi ve Kurumsal Bilgisayar Ağları — Gazi Üniversitesi, Bilgisayar Mühendisliği Yüksek Lisans
**Hazırlayan:** Alper Ağırman ([@MekaRaptor](https://github.com/MekaRaptor))
**Araç:** Cisco Packet Tracer 9.x (NetAcad *Getting Started with Cisco Packet Tracer* kursundaki sürüm)

Üç yerleşkeyi (Beşevler, Gölbaşı, Maltepe) birbirine ve internete bağlayan, **hiyerarşik, yedekli ve güvenli** bir kurumsal ağın Packet Tracer simülasyonu.

**Durum:** ✅ Tamamlandı — 12 adımın hepsi uygulandı; teslim öncesi sıfırdan açılış testinde 10/10 test senaryosu başarılı. Test özeti ve karşılaşılan sorunlar: [docs/12-test-ve-teslim.md](docs/12-test-ve-teslim.md)

## Öne çıkan özellikler

- 67 cihaz: 4 yönlendirici, 14 switch (3'ü Katman 3), 3 kablosuz erişim noktası, 8 sunucu, 38 uç cihaz
- 172.16.0.0/16 üzerinde **VLSM** ile adres planı, yerleşke bazında özetlenebilir bloklar
- Her yerleşkede bölüm bazlı **VLAN'lar**, 802.1Q trunk, native VLAN güvenliği
- Üç farklı **VLAN'lar arası yönlendirme** yöntemi: Katman 3 switch (SVI), router-on-a-stick, HSRP'li çift Katman 3 switch
- **Yedeklilik:** HSRP, EtherChannel (LACP), Rapid-PVST+, üçgen WAN
- **Çok alanlı OSPF** ve alan sınırında rota özetleme
- Merkezi **DHCP (relay)**, DNS, Web, E-posta, FTP, Syslog, NTP, AAA (RADIUS)
- **NAT/PAT** ile internet çıkışı
- **Güvenlik:** ACL, port security, yalnızca SSH, şifrelenmiş parolalar, DHCP snooping
- **Kablosuz:** WPA2 misafir ağları

## Topoloji

```mermaid
flowchart LR
    INET["🌐 İnternet"] --- ISP --- EDGE["BSV-EDGE"]
    EDGE --- BSV["Beşevler (Merkez)<br/>Veri merkezi"]
    EDGE ---|Seri| GLB["Gölbaşı"]
    EDGE ---|Seri| MLT["Maltepe"]
    GLB -.-|Yedek seri| MLT
```

Ayrıntılı topoloji ve bütün adres tabloları: [docs/01-tasarim-ve-adresleme.md](docs/01-tasarim-ve-adresleme.md)

## Yol haritası

| # | Adım | Durum | Belge |
|---|---|---|---|
| 1 | Ağ tasarımı, VLAN ve VLSM adres planı | ✅ | [01-tasarim-ve-adresleme.md](docs/01-tasarim-ve-adresleme.md) |
| 2 | Cihazların yerleştirilmesi ve kablolama | ✅ | [02-yerlestirme-ve-kablolama.md](docs/02-yerlestirme-ve-kablolama.md) |
| 3 | Temel cihaz yapılandırması (hostname, parola, SSH, banner) | ✅ | [03-temel-yapilandirma.md](docs/03-temel-yapilandirma.md) |
| 4 | VLAN'lar, trunk'lar, VTP, native VLAN | ✅ | [04-vlan-ve-trunk.md](docs/04-vlan-ve-trunk.md) |
| 5 | EtherChannel ve Rapid-PVST+ | ✅ | [05-etherchannel-ve-stp.md](docs/05-etherchannel-ve-stp.md) |
| 6 | VLAN'lar arası yönlendirme ve HSRP | ✅ | [06-vlanlar-arasi-yonlendirme-ve-hsrp.md](docs/06-vlanlar-arasi-yonlendirme-ve-hsrp.md) |
| 7 | Çok alanlı OSPF ve WAN | ✅ | [07-ospf.md](docs/07-ospf.md) |
| 8 | Sunucular ve merkezi DHCP (relay) | ✅ | [08-sunucular-ve-dhcp.md](docs/08-sunucular-ve-dhcp.md) |
| 9 | NAT/PAT ve internet çıkışı | ✅ | [09-nat.md](docs/09-nat.md) |
| 10 | Güvenlik: ACL, port security, DHCP snooping, AAA | ✅ | [10-guvenlik.md](docs/10-guvenlik.md) |
| 11 | Kablosuz ağlar | ✅ | [11-kablosuz.md](docs/11-kablosuz.md) |
| 12 | Testler ve sonuç raporu | ✅ | [12-test-ve-teslim.md](docs/12-test-ve-teslim.md) |

## Depo yapısı

```
gazi-kampus-ag-projesi/
├── README.md
├── docs/           # Her adımın açıklaması ve tabloları
├── komutlar/       # Her adımda cihazlara girilen komutlar (cihaz başına .txt)
├── configs/        # Her cihazın running-config çıktısı (.txt)
├── topology/       # Packet Tracer dosyası (.pkt)
└── screenshots/    # Topoloji ve test ekran görüntüleri
```

## Projeyi açmak

1. NetAcad üzerinden Cisco Packet Tracer 9.x'i kurun.
2. `topology/` klasöründeki `.pkt` dosyasını açın.
3. Cihazların yapılandırmaları ayrıca `configs/` klasöründe metin olarak bulunur.
