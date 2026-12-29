[Paper Reader](../README.tr.md) · [English](windows-066.md)

# Paper Reader 0.6.6 · Windows

Pencere üç saniye küçültüldükten sonra düzenlenen sayfa Paper Reader 0.6.6’da **53,04 ms**, 0.6.5’te **92,25 ms** içinde geri geldi. Ortanca bekleme süresi **%42,5 kısaldı**. Beşer denemede süreler sırasıyla 45,95–59,49 ms ve 83,35–107,73 ms aralığındaydı.

Önceki sürüm küçültülünce çizilmiş sayfayı bırakıyordu. Pencere ve belge aynı kalsa bile geri dönüşte sayfa yeniden çiziliyordu. Yeni sürüm hazır görüntüyü en fazla 15 saniye tutuyor. Geçici çizim alanı ve arka plandaki işlem önbelleği hemen bırakılıyor. Sayfa görüntülerinin toplamı en fazla 16 MiB ve boş RAM 768 MiB üzerinde olmalı. Süre dolarsa, görünüm veya boyut değişirse sayfa yeniden çiziliyor.

Hazır görüntünün bellek maliyeti var. Küçültülmüş durumda özel fiziksel bellek 16,30 MiB’dan 22,12 MiB’a çıktı. Her küçültmenin 0,6–2,6 saniye arasındaki örneklerinin ortancası, sonra beş denemenin ortancası alındı. Pencere geri geldikten sonra değerler 21,69 ve 22,12 MiB oldu.

İki Paper Reader sürümü aynı Windows bilgisayarda ölçüldü. 2.2.4 önizlemesinin değerleri önceki testten alındı. Değişiklik pencerenin geri gelmesine odaklanıyor. Açılış ve sekme geçişindeki küçük farklar denemeler arasında değişebilir.

| İşlem | 0.6.5 ms | 0.6.6 ms | 2.2.4 ms | 0.6.5 MiB | 0.6.6 MiB | 2.2.4 MiB |
|:--|--:|--:|--:|--:|--:|--:|
| Tek PDF | 99,83 | 95,28 | 509,23 | 11,10 | 11,21 | 72,53 |
| On PDF, son sekme | 138,33 | 120,94 | 806,93 | 13,93 | 14,21 | 110,91 |
| Sekme geçişi | 42,69 | 35,94 | 43,14 | 16,75 | 15,60 | 79,93 |
| Düzenleme sonrası geçiş | 42,78 | 37,86 | 52,38 | 27,38 | 20,44 | 81,57 |
| Pencereyi geri getir | 92,25 | 53,04 | 65,48 | 21,69 | 22,12 | 75,95 |

![Sayfanın görünme süresi](../media/reader-066/time.svg)

![Uygulamaya özel fiziksel bellek](../media/reader-066/memory.svg)

[Ölçümler](windows-066.csv) · [Beşer deneme](windows-066-runs.csv) · [Sekme geçişleri](windows-066-switches.csv) · [Ham örnekler](windows-066-samples.csv) · [Ücretli editör karşılaştırması](windows-065.tr.md)

## Yöntem ve sınırlamalar

Her açılış senaryosu beş tur tekrarlandı. Her turda sürümlerin sırası ters çevrildi. Grafikte bu serilerin ortancaları var. 0.6.6 ile seri öncesi yapılan ilk tek PDF denemesi 400,22 ms sürdü. Bunun 295,66 ms’si sürecin başlatılması sırasında geçti. Bu ölçüm ham örneklerde ayrı gösteriliyor. 0.6.5’in ilk ölçümü 119,79 ms idi. On PDF serisindeki en uzun süre olan 411,07 ms de 0.6.6 sonuçlarına dahil edildi. İşletim sisteminin disk önbelleği temizlenmedi.

- Windows 11 Pro, Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc. Ekran 2880 × 1800 ve ölçek %200. Her iki Paper Reader sürümünün pencere iç alanı 2640 × 1624, ücretli düzenleyicininki 2880 × 1704 piksel.
- Aynı sıradaki işaretli on PDF kopyası toplam 501 sayfa ve 48.479.866 bayt. Dosya özetleri öncesinde ve sonrasında doğrulandı. Belgeler ve ekran görüntüleri paylaşılmadı.
- Açılış, son sekmenin ilk sayfa işareti pencerede göründüğünde tamamlandı. Bu süre 501 sayfanın tamamının çizilmesini kapsamıyor. Her Paper Reader sürümünde beş geri dönüşün ortancası alındı. Eski C++ sürümünde her açılış ve geri dönüş bir kez ölçülmüştü.
- Bir ısınma turundan sonra on Ctrl+Tab işleminin ortancası hesaplandı. Her sekmeye aynı 480 × 264 görsel sıkıştırılmamış bitmap olarak yapıştırıldı, kaydedilmedi. İkinci turda görseller ve yaklaşık üç saniye küçültme sonrası son görsel kontrol edildi.
- Paper Reader denemesinde Ctrl+Tab doğrudan test penceresinin giriş kuyruğuna gönderildi. Uygulama penceresinden sayfa işareti okundu. Geçmiş testlerin ön plan ve klavye otomasyonu farklıydı. Odak kaybı ücretli düzenleyicinin geçmiş açılış sürelerine dahildir. Özellikle küçük farklar tek başına hızlanma kanıtı değildir.
- Bellek ölçümü ana süreç ve alt süreçlerin özel fiziksel belleğinin ortancasıdır. Yaklaşık 250 ms aralıklarla, açılış ve dönüşten 2–4 saniye sonra, geçişlerdeyse ilk komuttan son sayfaya kadar örneklendi. Paylaşılan sayfalar ve bağımsız güncelleyici hariç. Yapay zekâ çalıştırılmadı.

## 15 saniye sonra

Düzenleme yapılmamış on PDF ile yapılan ayrı denemede küçültülmüş pencerenin özel bellek ortancası 2–13. saniyelerde 11,28 MiB, 16–18. saniyelerde 6,43 MiB oldu. 18,5 saniye sonra aynı sayfa yeniden göründü. Bu deneme süre sınırını kontrol ediyor ve düzenlenmiş sekmelerle yapılan beş geri dönüşün dışında tutuldu.

## Ücretli editörle geçmiş ölçümlere dayalı karşılaştırma

Aşağıda yalnızca Paper Reader 0.6.6 için yeni ölçümler kullanıldı. Ücretli editörün geçmiş açılış süreleri odaklanma gecikmesini de içeriyor. [Önceki yöntem](windows-224.md) · [Değerler](windows-066-paid.csv)

![Süre](../media/reader-066/time-paid.svg)

![Bellek](../media/reader-066/memory-paid.svg)
