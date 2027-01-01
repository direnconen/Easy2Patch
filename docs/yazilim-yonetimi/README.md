# Yazılım Yönetimi

[English](../../docs-en/yazilim-yonetimi/README.md)

**Yazılım Yönetimi** menüsünde her yayın hedefi için bir kanal sayfası bulunur. Dört kanal da aynı sayfa düzenini kullanır; farkları kanal sayfalarında anlatılır.

| Kanal | Hedef | Lisans | Sayfa |
|---|---|---|---|
| **Uygulamalar (SCCM)** | SCCM uygulaması ve dağıtımı | Advanced, Enterprise, Demo | [Uygulamalar (SCCM)](uygulamalar-sccm.md) |
| **Güncellemeler (WSUS)** | WSUS yerel yayını | Tüm geçerli lisanslar | [Güncellemeler (WSUS)](guncellemeler-wsus.md) |
| **Intune Uygulamaları** | Intune Win32 uygulaması ve ataması | Enterprise, Demo | [Intune Uygulamaları](intune-uygulamalari.md) |
| **Intune Güncellemeleri** | Güncelleme amaçlı Intune Win32 uygulaması ve ataması | Enterprise, Demo | [Intune Güncellemeleri](intune-guncellemeleri.md) |
| **Store Uygulamaları** | Microsoft Store (MSIX/AppX) uygulamaları; Intune'a Win32 uygulaması ya da SCCM'e uygulama olarak yayın | Liste ve SCCM'e yayın: Advanced, Enterprise, Demo · Intune'a yayın: Enterprise, Demo | [Store Uygulamaları](store-uygulamalari.md) |

## Sayfa düzeni

Bir kanal sayfası yukarıdan aşağıya şu parçalardan oluşur:

1. **Durum kartı** — Kanalın yayına hazır olup olmadığı (**Yayınlama hazır** / **Yayınlama sürüyor**), hedef sisteme bağlantının durumu (**Bağlantı sağlıklı** / **Bağlantı sorunu** / **Bağlantı sınanıyor**) ve **Bağlantıyı sına** düğmesi. Easy2Patch yeniden başladıktan sonra bağlantılar birkaç dakika içinde kendiliğinden kurulur; bu sırada durum **Bağlantı sınanıyor** görünür ve yanında son bilinen durum (ör. "son bilinen durum: sağlıklı (11 Eki 12:03)") yer alır. Son bilinen durum varken çip onu saatiyle birlikte soluk gösterir (ör. **Bağlantı sağlıklı · son kontrol 21:04**) ve yanında **güncelleniyor** simgesi döner; ayrıntı için [Kanal durumu nasıl okunur](kanal-durumu.md). Yanıt geciken bir sınama **Bağlantı sorunu** sayılmaz; sınama arka planda sürer. Durum yalnız bağlantı gerçekten kurulamadığında, yetki ya da adres hatasında **Bağlantı sorunu** olur. Sağ tarafta **Bakım** (hedefteki nesneler), **İlgili ayarlar** menüsü ve kanala göre **Eşitle** ile **Özel uygulama ekle** düğmeleri bulunur.
2. **Zamanlanmış yayın planı şeridi** — Plandaki ürün sayısı, tekrar, sonraki çalışma; **Otomatik yayın** anahtarı, **Planı düzenle** ve **Planı şimdi çalıştır** düğmeleri ([Zamanlanmış plan](zamanlanmis-plan.md)).
3. **Kilit şeridi** — Kanalda yayın sürerken görünür; adım, ilerleme ve geçen süre gösterilir ([Yayın penceresi ve kilit](yayin-penceresi-ve-kilit.md)).
4. **Özet kutuları** — **Ürün**, **Zamanlanmış**, **Elle**, **Dağıtıldı**, **Yayınlandı**, **Başarısız** sayıları ([Satır durumları ve renkler](satir-durumlari.md)).
5. **Filtre çubuğu ve ürün listesi** ([Liste ve filtreler](liste-ve-filtreler.md)).
6. **Toplu işlem çubuğu** — Bir veya daha çok satır seçtiğinizde altta açılır.

Bir ürünün ayrıntısı satıra çift tıklayarak, satırdaki ürün adına tıklayarak ya da **⋯** menüsündeki **Detaylar** ile açılır ([Ürün detayı](urun-detayi.md)).

## İşlemler nereden yapılır?

Aynı işlem üç yerden başlatılabilir: satırın **⋯** menüsü (veya satıra sağ tıklama), birden çok satır seçildiğinde açılan **toplu işlem çubuğu** ve ürün ayrıntı panelinin altındaki düğmeler. İşlemler beş grupta toplanır:

