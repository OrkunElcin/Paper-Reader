[← Paper Reader](README.md) · [Türkçe](README.tr.md) · [Benchmark](benchmarks/windows-300.md)

# Download and setup guide

[Installation](#installation) · [First paper](#first-paper) · [Technical glossary](#technical-glossary) · [Uninstall](#uninstall-paper-reader)

## Downloads

| Paper Reader | Size | Verify |
|:--|--:|:--|
| [Windows x64 · 3.0.33 · Vision](https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.33/PaperReader-3.0.33-Windows-x64-Setup.exe) | 78.0 MB | [SHA-256](https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.33/PaperReader-3.0.33-Windows-x64-Setup.exe.sha256) |
| [Linux x64 · 3.0.24](https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.24/PaperReader-3.0.24-Linux-x64.tar.gz) | 100.2 MB | [SHA-256](https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.24/PaperReader-3.0.24-Linux-x64.tar.gz.sha256) |

These packages are unsigned. Check the SHA-256 value against the matching file. GitHub’s automatic source archives contain the public website. The application source is private.

## Opening a paper by ID

Choose **File → Open by ID** and enter the DOI. Paper Reader checks for an accessible PDF. Use your campus connection or university VPN if available. When a publisher asks you to sign in, use the university access window. Access depends on the publisher and your institution. Some providers may require you to select the PDF link in that window.

The tab holds a temporary copy. Closing an unmodified tab removes that copy. **Save** creates a file in Downloads, adding a number if the name already exists. **Save As** lets you select the destination. After saving, use **File → Info → Open file location** to visit the folder.

Windows uses WebView2 for university sign-in. Linux uses Python 3 for Open by ID and WebKitGTK for sign-in. On Ubuntu 24.04 the packages are `python3`, `python3-gi` and `gir1.2-webkit2-4.1`.

**Türkçe** · **Dosya → Kimlikle aç** bölümüne DOI’yi girin. Paper Reader erişilebilir bir PDF arar. Varsa kampüs ağına veya okul VPN’ine bağlanın. Yayıncı giriş isterse üniversite erişimi penceresini kullanın. Erişim kurumunuzun aboneliğine ve yayıncıya bağlıdır. Bazı yayıncılarda aynı pencerede PDF bağlantısını seçmeniz gerekebilir.

Değişiklik yapmadan sekmeyi kapatırsanız geçici kopya silinir. İlk **Kaydet** dosyayı İndirilenler’e kaydeder, aynı ad kullanılıyorsa dosya adına numara ekler. **Farklı Kaydet** ile konumu siz seçersiniz. Kaydettikten sonra **Dosya → Bilgi → Dosya konumunu aç** ile klasöre ulaşabilirsiniz.

Windows’ta üniversite girişi WebView2 kullanır. Linux’ta kimlikle açmak için Python 3, üniversite girişi için WebKitGTK gerekir. Ubuntu 24.04’te ilgili paketler `python3`, `python3-gi` ve `gir1.2-webkit2-4.1` adlarını taşır.

## Saving PDF edits

For local files, **Ctrl+S** saves to the open PDF. **Ctrl+Shift+S** opens **Save As** and switches to the file you choose. When closing a tab or window, choose **Save to existing PDF** to update the open file or **Save to new PDF** to write a separate copy. **Discard changes** drops unsaved edits. **Cancel** returns to the document.

Yerel dosyalarda **Ctrl+S** açık PDF’ye kaydeder. **Ctrl+Shift+S** ile **Farklı Kaydet** penceresini açabilir ve seçtiğiniz dosyada çalışmaya devam edebilirsiniz. Kapatırken **Mevcut PDF’ye kaydet** açık dosyayı günceller. **Yeni PDF’ye kaydet** ayrı bir kopya oluşturur. Kaydedilmemiş değişiklikleri silebilir veya kapatmayı iptal edip belgeye dönebilirsiniz.

### Editing annotations

Right-click selected text to highlight, underline or strike it through. Click a mark and drag either blue handle. To extend to another page, use continuous view and drag toward the edge of the window. **Ctrl+Z** undoes the change across all affected pages. To edit it later, select the part on the page you want to change.

Select an annotation and use **Ctrl+C**, **Ctrl+X** and **Ctrl+V** to copy, cut and paste within Paper Reader.

**Türkçe** · Seçili metne sağ tıklayarak metni vurgulayabilir, altını veya üstünü çizebilirsiniz. İşarete tıklayıp mavi tutamaçlardan birini sürükleyin. Başka bir sayfaya geçmek için sürekli görünümde pencerenin kenarına doğru sürükleyin. **Ctrl+Z** ile tüm hareketi geri alabilirsiniz. Daha sonra düzenlemek için değiştirmek istediğiniz sayfadaki işareti seçin.

Paper Reader içinde bir işaretlemeyi seçip **Ctrl+C**, **Ctrl+X** ve **Ctrl+V** ile kopyalayabilir, kesebilir ve yapıştırabilirsiniz.

## Forms and digital signatures on Windows

Click a fillable field to enter text. Use the formatting controls to set the font, size and color for that field. Save your changes before signing.

Click an empty signature field or press **Ctrl+Shift+D**. Choose a Windows signing certificate, open a PFX/P12 file or use **Create ID** to make a self-signed personal ID. Recipients may need to verify a personal ID separately. Use **Configure style…** to preview the appearance. **Save signature** keeps the style for later. To sign the document, select a field and choose **Sign and save as…**. The original stays open.

**Türkçe** · Yazmak için doldurulabilir bir alana tıklayın. Yazı tipini, boyutunu ve rengini her alan için ayrı ayarlayabilirsiniz. İmzalamadan önce değişikliklerinizi kaydedin.

Boş imza alanına tıklayın veya **Ctrl+Shift+D** tuşlarına basın. Bir Windows sertifikası seçin, PFX/P12 dosyası açın veya **Kimlik oluştur** ile kendinden imzalı bir kişisel kimlik oluşturun. Alıcının bu kimliği ayrıca doğrulaması gerekebilir. **Stili düzenle…** ile önizlemeyi kontrol edin. **İmzayı kaydet** seçeneği görünümü daha sonra kullanmak üzere saklar. Belgeyi imzalamak için alanı seçip **İmzala ve kaydet…** düğmesine tıklayın. İmzalı PDF ayrı bir dosyaya kaydedilir ve özgün belge açık kalır.

## Printing and saving selected pages on Windows

Press **Ctrl+P** and choose **All**, **Current** or **Custom**. For example, type `1-3, 5` to select four pages. Check the preview and thumbnails before printing. Use **Save as PDF** with **Original page size** to copy those pages directly from a PDF. Choose a printer for paper output or use **Ctrl+Shift+P** for the Windows dialog.

**Windows’ta yazdırma ve seçili sayfaları kaydetme**

**Ctrl+P** ile yazdırma ekranını açın. **Özel** alanına `1-3, 5` yazarsanız dört sayfa seçilir. Önizlemeyi ve küçük resimleri kontrol edin. Sayfaları doğrudan kaynak PDF’den kopyalamak için **PDF olarak kaydet** ve **Özgün sayfa boyutu** seçeneklerini kullanın. Kâğıt çıktı için bir yazıcı seçin. **Ctrl+Shift+P** Windows’un yazdırma penceresini açar.

## Installation

### Windows x64

Save your edits, close Paper Reader and run the setup file. You can keep 2.2.6 installed. Select **Paper Reader** in Windows Settings → Apps → Installed apps to remove the application. If two entries are present, check the version number before uninstalling. The default installation folder is %LOCALAPPDATA%\Programs\Paper Reader.

**Türkçe** · Düzenlemelerini kaydet, açık Paper Reader pencerelerini kapat ve kurulum dosyasını çalıştır. İki kayıt varsa kaldırmadan önce sürüm numarasına bak. Windows Ayarlar → Uygulamalar → Yüklü uygulamalar bölümünden **Paper Reader** adıyla kaldırabilirsin.

**Windows 3.0.33** · Close Paper Reader and select a new folder, an existing empty folder or your current Paper Reader installation. For example, use `D:\PROGRAMLAR\Paper Reader`. ReaderData holds new models, settings and caches. With Local Qwen enabled, setup checks supported models in the current and previous installations, Review Research Studio, RRS_GGUF_DIR and the legacy user profile. It verifies the files and saves their paths. If none are usable, setup downloads one model (up to 2.75 GB). Keep shared files in place. If a model moves, run setup again. Compatible CUDA packs are probed before downloading. Matching engine files can share disk space using hard links on the same volume. Uninstall keeps ReaderData. Windows maintains shortcuts, credentials and installer records.

Open **Help → Settings → Cloud AI** to choose a provider and model. For **ChatGPT account**, use an up-to-date Codex installation and choose **Reasoning effort** under Model. The list includes the levels the model supports, such as Low, Medium and High. **Model default** leaves the choice to Codex. Select **Save**. The chat model menu uses the same settings. **Disconnect** unlinks ChatGPT from Paper Reader and keeps Codex signed in. Gemini, Claude and DeepSeek share one OpenRouter connection. API keys entered in the app last for the current session.

**Vision** is selected by default with Local Qwen and llama.cpp. For Qwen 3.5 4B, setup reuses a verified Vision adapter or downloads 672 MB from Hugging Face and checks its SHA-256. The download is separate from the language model. If it fails, retry or finish setup and run it again later. Vision is experimental. Check interpretations against the PDF.

Open **AI → Qwen GPU** to compare the adapters Windows sees with the devices available to llama.cpp. On a laptop, a discrete card may be available even when Intel drives the screen. CUDA requires a supported NVIDIA card and driver. AMD uses Vulkan. If a GPU is missing, check the power mode and graphics drivers, then rerun setup with GPU support enabled.

**Windows 3.0.33 Türkçe** · Paper Reader’ı kapatın. Yeni bir yol, önceden oluşturduğunuz boş klasör veya mevcut Paper Reader kurulumunu seçin. Örneğin `D:\PROGRAMLAR\Paper Reader` kullanılabilir. Yeni modeller, ayarlar ve önbellek ReaderData altında tutulur. Yerel Qwen seçiliyse kurucu mevcut ve önceki Reader kurulumlarını, Review Research Studio’yu, RRS_GGUF_DIR yolunu ve eski kullanıcı klasörünü kontrol eder. Doğrulanmış modellerin yollarını kaydeder. Uyumlu model bulunamazsa tek model indirir (en fazla 2,75 GB). Ortak dosyaları koruyun. Modeli taşırsanız kurulumu yeniden çalıştırın. Kurucu indirmeden önce uyumlu CUDA paketlerini sınar. Aynı birimdeki eşleşen motor dosyaları sabit bağlantıyla tek kopya olarak kullanılabilir. Kaldırma işlemi ReaderData’yı korur. Windows kısayolları, kimlik bilgileri ve kurulum kayıtları kullanıcı hesabında kalır.

**Yardım → Ayarlar → Bulut AI** bölümünde sağlayıcıyı ve modeli seçin. **ChatGPT hesabı** için güncel Codex gerekir. Modelin altında **Düşünme düzeyi** alanında Düşük, Orta ve Yüksek gibi desteklenen seçenekler görünür. **Model varsayılanı** seçimi Codex’e bırakır. **Kaydet** ile onaylayın. Sohbetin model menüsü de aynı ayarları kullanır. **Bağlantıyı kes** yalnızca Paper Reader’ın ChatGPT bağlantısını keser. Gemini, Claude ve DeepSeek tek bir OpenRouter bağlantısını paylaşır. Uygulamaya girilen API anahtarları oturum sonuna kadar tutulur.

**Vision**, Yerel Qwen ve llama.cpp ile birlikte varsayılan olarak seçilidir. Qwen 3.5 4B için kurucu mevcut Vision bileşenini doğrulayıp kullanır. Gerekirse dil modeline ek olarak Hugging Face üzerinden 672 MB indirir ve SHA-256 değerini kontrol eder. İndirme başarısız olursa tekrar deneyebilir veya kurulumu tamamlayıp daha sonra yeniden çalıştırabilirsiniz. Görsel yorumlama deneyseldir. Sonuçları PDF ile karşılaştırın.

**Yapay Zekâ → Qwen GPU** bölümünde Windows’un gördüğü kartlar ile llama.cpp’nin kullanabildiği aygıtlar ayrı listelenir. Uyumlu NVIDIA kartlar CUDA, AMD kartlar Vulkan kullanabilir. Eksik kart varsa güç modunu ve ekran kartı sürücülerini kontrol edin, kurulumu GPU desteğiyle yeniden çalıştırın.

Some dialogs and local AI use native C++ components. Qwen weights and OPUS-MT translation data are separate. See the installed Guide.txt for shortcuts, model setup and language options.

### Linux x64

**Cloud AI on Linux** · To use your ChatGPT account, install a current Codex CLI on your PATH, sign in with `codex login` and choose **AI → Cloud AI → ChatGPT · Codex**. Leave the model blank to use the default, or enter a model your account can use. You can select a reasoning level. Disconnecting in Paper Reader returns to local Qwen and keeps the Codex session intact. When you use a cloud provider, your question and relevant text are sent to that provider.

**Linux’ta bulut yapay zekâ** · ChatGPT hesabı için güncel Codex CLI’ı kurun, `codex login` ile giriş yapın ve **AI → Bulut yapay zekâ → ChatGPT · Codex** seçeneğini kullanın. Varsayılan model için alanı boş bırakabilir veya hesabınızdaki bir modelin adını yazabilirsiniz. Düşünme düzeyini seçebilirsiniz. Paper Reader bağlantısını kesmek Codex oturumunu korur ve yerel Qwen’e döner. Bulut sağlayıcısı kullandığınızda sorunuz ve ilgili metinler o sağlayıcıya gönderilir.

In **Settings**, the Qwen controls let you set **Keep model loaded** (300 seconds by default) and **Automatic sleep delay** (45 seconds by default). Set the first to 0 to release the model after each answer. The second controls early sleep on supported engines when memory is low.

**Ayarlar** bölümünde Qwen için **Modeli bellekte tut** (varsayılan 300 saniye) ve **Otomatik uyku süresi** (varsayılan 45 saniye) seçenekleri bulunur. İlk süreyi 0 yaparsanız model her yanıttan sonra bellekten çıkar. İkinci süre, destekleyen motorlarda bellek azaldığında erken uykuya geçişi yönetir.

**Updating from Linux 3.0.7 or later** · Open **Help → Update** and choose **Download and install**. Paper Reader checks the package size and SHA-256 against GitHub before installing it for your account. Keep the app open until you see the installation result. Save your work, close Paper Reader and reopen it. You can also check for updates in **Help → About** starting with 3.0.10.

**Linux 3.0.7 ve üzeri sürümlerden güncelleme** · **Yardım → Güncelle → İndir ve kur** yolunu izleyin. Paper Reader paketin boyutunu ve SHA-256 değerini GitHub ile karşılaştırıp kullanıcı hesabınıza kurar. Sonuç görününce çalışmalarınızı kaydedin ve uygulamayı kapatıp yeniden açın. 3.0.10’dan itibaren **Yardım → Hakkında** üzerinden de güncellemeleri denetleyebilirsiniz.

In-app updates require internet access, `curl`, `tar` and Bash. If GitHub cannot be reached from the app, use the manual installation instructions below.

### First installation or manual upgrade

Extract the archive for your processor, open a terminal inside its folder and run `bash install.sh`. To download local Qwen weights as well, run `bash install.sh --model`. With Qwen 3.5 4B, setup also verifies or downloads the 672 MB Vision adapter. Choose the automatic local engine for numbered figures and equations. Check the interpretation against the PDF. The 2B model is text-only. The installer runs under your account.

**Türkçe** · İşlemcine uygun arşivi aç. Çıkan klasörde terminalden `bash install.sh` çalıştır. Yerel Qwen modelini de indirmek için `bash install.sh --model` kullan. Qwen 3.5 4B kullanılıyorsa kurucu 672 MB Vision bileşenini de doğrular ve gerekirse indirir. Numaralı şekil ve denklemler için otomatik yerel motoru seçin. Görsel yorumlarını PDF ile karşılaştırın. 2B model yalnızca metin içindir.

Linux x64 was built and tested on Ubuntu 24.04. The main executable requires glibc 2.35 or later. X11 desktops need libxkbcommon-x11-0. The launcher is `~/.local/bin/paper-reader`. The keyboard shortcut helper is `~/.local/bin/paper-reader-selection`.

## Previous releases

[Windows 2.2.6](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.6) · [Linux 2.2.1](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.1)

The remaining notes describe the previous desktop releases. Their setup screens and bundled models differ from those above.

## Installation for previous versions

Windows can use CUDA on supported NVIDIA systems or Vulkan on compatible GPUs, including AMD and Intel Arc. Setup can download the matching CUDA components. CPU fallback is available. Use Local Qwen in setup or Help → Local models. Run both apps under the same Windows account to share a supported GGUF file. Compatible requests with up to 8,192 tokens of context run one at a time. Loading the model after an idle period can add time. On Linux 2.2.1, the local Qwen3.5 4B engine runs on the CPU.

Windows 2.2.6 shares both Qwen timers with Review Research Studio 3.0.4. Open **Settings** to change them. By default, Qwen sleeps after 45 seconds of inactivity if memory is low and closes after 300 seconds of inactivity.

Both timers start when the last request finishes. Set the sleep delay to zero to disable automatic sleep, or the keep-alive time to zero to unload after each request. The apps also work independently. If you edit both windows at once, the second window shows the latest values for review before saving. Critical memory pressure can release the idle model sooner.

Windows 2.2.6 and Linux 2.2.1 include the C++ engine and offline translation files. On Linux desktops that provide a system tray, quit from the Paper Reader menu to fully exit. Closing the last window on desktops without a tray exits the app. Mac instructions below are for people with an earlier copy.

- **Windows** · Run the setup file and choose **English** or **Türkçe**. Choose an empty folder or keep the existing installation location. The installer copies the application and opens the setup wizard. Close Paper Reader before installing. Updates keep your existing folder.
- **Existing macOS installations** · Open the disk image and drag Paper Reader into Applications. Open the app to choose components. If you used a numbered app bundle, quit that copy first and update the Dock shortcut after installation.
- **Linux** · The .deb installs to /opt/paper-reader-2. For a custom location, extract the .tar.gz into a folder of your choice and open *paper-reader*. Keep the accompanying folders together. The archive requires your system’s OpenGL runtime (libOpenGL.so.0). The Debian package requests libopengl0 automatically.

### Guided setup

1. Open Paper Reader from the app icon. On a fresh Linux installation, choose **English** or **Türkçe** on first launch. On Windows, the wizard uses the language you selected at the start of installation. If you opened a PDF directly, select **Help → Setup wizard**. Choose **Full** for Qwen and automatic OCR, or **Custom** to choose them separately. Reading, annotation, OCR tools and offline English-to-Turkish translation come with every package.
2. The wizard detects memory and recommends one Qwen model. Pick another size if needed. The wizard downloads the selected model and any required acceleration components. Skip Qwen to keep using your existing models.
3. OpenAlex and cloud API keys are optional. The reader keeps them in memory for the current session. Google Translate is a separate option. When enabled, selected translation text and local answers requiring translation may be sent to Google.
4. Review the choices before starting the model download. For setup later, select **Yardım → Kurulum sihirbazı**. Change the interface language in **Yardım → Ayarlar → Program dili**.
5. Select **Start the guided tour** on the final screen. Replay it from **Help → Guided tour**.

**Türkçe** · Windows kurulumunda önce dili, ardından klasörü seçin. Linux’ta ilk kurulum için uygulamayı simgesinden açarak dil seçin. macOS’ta uygulamayı Applications klasörüne kopyalayın. Linux’ta özel konum için arşivi istediğiniz klasöre çıkarın. **Yardım → Kurulum sihirbazı** bölümünden bileşenleri seçin. Qwen ve API anahtarları isteğe bağlıdır. Sohbetin sağ altındaki model menüsünden **ChatGPT → ChatGPT hesabı → Hesabı bağla** yolunu izleyin. Modeli ve akıl yürütme düzeyini seçip **Kullan** düğmesine basın. ChatGPT hesabıyla giriş için API anahtarı gerekmez. Metin gönderilmeden önce onayınız istenir.

### Guided tour

The tour includes a practice PDF and a local web page. You can skip steps and come back later.

1. Open the sample PDF and insert a question. Select a model and press **Send**. Open a numbered citation to check the answer.
2. Open the practice page in Chrome or your default browser. Select the highlighted text and use the shortcut shown in the tour. Check the Turkish translation.
3. In the assistant, choose **Summarize page** or **Summarize document**. Review the full text and fill in any missing passages before confirming. Use an AI model for a summary or **Source excerpts only** for original passages.

**Uygulamalı tur** · Kurulumun sonunda **Paper Reader’ı aç** seçeneğinin altındaki **Uygulamalı turu başlat** kutusunu işaretleyip **Bitir**’e basın. Güncellemeden sonra **Yardım → Uygulamalı tur** menüsünü kullanabilirsiniz. Örnek PDF’de soru sorun ve kaynağı açın. Tarayıcıda renkli paragrafı seçip turda gösterilen kısayolla çevirin. **Sayfayı özetle** veya **Belgeyi özetle** ile önizlemeyi kontrol edip **Özetle**’ye basın. Sadece alıntıları görmek isterseniz **Yalnızca kaynak alıntıları** modunu seçin.

## EPUB and DjVu on Windows

Use **File → Open**, drag a book into the window, or choose **Open with → Paper Reader** in File Explorer. Setup preserves existing default apps. These formats open read-only.

- **EPUB** works offline with no extra installation. For books with multiple chapters the first part opens while pagination continues. Wait for the page count before searching or asking about the whole book. Encrypted EPUBs are unsupported. Complex styling and formulas may differ from the publisher’s layout.
- **DjVu and DJV** open offline with the included decoder. Single-page and bundled documents are supported. Indirect documents that reference separate page files are unsupported. The first page fits the window. Other tabs load as you visit them.
- **Figures, tables and equations** can be copied or saved as PNG when detected. Detection and search depend on text and layout. Use the camera shortcut to capture unrecognized regions in a scan.

Paper Reader uses a modified [djvu-rs](https://github.com/matyushkin/djvu-rs) decoder. The installer includes third-party notices in the licenses folder. Upgrading leaves any previously installed standalone tools untouched.

## Updating

Updates keep your language preference. In Paper Reader, choose **Yardım → Güncelle** (Help → Update). The app checks for a release when you ask. If you use the in-app updater, open **Yardım → Kurulum sihirbazı** after the update to review your settings.

## First paper

[Follow the English screenshot guide](GALLERY.md) · [Türkçe görsel rehber](GALLERY.tr.md) · [Practice PDF with simulated data](cooling-study.pdf?raw=1)

Windows 2.2.6 can list figures, tables and numbered equations. Click **Figures, tables and equations** next to Find and select an entry on the left. Detection depends on captions, numbering, layout and the text available in the PDF. Right-click a detected item to copy it or save a PNG. For other areas, drag with **Take a snapshot**. A blue selection stays visible until you click elsewhere or press Esc. Use **View → Favorite** to change the camera shortcut.


1. Open a PDF from **Dosya** (File) or drag it into the window. Select a passage to translate it or use the chat panel to ask about the paper.
2. For local summaries and answers, choose **Qwen kur…** (Install Qwen) in the settings. Paper Reader suggests a model for your hardware and checks for an existing installation. If needed it downloads the selected model. Allow several GB of free space.
3. Ask **“bunu özetler misin?”** or **“Summarize this paper”**. Click the page links to compare statements with their sources. AI summaries and translations may contain mistakes.

The offline English to Turkish translator is included. On Windows, for **ChatGPT**, open the model menu at the bottom right of chat, choose **ChatGPT → ChatGPT account → Connect account**. Select a model and reasoning level, then click **Use**. No API key is required. Account limits apply. For Gemini with a Google account, install Antigravity. The OpenRouter option for Claude, Gemini or DeepSeek uses OpenRouter credits. A personal chat subscription does not cover those requests. Cloud connections are optional. When enabled and approved, questions and relevant excerpts may go to the chosen provider.

## Technical glossary

The 5,033 built-in English–Turkish terms work offline. On first launch the app automatically obtains the original [Demir Çelik Sözlüğü (English–Turkish Technical Dictionary) from Metalurjik](https://www.metalurjik.com/ingilizce-turkce-teknik-sozluk) and verifies its SHA-256 before processing the 71 pages locally. Your papers, selected text and questions are never sent to Metalurjik.

The combined glossary indexes 8,568 terms and aliases. All 3,957 Metalurjik entries are searchable with source page numbers. The reader normalizes spelling and keeps ambiguous entries available for lookup. Open **Glossary** to compare usage and original definitions. Paper Reader and Review Research Studio share the same local supplement.

The dictionary downloads only once per user account on this computer. After a successful import, both apps load the saved terms without contacting Metalurjik. If the first download fails or the saved file is missing or invalid, the apps use the built-in terms and retry on the next launch. **Retry download** and manual PDF import are also available in Glossary. Set PAPER_READER_OFFLINE=1 before launch to skip the glossary download. The Metalurjik PDF and its extracted entries are not redistributed in the installers.

## Use selected text in other apps

On Windows and Linux X11, select text and press **Ctrl + right-click** (Control + right-click on Mac). On Wayland, the default request is **Ctrl + Alt + Q**. Existing shortcut settings are preserved. The selection assistant translates into Turkish. If **Google first** is enabled, the selected text goes to Google for translation. Turn it off before working with confidential text. You can also explain the selection, ask a question or choose **Summarize document**. Check the preview before submitting.

- **Windows** · Keep the tray helper running. Change the shortcut or sign-in preference in Settings. The shortcut supports keyboard or mouse combinations.
- **Existing macOS installations** · Keep Paper Reader open or minimized. Version 2.1.3 uses Control + Option + Q by default. Allow Accessibility access when prompted. You can change the key combination in Settings.
- **Linux** · Keep Paper Reader open or minimized. X11 uses the primary selection. On Wayland, approve the shortcut assigned by the desktop portal. Automatic capture depends on the desktop and its primary selection support. The wl-clipboard utility can help when available.

Protected fields and apps that restrict copying can prevent capture. Open **Selection assistant** and paste text manually if needed. On Windows and macOS, the shortcut can use the system clipboard. Other clipboard tools may retain copies. Windows can check the foreground viewer title to prepare the local model for a PDF. Disable this in Settings if desired.

## Uninstall Paper Reader

Save your work and quit Paper Reader first. Your papers, settings, shared technical glossary and local models stay on your computer.

- **Windows** · Right-click the open-book icon in the notification area and choose **Çıkış** (Exit). In **Settings → Apps → Installed apps**, find **Paper Reader** and choose **Uninstall**.
- **Existing macOS installations** · Move Paper Reader from Applications to the Trash in Finder.
- **Linux** · Remove the package *paper-reader-2* with your software installer, or delete the extracted folder.

**Memory use** · The offline translator can run without Qwen. Qwen can check technical terms on demand. PDF preloading is skipped when little memory is available. The default idle timeout is 300 seconds. Set **Keep model loaded** to 0 to skip preloading and release the model after each use.
