[← Paper Reader](README.md) · [Türkçe](README.tr.md) · [Benchmark](benchmarks/README.md)

# Download and setup guide

[Installation](#installation) · [Guided tour](#guided-tour) · [First paper](#first-paper) · [Technical glossary](#technical-glossary) · [Uninstall](#uninstall-paper-reader)

## Downloads

| Download | Supported desktop | Size | Verify |
| :--- | :--- | ---: | :--- |
| [**Windows 2.2.5 setup**](https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.5/PaperReader-2.2.5-Windows-Setup.exe) | Windows 10 (1809+) or 11 · x64 | 272 MB | [SHA-256](https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.5/PaperReader-2.2.5-Windows-Setup.exe.sha256) |
| [**Linux 2.2.1 package**](https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.deb) | Ubuntu 22.04 or newer and similar · x86-64 | 296 MB | [SHA-256](https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.deb.sha256) |
| [**Linux 2.2.1 archive**](https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.tar.gz) | Linux x86-64 · glibc 2.35+, libgomp1, OpenSSL 3 | 318 MB | [SHA-256](https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.tar.gz.sha256) |


No verified publisher signature is provided. Your operating system may warn before opening a package. Check that you trust the download source and compare its SHA-256 checksum before installation.

Use the application downloads above. GitHub's automatically generated source archives on the download page contain the public page files from the release tag. Paper Reader’s application source stays private.

**Moving from the previous download page?** Install this package once, even if Windows already shows 2.1.4. Earlier installers check the previous GitHub account for updates. This build checks OrkunElcin/Paper-Reader when you choose **Help → Update**.

**Eski indirme sayfasından geçiş** · Windows’ta 2.1.4 yüklü olsa bile bu sayfadaki paketi bir kez kurun. Yeni kurulum **Yardım → Güncelleme** seçeneğinde bu depoyu kontrol eder.

## Installation

Windows can use CUDA on supported NVIDIA systems or Vulkan on compatible GPUs, including AMD and Intel Arc. Setup can download the matching CUDA components. CPU fallback is available. Install a Qwen model separately through setup or settings. To share the model, run both apps under the same Windows account and select the same GGUF file. Compatible requests with up to 8,192 tokens of context run one at a time. Loading the model after an idle period can add time. On Linux 2.2.1, the local Qwen3.5 4B engine runs on the CPU.

Windows 2.2.5 shares both Qwen timers with Review Research Studio 3.0.4. Open **Settings** to change them. By default, Qwen sleeps after 45 seconds of inactivity if memory is low and closes after 300 seconds of inactivity.

Both timers start when the last request finishes. Set the sleep delay to zero to disable automatic sleep, or the keep-alive time to zero to unload after each request. The apps also work independently. If you edit both windows at once, the second window shows the latest values for review before saving. Critical memory pressure can release the idle model sooner.

Windows 2.2.5 and Linux 2.2.1 include the C++ engine and offline translation files. On Linux desktops that provide a system tray, quit from the Paper Reader menu to fully exit. Closing the last window on desktops without a tray exits the app. Mac instructions below are for people with an earlier copy.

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
- **DjVu and DJV** require an optional setup step. Choose **Help → Setup wizard**, select **DjVu / DJV**, and complete setup. The wizard needs an internet connection and Windows tar with Zstandard support. It downloads about 9 MB of pinned [MSYS2 packages](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-djvulibre) and verifies their SHA-256 checksums. Reading then works offline. Use a single-page or bundled file. Indirect documents with separate page files are unsupported.
- **Figures, tables and equations** can be copied or saved as PNG when detected. Detection and search depend on text and layout. Use the camera shortcut to capture unrecognized regions in a scan.

[DjVuLibre](https://djvu.sourceforge.net/) is an independent GPL-licensed program. Its tools are installed separately in %LOCALAPPDATA%\Programs\DjVuLibre-3.5.30-ucrt64 and remain there if you uninstall Paper Reader. PDF and EPUB work without these tools.

## Updating

Updates keep your language preference. In Paper Reader, choose **Yardım → Güncelleme** (Help → Update). The app checks for a release when you ask. If you use the in-app updater, open **Yardım → Kurulum sihirbazı** after the update to review your settings.

## First paper

[Follow the English screenshot guide](GALLERY.md) · [Türkçe görsel rehber](GALLERY.tr.md) · [Practice PDF with simulated data](cooling-study.pdf?raw=1)

Windows 2.2.5 can list figures, tables and numbered equations. Click **Figures, tables and equations** next to Find and select an entry on the left. Detection depends on captions, numbering, layout and the text available in the PDF. Right-click a detected item to copy it or save a PNG. For other areas, drag with **Take a snapshot**. A blue selection stays visible until you click elsewhere or press Esc. Use **View → Favorite** to change the camera shortcut.


1. Open a PDF from **Dosya** (File) or drag it into the window. Select a passage to translate it or use the chat panel to ask about the paper.
2. For local summaries and answers, choose **Qwen kur…** (Install Qwen) in the settings. Paper Reader suggests a model for your hardware and checks for an existing installation. If needed it downloads the selected model. Allow several GB of free space.
3. Ask **“bunu özetler misin?”** or **“Summarize this paper”**. Click the page links to compare statements with their sources. AI summaries and translations may contain mistakes.

The offline English to Turkish translator is included. For **ChatGPT**, open the model menu at the bottom right of chat, choose **ChatGPT → ChatGPT account → Connect account**. Select a model and reasoning level, then click **Use**. No API key is required. Account limits apply. For Gemini with a Google account, install Antigravity. The OpenRouter option for Claude, Gemini or DeepSeek uses OpenRouter credits. A personal chat subscription does not cover those requests. Cloud connections are optional. When enabled and approved, questions and relevant excerpts may go to the chosen provider.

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
