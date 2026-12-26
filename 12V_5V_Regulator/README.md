# 24V → 5V Buck Converter

LMR51430 tabanlı, 24V girişten 5V üreten anahtarlamalı güç kaynağı (SMPS) kartı. KiCad ile tasarlanıyor.

> **Durum:** Tasarım aşamasında. Kart henüz üretilmedi; aşağıdaki değerler hesaplanmıştır, ölçüm sonucu değildir.

![PCB 3D görünümü](images/pcb-3d.png)

## Amaç

Lineer regülatörle 24V'u 5V'a düşürmek, 3A yükte yaklaşık 57W ısı üretir. Bu proje aynı işi anahtarlamalı bir dönüştürücüyle, çok daha az kayıpla yapmayı hedefler. İleride yapılacak 24V DC motor sürücü kartının 5V beslemesi olarak kullanılması planlanıyor.

## Özellikler

| Özellik | Değer |
|---|---|
| Giriş gerilimi | 24V (nominal) |
| Çıkış gerilimi | 5V (hesaplanan: 4,98V) |
| Çıkış akımı | 3A (tasarım hedefi) |
| Anahtarlama frekansı | 500 kHz |
| Giriş koruması | Sigorta, ters polarite diyodu, TVS diyot |
| PCB | 2 katman |

## Şematik

![Şematik](images/schematic.png)

PDF sürümü: [docs/schematic.pdf](docs/schematic.pdf)

## Hesaplar

| Hesap | Formül | Sonuç |
|---|---|---|
| Çıkış gerilimi | `0,6 × (1 + R1 / R2)` | 4,98V |
| Duty cycle | `Vout / Vin` | 0,208 |
| Bobin akım dalgalanması | `(Vin - Vout) × D / (L × f)` | 1,16A |
| Bobin tepe akımı (3A yükte) | `Iout + ΔI / 2` | 3,58A |
| Çıkış gerilim dalgalanması | `ΔI / (8 × f × C)` | ≈ 6,6 mV |

Çıkış dalgalanması 44 µF nominal kapasiteyle hesaplandı. ESR ve seramik kondansatörlerin gerilim altındaki değer kaybı dahil değildir, gerçek değer daha yüksek olacaktır.

## Parça seçimi

| Ref | Değer | Neden? |
|---|---|---|
| U1 | LMR51430XDDCR | MOSFET'leri içinde, harici diyot gerektirmiyor; PFM modu hafif yükte verimi artırıyor |
| L1 | 6,8 µH | 5V çıkış ve 500 kHz için datasheet'te önerilen değer |
| C1, C2 | 4,7 µF, 50V | Giriş akım darbelerini karşılamak için |
| C3 | 100 nF, 50V | Yüksek frekanslı gürültüyü U1'in dibinde süzmek için |
| C4 | 100 nF, 50V | Bootstrap kondansatörü (CB-SW arası) |
| C5, C6 | 22 µF, 25V | Çıkış gerilimini düzleştirmek için |
| R1, R2 | 100k, 13,7k (%1) | Çıkışı 5V'a ayarlayan geri besleme bölücüsü |
| F1 | 1A | Aşırı akım koruması |
| D1 | 60V, 2A Schottky | Ters polarite koruması |
| D3 | SMBJ24A | Girişteki gerilim sıçramalarını sınırlamak için |

## PCB yerleşimi

![PCB yerleşimi](images/pcb-layout.png)

Yerleşimde hedeflenen kurallar:

- Giriş kondansatörleri (özellikle C3) U1'in VIN ve GND bacaklarına olabildiğince yakın
- SW hattı kısa ve geniş
- FB hattı SW'den ve bobinden uzak
- Alt katman kesintisiz GND düzlemi
- C5 ve C6 bobinin çıkışına yakın

### İlk yerleşimden öğrendiklerim

![İlk yerleşim](images/pcb-layout-v1.png)

İlk sürümde C3, U1'den yaklaşık 20 mm uzaktaydı, GND düzlemi yoktu ve SW hattı alt katmandan dolaşıyordu. Bu durum anahtarlama akımının dolaştığı alanı büyütür, gürültüyü ve gerilim sıçramalarını artırır. Yerleşim bu nedenle yeniden ele alındı.

## Yapılacaklar

- [x] Şematik
- [x] ERC kontrolü
- [x] İlk PCB yerleşimi
- [ ] Yerleşimin iyileştirilmesi
- [ ] DRC kontrolü
- [ ] LTspice simülasyonu
- [ ] Üretim dosyaları (Gerber, BOM)
- [ ] Üretim ve ölçüm

## Dosyaları açmak

Depoyu indirip `.kicad_pro` dosyasını KiCad ile aç.

## Kaynak

Devre, [TI LMR51430 datasheet'indeki](https://www.ti.com/lit/ds/symlink/lmr51430.pdf) tipik uygulama devresi temel alınarak hazırlandı.
