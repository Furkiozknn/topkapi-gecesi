# Değişiklik günlüğü

## v1.4 · Aralık 2026

Oyunun kuralları, görevleri, muhafız yapay zekası, puanlama ve mevcut kayıt verisi değişmedi; yeni özellikler yalnızca görsel/arayüz katmanındadır. Yeni kayıt anahtarı: `arena.topkapi.hints`.

### Yeni
- **Gece Raporu:** görev sonuç ekranında en önemli en fazla 3 an (yakalanma > alarm > şüphe) gösterilir: kaçıncı dakikada, hangi muhafız, hangi nedenle (adım sesi, vazo, taş, görüş alanı, başka muhafızın çağrısı…). Yıldızı kaçırdığında neyin yanlış gittiğini görmeni sağlar.
- **Son bilinen yer işareti:** şüphelenen, arayan ya da seni gözden kaybeden muhafızın gittiği nokta zemine soluk bir elmas çerçeveyle çizilir (daire olmayan şekil, yüksek karşıtlıkta daha belirgin, hareketi azalt açıkken dönmez/titremez). Muhafız davranışını etkilemez.
- **Bağlamsal tek seferlik ipuçları:** saray kedisi, aşçıbaşı, söndürülebilir fener ve vazo ilk karşılaşıldığı görevde, giriş bildiriminden sonra kısa bir ipucu çıkar (görev başına en fazla bir tane).
- Sürüm etiketi v1.4; Yenilikler penceresi TR + EN güncellendi.

## v1.3 · Aralık 2026

Oyunun kuralları, görevleri, muhafız yapay zekası, puanlama ve mevcut kayıt verisi değişmedi. Aşağıdakiler eklentidir; yeni kayıt anahtarı yalnızca `arena.topkapi.records`.

### Yeni
- **Kişisel rekorlar:** her görev için en iyi süre, en az alarm ve en az yakalanma saklanır. Görev özetinde "Rekor" satırı, sonuç ekranında "En iyi" satırı görünür; bir rekor kırılınca sonuç ekranında haber verilir (ilk bitiriş taban olur, rekor sayılmaz). Günün Meydan Okuması rekorları etkilemez.
- **Gece Nişanları:** sessiz bitiriş, üç yıldız, 5 / 9 görev, 25 fener, 50 taş. Gece Defteri'nde listelenir; yeni nişan sonuç ekranında bildirilir. Yeni etkileri hareketi azalt ayarında animasyonsuzdur.
- **Hızlı yeniden başlatma:** oyun sırasında `R` tuşuna iki kez bas (yanlışlıkla basmaya karşı ilk basışta uyarı çıkar); sonuç ekranında `R` ile görev yeniden başlar.
- Sürüm etiketi v1.3, Yenilikler penceresi TR + EN güncellendi.

## v1.2 · Aralık 2026

Oyunun kuralları, görevleri, muhafız yapay zekası, oyun dengesi ve mevcut kayıt verisi (`localStorage` anahtarları) korunmuştur.

### Düzeltmeler
- Yeni oyuncuda Günün Meydan Okuması (`#b-daily`) veya `?mission=1..9` ile başlandığında çömelme, taş atma ve saklanma eylemlerinin kilitli kalması giderildi.
- `FX` post-processing kurulumundaki çift vinyet kaldırıldı; Kalite ayarı (Düşük/Yüksek) artık post-processing geçişini, parçacık bütçesini, düşük kalitede bulanıklığı ve `arena.core.kalite` uyumunu günceller.
- `.webp` karakter görselleri için yükleme hatası yedeği ve `?noassets` uyumu eklendi (görsel yüklenemezse veya `?noassets` verilirse prosedürel 3D figürler görünür kalır).
- Gece Defteri süre birimi İngilizce dilinde `h` / `m` olarak çevrildi.
- Eğitim (Görev 0) başarısız olduğunda sonuç ekranında tamamlanmayan adımların yeşil tik göstermesi düzeltildi.
- Yakalanma kararması (`#fade`) zamanlayıcısı ve kırmızı alarm çerçevesi ekran değişimlerinde temizlenir.
- `Esc` artık Saray Haritası'ndan ana menüye döner; erişilebilirlik modalı açıkken oyun kısayollarının arkada tetiklenmesi engellendi.

### Mobil, Erişilebilirlik ve Performans
- Dokunmatik cihazlarda sanal çubuk ve tuşlar göreve girer girmez açılır; Koşma (`#t-run`) tuşu pointer capture ile parmak kaymasında kesilmez.
- Dar telefonlarda (`360px` dahil) bildirim (`.toasts`), görünürlük kartı (`.vis`), etkileşim ipucu (`.prompt`), eğitim şeridi (`.tut-banner`) ve dokunmatik kontroller arasındaki çakışmalar giderildi.
- Viewport yakınlaştırma kilidi kaldırıldı, ana ekran alt bağlantıları 44px dokunma hedefine çıkarıldı ve erişilebilirlik yazı ölçeği (`--arena-text-scale`) oyun metinlerine bağlandı.
- Mobil/Tek-El otomatik nişan (`findAutoAimTarget`) önbellekleme/seyreltme ile hızlandırıldı; çıkış ışını doku sızıntısı kapatıldı; görüş konileri, parçacıklar, geçici geometriler ve HUD güncellemeleri optimize edildi.

## v1.1 · Kasım 2026

Oyunun kuralları, görevleri, muhafız yapay zekası ve kayıt verisi değişmedi; eski kayıtla açılış çalışıyor.

### Yeni
- **Gece Defteri:** ana ekrandan açılır. Tamamlanan her görev için yıldızlar ve en iyi süre, ayrıca toplam yakalanma, atılan taş, söndürülen fener ve sarayda geçen süre. Veri yalnız bu cihazda, yeni `arena.topkapi.stats` anahtarında tutulur.
- **Sürüm etiketi ve Yenilikler penceresi:** ana ekranda "v1.1 · Kasım 2026"; dokununca bu sürümün maddeleri açılır. Ayarlar'dan da ulaşılır.
- **Ekran sarsıntısı ve titreşim:** yakalanınca ve vazo kırılınca kısa kamera sarsıntısı ile telefon titreşimi. Erişilebilirlik ayarlarında "hareketi azalt" açıksa sarsıntı olmaz; titreşim zaten ortak titreşim ayarına bağlı.
- **"Diğer oyunlar" bağlantısı** ana ekranda (merkez sayfa: furkiozknn.github.io).

### Sayfa
- Paylaşım kartı (Open Graph ve Twitter), simge, `theme-color`, canonical bağlantı ve Türkçe sayfa açıklaması eklendi (açıklama İngilizceydi, sayfa dili Türkçe).
- Özel `404.html` sayfası eklendi.
- Küçük masaüstü ekranlarda (örn. 1366x768) ana ekran paneli iç kaydırma istemiyor; alt bağlantılar görünür kalıyor.

### Geliştirici
- `test/duman.mjs` duman testi eklendi: sayfa açılışı, konsol/404 hatası, oyun başlangıcı, klavye ve dokunmatik girdi, duraklatma, telefonda taşma, eski kayıtla açılış, sayfa meta ögeleri. Bağımlılık depoya eklenmedi; kullanım dosyanın başında.
- `project-meta.json` sürümü 1.1.0 oldu.
