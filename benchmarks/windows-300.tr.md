[Paper Reader](../README.tr.md) · [English](windows-300.md)

# Windows PDF performans testi

**Windows 11** · Paper Reader 3.0.0, SumatraPDF 3.6.1 ve ücretli bir PDF editörü aynı belgelerle denendi. On PDF testinde süre son sekmenin ilk sayfası göründüğünde durdu. Grafikte her satırın ölçeği ayrı.

Paper Reader 3.0.0 sürümünü aynı bilgisayarda yeniden ölçtük. Diğer iki uygulama için aynı dosyalarla yaptığımız önceki ölçümleri kullandık. Ücretli editör daha küçük bir pencerede açıldı. Yapay zekâ çalıştırmadık.

## Sayfanın görünme süresi (ms)

| İşlem | Ücretli PDF editörü | SumatraPDF 3.6.1 | Paper Reader 3.0.0 |
|:--|--:|--:|--:|
| Bir PDF | 5311,97 | 367,08 | 102,41 |
| On PDF | 6956,97 | 2415,94 | 100,26 |
| Sekme değiştir | 210,70 | 55,69 | 42,59 |
| Pencereyi geri getir | 210,97 | 49,67 | 50,91 |

![Sayfanın görünme süresi](../media/reader-300/time.svg)

## Özel fiziksel bellek (MiB)

| İşlem | Ücretli PDF editörü | SumatraPDF 3.6.1 | Paper Reader 3.0.0 |
|:--|--:|--:|--:|
| Bir PDF | 64,34 | 11,39 | 10,66 |
| On PDF | 82,48 | 95,52 | 13,77 |
| Sekme değiştir | 502,89 | 96,99 | 16,39 |
| Pencereyi geri getir | 448,96 | 96,43 | 19,69 |

![Uygulamaya özel fiziksel bellek](../media/reader-300/memory.svg)

[Ortancalar](windows-300.csv) · [Denemeler](windows-300-runs.csv) · [Örnekler](windows-300-samples.csv)

## Ölçüm yöntemi

- Tek bilgisayarda Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc ve Windows 11 Pro kullandık. Ekran 2880 × 1800, ölçek %200 idi. Paper Reader ve SumatraPDF’nin pencere iç alanları 2640 × 1624, ücretli editörün (2025.3.0.35737) açılış alanı 1438 × 1006 idi. Geçiş ölçümlerinde işaretleri görebilmek için editörü 2880 × 1704 boyutuna büyüttük ve ısınma turunda her belgeyi sayfaya sığdırdık. Uygulama ayarları ve ekrandaki sayfa boyutları farklıydı.

- Aynı işaretli kopyaları aynı sırayla kullandık ve dosya özetlerini doğruladık. Tek PDF 11 sayfaydı. On PDF toplam 501 sayfa ve 48.479.866 bayttı. Uygulamanın başlatılmasından uygulama penceresinde beklenen renk şeridinin algılanmasına kadar geçen süreyi ölçtük. Pencere bulunduğunda arka planda da ölçüm yapıldı. Ücretli editörde sayfa ve bellek örneği alınamayan bir toplu açılış denemesi tekrarlandı. Arka planda sekmeler yüklenmeye devam edebilir. Örneklerde belgeler, ekran görüntüleri ve dosya yolları yok.

- Açılış başına beş yeni işlemin ortancasını aldık. Paper Reader ve SumatraPDF için her denemede ayrı profil kullandık. Ücretli editör kendi ayarlarıyla çalıştı. İşletim sisteminin dosya önbelleğini temizlemedik. Uygulamaları ayrı oturumlarda çalıştırdık. Her senaryoda açılış süreleri değişkenlik gösterebilir.

- Bir ısınma turundan sonra arka arkaya on sekme geçişini ölçtük. Tuşun işlenmesi ve sayfanın algılanması süreye dahil. Ücretli editörün ek başlangıç sekmesine geçişini süreye katmadık. İlk geçiş bu sekmeden birinci belgeye, diğer iki uygulamada onuncu belgeden birinci belgeye yapıldı. İşaretlerin okunamadığı ön denemeler dahil edilmedi. Test pencerelerine Ctrl+Tab, [SumatraPDF’e Ctrl+PageDown](https://www.sumatrapdfreader.org/docs/Keyboard-shortcuts) gönderdik. Düzenleme yapmadan pencereyi beş kez simge durumuna küçültüp her seferinde yaklaşık üç saniye sonra açtık. Sonuçlar ortanca değerlerdir. Örnekleme ve ekranın yenilenmesi hassasiyeti sınırlar.

- Ana işlemin ve alt işlemlerinin kendilerine özel fiziksel belleğini yaklaşık 250 ms aralıklarla örnekledik. Açılışta ve geri getirmede sayfa göründükten sonraki 2–4 saniye arasının, sekme geçişlerinde tüm turun ortancasını aldık. Paylaşılan sayfalar, ayrı GPU belleği ve bağımsız güncelleyici hariç. Yapay zekâ çalıştırmadık. Kısa işlemleri ölçtük. Uzun düzenleme oturumlarındaki en yüksek bellek tüketimi farklı olabilir.

[Önceki ölçümler ve düzenleme testleri](windows-067.tr.md)
