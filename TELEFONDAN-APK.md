# Bilgisayar olmadan APK oluşturma

Bu projeye GitHub Actions ile bulutta APK derleme iş akışı eklendi.

1. Telefonda GitHub hesabı açın veya mevcut hesabınıza giriş yapın: https://github.com
2. Yeni bir repository oluşturun (ör. `kisisel-ai-android`). Public veya Private seçebilirsiniz.
3. Proje klasöründeki dosyaları ve `.github/workflows/android-apk.yml` dosyasını klasör yapısını koruyarak repository'ye yükleyin. ZIP dosyasını doğrudan repository'ye koymak yeterli değildir; içeriği açılmalıdır.
4. Repository'de **Actions** sekmesini açın. `Android APK` iş akışını seçip **Run workflow** düğmesine basın. İlk yüklemeden sonra otomatik de çalışabilir.
5. İşlem başarılı olunca çalıştırma kaydını açın. **Artifacts** bölümünden `KisiselAI-debug-apk` dosyasını indirin.
6. İndirilen ZIP'i telefonda açın; içindeki `app-debug.apk` dosyasına dokunup yükleyin. Android sorarsa tarayıcı/dosya yöneticisi için bu kaynaktan yüklemeye izin verin.

Notlar:
- Bu, test amaçlı imzasız olmayan debug APK'sıdır; Play Store yayını için uygun release imzası değildir.
- Derleme başarısız olursa Actions ekranındaki hata çıktısı gerekir.
- API anahtarını uygulama içine gömmeyin; uygulamanın ayarlarından girin ve kimseyle paylaşmayın.
