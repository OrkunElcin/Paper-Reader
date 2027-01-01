[English](README.md) · **Türkçe** 　/　 [İndir](#kurulum-paketleri) · [Özellikler](#özellikler) · [Ekran görüntüleri](GALLERY.tr.md) · [Performans](#performans) · [Kurulum](GUIDE.md)

![Paper Reader — Masaüstü PDF okuyucu](media/cover.svg)

**Paper Reader**, bir makaleyi okurken not alabileceğin, seçtiğin metni Türkçeye çevirebileceğin ve yanıtların kaynağına dönebileceğin bir **PDF okuyucu**. Okumak, not almak ve belgede arama yapmak için hesap açman gerekmez.

## Kurulum paketleri

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.33/PaperReader-3.0.33-Windows-x64-Setup.exe"><img src="media/reader-windows.svg" width="32%" alt="Windows x64 kurulumu"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.24/PaperReader-3.0.24-Linux-x64.tar.gz"><img src="media/reader-archive.svg" width="32%" alt="Linux x64 kurulumu"></a>
</p>

**Paper Reader** · [Windows 3.0.33 · Vision](https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.33/PaperReader-3.0.33-Windows-x64-Setup.exe) · [Linux 3.0.24](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v3.0.24) · [Kurulum ve doğrulama](GUIDE.md#downloads)

Windows kurucusu (78,0 MB), yerel Qwen 3.5 4B için gereken Vision bileşenini (672 MB) yalnızca eksikse veya doğrulanamazsa indirir.

**Windows · PDF formları ve imzalar** · Desteklenen alanları doldurup **Ctrl+Shift+D** ile [imzalı bir kopya oluşturabilirsiniz](GUIDE.md#forms-and-digital-signatures-on-windows).

**Windows · Dosya → Yazdır** ekranında seçtiğiniz sayfaları önizleyebilirsiniz. **Özel** alanına sayfa aralığını yazıp bu sayfaları yazdırabilir veya [PDF olarak kaydedebilirsiniz](GUIDE.md#printing-and-saving-selected-pages-on-windows).

**Linux x64** · Arşivi açın ve klasöründe `bash install.sh` çalıştırın. Yerel Qwen’i de kurmak için `bash install.sh --model` kullanın. Vision için Qwen 3.5 4B ve otomatik yerel motor gerekir.

**Windows ve Linux’ta bulut sohbeti** · Özet veya yanıttaki yeşil kaynağa tıklayınca PDF’de ilgili sayfa açılır. Eşleşen cümle geçici olarak sarıyla vurgulanır. PDF değişmez. [Linux’ta ChatGPT kullanımı](GUIDE.md#linux-x64)

**Windows** · Yerel Qwen’e Paper Reader’ın seçtiği kısa pasajlar gidiyor ve çoğu soru tek istekte yanıtlanıyor. Sayılar, birimler ve artış ya da azalış yönü kaynakla karşılaştırılıyor.

**Dosya → Bilgi** bölümünde geçerli sayfanın boyutunu, sayfa sayısını ve belgedeki diğer bilgileri görebilirsiniz. **Dosya konumunu aç** ile kayıtlı PDF’nin klasörüne gidebilirsiniz.

**Kimlikle aç**, erişebildiğiniz PDF’leri geçici bir sekmede açar. İlk **Ctrl+S** dosyayı İndirilenler’e kaydeder. Başka bir klasör seçmek için **Ctrl+Shift+S** kullanın. [Windows ve Linux’ta üniversite girişi](GUIDE.md#opening-a-paper-by-id)

Vurguyu, alt çizgiyi veya üstü çizili metni başka bir sayfaya uzatmak için mavi tutamacı sürükleyin. **Ctrl+Z** ile tüm hareketi tek adımda geri alabilirsiniz. İki sütunlu makalelerde seçim artık metnin okuma sırasını daha iyi izler.

Yerel dosyalarda **Ctrl+S** açık PDF’ye kaydeder. Orijinali korumak için ilk kayıttan önce **Farklı Kaydet** (**Ctrl+Shift+S**) seçeneğini veya kapatırken **Yeni PDF’ye kaydet** düğmesini kullanın.

Windows ve Linux’ta dosya yöneticisinden açtığınız belgeler aynı pencerede sekmelere eklenir. Windows’ta taranmış PDF’ler açılırken daha az bellek kullanılır. **OCR → Metni tanı** işlemi hızlandırır. Otomatik tanıma arka planda daha az bellek kullanır.

Linux x64’te 3.0.7, 3.0.10, 3.0.11 veya 3.0.13’ten güncellemek için **Yardım → Güncelle → İndir ve kur** yolunu izleyin. Kurulum bitince Paper Reader’ı kapatıp yeniden açın. İlk kurulumda Linux arşivini çıkarın ve paket klasöründe `bash install.sh` çalıştırın.

Windows kurulumu, yüklü uygulamalara **Paper Reader** kaydını ekler. Güncellemeden önce açık Paper Reader pencerelerini kapat. 2.2.6 yüklü kalabilir. Yerel Qwen model dosyası ayrıca indirilir.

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

**Windows 11** · Paper Reader 3.0.0, SumatraPDF 3.6.1 ve ücretli bir PDF editörü aynı belgelerle denendi. On PDF testinde süre son sekmenin ilk sayfası göründüğünde durdu. Grafikte her satırın ölçeği ayrı.

Paper Reader 3.0.0 sürümünü aynı bilgisayarda yeniden ölçtük. Diğer iki uygulama için aynı dosyalarla yaptığımız önceki ölçümleri kullandık. Ücretli editör daha küçük bir pencerede açıldı. Yapay zekâ çalıştırmadık.

![Sayfanın görünme süresi](media/reader-300/time.svg)

![Uygulamaya özel fiziksel bellek](media/reader-300/memory.svg)

[Yöntem ve sonuçlar](benchmarks/windows-300.tr.md) · [Ortancalar](benchmarks/windows-300.csv) · [Denemeler](benchmarks/windows-300-runs.csv) · [Örnekler](benchmarks/windows-300-samples.csv)

## İlk belgeni aç

1. Örnek bir belgeyle denemek için **Yardım → Uygulamalı tur** seçeneğini aç.
2. Bir PDF’yi pencereye sürükle. Bir paragraf seçip soru sor veya sohbet panelinden **Türkçe özetle** seçeneğini kullan. Özet için bir model gerekir.
3. Tarayıcıda bir yazı seçip kısayola bas. **Sayfayı özetle** seçeneğinde uygulamanın alabildiği metni kontrol et. Eksik bölümleri ekledikten sonra onayla.

**Gizlilik.** Önce Google seçeneği açıkken çeviri komutu seçilen metni doğrudan Google’a gönderir. Bulut modelleri sorunu ve ilgili bölümleri seçtiğin sağlayıcıya iletebilir. Hassas belgeler için çevrimdışı çeviriyi ve yerel modeli kullan. Önemli bilgileri kaynak sayfadan kontrol et.

[Kurulum, güncelleme ve kaldırma](GUIDE.md) · [Hata bildir](https://github.com/OrkunElcin/Paper-Reader/issues)
