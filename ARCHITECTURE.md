# Mimari

- `index.js`: Expo giriş noktası; `App.js`: kullanıcı arayüzü, fiş akışı ve yerel veri yönetimi.
- `mobileAds` modülü: mobil reklam bağlantısı; mevcut etkinlik ayarlarını koddan doğrula.
- AsyncStorage ve Expo FileSystem: yerel kayıtlar ve dosyalar.
- `server/receipt-analysis-server.js`: HTTP analiz servisi; yapılandırma ortam değişkenlerinden sağlanır. Gizli anahtarları depoya ekleme.
- `app.json` ve `eas.json`: mobil yapılandırma/yayın profilleri; `package.json` kontrol komutları (`check:config`, `check:doctor`, `check:ios-export`).
- Test ve dağıtım durumu güncel görevde ayrıca doğrulanmalıdır.
