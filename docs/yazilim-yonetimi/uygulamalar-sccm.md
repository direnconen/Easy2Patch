# Uygulamalar (SCCM)

[English](../../docs-en/yazilim-yonetimi/uygulamalar-sccm.md)

**Yazılım Yönetimi › Uygulamalar (SCCM)** kanalı, katalogdaki üçüncü parti ürünleri Microsoft Configuration Manager'a **uygulama** olarak yayınlar ve isterseniz koleksiyonlara dağıtır. Bu kanal **Advanced**, **Enterprise** ve **Demo** lisanslarında görünür.

![Uygulamalar (SCCM) sayfası](../.gitbook/assets/yazilim-uygulamalar.png)

## Ön koşullar

* **Ayarlar › Bağlantı Ayarları › SCCM** sayfasında SMS Provider sunucusu ve kimlik doğrulama tanımlı olmalı ([SCCM bağlantısı](../ayarlar/baglanti-ayarlari/sccm.md)).
* **Ayarlar › Dağıtım Ayarları › Uygulama** sayfasında içerik kaynak paylaşımı (UNC) ve içeriğin dağıtılacağı dağıtım noktaları seçilmiş olmalı ([Uygulama dağıtımı](../ayarlar/dagitim-ayarlari/uygulama.md)).
* Kurulu cihaz sayıları ve raporlar için **Ayarlar › Bağlantı Ayarları › Veritabanı** sayfasında SCCM veritabanı tanımlı olmalı ([Veritabanı](../ayarlar/baglanti-ayarlari/veritabani.md)).

## Yayında ne olur?

1. Kurulum dosyası indirilir ve katalogdaki SHA-256 değeriyle doğrulanır.
2. Dosyalar içerik kaynak paylaşımına kopyalanır.
3. SCCM'de uygulama ve dağıtım türü oluşturulur (kurulum / kaldırma komutları, algılama yöntemi, en fazla çalışma süresi katalogdan ya da ürünün özel ayarlarından gelir).
4. **Yayın sırasında içeriği DP'lere dağıt** açıksa içerik seçili dağıtım noktalarına gönderilir.
5. **Yayından sonra otomatik dağıtım oluştur** açıksa ya da **Şimdi yayınla ve dağıt** kullanıldıysa hedef koleksiyonlara dağıtım oluşturulur.

Katalogda yeni sürüm geldiğinde ne olacağını **Ayarlar › Dağıtım Ayarları › Uygulama** sayfasındaki **Katalogda yeni sürüm geldiğinde** seçeneği belirler: aynı SCCM uygulaması yeni revizyonla güncellenir ya da eskisi emekliye ayrılıp yeni bir uygulama oluşturulur (bu durumda son N sürüm korunur).

Yeni sürüm hiçbir hedef koleksiyona dağıtılamazsa önceki sürüm emekliye ayrılmaz ve son N sürüm temizliği yapılmaz; önceki sürüm ve dağıtımları etkin kalır ve olay **3222** (Önceki sürüm korundu: yeni sürüm dağıtılamadı) yazılır. Dağıtım hatası giderilip ürün yeniden dağıtılır; önceki sürüm, sonraki sürümün yayınında emekliye ayrılır.

## Takip eşitlemesi ve kopya koruması

Easy2Patch yayınladığı her SCCM uygulamasını bir takip kaydıyla izler. Uygulamayı SMS Provider üzerinden yazar, takip eşitlemesinde ise SCCM veritabanından okur. Eşitleme her yayın koşusunda, **Eşitle** düğmesiyle ve bakım işlerinde çalışır.

### SCCM'de görünmeyen uygulamanın kaydı ne zaman kaldırılır

SCCM veritabanında görünmeyen bir uygulamanın takip kaydı **hemen kaldırılmaz**. Kayıt ancak iki koşul birlikte sağlanınca kaldırılır:

* uygulama **3 ardışık eşitlemede** görülmemiş olmalı;
* ilk görülmediği andan bu yana **en az 60 dakika** geçmiş olmalı.

Bu kural sabittir; ayarı yoktur.

**Neden?** Yeni oluşturulan bir uygulama SCCM veritabanında birkaç saniye ile birkaç dakika arasında geç görünebilir. Bu gecikme yoğun SQL'de, yavaş SMS Provider'da ya da siteler arası çoğaltmada olur. Eskiden eşitleme bu sırada yeni kaydı siliyordu. Sonraki yayın ürünü hiç yayınlanmamış sayıp SCCM'de ikinci bir uygulama açıyordu.

**Bu sürede ne görürsünüz?**

* Ürün listede son yayın durumuyla görünmeye devam eder.
* Yayın koşuları aynı uygulamayı kullanır ve yeni uygulama açmaz.
* Kayıtlar'da olay yazılmaz.
* Uygulama veritabanında görünür görünmez sayaç sıfırlanır.

