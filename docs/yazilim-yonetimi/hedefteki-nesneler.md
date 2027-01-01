# Hedefteki nesneler (Bakım)

[English](../../docs-en/yazilim-yonetimi/hedefteki-nesneler.md)

Kanal sayfasındaki durum kartında bulunan **Bakım** düğmesi, hedef sistemde (SCCM, WSUS veya Intune) bulunan **Easy2Patch nesnelerini** listeleyen pencereyi açar. Bu pencere, katalog listesinden bağımsız olarak hedefte gerçekten ne olduğunu görmenizi ve toplu bakım yapmanızı sağlar: eski sürümleri temizlemek, süresi dolanları yeniden göndermek, plandan çıkarmak.

Bu pencere bir zaman penceresi değildir ve işlemleri hedefe hemen uygular. Kurulumun hangi saatlerde yapılacağını belirleyen SCCM bakım penceresi için: [Bakım penceresi ve kurulum zamanı](bakim-penceresi-ve-kurulum-zamani.md).

## Liste

Pencerenin başlığında hedef adı ve nesne sayısı yazar (ör. "SCCM · Bakım — SCCM üzerindeki Easy2Patch nesneleri. 124 nesne").

| Sütun | Anlamı |
|---|---|
| **Ürün** | Nesnenin ürün adı ve sürümü. |
| **ID** | Nesnenin hedef sistemdeki kimliği. |
| **Gönderim** | Nesnenin hedefe gönderildiği zaman ve yayın türü (zamanlanmış / elle). |
| **Hedefteki durum** | **Yayınlandı**, **Dağıtıldı**, **Süresi doldu**; WSUS'ta ayrıca reddedilmiş veya yerine geçilmiş nesneler. |
| **Dağıtım** | Nesneye bağlı dağıtım / atama sayısı. |
| **Planda** | Nesnenin ürünü kanal planındaysa **Zamanlanmış** etiketi. |

