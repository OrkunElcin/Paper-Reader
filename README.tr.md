[English](README.md) · **Türkçe** 　/　 [İndir](#kurulum-paketleri) · [Özellikler](#özellikler) · [Performans](#performans) · [Kurulum](GUIDE.md)

![Paper Reader — Windows ve Linux için PDF okuyucu](media/cover.svg)

**Paper Reader**, bir makaleyi okurken not alabileceğin, seçtiğin metni Türkçeye çevirebileceğin ve yanıtların kaynağına dönebileceğin bir **PDF okuyucu**. Okumak, not almak ve belgede arama yapmak için hesap açman gerekmez.

## Kurulum paketleri

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.3/PaperReader-2.2.3-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Windows kurulumunu indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.deb"><img src="media/debian.svg" width="32%" alt="Linux DEB paketini indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Linux arşivini indir"></a>
</p>

**Windows 2.2.3** · Windows 10 (1809+) ve 11 x64 · **Linux 2.2.1** · x86-64 · [Sistem gereksinimleri ve SHA-256](GUIDE.md#downloads) · [Sürüm notları](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.3)

**Windows güncellemesi** · Windows 2.2.3 sürümünde iki Qwen süresini de **Ayarlar** bölümünden değiştirebilirsiniz. Süreler Review Research Studio 3.0.4 ile ortaktır. Varsayılan ayarlarda Qwen, bellek azsa 45 saniye boşta kaldığında uyur ve 300 saniye kullanılmadığında kapanır.

Paketlerde doğrulanmış yayıncı imzası yok. Önceki GitHub hesabından yüklediysen güncellemeleri yeni adresten almak için bu paketi bir kez elle kur. Bu sürüm için macOS paketi yok. Mac sürümü için Apple Silicon (M1 veya sonrası) ve macOS 15 ya da üzeri gerekiyor. Intel işlemcili Mac’ler desteklenmiyor.

[![Paper Reader ile PDF okuma, bölüm başlıkları ve sohbet paneli](media/reader.png)](media/reader.png)

## Özellikler

| PDF’ye not ekle | Kaynağı kontrol et |
| :--- | :--- |
| [![Mavi çerçeveyle işaretlenmiş tablo ve not](media/annotation.png)](media/annotation.png) | [![Örnek sorunun ilk sayfadaki kaynak metni](media/source.png)](media/source.png) |
| Bir cümleyi vurgula, tabloyu çerçeve içine al veya sayfanın üzerine not yaz. | Sorunu sorup sayfa bağlantısını aç. Burada **Yalnızca kaynak alıntıları** seçeneğiyle model kullanmadan ilgili paragraf bulundu. |

| Seçili metni çevir | Teknik terimleri karşılaştır |
| :--- | :--- |
| [![Çevrimdışı çeviride 80 °C ve 65 °C değerleri](media/translate.png)](media/translate.png) | [![Creep ve creep resistance için Türkçe karşılıklar](media/glossary.png)](media/glossary.png) |
| Başka bir uygulamada metni seçip Windows veya Linux X11’de **Ctrl + sağ tık** kullan. Çevrimdışı İngilizce-Türkçe çeviri pakete dahildir. | İngilizce ve Türkçe karşılıkları yan yana gör. Yerleşik 5.033 terimde internetsiz arama yapabilirsin. [Sözlük kaynakları](GUIDE.md#technical-glossary) |

| Taranmış belgeyi gece modunda oku | Modelini seç |
| :--- | :--- |
| [![Gece modunda Türkçe ve İngilizce OCR ayarları](media/night.png)](media/night.png) | [![Yerel model ve bulut seçenekleri](media/models.png)](media/models.png) |
| Optik karakter tanıma (OCR) ile taranmış sayfalarda arama yap. Belgenin tamamını veya bir sayfa aralığını seç. | llama.cpp ile yerel Qwen kullanabilir veya desteklenen bir bulut hesabı bağlayabilirsin. Model indirme boyutu ve kullanım sınırları seçimine bağlıdır. |

Görsellerde İngilizce arayüz ve örnek belgeler kullanıldı. Bir görseli büyütmek için üzerine tıkla. Wayland’da masaüstünün onayladığı klavye kısayolunu kullan.

## Performans

**Paper Reader’ın yerel önizleme sürümünü** aynı Windows bilgisayarda bir ücretli PDF editörüyle karşılaştırdık. İki uygulamada da toplam 501 sayfalık aynı 10 PDF’yi kullandık. Ölçümler önceki önizleme sürümüne aittir.

[![Açılış, sekme değiştirme ve pencereyi geri getirme süreleri](media/time-10-tabs.svg)](benchmarks/preview-windows.md)

On PDF’nin her birine birer görsel ekledik. Değişiklikleri kaydetmeden yaptığımız on sekme geçişinin ortanca süresi Paper Reader’da **100 ms**, diğer editörde **333 ms** oldu. Dosya açılışını ve pencereyi geri getirmeyi her senaryoda birer kez ölçtük.

[![Beş işlem sırasında yardımcı süreçler dahil özel RAM kullanımı](media/memory-10-tabs.svg)](benchmarks/preview-windows.md)

Paper Reader ve yardımcıları tek PDF açılışında **72 MiB**, on PDF açılışında **112 MiB** özel RAM kullandı. Diğer editörde bu değerler sırasıyla **92 MiB** ve **106 MiB** oldu. Düzenlenmiş sekmeler arasında geçerken Paper Reader **75 MiB**, diğer editör **357 MiB** kullandı. Ayrı çalışan güncelleyiciyi grafiklere dahil etmedik. İki uygulamanın pencere boyutları ve yakınlaştırma oranları farklıydı.

[Yöntem ve sonuçlar](benchmarks/preview-windows.md) · [Ölçümler (CSV)](benchmarks/windows-10-tabs.csv) · [Önceki 2.1.4 testi](benchmarks/README.tr.md)

## İlk belgeni aç

1. Kurulumun sonunda **Uygulamalı turu başlat** seçeneğini işaretle. Daha sonra **Yardım → Uygulamalı tur** yoluyla da açabilirsin.
2. Bir PDF’yi pencereye sürükle. Bir paragraf seçip soru sor veya sohbet panelinden **Türkçe özetle** seçeneğini kullan. Özet için bir model gerekir.
3. Tarayıcıda bir yazı seçip kısayola bas. **Sayfayı özetle** seçeneğinde uygulamanın alabildiği metni kontrol et. Eksik bölümleri ekledikten sonra onayla.

**Gizlilik.** Çevrimiçi çeviriyi etkinleştirirsen çevrilecek metin Google’a gönderilebilir. Bulut modelleri sorunu ve ilgili bölümleri seçtiğin sağlayıcıya iletebilir. Hassas belgeler için çevrimdışı çeviriyi ve yerel modeli kullan. Önemli bilgileri kaynak sayfadan kontrol et.

[Kurulum, güncelleme ve kaldırma](GUIDE.md) · [Hata bildir](https://github.com/OrkunElcin/Paper-Reader/issues)
