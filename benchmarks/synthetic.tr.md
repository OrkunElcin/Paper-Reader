[← Kurulu uygulamalar](README.tr.md) · [English](synthetic.md) · [Ölçüm verileri](windows-2.1.4.csv)

# Örnek PDF’lerle açılış testi

**Windows 11 · 26 Aralık 2026**

Bu ayrı testte Paper Reader 2.1.4 ile başka bir PDF okuyucuyu her seferinde yeni bir işlem başlatarak karşılaştırdık. Diğer okuyucu ile [kurulu uygulama testindeki](README.tr.md) ücretli editör farklı ürünlerdir. Dört sayfalık raporda vektör çizimler, 80 sayfalık belgede her sayfada farklı bir JPEG görsel var.

İki dosyada da Paper Reader ilk sayfayı daha erken gösterdi. Diğer okuyucunun penceresi daha önce açıldı ve 10. saniyede daha az RAM kullandı. Bu testte güncelleme hizmetleri devre dışıydı. Açılış sırasındaki en yüksek bellek kullanımı ölçülmedi.

![Ortanca açılış süresi, bellek ve işlemci kullanımı](../media/comparison-tr.svg)

## Sonuçlar

Her değer sekiz açılışın ortancasıdır. İki programın da ilk penceresi, belgenin ilk sayfasından önce görünebilir.

| PDF | Okuyucu | İlk pencere | İlk sayfa | RAM | İşlemci |
|---|---|---:|---:|---:|---:|
| 4 sayfa | Paper Reader | 0,54 sn | 1,29 sn | 86,7 MiB | 1,30 sn |
| 4 sayfa | Diğer okuyucu | 0,44 sn | 1,77 sn | 67,9 MiB | 1,44 sn |
| 80 sayfa | Paper Reader | 0,59 sn | 1,60 sn | 127,0 MiB | 1,56 sn |
| 80 sayfa | Diğer okuyucu | 0,42 sn | 1,76 sn | 73,6 MiB | 1,66 sn |

![İlk sayfanın tüm açılış süreleri](../media/spread-tr.svg)

Süreler tek bir bilgisayara ait. Yuvarlama iki ondalık basamağa yapıldı. Ölçümler yaklaşık 50 ms aralıkla alındığı için küçük farklara fazla anlam yüklemeyin. Noktaların yatay konumu süreyi gösterir.

## Ölçüm yöntemi

- **Ortam.** Windows 11 Pro 10.0.26300, Intel Core Ultra 7 155H, 16 GB RAM. Paper Reader 2.1.4 x64 ve diğer PDF okuyucu x64, resmi kurulum paketlerinden ayrı klasörlere çıkarıldı. Kurulum sihirbazı, dosya ilişkilendirmeleri ve güncelleme servisleri ölçümün dışında.
- **Sıra.** Her okuyucu ve dosya eşleşmesi için önce bir ısınma turu yapıldı. Ardından her eşleşme sekiz kez ölçüldü. Uygulama sırası değiştirildi. Her açılış yeni bir işlemle başladı. Windows dosya önbelleği temizlenmedi. CSV’de 0 numaralı tur ısınmadır ve grafiklere dahil edilmedi.
- **İlk pencere.** Sayaç, PDF yolu verilerek program başlatılmadan hemen önce başladı. Başlıklı, görünür ve en az 600 × 400 piksel olan ilk pencere kaydedildi.
- **İlk sayfa.** Ayrı bir Windows masaüstünde pencere görüntüsü örneklendi. İlk sayfanın üstündeki üç renkli şerit doğru sırada göründüğünde süre kaydedildi. Bu süre tüm sayfaların işlendiği veya programın etkileşime hazır olduğu anlamına gelmez.
- **RAM.** Başlangıçtan 10 saniye sonra uygulamaya ve açık alt işlemlerine ait, başka işlemlerle paylaşılmayan fiziksel belleğin toplamı ölçüldü (USS, MiB). Paper Reader’ın kısayol yardımcısı dahildir. CSV’de paylaşılan sayfaları da sayabilen çalışma kümesi ve ayrılmış özel bellek ayrı sütunlardadır.
- **İşlemci.** İlk 10 saniyede işlem ağacının kullanıcı ve çekirdek modlarında tükettiği toplam işlemci süresidir. Birimi saniyedir.
- **Kapsam.** Programların kendi pencere boyutları ve yakınlaştırma ayarları kullanıldı. Paper Reader 2640 × 1624, diğer okuyucu 2160 × 1241 pikselde açıldı. Çizilen alan ve yardımcı işlemler sonuçları etkileyebilir. Paper Reader’da model ön yüklemesi ve ilk açılış sözlük indirmesi kapalıydı. Yapay zekâ, OCR, çeviri, kaydırma veya pil tüketimi test edilmedi. Bunlar diğer bilgisayarlar ve işletim sistemleri için hız garantisi vermez.

## Aynı dosyalarla deneyin

[CSV dosyasını açın](windows-2.1.4.csv). Süreler milisaniye, işlemci süresi saniye ve bellek MiB cinsindendir. Ölçümün yapıldığı an `sample_s` sütunundadır.

- [brief.pdf](https://raw.githubusercontent.com/OrkunElcin/Paper-Reader/main/benchmarks/brief.pdf) · 39 KB<br>
  SHA-256 `1bd27d9a1b76421f5d73581939fc524bb400876bd8af2126558231cb1db64822`
- [atlas.pdf](https://raw.githubusercontent.com/OrkunElcin/Paper-Reader/main/benchmarks/atlas.pdf) · 20.16 MB<br>
  SHA-256 `fcca4d86ce8d66111e2206ff8acd1445df9ee2b01567fd1c23e15a19caffb6ae`

[Paper Reader 2.1.4](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.1.4)
