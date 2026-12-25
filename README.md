# AR WARS BETA — Solo entegrasyonu

## Yükleme
1. ZIP içindeki tüm dosyaları GitHub'daki `AR-WARS-BETA` deposunun kök dizinine yükleyin.
2. Aynı adlı eski `index.html` dosyasını yenisiyle değiştirin.
3. `solo.html` dosyasını da depo köküne ekleyin.
4. GitHub Pages `main` / `/(root)` olarak kalmalı. Yeni commit'ten sonra sayfayı yenileyin.

## Entegrasyon
- `solo.html`, kullanıcının gönderdiği `kamera-drone-120hz-yuksek-kalite.html` dosyasının birebir kopyasıdır.
- Ana menüde Solo Operasyon düğmesi `solo.html` dosyasını iframe içinde açar.
- Ana menüye dönmek için oyun içindeki `ANA MENÜ` düğmesi kullanılır.
- Kamera ve sensör izinleri için HTTPS gerekir. GitHub Pages HTTPS sağlar.

## Bilinen durum
- Bu paket, sağlanan Solo HTML oyununu ana menüye bağlar; Solo motorunun iç kodunu yeniden yazmaz.
- 120 FPS, 1080p/1440p/4K kamera ve sensör özellikleri cihaz, tarayıcı, kamera ve ekran desteğine bağlıdır.
- Antrenman, 1v1 ve Multiplayer kartları ana menüde görünür; bu sürümde henüz oynanabilir değiller.
- Kamera/sensör izinleri tarayıcı tarafından sorulur. İzin verilmezse Solo mod başlayamaz.
