SATRANÇ ANALİZ — GitHub Pages PWA paketi

YAYINLAMA
1. GitHub’da yeni bir repository oluştur.
2. Bu klasördeki dosyaların hepsini repository’nin kök dizinine yükle (index.html kökte olmalı).
3. Settings > Pages bölümünde Deploy from a branch seç; branch olarak main ve folder olarak /(root) seçip kaydet.
4. GitHub’ın verdiği HTTPS adresini aç.

TELEFONA EKLEME
Android/Chrome: siteyi aç > ⋮ > “Ana ekrana ekle” veya “Uygulamayı yükle”.
iPhone/Safari: siteyi aç > Paylaş > “Ana Ekrana Ekle”.

NOTLAR
- Site herkese açık olur; bağlantısı olan herkes erişebilir.
- Bu paket uygulamanın mevcut HTML’sini korur ve PWA manifesti, ikon ve service worker ekler.
- Uygulama arayüzü çevrimdışı önbelleğe alınabilir; satranç motoru/CDN bağımlılıkları internet gerektirebilir.
- Service worker’ın çalışması için HTTPS gerekir (GitHub Pages bunu sağlar).
- iOS’ta ana ekrana ekleme ve bazı yükleme davranışları iOS sürümüne göre değişebilir.