Uygulamayı SCCM konsolundan bilerek sildiyseniz, kayıt en geç 60 dakika ve 3 eşitleme sonra kendiliğinden kaldırılır. Beklemek istemiyorsanız aradaki eşitlemeleri **Eşitle** ile tetikleyebilirsiniz. Dağıtımdaki bir sürüm kaldırılırsa olay **3139** yazılır.

Eşitleme tek seferde takip kayıtlarının olağan dışı bir kısmını (yarısı ya da tamamı) kaldıracak olursa hiçbir kaydı silmez. Bu durumda olay **3122** yazılır; bu koruma aynen geçerlidir.

### Takip kaydı kaybolan yeni sürüm

Bazen yeni sürümün uygulaması SCCM'de oluşur ama takip kaydı yazılamaz. Örnek nedenler: yanıt kaybı, zaman aşımı, kilidin kaldırılması. Önceki sürüm takipteyken bu uygulama eskiden kalıcı yetim kalırdı; artık iki yoldan tanınır:

* **Sonraki yayın:** SCCM'de aynı ürün damgası, aynı sürüm ve aynı seçenekle (Uygulama / Güncelleme) takip edilmeyen uygulama aranır. Bulunursa yeni uygulama oluşturulmaz, o uygulama kullanılır. Önceki sürüm her zamanki gibi emekliye ayrılır.
* **Eşitleme:** Bu tür uygulama, takipteki sürümlerden farklı bir sürümse ve onlardan sonra oluşturulduysa takibe alınır. Sonraki yayın koşusu içeriği dağıtır, otomatik dağıtım açıksa dağıtır ve önceki sürümü emekliye ayırır.

Takipteki sürümle aynı sürümü taşıyan ikinci uygulama gerçek kopyadır. Takibe alınmaz; olay **3126** özetinde "kopya" olarak sayılır. Easy2Patch SCCM'deki hiçbir uygulamayı kendiliğinden silmez.

### SCCM veritabanı ile SMS Provider farklı siteyi gösteriyor (olay 3827)

Eşitleme, koşu başına bir kez iki site kodunu karşılaştırır:

* **Ayarlar › Bağlantı Ayarları › Veritabanı** sayfasındaki SCCM veritabanının sitesi;
* SMS Provider'ın bağlı olduğu site.

İkisi farklıysa olay **3827** (uyarı, kullanıcı eylemi) yazılır. Bu durum genellikle veritabanı merkezi yönetim sitesini (CAS), Provider ise birincil siteyi gösterdiğinde olur. Easy2Patch uygulamayı Provider'ın sitesinde oluşturur, ama veritabanı onu ancak çoğaltmadan sonra görür. Çoğaltma gecikir ya da bozulursa yeni uygulamalar geç görünür.

**Ne yapmalı?** Veritabanı ayarını, olayda adı geçen Provider sitesinin veritabanına (`CM_<site kodu>`) çevirin.

Site kodlarından biri okunamazsa uyarı yazılmaz.

### Destek kontrol listesi

SCCM konsolunda aynı ürün ve sürümden birden çok uygulama görürseniz nedeni Kayıtlar'daki şu izlerden bulunur. **Kayıtlar › Yayın** ayrıntısı da koşunun notlarını gösterir: takipsiz kalan SCCM uygulaması sayısı, zaman aşımına uğrayan işlem sayısı ve koşunun **Yayın kilitlerini kaldır** ile durdurulduğu ([Yayın kayıtları](../kayitlar/yayin-kayitlari.md)).

| Nerede bakılır | Ne anlatır | Ne yapılır |
|---|---|---|
| Olay **5121** ve bilette ürün satırı "Yayın tamamlanmadı: … takip kaydını tamamlayamadı" (nedeniyle) | Uygulama SCCM'de oluştu ama takip kaydı tamamlanamadı. Neden alanı ayırır: takip kaydı yazılamadı, içerik paketi henüz görünmüyor, SCCM veritabanı okunamadı ya da tanımlı değil. | Sonraki yayın ya da eşitleme tamamlar. Sürerse SCCM veritabanı bağlantısını denetleyin. |
| Olay **3124** / **3109** | SCCM veritabanı tanımlı değil; takipsiz uygulama aranamıyor, yayın başlamaz. | **Ayarlar › Bağlantı Ayarları › Veritabanı**'nda SCCM veritabanını tanımlayın. |
| Olay **3126** | Eşitlemenin takipsiz uygulama sayıları: takibe alınan, kopya, ürünü katalogda olmayan, okunamayan, eşleşme kararı bekleyen. | Kopyaları konsolda dağıtımı olmadığını denetleyip emekliye ayırın ya da silin. |
| Olay **1180** / **3181** / **3182** | Yayın, SCCM'de takipsiz kalmış aynı sürümü yeniden kullandı (3181: başka kopyalar da var) ya da arama yapılamadı. | 3181'de diğer kopyaları inceleyin; 3182 sürerse SMS Provider erişimini denetleyin. |
| Olay **5109** ve bilette "Koşu bu ürün bitmeden sona erdi" | Ürün süre sınırını aştı. Hedefteki işlem arkada sürerken kanal kilidi en çok 25 dakika tutulur; bekleyen yayın aynı ürünü ikinci kez göndermez. | Büyük içerikte **İşlem başına zaman aşımı (sn)** değerini en az 1200 yapın. |
| Bilette "Durduruldu: … Yayın kilitlerini kaldır" ve olay **3674** | Kilit elle kaldırıldı; süren yayın durduruldu. Yayın bitene kadar kilit korunur. | Yayın sürerken kilidi kaldırmayın; kilit kalktıktan sonra yeniden yayınlayın. |
| Olay **3827** | SCCM veritabanı ile SMS Provider farklı siteyi gösteriyor; yeni uygulamalar eşitlemede geç görünür. | Veritabanını Provider'ın sitesinin veritabanına çevirin (yukarıda). |
| Olay **3185** | Betikler yeniden imzalanamadı; uygulama değiştirilmedi ve takipte. | Zaman damgası adresine vekil sunucu üzerinden erişimi denetleyin; imza kendiliğinden yeniden denenir. |

