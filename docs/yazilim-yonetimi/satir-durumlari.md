# Satır durumları ve renkler

[English](../../docs-en/yazilim-yonetimi/satir-durumlari.md)

Ürün listesinde her satır iki şeyi gösterir: ürünün **plan** ile ilişkisi ve son yayının **sonucu** (durum). Kanal listelerindeki **Plan** sütunu planla ilişkiyi gösterir; gönderimin elle mi zamanlanmış mı yapıldığı **Durum** hücresinde ("· Elle" / "· Zamanlanmış") ve **Dağıtım kayıtları** ekranının **Gönderim şekli** sütununda yazar.

## Plan ve satırın sol kenar rengi

| Plan | Satırın sol kenarı | Anlamı |
|---|---|---|
| **Planda** | Deniz mavisi (turkuaz) şerit | Ürün kanalın zamanlanmış planındadır; plan her çalıştığında ürünün yeni sürümü yayınlanır. Hücrenin altında planın **sonraki çalışma** zamanı yazar. Ürün ayrıca elle de yayınlandıysa "son elle" tarihi eklenir. |
| **Elle** | Mor şerit | Ürün planda değildir; son yayını elle (tek seferlik) yapılmıştır ve nesne hâlâ hedeftedir. Hücrenin altında son yayın zamanı yazar. |
| **Planda değil** | Şerit yok | Ürün planda değildir ve elle yayınlanmış bir nesnesi de yok (hiç yayınlanmamış, hedeften kaldırılmış ya da gönderen bilinmiyor). |

Plan şeridinin sağ altında bu renklerin açıklaması vardır: "Zamanlanmış: plan dahilinde, otomatik" ve "Elle: bir kez, hemen".

Özel uygulamalarda sol kenarda ayrıca koyu renkli ince bir şerit bulunur. **Pasif** özel uygulamaların satırı soluk görünür.

## Durum

