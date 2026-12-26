[English](README.md) · **Türkçe** 　/　 [İndir](#kurulum-paketleri) · [Özellikler](#özellikler) · [Performans](#performans) · [Kurulum](GUIDE.md)

![Paper Reader — Windows ve Linux için PDF okuyucu](media/cover-tr.svg)

**Paper Reader**, bir makaleyi okurken not alabileceğin, seçtiğin metni Türkçeye çevirebileceğin ve yanıtların kaynağına dönebileceğin bir **PDF okuyucu**. Okumak, not almak ve belgede arama yapmak için hesap açman gerekmez.

## Kurulum paketleri

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Windows-Setup.exe"><img src="media/windows-tr.svg" width="32%" alt="Windows kurulumunu indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.deb"><img src="media/debian-tr.svg" width="32%" alt="Linux DEB paketini indir"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.tar.gz"><img src="media/archive-tr.svg" width="32%" alt="Linux arşivini indir"></a>
</p>

**2.1.4** · Windows 10 (1809+) ve 11 x64 · Linux x86-64 · [Sistem gereksinimleri ve SHA-256](GUIDE.md#paper-reader-214) · [Sürüm notları](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.1.4)

Paketlerde doğrulanmış yayıncı imzası yok. Önceki GitHub hesabından yüklediysen güncellemeleri yeni adresten almak için bu paketi bir kez elle kur. Bu sürümün macOS paketi henüz hazır değil.

[![Paper Reader ile PDF okuma, bölüm başlıkları ve sohbet paneli](media/reader-tr.png)](media/reader-tr.png)

## Özellikler

| PDF’ye not ekle | Kaynağı kontrol et |
| :--- | :--- |
| [![Mavi çerçeveyle işaretlenmiş tablo ve not](media/annotation-tr.png)](media/annotation-tr.png) | [![Örnek sorunun ilk sayfadaki kaynak metni](media/source-tr.png)](media/source-tr.png) |
| Bir cümleyi vurgula, tabloyu çerçeve içine al veya sayfanın üzerine not yaz. | Sorunu sorup sayfa bağlantısını aç. Burada **Yalnızca kaynak alıntıları** seçeneğiyle model kullanmadan ilgili paragraf bulundu. |

| Seçili metni çevir | Teknik terimleri karşılaştır |
| :--- | :--- |
| [![Çevrimdışı çeviride 80 °C ve 65 °C değerleri](media/translate-tr.png)](media/translate-tr.png) | [![Creep ve creep resistance için Türkçe karşılıklar](media/glossary-tr.png)](media/glossary-tr.png) |
| Başka bir uygulamada metni seçip Windows veya Linux X11’de **Ctrl + sağ tık** kullan. Çevrimdışı İngilizce-Türkçe çeviri pakete dahildir. | İngilizce ve Türkçe karşılıkları yan yana gör. Yerleşik 5.033 terimde internetsiz arama yapabilirsin. [Sözlük kaynakları](GUIDE.md#technical-glossary) |

| Taranmış belgeyi gece modunda oku | Modelini seç |
| :--- | :--- |
| [![Gece modunda Türkçe ve İngilizce OCR ayarları](media/night-tr.png)](media/night-tr.png) | [![Yerel model ve bulut seçenekleri](media/models-tr.png)](media/models-tr.png) |
| Optik karakter tanıma (OCR) ile taranmış sayfalarda arama yap. Belgenin tamamını veya bir sayfa aralığını seç. | Ollama üzerinden yerel Qwen kullanabilir veya desteklenen bir bulut hesabı bağlayabilirsin. Model indirme boyutu ve kullanım sınırları seçimine bağlıdır. |

Görüntüleri büyütmek için üzerlerine tıkla. Örnek belgelerdeki veriler eğitim amaçlıdır. Wayland’da masaüstünün onayladığı klavye kısayolunu kullan.

## Performans

**Paper Reader 2.1.4 ve Foxit PDF Reader 2026.2.2** aynı Windows 11 bilgisayarda karşılaştırıldı. İki belgede de ilk sayfa Paper Reader’da daha erken göründü. Foxit’in penceresi daha önce açıldı ve Foxit daha az RAM kullandı.

[![4 ve 80 sayfalık PDF’lerde ilk sayfa süresi, RAM, ilk pencere ve işlemci süresi](media/comparison-tr.svg)](benchmarks/README.tr.md)

Her değer sekiz ölçümün ortancasıdır. Pencere boyutları farklıydı. Test sırasında yapay zekâ modeli yüklenmedi. [Ölçüm yöntemi ve tüm sonuçlar](benchmarks/README.tr.md) · [Ham veriler](benchmarks/windows-2.1.4.csv)

## İlk belgeni aç

1. Kurulumun sonunda **Uygulamalı turu başlat** seçeneğini işaretle. Daha sonra **Yardım → Uygulamalı tur** yoluyla da açabilirsin.
2. Bir PDF’yi pencereye sürükle. Bir paragraf seçip soru sor veya sohbet panelinden **Türkçe özetle** seçeneğini kullan. Özet için bir model gerekir.
3. Tarayıcıda bir yazı seçip kısayola bas. **Sayfayı özetle** seçeneğinde uygulamanın alabildiği metni kontrol et. Eksik bölümleri ekledikten sonra onayla.

**Gizlilik.** Çevrimiçi çeviriyi etkinleştirirsen çevrilecek metin Google’a gönderilebilir. Bulut modelleri sorunu ve ilgili bölümleri seçtiğin sağlayıcıya iletebilir. Hassas belgeler için çevrimdışı çeviriyi ve yerel modeli kullan. Önemli bilgileri kaynak sayfadan kontrol et.

[Kurulum, güncelleme ve kaldırma](GUIDE.md) · [Hata bildir](https://github.com/OrkunElcin/Paper-Reader/issues)
