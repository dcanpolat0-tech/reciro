# AGENTS.md — Kalıcı proje hafızası

## Her çalışma oturumunun başında
1. Doğru proje, dal ve son commit'i doğrula; başka projelerin bilgilerini karıştırma.
2. Bu dosyayı, PROJECT.md, STATUS.md, TASKS.md, DECISIONS.md, ARCHITECTURE.md ve CHANGELOG.md dosyalarını oku. Var olan README, yol haritası ve alt dizin yönergelerine de uy.
3. Mevcut kodu ve git durumunu kontrol et; belgeleri veya eski sohbetleri doğrulanmış kodun yerine koyma. Çelişki varsa incele ve gerekiyorsa kullanıcıya bildir.

## Çalışma ve devir
- Her iş biriminde hedefi ve kabul koşullarını belirle; küçük, güvenli değişiklikler yap; mevcut tasarım ve işlevleri koru.
- Uygun testleri çalıştır; başarısız/çalıştırılmamış testleri açıkça belirt. Canlı yayın, ücretli işlem veya harici yetki değişikliğini yalnızca yetki ve mevcut süreç kapsamında yap.
- İş tamamlandığında veya bağlam sıkışması/yeni sohbet öncesinde STATUS.md ve TASKS.md'yi güncelle. Teknik kararları DECISIONS.md, mimari değişiklikleri ARCHITECTURE.md, kapsam değişikliklerini PROJECT.md ve işin özetini CHANGELOG.md'ye ekle.
- Devir notu kısa olsun: doğrulanmış durum, değişen dosyalar, test/kanıt, açık engeller, sonraki adım. Tarih ve mümkünse commit/PR referansı belirt. Varsayım ile doğrulanmış sonucu ayır.
- Git değişikliklerini kontrol et; ilgisiz kullanıcı değişikliklerini geri alma. Yeni bir sohbette yalnızca güncel depoya dayanarak devam edilebilmelidir.
- Kimlik bilgisi, API anahtarı, erişim belirteci, gerçek müşteri/finans/kişisel veri veya özel sohbet içeriği bu belgelere yazılmaz. Veri ve güvenlik sınırlarını koru.
- Türkçe, kısa ve açık sonuç ver; tamamlanan, bekleyen ve sıradaki adımı belirt.