| Durum | Renk | Anlamı |
|---|---|---|
| **Dağıtıldı** | Yeşil | Yayın ve dağıtım (SCCM) ya da atama (Intune) yapıldı. |
| **Kaldırma dağıtıldı** | Sarı | Ürünün güncel dağıtımı bir **kaldırma** dağıtımıdır (ürün cihazlardan kaldırılıyor). Kurma dağıtımına dönmek için **Kurma dağıtımına geri dön** kullanılır. |
| **Yayınlandı** | Deniz mavisi | Ürün hedef sisteme yüklendi; dağıtım ya da atama yok. Dağıtım göndermek için **Şimdi yayınla ve dağıt** ya da (yeniden yayınlamadan) **Kurma dağıtımına geri dön** kullanılır. Dağıtımsız yayınlanmış bu sürümde hedef koleksiyon / grup listesini değiştirmek zamanlanmış koşuda dağıtım açmaz; **Şimdi yayınla ve dağıt** ise **Varolan dağıtımları koru** (Intune'da **Varolan atamaları koru**) kapalıyken dağıtımı güncel listeye oluşturur, açıkken açmaz ve bilet kalemi **Kurma dağıtımına geri dön** (yalnız dağıtım; sunucu iletisinde "Deploy (deploy only)") ile oluşturmanızı söyler ([Özel ayarlar](ozel-ayarlar.md#sccm)). |
| **Başarısız** | Kırmızı | Son yayın denemesi başarısız oldu. Ayrıntı **Kayıtlar › Yayın** sekmesinde ve ürün ayrıntısının yayın geçmişindedir. |
| **Süresi doldu** | Sarı | Nesnenin süresi dolduruldu; istemciler bu sürümü artık almaz. |
| **Yayınlanmadı** | Gri çerçeve | Ürün bu kanalda hedefte değil: hiç yayınlanmadı ya da yayını/dağıtımı hedeften kaldırıldı. Kaldırılan ürün de bu durumla görünür (ayrı bir "Hedeften kaldırıldı" durumu yoktur), durum süzgecinde **Yayınlanmadı** altında listelenir ve yeniden yayınlanabilir; kaldırma kaydı ürün geçmişinde ve **Kayıtlar**'da kalır. |

Durum ürün başınadır. Uygulama hedefte duruyorsa (son sonuç **Başarısız** olsa bile) **Yeniden gönder**, **Süresini doldur**, **Uygulamayı kaldır** ve **Dağıtımı kaldır** satır menüsünde görünür. Katalogda hedeftekinden **yeni bir sürüm** varsa **Şimdi yayınla** ve **Şimdi yayınla ve dağıt** durum ne olursa olsun açılır; süresi dolmuş uygulamanın dağıtımları **Dağıtımı kaldır** ile silinebilir. Hedef sistemle bağlantı yokken **Süresini doldur**, **Uygulamayı kaldır** ve **Dağıtımı kaldır** pasif görünür ve nedeni yazar.

Durumun altında son işlemin zamanı ve türü ("zamanlanmış" veya "elle") yazar (**Süresi doldu** durumunda tür yazılmaz; süresi doldurma işleminin türü bilinmez). İmleci bu satırın üzerine getirdiğinizde son yayının iletisi gösterilir.

## SCCM durumu hedeften eşitlenir

**Uygulamalar (SCCM)** kanalında satır durumu, Easy2Patch'in kendi yayın kayıtlarından değil, SCCM'de şu an olandan gelir:

| SCCM'de | Satır durumu |
|---|---|
| Uygulama yok (Easy2Patch dışında silinmiş) | **Yayınlanmadı** |
| Uygulama var, dağıtımı var (dağıtım Easy2Patch dışında yapılmış olsa da) | **Dağıtıldı** |
| Uygulama var, dağıtımı yok | **Yayınlandı** |
| Uygulama var, dağıtımı yok ve aynı sürümün son yayını ya da dağıtımı başarısız (yayın yarım kaldı) | **Başarısız · yarım kaldı** (**Başarısız** süzgecinde listelenir) |
| Uygulama emekliye ayrılmış (Retired) | **Süresi doldu** (ürünün etkin başka bir uygulaması yoksa; süresi dolan eski uygulamadan sonra yeniden yayınlanan ürün yeni uygulamanın durumunu gösterir) |

Hedef sürüm de SCCM'deki uygulamadan okunur. "Zaten yayınlı" sonucu olan bir koşu, var olan bir dağıtımı **Yayınlandı**'ya geri çekmez.

- **Ne zaman:** 30 dakikada bir (**SCCM durum uzlaştırması** görevi, web uygulamasıyla birlikte çalışır), **Sync** düğmesine basıldığında ve her SCCM yayın / kaldırma koşusunun sonunda. Sayfa açılışı ve **Yenile** SCCM'ye gitmez; son bilinen durum anında gösterilir.
- **Gereken:** Ayarlar › Bağlantılar'daki SCCM veritabanı bağlantısı ve hesabın SCCM görünümlerini (`v_ConfigurationItems`, `v_Applications`, `v_CIAssignment`, `v_CIAssignmentToCI`) okuma izni. Yalnız okuma yapılır; yeni bağlantı ya da ayar yoktur. Bağlantı yoksa eşitleme atlanır, kayıtlardaki durum kalır.
- **Olaylar:** SCCM'de bulunamayan uygulama (3133), Easy2Patch dışında yapılmış dağıtım (3221), SCCM okunamadı (3136). Uygulamanın silinmiş olması ürün geçmişinde ve **Kayıtlar**'da kalır.
- **Dağıtımdaki sürüm SCCM'de yoksa:** Easy2Patch'in dağıttığı (ya da halkalı dağıtımda kullanılan) bir sürümün uygulaması SCCM'de bulunamazsa takip kaydı kaldırılır, olay **3139** (Dağıtımdaki SCCM uygulaması bulunamadı) yazılır ve durumun altında "**X sürümü SCCM'de bulunamadı**" uyarısı görünür. Uyarı ürün yeniden dağıtılınca kalkar. Dağıtımı olmayan sürümün kaydı eskisi gibi olaysız kaldırılır.
- **Güvenlik kilidi:** İzlenen ürünlerin olağan dışı bir kısmı birden bulunamazsa (en az 5 ürün ve %30'dan fazlası ya da 50'den fazlası) bu ürünler bir sonraki tura kadar son bilinen durumda tutulur, diğer ürünlerin durumu güncellenir ve uyarı 3135 yazılır. En az 25 dakika sonra hâlâ bulunamazlarsa ve izlenen ürünlerin en az yarısı SCCM'de bulunuyorsa (bağlantı doğru siteye bakıyor) **Yayınlanmadı** olarak işaretlenir; SCCM'de toplu silme yaptıysanız bir şey yapmanız gerekmez. İzlenen ürünlerin yarısından azı bulunuyorsa kilit açılmaz: SCCM veritabanı bağlantısı yayın yapılan siteden başka bir siteye bakıyor ya da okuma eksik olabilir. SCCM boş liste döndürdüyse hiçbir durum değiştirilmez.
- **Günlük:** Her tur `Logs\Easy2Patch.SccmReconcile.log` dosyasına (CMTrace biçimi) yazılır: başlangıç / bitiş, tetik, süre, okunan uygulama ve dağıtım sayıları, ürün başına eski → yeni durum ve nedeni, kilit kararı, hatalar.

Yayın penceresinde ürün başına ayrıca şu ara durumlar görülebilir: **Sırada** (henüz işlenmedi) ve **Atlandı** (ürün zaten güncel ya da katalogda bulunamadı).

## Ürün adının yanındaki işaretler

| İşaret | Anlamı |
|---|---|
| **ÖZEL** | Katalog dışı, sizin eklediğiniz özel uygulama. |
| **Pasif** | Özel uygulama pasif; listede görünür ama plana alınamaz ve yayınlanamaz. |
| Ayar simgesi (kaydırıcılar) | Üründe genel ayarların yerine geçen **özel ayar** var. İmleci üzerine getirdiğinizde hangi ayarın (Process çakışması, kurulum ayarları) özelleştirildiği yazar. |

## Risk sütunu

**Risk (CVSS)** sütunu ürünün bilinen açıklarının en yüksek CVSS skorunu ve bandını gösterir: **Kritik** (≥ 9), **Yüksek** (≥ 7), **Orta** (≥ 4), **Düşük** (> 0), **Yok**. Altında CVE sayısı ve son 90 günde eklenenler (ör. "+3 / 90 gün") yazar. "Katalog puanı" ibaresi, ürünle eşleşen CVE kaydı olmadığını ve skorun katalogdan geldiğini belirtir.

## Özet kutuları

Listenin üstündeki kutular kanaldaki ürünleri sayar:

| Kutu | Anlamı |
|---|---|
| **Ürün** | Kanaldaki toplam ürün sayısı. |
| **Zamanlanmış** | Kanal planındaki ürünler. |
| **Elle** | Son yayını elle yapılmış ürünler. |
| **Dağıtıldı** | Son yayını dağıtım ya da atama ile tamamlanan ürünler. |
| **Yayınlandı** | Son yayını başarılı olan, hedef sisteme yüklenmiş ürünler. |
| **Başarısız** | Son yayın denemesi başarısız olan ürünler. |