Easy2Patch'in yayınladığı Microsoft Store uygulamaları da SCCM ve Intune listelerinde görünür ve **Microsoft Store** rozeti taşır. Buradan kaldırılan Store uygulaması Store kaydına da yansır: **Store Uygulamaları** listesinde o yöntem yayınlanmamış sayılır ve **Yayın geçmişi**'nde **Hedeften kaldırıldı** görünür. Yöntem plandaysa sonraki zamanlanmış çalışma uygulamayı yeniden oluşturur ([Store Uygulamaları](store-uygulamalari.md#hedeften-kaldır)).

Üstteki **Nesne ara…** kutusu ürün adında, kimlikte ve ürün kimliğinde arar. Sütun başlıklarından sıralama ve süzgeç uygulanabilir; süzgeçler hedefteki tüm nesnelere uygulanır.

### Listenin güncelliği

Hedefteki nesne listesi kısa bir süre önbellekte tutulur; pencere hızlı açılır ve arka planda yeniden denetlenir. Bir yayın, süre doldurma veya kaldırma işlemi bittiğinde liste kendiliğinden yenilenir. Hedef sistemden hemen yeniden okumak için **Yenile** düğmesine tıklayın.

Hedef sisteme ulaşılamıyorsa "… hedefinden nesne listesi alınamadı. Bağlantı ayarlarını kontrol edin." uyarısı ve **Yeniden dene** düğmesi görünür.

## İşlemler

Bir satırın **⋯** menüsünden ya da satırları seçip pencerenin altındaki düğmelerden şu işlemleri yapabilirsiniz:

| İşlem | Ne yapar | Ne zaman görünür |
|---|---|---|
| **Yeniden gönder** | Nesneyi hedefe yeniden gönderir; içerik ve meta veri yenilenir. Zamanlanmış plan değişmez. | Nesne hedefteyse (yayınlandı, dağıtıldı veya süresi doldu) ve katalogdaki bir ürüne bağlıysa. |
| **Süresini doldur** | **SCCM:** önce uygulamanın bütün dağıtımları (elle eklenenler dahil) kapatılır (silinmez, ayarlarıyla konsolda kalır), sonra uygulama süresi dolmuş olarak işaretlenir. Bir dağıtım kapatılamazsa uygulama emekliye ayrılmaz ve kapatılanlar yeniden açılır. **Intune:** uygulamanın atamaları kaldırılır. Her ikisinde de uygulama silinmez, istemciler bu sürümü artık almaz ve cihazlarda kurulu yazılım kaldırılmaz. | SCCM ve Intune kanallarında, yayınlanmış veya dağıtılmış nesnelerde. |
| **Plandan çıkar** | Nesnenin ürününü kanal planından çıkarır. Nesne hedefte kalır. | Ürün plandaysa. |
| **Dağıtımı sil** | Uygulama hedefte kalır; seçtiğiniz dağıtımlar (SCCM) ya da atamalar (Intune) silinir. Ayrıntı: [Dağıtımı sil](#dağıtımı-sil). | SCCM ve Intune kanallarında, dağıtımı olan nesnelerde (**Dağıtım** sütunu 0'dan büyük). WSUS kanalında yoktur. |
| **Kaldırma dağıtımı gönder** / **Kurma dağıtımına geri dön** | Uygulamayı yeniden yayınlamadan kaldırma ya da kurma dağıtımı gönderir; hedef koleksiyon / gruplar bu gönderim için seçilebilir ([Şimdi yayınla](simdi-yayinla.md#kurulu-bir-uygulamayı-kaldırmak-kaldırma-dağıtımı-gönder)). | SCCM ve Intune kanallarında, katalogdaki bir ürüne bağlı ve hedefte duran nesnelerde (**Yayınlandı**, **Dağıtıldı**); kaldırma için dağıtımı zaten kaldırma, kurma için dağıtımı zaten kurma olan nesneler dışarıda kalır. Düğme, seçilen nesnelerden işleme uygun ve meşgul olmayan en az biri varsa etkindir; uygun nesnelerin hepsi meşgulse pasiftir ve nedeni yanında yazar. |
| **… üzerinden sil** | Nesneyi hedeften kaldırır. Geri alınamaz. Ürün zamanlanmış plandaysa onay penceresinde **Plandan da çıkar** seçeneği (başlangıçta seçili) görünür: seçilmezse sonraki zamanlanmış çalışma uygulamayı hedefte yeniden oluşturur. Nesne açık bir halka koşusundaysa onay penceresi bunu uyarır; onaylarsanız nesne gerçekten kaldırıldıktan sonra koşu **İptal edildi** olarak kapanır ([Halkalar](halkalar.md#hedeften-kaldırma-ve-açık-koşu)). | Her durumdaki nesnede: devre dışı, reddedilmiş veya yerine geçilmiş nesneler ve katalogda karşılığı olmayan nesneler dahil. |

**Yeniden gönder** SCCM ve Intune'da katalogdaki **güncel** sürümü gönderir (üzerine yazar); eski bir sürüm nesnesini seçtiyseniz onay penceresi bunu uyarır. WSUS'ta seçtiğiniz revizyon gönderilir.

**Dağıtımı sil** dışındaki işlemler bir onay penceresi açar: "N nesne için '…' işlemi … üzerinde çalıştırılacak." Silme işlemi kırmızı bir düğmeyle onaylanır.

Birden çok nesne seçildiğinde pencere seçimi ikiye ayırır: işleme uygun nesneler çalıştırılır, uygun olmayanlar **Seçilenlerden gönderilmeyecek olanlar** altında nedeniyle listelenir (hedefte uygulaması yok, yayın tamamlanmadı, süresi dolmuş, dağıtımı zaten kaldırma / kurma, başka bir işlem sürüyor); sayılar yalnız çalıştırılan kümeyi sayar ve hiçbir nesne sessizce düşürülmez. Sunucu da nesnenin ürününü ayrıca denetler: bu listeden sonra uygun kalmayan ürün (ör. ürünün son yayını başarısız olmuş) bilet kaleminde **Atlandı** olarak nedeniyle görünür, kalanlar çalışır. **Süresini doldur** ve **… üzerinden sil** işlemlerinde o anda başka bir işlemde olan ürün **Atlandı: ürün başka bir işlemde** kalemiyle bekler; görev dizisinin kullandığı uygulama silinmez, kalemi **Korundu: uygulamayı bir görev dizisi kullanıyor** olur ve özet kaldırılan ile korunan (görev dizisi) sayılarını ayrı verir. Sonuç ilerleme penceresinde ve **Kayıtlar › Yayın** sekmesinde görünür.

### Dağıtımı sil

Bir uygulamayı hedefte tutup yalnız dağıtımlarını temizlemek için kullanılır (ör. pilot dağıtımı bitince). Uygulama silinmez, süresi dolmaz ve görev dizilerine hiçbir şekilde dokunulmaz; kanalın **Hedeften kaldır › yalnız dağıtım** ile aynı kaldırma işi çalışır.

1. Nesneyi seçin (en çok 25 nesne) ve **Dağıtımı sil** düğmesine ya da satırın **⋯** menüsündeki **Dağıtımı sil** işlemine tıklayın. Ürün listesindeki satır menüsü, toplu seçim çubuğu ve ürün ayrıntısındaki **Dağıtımı … kaldır** düğmesi aynı pencereyi açar (ürünün hedefteki nesneleri bulunur, silinecek koleksiyon / gruplar bu pencerede seçilir).
2. Açılan pencere her nesnenin dağıtımlarını listeler: **Koleksiyon** (Intune'da **Grup**; "Tüm kullanıcılar" / "Tüm cihazlar" atamaları ve hariç tutulan gruplar da görünür), **Amaç** (**Zorunlu** / **Kullanılabilir**) ve **Eylem** (**Kur** / **Kaldır**). Başlangıçta hepsi seçilidir; silmek istemediklerinizin işaretini kaldırın. Hiçbiri seçili değilse düğme pasiftir.
3. Ürün kanalın zamanlanmış planındaysa **Plandaki otomatik dağıtımı da kapat** seçeneği görünür (başlangıçta seçili). Seçiliyse ürünün kendi ayarında **Özel ayarlar › Dağıtım › Otomatik dağıtım** (Intune'da **Otomatik atama**) kapatılır: ürün **plandan çıkmaz**, yeni sürümleri zamanlanmış olarak yayınlanmaya devam eder (yama akışı sürer); yalnız dağıtım durur ve silinen dağıtımlar sonraki çalışmada yeniden oluşmaz. Ürünün ayarını değiştirme yetkiniz yoksa dağıtımlar yine silinir ve bir uyarı görünür. Seçili değilse ürünün ayarı değişmez; dağıtımlar en geç sonraki sapma denetiminde (varsayılan 6 saat) yeniden oluşturulabilir ([Zamanlanmış plan](zamanlanmis-plan.md)). Sonradan dağıtıma yeniden başlamak için ürünün özel ayarlarında otomatik dağıtımı açın ya da **Şimdi yayınla ve dağıt** kullanın.
4. **Dağıtımı sil** ile onaylayın.

Sonuç:

* Nesnenin hedefteki durumu **Yayınlandı** olur (dağıtımı kalmadığı için **Dağıtıldı** değildir); ürün listesindeki son durum da **Yayınlandı** görünür. Seçmediğiniz dağıtımlar kaldıysa ürün **Dağıtıldı** olarak kalır.
* Intune'da yalnız seçilen atamalar silinir, diğer atamalar olduğu gibi kalır.
* Ürün geçmişinde **Dağıtım silindi** satırı yazılır; denetim kaydında ve sistem günlüğünde (olay 1203, "Dağıtım kaldırıldı") işlem kullanıcı adıyla görünür.
* Bir nesnenin dağıtımları hedeften okunamıyorsa o nesne için bir uyarı görünür ve o nesnede seçim yapılamaz. Seçilen dağıtım bu arada başka biri tarafından silinmişse nesne **bulunamadı** olarak sayılır, hata verilmez.

**Gerekenler:** kanalda yazma yetkisi (Bakım penceresindeki diğer işlemlerle aynı), hedef sistem bağlantısının tanımlı olması ve ürünün süren bir yayında ya da başka bir bakım işinde olmaması. Aksi halde işlem başlatılmaz ve nedeni bir iletiyle bildirilir.

> [!NOTE]
> Ürün ayrıntısındaki **Hedefteki sürümler** bölümü aynı bilgiyi tek bir ürün için gösterir ve eski sürümleri tek tek kaldırmanızı sağlar ([Ürün detayı](urun-detayi.md)).

## WSUS sunucu bakımı

**Güncellemeler (WSUS)** kanalının Bakım penceresinde, arama kutusunun yanında iki ek düğme bulunur. Bu düğmeler kanalda yazma yetkisi olan rollere ve WSUS bağlantısı tanımlıyken görünür:

| Düğme | Ne yapar |
|---|---|
| **WSUS temizliği** | WSUS sunucu temizliğini çalıştırır: süresi dolan ve yerine yenisi gelen güncellemeler reddedilir, kullanılmayan güncellemeler ve bilgisayarlar silinir, disk alanı boşaltılır. İşlem birkaç dakika sürebilir. Bitince "WSUS temizliği tamamlandı (N sn)" iletisi görünür. |
| **Yerine yenisi gelenleri kaldır** | Easy2Patch'in yayınladığı ve yerine yeni sürümü gelen güncellemeleri WSUS'tan kaldırır. Sonuç "N güncellemeden M tanesi WSUS'tan kaldırıldı" biçiminde bildirilir; kaldırılamayanlar varsa sayısı ayrıca yazılır, kaldırılacak güncelleme yoksa "Kaldırılacak güncelleme yok" görünür. |

Her iki düğme de önce **WSUS sunucu bakımı** başlıklı bir onay penceresi açar; işlem **Çalıştır** ile başlar. Kanalda yayın sürerken bu işlemler başlatılamaz.

> [!NOTE]
> Yayından sonra otomatik WSUS temizliği ve eskimiş güncellemelerin silinmesi **Ayarlar › Dağıtım Ayarları › Güncelleme** sayfasından ayrıca ayarlanır ([Güncelleme](../ayarlar/dagitim-ayarlari/guncelleme.md)). Buradaki düğmeler bu işlemleri beklemeden, istediğiniz anda çalıştırır.

## Ne zaman kullanılır?

* **Emekliye ayırma** modunda biriken eski SCCM uygulamalarını kontrol etmek ve "Son N sürümü koru" kuralı dışında kalanları kaldırmak.
* Hedef sistemden elle silinmiş ya da değiştirilmiş nesneleri tespit etmek ve gerekirse **Yeniden gönder** ile geri getirmek.
* Bir ürünü kullanımdan kaldırırken önce **Plandan çıkar**, sonra **… üzerinden sil** ile hedeften temizlemek.
* WSUS'ta biriken eski Easy2Patch güncellemelerini **Yerine yenisi gelenleri kaldır** ile, sunucuyu **WSUS temizliği** ile toparlamak.

Kanalın bağlantısı tanımlı değilse pencerede liste yerine **Bağlantı tanımlı değil** kutusu ve **Bağlantı ayarlarını aç** bağlantısı görünür. Bu durumda başlatılan bir işlem "Hedef sistemin bağlantısı tanımlı değil; işlem başlatılmadı." iletisiyle reddedilir ([Bağlantı yapılandırılmamış](../sorun-giderme/baglanti-yapilandirilmamis.md)).