| Grup | İşlemler |
|---|---|
| **Bu ürün** | **Detaylar**, **CVE listesi**, **Özel ayarlar**, **Geri bildirim gönder** |
| **Özel uygulama** | **Düzenle**, **Etkinleştir** / **Pasifleştir**, **Sil** (yalnız özel uygulamalarda) |
| **Zamanlanmış yayın** | **Zamanlanmış plana ekle**, **Plandan çıkar**, **CVE kuralına dahil et** / **CVE kuralından çıkar** |
| **Tek seferlik · hemen gönderilir** | **Şimdi yayınla**, **Şimdi yayınla ve dağıt** |
| **Hedefteki nesne** | **Yeniden gönder**, **Süresini doldur**, kanala göre **Uygulamayı … kaldır**, **Dağıtımı … kaldır** veya **Ürünü WSUS'tan kaldır** |

Bir işlem yalnızca seçili ürünlerin durumu için anlamlıysa görünür. Örneğin henüz yayınlanmamış bir ürün için **Yeniden gönder** gösterilmez; zaten planda olan bir ürün için **Zamanlanmış plana ekle** yerine **Plandan çıkar** görünür. Kanalda yayın sürerken yeni yayın düğmeleri yerine "Bu kanalda yayın sürüyor" yazar.

**Hedefteki nesne** grubu bir istisnadır: yazma izniniz varsa, ürünün hedefte Easy2Patch'e ait nesnesi olmasa da satır menüsünde görünür. Nesne yokken grubun işlemleri pasiftir ve grup başlığının altında nedeni tek satır yazar: "Hedefte Easy2Patch'e ait nesne yok"; son gönderim başarısız olduysa "Gönderim başarısız oldu; hedefte nesne oluşmadı". Böylece işlemler kaldırılmış gibi görünmez. Başarısız gönderim hedefte yarım nesne bıraktıysa onu Easy2Patch tanımaz; bunun için hedef sistemin kendi konsoluna bakın. Yazma izniniz yoksa grup hiç görünmez. Toplu işlem çubuğu değişmez: yalnız uygun ürünler için işlem sunar.

## Bu bölümdeki diğer sayfalar

* [Zamanlanmış plan](zamanlanmis-plan.md) — ürünleri plana ekleme / çıkarma, planı düzenleme ve hemen çalıştırma
* [Şimdi yayınla](simdi-yayinla.md) — tek seferlik yayın, yayınla ve dağıt, yeniden gönder
* [Gönder menüsü](gonder-menusu.md) — CVE, kurulu sürümler, panel ve aramada ürün adına tıklayınca kanal seçimi; CVE'lerden toplu gönderim
* [Yayın penceresi ve kilit](yayin-penceresi-ve-kilit.md) — adımlar, ilerleme, arka planda sürdürme, kanal kilidi
* [Hedefteki nesneler (Bakım)](hedefteki-nesneler.md) — hedef sistemdeki Easy2Patch nesneleri üzerinde işlemler
* [Ürün detayı](urun-detayi.md) — sürüm bilgileri, hedefteki sürümler, CVE, dağıtım durumu, yayın geçmişi
* [Özel ayarlar](ozel-ayarlar.md) — ürün bazında kurulum ve dağıtım ayarları
* [Process çakışması](process-cakismasi.md) — kullanıcının açık uygulamalarıyla çakışma
* [CVE kuralı kapsamı](cve-kurali-kapsami.md) — ürünü CVE tabanlı otomatik yayın kuralına dahil etme ya da kuraldan çıkarma
* [WSUS'ta eski sürümleri kapatma](wsus-eski-surumler.md) — yerine geçirme ve süresi dolmuş yapma
* [Özel uygulamalar](ozel-uygulamalar.md) — katalog dışı uygulama ekleme sihirbazı
* [Halkalı dağıtım](halkalar.md) — yeni sürümü halka halka dağıtma: halka setleri, ürün atamaları, koşular, geçiş şartları
* [Devre kesici ve durdurma](devre-kesici.md) — kesici eşikleri, beklenmeyen yayılım, acil durdurma ve tek tıkla çıkış, onaylı sürdürme
* [Bakım penceresi ve kurulum zamanı](bakim-penceresi-ve-kurulum-zamani.md) — SCCM bakım penceresi ile Easy2Patch'in halka açma ve kurulum pencereleri: neden ikisi var, kim ne zaman etkilenir