## Listedeki sütunlar

| Sütun | Anlamı |
|---|---|
| **Ürün** | Ürün adı, üretici, mimari, paket türü ve kategori. Özel uygulamalarda **ÖZEL** rozeti. |
| **Sürüm** | Katalogdaki paketin sürümü; altında üreticinin yayın tarihi. |
| **Boyut** | Kurulum dosyasının boyutu. |
| **Risk (CVSS)** | Ürünün bilinen açıklarının en yüksek CVSS skoru, CVE sayısı ve son 90 günde eklenenler. |
| **Kurulu (son sürüm)** | Son sürümün kurulu olduğu bilgisayar sayısı; SCCM, WSUS ve Intune birlikte okunur, aynı bilgisayar bir kez sayılır. |
| **Gerekli** | Zorunlu bir dağıtımın son sürüme ihtiyacı olduğunu söylediği (kurulumu süren ya da hata veren) ve henüz kurulmamış bilgisayarlar. Dağıtım durumu SCCM'de **Bilinmiyor** (Unknown) olan bilgisayarlar sayılmaz, ayrıntıda ayrı satırda yazar. Ürün yayınlanmadan önce "—". |
| **Eski sürüm yüklü** | Ürünün eski bir sürümü kurulu olan bilgisayarlar. Özel uygulamalarda "—". |
| **Plan** | **Planda**, **Elle** veya **Planda değil**. |
| **Durum** | Son yayının sonucu ([Satır durumları ve renkler](satir-durumlari.md)). |

## Kanala özgü düğmeler ve işlemler

| Öğe | Açıklama |
|---|---|
| **Eşitle** | SCCM'deki Easy2Patch nesnelerinin listesini yeniden okur ve Easy2Patch'in kayıtlarını SCCM'deki gerçek durumla eşitler. SCCM konsolundan elle silinen ya da değiştirilen uygulamalardan sonra kullanın. |
| **N eşleşme adayı** (rozet) | Easy2Patch 3 ya da eski 4.x sürümlerinden kalan, takipsiz uygulamaları gösterir; pencereden sahiplenebilir ya da emekliye ayırabilirsiniz ([Easy2Patch 3 ve eski 4.x sürümlerinden kalan SCCM uygulamaları](sccm-eski-uygulamalar.md)). |
| **Özel uygulama ekle** | Katalogda olmayan bir uygulamayı ekler ([Özel uygulamalar](ozel-uygulamalar.md)). |
| **Şimdi yayınla ve dağıt** | Yayından hemen sonra hedef koleksiyonlara dağıtım oluşturur ([Şimdi yayınla](simdi-yayinla.md)). |
| **Süresini doldur** | SCCM'deki uygulamayı emekliye ayırır; istemciler artık bu sürümü almaz. Nesne silinmez, gerekirse yeniden gönderilebilir. |
| **Uygulamayı SCCM'den kaldır** | Uygulamayı ve bağlı nesnelerini SCCM'den siler. Geri alınamaz. |
| **Dağıtımı SCCM'den kaldır** | Yalnız dağıtımları kaldırır; uygulama SCCM'de kalır. Dağıtılmış ürünlerde görünür. |

Bakım penceresindeki **Dağıtımı sil** ise hangi dağıtımların silineceğini listeden seçtirir ([Hedefteki nesneler](hedefteki-nesneler.md#dağıtımı-sil)).

## Ürün özel ayarları

**⋯ › Özel ayarlar** penceresinde ürün için görünen ad, simge, kurulum / kaldırma komutları, kurulum davranışı, otomatik dağıtım, dağıtım amacı, hedef koleksiyonlar, içerik klasörleri ve çalışma süreleri genel ayarlardan farklı tanımlanabilir. Ayrıntı: [Özel ayarlar](ozel-ayarlar.md).

## İlgili ayarlar

Durum kartındaki **İlgili ayarlar** menüsü bu kanalın ayar sayfalarına götürür: **Dağıtım Ayarları · Uygulama**, **Bağlantı Ayarları · SCCM** ve **Genel Ayarlar · Bakım**.
