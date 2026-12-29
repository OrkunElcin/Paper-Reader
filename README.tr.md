[English](README.md) · **Türkçe** 　/　 [İndir](#kurulum-paketleri) · [Özellikler](#özellikler) · [Ekran görüntüleri](GALLERY.tr.md) · [Performans](#performans) · [Kurulum](GUIDE.md)

![Paper Reader — Windows ve Linux için PDF okuyucu](media/cover.svg)

**Paper Reader**, bir makaleyi okurken not alabileceğin, seçtiğin metni Türkçeye çevirebileceğin ve yanıtların kaynağına dönebileceğin bir **PDF okuyucu**. Okumak, not almak ve belgede arama yapmak için hesap açman gerekmez.

## Kurulum paketleri

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.6/PaperReader-2.2.6-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Windows kurulumunu indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.deb"><img src="media/debian.svg" width="32%" alt="Linux DEB paketini indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Linux arşivini indir"></a>
</p>

**Windows 2.2.6** · Windows 10 (1809+) ve 11 x64 · **Linux 2.2.1** · x86-64 · [Sistem gereksinimleri ve SHA-256](GUIDE.md#downloads) · [Sürüm notları](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.6)

**Windows 2.2.6 ile yeni** · DjVu ve DJV dosyalarını çevrimdışı açabilirsin. Dahili Rust okuyucusu yalnızca bu dosyaları açtığında yüklenir. Metin ararken sıkıştırılmış sayfa görselleri belleğe kopyalanmaz. [Kitap biçimleri ve sınırlamalar](GUIDE.md#epub-and-djvu-on-windows)

**Şekil, tablo ve denklemler** · Grafiğe, tabloya veya numaralı denkleme doğrudan git. Sağ tıklayarak yüksek çözünürlükte kopyala veya PNG olarak kaydet. [Görsel rehberi aç](GALLERY.tr.md)

Paketlerde doğrulanmış yayıncı imzası yok. Önceki GitHub hesabından yüklediysen güncellemeleri yeni adresten almak için bu paketi bir kez elle kur. Bu sürüm için macOS paketi yok. Mac sürümü için Apple Silicon (M1 veya sonrası) ve macOS 15 ya da üzeri gerekiyor. Intel işlemcili Mac’ler desteklenmiyor.

[![Başlıklar, makaledeki grafik ve yerel Qwen’in kaynaklı yanıtı](media/v224/interval.png)](media/v224/interval.png)

[29 ekran görüntüsünün tamamı](GALLERY.tr.md) · [Örnek PDF’yi indir](cooling-study.pdf?raw=1)

## Özellikler

### Doğru sayfaya git

Arama kutusunun yanındaki **Şekil, tablo ve denklem** düğmesine tıkla. Solda açılan listeyi filtrele ve istediğin öğeyi seçerek PDF’deki konumuna git.

[![Sol panelde Tablo 2 seçilince üçüncü sayfadaki başlık vurgulanıyor](media/v224/navigate.png)](media/v224/navigate.png)

### Şekil, tablo veya denklem kopyala

Algılanan öğeye sağ tıklayarak yüksek çözünürlükte kopyala veya **Farklı kaydet** ile PNG olarak kaydet. Tablo ve denklemler görsel olarak aktarılır. Taranmış sayfalarda veya tanınmayan bölgelerde kamera düğmesini kullan.

| Grafiği kopyala | Tabloyu PNG olarak kaydet |
| :--- | :--- |
| [![Grafiği kopyala](media/v224/figure.png)](media/v224/figure.png) | [![Tabloyu PNG olarak kaydet](media/v224/table.png)](media/v224/table.png) |

| Numaralı denklemi kopyala | İstediğin alanı seç |
| :--- | :--- |
| [![Numaralı denklemi kopyala](media/v224/equation.png)](media/v224/equation.png) | [![İstediğin alanı seç](media/v224/snapshot.png)](media/v224/snapshot.png) |

### Soru sor ve kaynağı kontrol et

Örnekte bilgisayarda çalışan **Qwen3.5 4B** kullanıldı. Sensörün hangi aralıklarla ölçüm yaptığını sor. Sayfa bağlantısına tıklayarak beş dakikalık aralığı kaynak paragrafta kontrol et.

| Kaynak cümleye dön | Makalenin özetini çıkar |
| :--- | :--- |
| [![Kaynak cümleye dön](media/v224/evidence.png)](media/v224/evidence.png) | [![Makalenin özetini çıkar](media/v224/summary.png)](media/v224/summary.png) |

| Şekil 1’i sohbette gör | Yerel veya bulut modeli seç |
| :--- | :--- |
| [![Şekil 1’i sohbette gör](media/v224/visual.png)](media/v224/visual.png) | [![Yerel veya bulut modeli seç](media/v224/models.png)](media/v224/models.png) |

### Oku, düzenle ve çevir

| Metni vurgula ve not ekle | Sayfaya görsel yapıştır |
| :--- | :--- |
| [![Metni vurgula ve not ekle](media/v224/annotate.png)](media/v224/annotate.png) | [![Sayfaya görsel yapıştır](media/v224/paste.png)](media/v224/paste.png) |

| Seçimi çevrimdışı çevir | Özetlemeden önce metni kontrol et |
| :--- | :--- |
| [![Seçimi çevrimdışı çevir](media/v224/translate.png)](media/v224/translate.png) | [![Özetlemeden önce metni kontrol et](media/v224/preview.png)](media/v224/preview.png) |

Windows’ta başka bir uygulamadan metin seçip **Ctrl + sağ tık** kullan. [Görsel rehberde](GALLERY.tr.md) ayrıca OCR, Word’e aktarma, iki sayfa görünümü, gece modu, teknik sözlük, sık kullanılanlar, Qwen ayarları ve uygulamalı tur var.

## Performans

Pencere üç saniye küçültüldükten sonra düzenlenen sayfa Rust 0.6.6’da **53,04 ms**, 0.6.5’te **92,25 ms** içinde geri geldi. Ortanca bekleme süresi **%42,5 kısaldı**. Beşer denemede süreler sırasıyla 45,95–59,49 ms ve 83,35–107,73 ms aralığındaydı.

İki Rust sürümü aynı Windows bilgisayarda ölçüldü. 2.2.4 önizlemesinin değerleri önceki testten alındı. Değişiklik pencerenin geri gelmesine odaklanıyor. Açılış ve sekme geçişindeki küçük farklar denemeler arasında değişebilir.

![Sayfanın görünme süresi](media/rust-066/time.svg)

![Uygulamaya özel fiziksel bellek](media/rust-066/memory.svg)

[Ayrıntılı rapor](benchmarks/windows-rust-066.tr.md) · [Ölçümler](benchmarks/windows-rust-066.csv) · [Beşer deneme](benchmarks/windows-rust-066-runs.csv) · [Sekme geçişleri](benchmarks/windows-rust-066-switches.csv) · [Ham örnekler](benchmarks/windows-rust-066-samples.csv) · [Ücretli editör karşılaştırması](benchmarks/windows-rust-066.tr.md#ücretli-editörle-geçmiş-ölçümlere-dayalı-karşılaştırma)

## İlk belgeni aç

1. Kurulumun sonunda **Uygulamalı turu başlat** seçeneğini işaretle. Daha sonra **Yardım → Uygulamalı tur** yoluyla da açabilirsin.
2. Bir PDF’yi pencereye sürükle. Bir paragraf seçip soru sor veya sohbet panelinden **Türkçe özetle** seçeneğini kullan. Özet için bir model gerekir.
3. Tarayıcıda bir yazı seçip kısayola bas. **Sayfayı özetle** seçeneğinde uygulamanın alabildiği metni kontrol et. Eksik bölümleri ekledikten sonra onayla.

**Gizlilik.** Çevrimiçi çeviriyi etkinleştirirsen çevrilecek metin Google’a gönderilebilir. Bulut modelleri sorunu ve ilgili bölümleri seçtiğin sağlayıcıya iletebilir. Hassas belgeler için çevrimdışı çeviriyi ve yerel modeli kullan. Önemli bilgileri kaynak sayfadan kontrol et.

[Kurulum, güncelleme ve kaldırma](GUIDE.md) · [Hata bildir](https://github.com/OrkunElcin/Paper-Reader/issues)
