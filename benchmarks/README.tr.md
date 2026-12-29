[← Paper Reader](../README.tr.md) · [English](README.md)

# Windows’ta PDF performansı

## Paper Reader Rust 0.6.7

**Windows 11** · Paper Reader Rust 0.6.7, SumatraPDF 3.6.1 ve ücretli bir PDF editörü aynı belgelerle denendi. On PDF testinde süre son sekmenin ilk sayfası göründüğünde durdu. Grafikte her satırın ölçeği ayrı.

Rust bu dört testte en az özel fiziksel belleği kullandı. Tek PDF’te fark yalnızca 0,38 MiB oldu. SumatraPDF simge durumundaki pencereyi 4,36 ms daha erken açtı. Ücretli editör daha küçük bir pencerede açıldı. Sayfa görüntülemeyi ölçtük. Yapay zekâ çalıştırmadık. Küçük süre farkları ölçüm belirsizliği içinde kalabilir.

![Sayfanın görünme süresi](../media/rust-067/time.svg)

![Uygulamaya özel fiziksel bellek](../media/rust-067/memory.svg)

[Yöntem ve sonuçlar](windows-rust-067.tr.md) · [Ortancalar](windows-rust-067.csv) · [Denemeler](windows-rust-067-runs.csv) · [Örnekler](windows-rust-067-samples.csv) · [Düzenlemeler](windows-rust-067-edited.csv)

[Önceki Rust ölçümleri](windows-rust-066.tr.md)

<details>
<summary>Arşiv · Paper Reader 2.1.4</summary>

[← Paper Reader](../README.tr.md) · [English](README.md) · [Altı açılış](installed-trials.csv) · [Bellek ve işlemci ölçümleri](installed-timeline.csv)

# Windows’ta 11 sayfalık bir PDF açmak

**26 Aralık 2026** · Windows 11 Pro · Intel Core Ultra 7 155H · 16 GB RAM

Aynı makaleyi **Paper Reader 2.1.4** ve **bir ücretli PDF editörü** ile açtık. Paper Reader sistem tepsisinde hazırdı. Editör her açılışta yeni bir işlem başlattı. Sonuçlar bu bilgisayardaki kurulum için geçerli. Başlangıç ayarları, arka plan görevleri ve güncelleme zamanları sonuçları etkileyebilir.

![Editörün geçici güncelleme işlemi dâhil ilk 25 saniyedeki özel RAM kullanımı](../media/installed.svg)

## Belleği hangi işlem kullandı?

Ücretli editörün güncelleyicisi üç turda 11,38 ile 12,23 saniye arasında çalıştı. Her turda yaklaşık 10 saniye boyunca 1 GiB’nin üzerinde RAM kullandı ve 2 GiB’ye yaklaştı. Editörün ana işleminde tepe değerlerin ortancası 93,6 MiB oldu. **25. saniyede iki uygulama da yardımcılarıyla birlikte yaklaşık 92 MiB kullandı.**

Tablodaki her değer üç açılışın ortancasıdır. İlk pencere, PDF okunabilir hâle gelmeden önce görünebilir.

| Ölçüm | Paper Reader 2.1.4 | Ücretli PDF editörü |
|---|---:|---:|
| İlk pencere | 0,77 sn | 6,36 sn |
| Dosya adının pencere başlığında görünmesi | 0,77 sn | 7,80 sn |
| Ana işlemin en yüksek RAM kullanımı | 70,2 MiB | 93,6 MiB |
| Yardımcılarla en yüksek RAM kullanımı | 92,0 MiB | 2.134,8 MiB |
| 10. saniyede toplam RAM | 91,9 MiB | 2.134,1 MiB |
| 25. saniyede ana işlemin RAM kullanımı | 70,2 MiB | 89,4 MiB |
| 25. saniyede toplam RAM | 92,0 MiB | 92,0 MiB |
| İlk 10 saniyede toplam işlemci süresi | 0,92 sn | 11,05 sn |
| İlk 25 saniyede toplam işlemci süresi | 3,28 sn | 21,09 sn |

## Ölçüm yöntemi

- **Açılış.** Her turda Dosya Gezgini’nde **Birlikte aç** menüsünden önce editörü, sonra Paper Reader’ı seçtik. Aynı 3,98 MiB boyutundaki PDF’yi uygulamaların kendi görünüm ayarlarıyla açtık. Açılışlar arasında pencereyi kapattık. Süreyi uygulama seçildiğinde başlattık. Sohbet, çeviri ve OCR çalıştırmadık.
- **İlk sayfa.** Paper Reader’da ilk sayfanın okunabildiğini 1,04, 1,22 ve 1,18 saniye içinde doğruladık. Editörde ikinci turda 9,44 saniye içinde doğruladık. Diğer iki turda editörün ekran görüntüsü alınamadı. Bu süreler görüntüyü kaydetme gecikmesini de içerdiği için ilk sayfa hızına ilişkin bir oran vermiyoruz.
- **Bellek.** Yaklaşık 51 milisaniyede bir her işlemin kendine özel fiziksel belleğini ölçtük. Paper Reader’ın tepsi ve arka plan yardımcılarını, editörün güncelleme hizmetini ve güncelleyicisini kendi uygulamalarının toplamlarına kattık. Haricî model sunucularını ayrı tuttuk. Her turdaki en yüksek değer, aynı anda çalışan işlemlerin toplamından hesaplandı. Grafikte 50 milisaniye arayla en yakın ölçümlerin ortancası gösteriliyor.
- **İşlemci.** Belirtilen zaman aralığında süreçlerin kullanıcı ve çekirdek modlarında harcadıkları işlemci sürelerini topladık. Birden çok çekirdek çalıştığında bu toplam geçen süreden uzun olabilir. Çok kısa işlemler iki örnek arasına denk gelebilir.
- **Arka plan.** İkinci turda editörün bir işlemi pencere kapandıktan sonra da çalıştı. Bu durum sonraki süreleri etkilemiş olabilir. Önceki işlemin belleğini `prior_editor_excluded_mib` sütununda gösterdik. Bu işlemin RAM ve işlemci tüketimini üçüncü açılışın toplamına katmadık.

## Veriler ve diğer test

[Açılış kayıtları](installed-trials.csv) · [Zaman serisi](installed-timeline.csv) · [Örnek PDF testi](synthetic.tr.md)

CSV dosyalarında E editörü, P ise Paper Reader’ı gösterir. Eksi zaman değerleri seçimden hemen önceki ölçümdür. Sayfa görüntüsü süresinin boş olması, sürenin görsel olarak doğrulanamadığını belirtir.

[4 ve 80 sayfalık örneklerle yapılan ayrı testte](synthetic.tr.md) her iki okuyucu da yeni bir işlem başlattı. O testte farklı bir PDF okuyucu kullandık ve güncelleme hizmetlerini ölçüm dışında tuttuk. İki test farklı kullanım koşullarını gösteriyor.

</details>
