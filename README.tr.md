[English](README.md) · **Türkçe** 　/　 [İndir](#kurulum-paketleri) · [Özellikler](#özellikler) · [Performans](#performans) · [Kurulum](GUIDE.md)

![Paper Reader — Windows ve Linux için PDF okuyucu](media/cover.svg)

**Paper Reader**, bir makaleyi okurken not alabileceğin, seçtiğin metni Türkçeye çevirebileceğin ve yanıtların kaynağına dönebileceğin bir **PDF okuyucu**. Okumak, not almak ve belgede arama yapmak için hesap açman gerekmez.

## Kurulum paketleri

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.0/PaperReader-2.2.0-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Windows kurulumunu indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.deb"><img src="media/debian.svg" width="32%" alt="Linux DEB paketini indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Linux arşivini indir"></a>
</p>

**Windows 2.2.0** · Windows 10 (1809+) ve 11 x64 · **Linux 2.1.4** · x86-64 · [Sistem gereksinimleri ve SHA-256](GUIDE.md#downloads) · [Sürüm notları](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.0)

**Windows 2.2.0’daki yenilikler** · Büyük PDF’lerde metin arama hızlandı ve sayfalar arasında gezinirken bellek kullanımı azaldı. Sohbet, çeviri, OCR ve Word’e aktarma artık Python gerektirmiyor.

Paketlerde doğrulanmış yayıncı imzası yok. Önceki GitHub hesabından yüklediysen güncellemeleri yeni adresten almak için bu paketi bir kez elle kur. Bu sürüm için macOS paketi yok.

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
| Optik karakter tanıma (OCR) ile taranmış sayfalarda arama yap. Belgenin tamamını veya bir sayfa aralığını seç. | Ollama üzerinden yerel Qwen kullanabilir veya desteklenen bir bulut hesabı bağlayabilirsin. Model indirme boyutu ve kullanım sınırları seçimine bağlıdır. |

Görsellerde İngilizce arayüz ve örnek belgeler kullanıldı. Bir görseli büyütmek için üzerine tıkla. Wayland’da masaüstünün onayladığı klavye kısayolunu kullan.

## Performans

Aynı 11 sayfalık makaleyi Windows 11’de **Paper Reader 2.1.4** ve **bir ücretli PDF editörü** ile üçer kez açtık. Paper Reader sistem tepsisinde hazırdı. Editör her açılışta yeni bir işlem başlattı.

[![İlk 25 saniyede bellek kullanımı. Editörün güncelleyicisi kısa süreyle yaklaşık 2 GiB kullandı. 25. saniyede iki uygulama da yaklaşık 92 MiB kullandı.](media/installed.svg)](benchmarks/README.tr.md)

İlk pencerenin görünme süresinin ortancası Paper Reader’da **0,77 saniye**, editörde **6,36 saniyeydi**. Editörün güncelleyicisi geçici olarak yaklaşık 2 GiB kullandı. **25. saniyede her iki uygulama da** yardımcılarıyla birlikte **yaklaşık 92 MiB** kullanıyordu.

[Ölçüm yöntemi ve sonuçlar](benchmarks/README.tr.md) · [Altı açılışın verileri](benchmarks/installed-trials.csv) · [4 ve 80 sayfalık örneklerle ayrı test](benchmarks/synthetic.tr.md)

## İlk belgeni aç

1. Kurulumun sonunda **Uygulamalı turu başlat** seçeneğini işaretle. Daha sonra **Yardım → Uygulamalı tur** yoluyla da açabilirsin.
2. Bir PDF’yi pencereye sürükle. Bir paragraf seçip soru sor veya sohbet panelinden **Türkçe özetle** seçeneğini kullan. Özet için bir model gerekir.
3. Tarayıcıda bir yazı seçip kısayola bas. **Sayfayı özetle** seçeneğinde uygulamanın alabildiği metni kontrol et. Eksik bölümleri ekledikten sonra onayla.

**Gizlilik.** Çevrimiçi çeviriyi etkinleştirirsen çevrilecek metin Google’a gönderilebilir. Bulut modelleri sorunu ve ilgili bölümleri seçtiğin sağlayıcıya iletebilir. Hassas belgeler için çevrimdışı çeviriyi ve yerel modeli kullan. Önemli bilgileri kaynak sayfadan kontrol et.

[Kurulum, güncelleme ve kaldırma](GUIDE.md) · [Hata bildir](https://github.com/OrkunElcin/Paper-Reader/issues)
