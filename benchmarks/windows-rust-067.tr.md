[Paper Reader](../README.tr.md) · [English](windows-rust-067.md)

# Windows PDF performans testi

**Windows 11** · Paper Reader Rust 0.6.7, SumatraPDF 3.6.1 ve ücretli bir PDF editörü aynı belgelerle denendi. On PDF testinde süre son sekmenin ilk sayfası göründüğünde durdu. Grafikte her satırın ölçeği ayrı.

Rust bu dört testte en az özel fiziksel belleği kullandı. Tek PDF’te fark yalnızca 0,38 MiB oldu. SumatraPDF simge durumundaki pencereyi 4,36 ms daha erken açtı. Ücretli editör daha küçük bir pencerede açıldı. Sayfa görüntülemeyi ölçtük. Yapay zekâ çalıştırmadık. Küçük süre farkları ölçüm belirsizliği içinde kalabilir.

## Sayfanın görünme süresi (ms)

| İşlem | Ücretli PDF editörü | SumatraPDF 3.6.1 | Paper Reader Rust 0.6.7 |
|:--|--:|--:|--:|
| Bir PDF | 5311,97 | 367,08 | 142,61 |
| On PDF | 6956,97 | 2415,94 | 137,32 |
| Sekme değiştir | 210,70 | 55,69 | 34,42 |
| Pencereyi geri getir | 210,97 | 49,67 | 54,03 |

![Sayfanın görünme süresi](../media/rust-067/time.svg)

## Özel fiziksel bellek (MiB)

| İşlem | Ücretli PDF editörü | SumatraPDF 3.6.1 | Paper Reader Rust 0.6.7 |
|:--|--:|--:|--:|
| Bir PDF | 64,34 | 11,39 | 11,01 |
| On PDF | 82,48 | 95,52 | 13,91 |
| Sekme değiştir | 502,89 | 96,99 | 20,22 |
| Pencereyi geri getir | 448,96 | 96,43 | 16,53 |

![Uygulamaya özel fiziksel bellek](../media/rust-067/memory.svg)

[Ortancalar](windows-rust-067.csv) · [Denemeler](windows-rust-067-runs.csv) · [Örnekler](windows-rust-067-samples.csv) · [Düzenlemeler](windows-rust-067-edited.csv)

## Ölçüm yöntemi

- Tek bilgisayarda Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc ve Windows 11 Pro kullandık. Ekran 2880 × 1800, ölçek %200 idi. Rust ve SumatraPDF’nin pencere iç alanları 2640 × 1624, ücretli editörün (2025.3.0.35737) açılış alanı 1438 × 1006 idi. Geçiş ölçümlerinde işaretleri görebilmek için editörü 2880 × 1704 boyutuna büyüttük ve ısınma turunda her belgeyi sayfaya sığdırdık. Uygulama ayarları ve ekrandaki sayfa boyutları farklıydı.

- Aynı işaretli kopyaları aynı sırayla kullandık ve dosya özetlerini doğruladık. Tek PDF 11 sayfaydı. On PDF toplam 501 sayfa ve 48.479.866 bayttı. Uygulamanın başlatılmasından uygulama penceresinde beklenen renk şeridinin algılanmasına kadar geçen süreyi ölçtük. Pencere bulunduğunda arka planda da ölçüm yapıldı. Ücretli editörde sayfa ve bellek örneği alınamayan bir toplu açılış denemesi tekrarlandı. Arka planda sekmeler yüklenmeye devam edebilir. Örneklerde belgeler, ekran görüntüleri ve dosya yolları yok.

- Açılış başına beş yeni işlemin ortancasını aldık. Rust ve SumatraPDF ayrı profillerle dönüşümlü açıldı. Ücretli editörü ayrı çalıştırdık. İşletim sisteminin dosya önbelleğini temizlemedik. Rust ilk tek PDF denemesinde 378,55 ms sürdü. Tek ve on dosya testleri ayrı yapıldı. On dosyanın ortancasının daha düşük çıkması, dosya sayısı arttıkça okuyucunun hızlandığı anlamına gelmez.

