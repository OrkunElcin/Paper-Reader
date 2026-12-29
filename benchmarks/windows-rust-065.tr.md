[Paper Reader](../README.tr.md) · [English](windows-065.md)

# Paper Reader 0.6.5 · Windows

Windows üzerinde **Paper Reader 0.6.5** ile 11 sayfalık tek PDF **0,120 sn** içinde göründü. On PDF ile başlatıldığında son sekme **0,137 sn** içinde görüntülendi. Sekme geçişlerinin ortancası **35,0 ms**, her sekmede kaydedilmemiş bir görsel varken **46,5 ms** oldu. Küçültülen pencereyi geri getirme süresi eski ölçümde 65,5 ms, Paper Reader’ta **91,2 ms** idi.

Yalnızca Paper Reader yeniden ölçüldü. 2.2.4 önizlemesi ve ücretli düzenleyicinin sonuçları geçmiş oturumlara ait. Önbellek, odak ve tuş gönderme yöntemi sonuçları etkileyebilir.

![Sayfa gösterim süresi](../media/reader-065/time.svg)

![Özel bellek](../media/reader-065/memory.svg)

| İşlem | Paper Reader ms | 2.2.4 ms | Ücretli ms | Paper Reader MiB | 2.2.4 MiB | Ücretli MiB |
|:--|--:|--:|--:|--:|--:|--:|
| Tek PDF | 119,79 | 509,23 | 7357,55 | 10,84 | 72,53 | 91,78 |
| On PDF, son sekme | 137,11 | 806,93 | 8645,04 | 14,34 | 110,91 | 106,07 |
| Sekme değişimi | 35,02 | 43,14 | 316,44 | 16,78 | 79,93 | 351,67 |
| Düzenleme sonrası | 46,48 | 52,38 | 332,60 | 24,05 | 81,57 | 356,52 |
| Pencereyi geri getir | 91,23 | 65,48 | 534,39 | 22,05 | 75,95 | 348,05 |

[Ölçümler](windows-065.csv) · [Sekme süreleri](windows-065-switches.csv) · [Ham örnekler](windows-065-samples.csv) · [Önceki test](windows-224.md)

## Yöntem ve sınırlamalar

- Windows 11 Pro, Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc. Ekran 2880 × 1800 ve ölçek %200. Her iki Paper Reader sürümünün pencere iç alanı 2640 × 1624, ücretli düzenleyicininki 2880 × 1704 piksel.
- Aynı sıradaki işaretli on PDF kopyası toplam 501 sayfa ve 48.479.866 bayt. Dosya özetleri öncesinde ve sonrasında doğrulandı. Belgeler ve ekran görüntüleri paylaşılmadı.
- Açılış ve geri getirme başına tek gözlem yapıldı. İlk sayfanın işaretinin pencere yüzeyinde okunması beklendi. Son sekmenin görünmesi bütün sayfaların işlendiği anlamına gelmez. Disk önbelleği boşaltılmadı.
- Bir ısınma turundan sonra on Ctrl+Tab işleminin ortancası hesaplandı. Her sekmeye aynı 480 × 264 görsel sıkıştırılmamış bitmap olarak yapıştırıldı, kaydedilmedi. İkinci turda görseller ve yaklaşık üç saniye küçültme sonrası son görsel kontrol edildi.
- Paper Reader denemesinde Ctrl+Tab doğrudan test penceresinin giriş kuyruğuna gönderildi. Uygulama penceresinden sayfa işareti okundu. Geçmiş testlerin ön plan ve klavye otomasyonu farklıydı. Odak kaybı ücretli düzenleyicinin geçmiş açılış sürelerine dahildir. Özellikle küçük farklar tek başına hızlanma kanıtı değildir.
- Bellek ölçümü ana süreç ve alt süreçlerin özel fiziksel belleğinin ortancasıdır. Yaklaşık 250 ms aralıklarla, açılış ve dönüşten 2–4 saniye sonra, geçişlerdeyse ilk komuttan son sayfaya kadar örneklendi. Paylaşılan sayfalar ve bağımsız güncelleyici hariç. Yapay zekâ çalıştırılmadı.
