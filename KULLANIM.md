# Akıllı TV & Radyo — Android v1.1

Android 6.0 (API 23) ve üzeri için yerel Android uygulaması. Hedef sürüm Android 14; Android 16 üzerinde kurulum testi ayrıca gerekir.

- Hazır katalog, yayıncıların kendi sitelerine veya resmi yayın sayfalarına gider. Uygulama içindeki WebView normal sayfayı açar, korumaları ve reklamları atlamaz. Yayıncıya göre oynat tuşuna basmak, çerez seçmek, resmi tarayıcıya geçmek veya abonelik gerekebilir. Her bağlantının canlı akışı telefonda test edilmedi.
- Açılışta son yayın, isteğe bağlı kapatılabilen otomatik devam; yerel kullanım sıklığına göre sıralama; favorilere ekleme, sıralama ve kategori arama.
- Yeni yetkili HTTPS adresleri Ayarlar > Yeni yayın ekle ile eklenebilir. Doğrudan radyo ses adresi eklenirse arka plan MediaPlayer servisi vardır; hazır web radyo sayfaları ekran kapandığında siteye/Android'e bağlı olarak durabilir.
- Bir kanala uzun basınca kaynak açılabilir, gizlenebilir veya eklenen adres değiştirilebilir.
- Arama ve favoriler cihazda kalır. Uygulama kendisi reklam veya hesap içermez; yayıncıların kendi sayfaları kendi koşullarına tabidir.

## v1.1 katalog genişletmesi

50 TV/video kaynağı ve 46 radyo kaynağı. Arabesk ve Damar, Fantezi, Türkü, Tarım ve Doğa, Film ve Dizi kategorileri öne çıkarıldı. Köy TV bağlantısı resmi YouTube yayın arşividir; canlı yayın her zaman bulunmayabilir. Bereket TV ve Tarım Orman Ekranı resmi sayfalarına yönlendirilir. İstanbul FM sayfasında Fantezi istasyonu seçilebilir. Özel 24 saat sinema kanallarının ücretli yayınları eklenmedi; TV4 ve tv2 gibi film kuşaklı, a2 gibi dizi ağırlıklı yayınlar eklendi.

## APK oluşturma

GitHub Actions'da "Android APK oluştur" iş akışını çalıştırın. Tamamlanınca ilgili başarılı çalışmanın Artifacts bölümünden Akilli-TV-Radyo arşivini indirin, ZIP'i açın ve Akilli-TV-Radyo.apk dosyasını kurun.

Bu sürüm debug imzalı test APK'sıdır. Bir sonraki sürüm farklı geçici imza ile derlenirse önce eski uygulamanın kaldırılması gerekebilir; bu durumda yerel favoriler silinir. Kalıcı sürüm imzası sonraki adımda kurulabilir.

Yerelde Android SDK 35, JDK 17 ve Gradle 8.10.2 ile `gradle :app:assembleDebug` komutu kullanılabilir.