- Bir ısınma turundan sonra arka arkaya on sekme geçişini ölçtük. Tuşun işlenmesi ve sayfanın algılanması süreye dahil. Ücretli editörün ek başlangıç sekmesine geçişini süreye katmadık. İlk geçiş bu sekmeden birinci belgeye, diğer iki uygulamada onuncu belgeden birinci belgeye yapıldı. İşaretlerin okunamadığı ön denemeler dahil edilmedi. Test pencerelerine Ctrl+Tab, [SumatraPDF’e Ctrl+PageDown](https://www.sumatrapdfreader.org/docs/Keyboard-shortcuts) gönderdik. Düzenleme yapmadan pencereyi beş kez simge durumuna küçültüp her seferinde yaklaşık üç saniye sonra açtık. Sonuçlar ortanca değerlerdir. Örnekleme ve ekranın yenilenmesi hassasiyeti sınırlar.

- Ana işlemin ve alt işlemlerinin kendilerine özel fiziksel belleğini yaklaşık 250 ms aralıklarla örnekledik. Açılışta ve geri getirmede sayfa göründükten sonraki 2–4 saniye arasının, sekme geçişlerinde tüm turun ortancasını aldık. Paylaşılan sayfalar, ayrı GPU belleği ve bağımsız güncelleyici hariç. Yapay zekâ çalıştırmadık. Kısa işlemleri ölçtük. Uzun düzenleme oturumlarındaki en yüksek bellek tüketimi farklı olabilir.

## Rust ile ayrı düzenleme testi

Her sekmede kaydedilmemiş 480 × 264 piksellik birer görüntü varken sekme geçişi 38,76 ms, pencereyi geri getirmek 47,82 ms sürdü. Özel fiziksel bellek sırasıyla 28,77 ve 29,44 MiB oldu. Önceki 0.6.6 testinde 37,86 ve 53,04 ms ile 20,44 ve 22,12 MiB ölçüldü. Yeni oturumda düzenlemeden sonra daha fazla bellek kullanımda kaldı. Her sürümde bir düzenleme turu yaptığımız için farkın kaynağını belirleyemedik. 0.6.5’te geri dönüş 92,25 ms sürüyordu. Artık sayfa görüntüleri en fazla 16 MiB tuttuğunda ve kullanılabilir RAM 768 MiB üzerindeyken tamamlanmış görüntü simge durumunda 15 saniyeye kadar saklanabiliyor.

[Önceki Windows sonuçları ve test ayrıntıları](windows-rust-066.tr.md)

## Tek dosya açılışının ikinci ölçümü

Önceki testte 0.6.6 için 95,28 ms, üçlü testte 0.6.7 için 142,61 ms ölçüldü. Oturum farkını kontrol etmek için aynı dosyayı 0.6.6 ve 0.6.7 ile dönüşümlü olarak yedişer kez açtık. Ortancalar sırasıyla **136,23 ms** ve **127,76 ms** oldu. Bu denemeleri üçlü grafiklere dahil etmedik. [Yedi eşleştirilmiş deneme](windows-rust-067-launch.csv)

## Linux x64 kurulum testi

Kurulan sürümleri ayrı Ubuntu 24.04 makinelerinde Xvfb ile 1280 × 800 çözünürlükte yazılımsal çizimle çalıştırdık. Örnek PDF, DjVu ve EPUB dosyalarını ayrı işlemlerde açtık. Pencerenin görünürlüğünü ve görüntü kontrastını kontrol ettik. Açılıştan dört saniye sonra başlayarak 250 ms arayla sekiz örnek aldık. Tablo `/proc/PID/smaps_rollup` içindeki özel temiz ve kirli sayfaların toplamının ortancasını gösteriyor. Yazılımsal çizim belleği dahil. Üç belgede de 0.6.6 ve 0.6.7 sürümlerinin 1280 × 800 ekran görüntülerindeki tüm RGB pikselleri eşleşti. Bu kısa tek sayfa testlerinde boşta bellek tüketiminde azalma gözlenmedi. Bu sonuçlarla fiziksel GPU, Windows veya macOS performansı hakkında çıkarım yapılamaz. [Örnekler ve RSS](windows-rust-067-linux.csv)

| Belge | 0.6.6 MiB | 0.6.7 MiB |
|:--|--:|--:|
| Creep-study.pdf | 125,08 | 125,52 |
| mini.djvu | 117,66 | 117,99 |
| mini.epub | 138,99 | 139,25 |

### Linux’ta ilk sayfa

Ubuntu’da üç belgeyi de kontrol ettikten sonra kurulu 0.6.7 ile Creep-study.pdf dosyasını beş kez açtık. Tablonun görünme süresinin ortancası **98,16 ms** oldu. Sanal ekranda dokuz konumda üç rengi 5 ms arayla kontrol ettik. Görüntüden sonraki 2–4 saniye aralığında özel fiziksel belleğin ortancası **120,82 MiB** oldu. Dosya kurulum testi için daha önce açılmıştı. Bu küçük örnek sayfa Windows’taki belgelerden farklıdır. [Beş açılış](windows-rust-067-linux-launch.csv)
