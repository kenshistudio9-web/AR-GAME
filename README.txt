AR WARS BETA – MULTIPLAYER TEST BUILD

GitHub AR-GAME deposunun kök dizinine şu dosyaları yükleyin ve eskilerin üzerine yazın:
- index.html
- solo.html (mevcut Solo dosyası; değiştirilmedi)
- supabase-config.js
- multiplayer.html (yeni dosya)

ÖNEMLİ:
- Solo modu solo.html dosyasını açar. Multiplayer artık ayrı multiplayer.html ekranını açar.
- Oda sahibi MAÇI BAŞLAT düğmesine basar.
- Her oyuncu Multiplayer ekranında KAMERAYI AÇ düğmesine basıp ön kamera izni vermelidir.
- Canlı görüntü WebRTC peer-to-peer ile aktarılır. Face detector MediaPipe WASM/model dosyalarını CDN'den yükler.
- Bu test sürümünde ateş düğmesi arayüz prototipidir; isabet doğrulama, can/hasar ve skor henüz uygulanmamıştır.
- STUN sunucuları kullanılıyor. Bazı mobil ağlarda NAT nedeniyle doğrudan bağlantı kurulamayabilir; güvenilir dağıtım için TURN sunucusu gerekir.
- Canlı kamera aktarımı için oyuncuların açık rızası ve kamera izni gerekir.

SQL değişikliği yoktur. Mevcut aw_rooms / aw_room_players tabloları ve RPC fonksiyonları kullanılır.
