<img src="Reader.svg" width="84" alt="Paper Reader">

# Paper Reader

A desktop PDF reader with annotations, searchable scans, Turkish translation and answers linked to passages in the paper.

**Türkçe** · Makaleleri okuyun, not alın ve sorularınıza verilen yanıtları kaynaktan kontrol edin.

[Downloads · İndirmeler](https://github.com/OrkunElcin/Paper-Reader/releases)

## Installation

- **Windows** · Run the setup file and choose **English** or **Türkçe**. Choose an empty folder or keep the existing installation location. The installer copies the application and opens the setup wizard. Close Paper Reader before installing. Updates keep your existing folder.
- **macOS** · Open the disk image and drag Paper Reader into Applications. Open the app to choose components. If you used a numbered app bundle, quit that copy first and update the Dock shortcut after installation.
- **Linux** · The .deb installs to /opt/paper-reader-2. For a custom location, extract the .tar.gz into a folder of your choice and open *paper-reader*. Keep the accompanying folders together. The archive requires your system’s OpenGL runtime (libOpenGL.so.0). The Debian package requests libopengl0 automatically.

### Guided setup

1. Open Paper Reader from the app icon. On a fresh Mac or Linux installation, choose **English** or **Türkçe** on first launch. On Windows, the wizard uses the language you selected at the start of installation. If you opened a PDF directly, select **Help → Setup wizard**. Choose **Full** for Qwen and automatic OCR, or **Custom** to choose them separately. Reading, annotation, OCR tools and offline English-to-Turkish translation come with every package.
2. The wizard detects memory and recommends one Qwen model. Pick another size if needed. The wizard downloads only the selected model, plus Ollama if required. Skip Qwen to keep using your existing models.
3. OpenAlex and cloud API keys are optional. The reader keeps them in memory for the current session. Google Translate is a separate option. When enabled, selected translation text and local answers requiring translation may be sent to Google.
4. Review the choices before starting the model download. For setup later, select **Yardım → Kurulum sihirbazı**. Change the interface language in **Yardım → Ayarlar → Program dili**.

**Türkçe** · Windows kurulumunda önce dili, ardından klasörü seçin. Mac ve Linux’ta ilk kurulum için uygulamayı simgesinden açarak dil seçin. macOS’ta uygulamayı Applications klasörüne kopyalayın. Linux’ta özel konum için arşivi istediğiniz klasöre çıkarın. **Yardım → Kurulum sihirbazı** bölümünden bileşenleri seçin. Qwen ve API anahtarları isteğe bağlıdır. Sohbetin sağ altındaki model menüsünden **ChatGPT → ChatGPT hesabı → Hesabı bağla** yolunu izleyin. Modeli ve akıl yürütme düzeyini seçip **Kullan** düğmesine basın. ChatGPT hesabıyla giriş için API anahtarı gerekmez. Metin gönderilmeden önce onayınız istenir.

No verified publisher signature is provided. Your operating system may warn before opening a package. Check that you trust the download source and compare its SHA-256 checksum before installation.

Use the application downloads above. GitHub's automatically generated source archives on the download page contain the page files only.
