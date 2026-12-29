[English](README.md) · **Türkçe** 　/　 [İndir](#kurulum-paketleri) · [Özellikler](#özellikler) · [Ekran görüntüleri](GALLERY.tr.md) · [Performans](#performans) · [Kurulum](GUIDE.md)

![Paper Reader — Masaüstü PDF okuyucu](media/cover.svg)

**Paper Reader**, bir makaleyi okurken not alabileceğin, seçtiğin metni Türkçeye çevirebileceğin ve yanıtların kaynağına dönebileceğin bir **PDF okuyucu**. Okumak, not almak ve belgede arama yapmak için hesap açman gerekmez.

## Kurulum paketleri

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/rust-v0.6.7/PaperReader-Rust-0.6.7-Windows-x64-Setup.exe"><img src="media/rust-windows.svg" width="32%" alt="Windows x64 kurulumu"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/rust-v0.6.7/PaperReader-Rust-0.6.7-Linux-x64.tar.gz"><img src="media/rust-archive.svg" width="32%" alt="Linux x64 kurulumu"></a>
</p>

**Paper Reader Rust 0.6.7** · [Kurulum ve doğrulama](GUIDE.md#downloads) · [Sürüm notları](https://github.com/OrkunElcin/Paper-Reader/releases/tag/rust-v0.6.7)

Windows kurulumu, yüklü uygulamalara **Paper Reader Rust** kaydını ekler. Güncellemeden önce açık Rust pencerelerini kapat. 2.2.6 yüklü kalabilir. Yerel Qwen model dosyası ayrıca indirilir.

Paketlerde doğrulanmış yayıncı imzası yok. Kurulumdan önce SHA-256 değerini kontrol et. Aşağıdaki ekran görüntüleri önceki sürümlerden. Denetimler ve özellikler platforma göre değişebilir.

Önceki sürümler · [Windows 2.2.6](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.6) · [Linux 2.2.1](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.1)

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

**Windows 11** · Paper Reader Rust 0.6.7, SumatraPDF 3.6.1 ve ücretli bir PDF editörü aynı belgelerle denendi. On PDF testinde süre son sekmenin ilk sayfası göründüğünde durdu. Grafikte her satırın ölçeği ayrı.

Rust bu dört testte en az özel fiziksel belleği kullandı. Tek PDF’te fark yalnızca 0,38 MiB oldu. SumatraPDF simge durumundaki pencereyi 4,36 ms daha erken açtı. Ücretli editör daha küçük bir pencerede açıldı. Sayfa görüntülemeyi ölçtük. Yapay zekâ çalıştırmadık. Küçük süre farkları ölçüm belirsizliği içinde kalabilir.

![Sayfanın görünme süresi](media/rust-067/time.svg)

![Uygulamaya özel fiziksel bellek](media/rust-067/memory.svg)

[Yöntem ve sonuçlar](benchmarks/windows-rust-067.tr.md) · [Ortancalar](benchmarks/windows-rust-067.csv) · [Denemeler](benchmarks/windows-rust-067-runs.csv) · [Örnekler](benchmarks/windows-rust-067-samples.csv) · [Düzenlemeler](benchmarks/windows-rust-067-edited.csv)

## İlk belgeni aç

1. Örnek bir belgeyle denemek için **Yardım → Uygulamalı tur** seçeneğini aç.
2. Bir PDF’yi pencereye sürükle. Bir paragraf seçip soru sor veya sohbet panelinden **Türkçe özetle** seçeneğini kullan. Özet için bir model gerekir.
3. Tarayıcıda bir yazı seçip kısayola bas. **Sayfayı özetle** seçeneğinde uygulamanın alabildiği metni kontrol et. Eksik bölümleri ekledikten sonra onayla.

**Gizlilik.** Önce Google seçeneği açıkken çeviri komutu seçilen metni doğrudan Google’a gönderir. Bulut modelleri sorunu ve ilgili bölümleri seçtiğin sağlayıcıya iletebilir. Hassas belgeler için çevrimdışı çeviriyi ve yerel modeli kullan. Önemli bilgileri kaynak sayfadan kontrol et.

[Kurulum, güncelleme ve kaldırma](GUIDE.md) · [Hata bildir](https://github.com/OrkunElcin/Paper-Reader/issues)
