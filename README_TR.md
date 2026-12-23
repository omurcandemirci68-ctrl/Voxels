# Voxel Yıkım Online — Android APK Paketi (v2.0)

İçinde oyunun en güncel sürümü (`www/index.html`) bulunur:
- PeerJS **Online / Çok Oyunculu** (Oda Kur / Koda Katıl)
- **Minecraft Köyü** (tam boyutlu, ayrıntılı) + Dust 2 + 4 klasik harita
- **Cımbız**, **Hortum**, **Şafak Çekici**, **Tahta**, **Çivi Tüfeği**, kopan parça fırlatma ve tüm diğer silahlar

## Yöntem 1: Android Studio Olmadan GitHub Actions ile APK Alma (En Kolay)
1. GitHub'da yeni bir repo oluştur ve bu klasörün tamamını (`.github/workflows/build-apk.yml` dahil) yükle.
2. GitHub'da **Actions** sekmesine gir ve **Build Android APK** işleminin bitmesini bekle (~2 dk).
3. İşlem bitince **Artifacts → voxel-yikim-online-apk** dosyasını indir, içindeki `app-debug.apk` dosyasını telefonuna atıp kur.

## Yöntem 2: Bilgisayarda Android Studio ile APK Derleme
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Android Studio'da **Build → Build Bundle(s) / APK(s) → Build APK(s)** seçip oluşan `app-debug.apk` dosyasını telefonuna kur.

## Yöntem 3: APK Derlemeden PWA Olarak Kurma
`www/` klasörünü Netlify Drop, Vercel veya GitHub Pages'e yükleyip telefondaki Chrome'dan aç; **Menü → Uygulamayı yükle / Ana ekrana ekle** ile tam ekran uygulama gibi kur.
