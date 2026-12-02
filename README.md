# Sistem Bilgisi (Android)

RAM, işlemci, sıcaklık, pil, depolama, ekran ve cihaz bilgilerini saniyede bir yenileyerek gösteren, harici kütüphane kullanmayan küçük bir Android uygulaması.

- Dil: Java, minSdk 24 (Android 7.0), targetSdk 34
- Paket adı: `com.example.sistembilgi`
- İzin gerektirmez

## APK nasıl üretilir?

### Yol 1: Android Studio (bilgisayarda)

1. Android Studio'yu aç, **Open** ile bu klasörü seç, Gradle senkronizasyonunun bitmesini bekle.
2. Menüden **Build > Build Bundle(s) / APK(s) > Build APK(s)** seç.
3. APK şurada oluşur: `app/build/outputs/apk/debug/app-debug.apk`

Komut satırından da olur (JDK 17+ ve Android SDK kuruluysa):

```
./gradlew assembleDebug
```

### Yol 2: GitHub Actions (bilgisayar gerekmez)

1. Bu klasörü bir GitHub deposuna yükle (`main` dalına push et).
2. Depodaki **Actions** sekmesinde "APK derle" iş akışı kendiliğinden çalışır (elle de başlatabilirsin).
3. İş akışı bitince çalıştırmanın sayfasındaki **Artifacts** bölümünden `SistemBilgi-debug-apk` dosyasını indir, içinden `app-debug.apk` çıkar.

## Telefona kurulum

APK'yı telefona aktar, dosyaya dokun ve "Bilinmeyen kaynaklardan yüklemeye izin ver" uyarısını onayla. Debug APK otomatik imzalıdır, doğrudan kurulabilir.

## Bilinen kısıtlar

Android 8 ve sonrasında bazı sistem dosyaları normal uygulamalara kapalıdır. Bu yüzden bazı cihazlarda şunlar "Erişilemiyor" görünebilir:

- CPU kullanım yüzdesi (`/proc/stat`)
- İşlemci sıcaklığı (`/sys/class/thermal`)
- Çekirdek frekansları (`/sys/devices/system/cpu`)

Pil sıcaklığı, RAM, depolama ve pil bilgileri tüm cihazlarda çalışır.
