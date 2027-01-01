# Intune Uygulamaları

[English](../../docs-en/yazilim-yonetimi/intune-uygulamalari.md)

**Yazılım Yönetimi › Intune Uygulamaları** kanalı, katalogdaki üçüncü parti uygulamaları Microsoft Intune'a **Win32 uygulaması** olarak yükler ve isterseniz Entra ID gruplarına atar. Bu kanal **Enterprise** ve **Demo** lisanslarında görünür.

![Intune Uygulamaları sayfası](../.gitbook/assets/yazilim-intune-uygulamalari.png)

## Ön koşullar

* **Ayarlar › Bağlantı Ayarları › Intune** sayfasında Tenant ID, Client ID ve gizli anahtar tanımlı olmalı ([Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md)).
* Otomatik atama kullanacaksanız **Ayarlar › Dağıtım Ayarları › Intune** sayfasında Entra ID grupları seçilmiş olmalı ([Intune dağıtımı](../ayarlar/dagitim-ayarlari/intune.md)).

## Yayında ne olur?

1. Kurulum dosyası indirilir ve katalogdaki SHA-256 değeriyle doğrulanır.
2. Intune paketi hazırlanır ve Intune'a Win32 uygulaması olarak yüklenir. Uygulama, Company Portal'da **Intune dağıtımı** ayarlarındaki **Uygulama kategorisi** altında listelenir (varsayılan: "Easy2Patch Application").
3. **Yayından sonra gruplara otomatik ata** açıksa ya da **Şimdi yayınla ve dağıt** kullanıldıysa seçili Entra ID gruplarına atama yapılır. Atamanın amacı **Kullanılabilir (Company Portal)** veya **Zorunlu** olabilir.

Katalogda yeni sürüm geldiğinde ne olacağını **Ayarlar › Dağıtım Ayarları › Intune** sayfasındaki **Yeni sürüm geldiğinde** seçeneği belirler: aynı Intune uygulamasının içeriği yenilenir ya da önceki uygulama silinip yeni sürüm ayrı bir uygulama olarak oluşturulur. Uygulama yerinde güncellenirken mevcut atamaların korunup korunmayacağı **Varolan atamaları koru** seçeneğiyle belirlenir.

### Eşleşme bekliyor: yayın kapısı

Ürünün bu kanalda takip kaydı yoksa Easy2Patch yeni bir Intune uygulaması oluşturmadan önce Intune'daki takipsiz uygulamalara bakar. Aynı ürüne ait olduğu **güçlü izle** anlaşılan (Easy2Patch damgası, `Easy2Patch` yayımcısı, E2PDTTool kurulum komutu ya da katalogla birebir aynı açıklama) takipsiz bir uygulama varsa:

* Yeni uygulama **oluşturulmaz**; ikinci bir uygulama açılıp kopya oluşması engellenir ve uygulama kendiliğinden sahiplenilmez.
* Ürünün durumu sarı **Eşleşme bekliyor** olur. Bu bir hata değildir: başarısız sayılarına, uyarı kurallarına ve e-postalara girmez. Yayın biletinde ürünün satırı **Atlandı** görünür ve açıklaması karar vermeniz gerektiğini söyler (satır kodu `intune.adoption_pending`).
* **Eşleşme adayları** penceresinde ürünün satırında **Yayın bekletildi** rozeti ve **Yayın durumu** alanı görünür.

Ne yapmalı:

1. Durumdaki **Eşleşme bekliyor** rozetine tıklayın (ya da **N eşleşme adayı** rozetini kullanın); **Eşleşme adayları** penceresi açılır. Panoda ürünün **Yayına al** menüsünde Intune satırı da **Eşleşme bekliyor** yazar; satıra tıklayınca ilgili Intune listesi yalnız bu ürünlerle süzülmüş açılır.
2. Adaya **Sahiplen** ya da **Benim değil** kararını verin. Sahiplenince sonraki yayın bu uygulamayı günceller; **Benim değil** derseniz yayın kapısı bu uygulama için artık durmaz. Ürün için bekleyen aday kalmayınca rozet kendiliğinden kalkar (yayın satırı `intune.adoption_resolved` olur).
3. Ürünü yeniden yayınlayın ya da bir sonraki zamanlanmış yayını bekleyin.
4. Durum süzgecinde **Eşleşme bekliyor** seçeneğiyle bu ürünleri ayrıca listeleyebilirsiniz.

Kapı yalnız güçlü izli ve onay istemeyen adaylarda durur. **Zayıf iz**, **başka kurulum damgası**, belirsiz eşleşme ve yayın kolu ya da sürüm satırı doğrulanamayan adaylar yayını durdurmaz; bunlar yalnız **Eşleşme adayları** penceresinde, tek tek onayla sahiplenilir. Takipli ürünlerin yayını hiç değişmez. Kapı yalnız aynı yayın kolunu (Uygulamalar ya da Güncellemeler) denetler.

Intune uygulama listesi tam okunamadığında kapı denetlenemez; Easy2Patch yine yeni uygulama oluşturmaz ve ürün bu kez **Başarısız** olur (kopya riski). Intune bağlantısını giderip yeniden yayınlayın.

Olaylar: **3170** (ürün eşleşme bekliyor; aynı aday kümesi için 24 saatte bir yazılır), **3171** (karar kaydedildi ama **Eşleşme bekliyor** durumu kaldırılamadı; durum sonraki yayında kalkar) ([Olay kataloğu](../kayitlar/olay-katalogu.md)).

## Listedeki sütunlar

Sütunlar [Uygulamalar (SCCM)](uygulamalar-sccm.md) kanalıyla aynıdır; **Kurulu (son sürüm)**, **Gerekli** ve **Eski sürüm yüklü** sayıları SCCM, WSUS ve Intune birlikte okunarak hesaplanır ([Liste ve filtreler](liste-ve-filtreler.md#cihaz-kapsamı-sütunları)); hücrenin ayrıntısındaki **Intune** satırı Intune'un kendi sayısını ve durumunu (eşitleme kapalı, anlık görüntü yok gibi nedenleri) gösterir. Bu kanalda ayrıca **Hatalı** sütunu bulunur.

## Kanala özgü işlemler

| İşlem | Açıklama |
|---|---|
| **Eşitle** | Intune'daki Easy2Patch uygulamalarını yeniden okur ve kayıtları Intune'daki gerçek durumla eşitler ([Eşitle ve eşleşme adayları](#eşitle-ve-eşleşme-adayları)). |
| **N eşleşme adayı** (rozet) | Damgası olmayan Easy2Patch izli Intune uygulamalarını gösterir; pencereden sahiplenebilir ya da **Benim değil** diyebilirsiniz. |
| **Easy2Patch 3 Intune takip dosyasını içe aktar** | Easy2Patch 3'ün Intune'da açtığı uygulamaları dosyadaki eşlemeyle ürünlere bağlar ([içe aktarma](#easy2patch-3-intune-takip-dosyasını-içe-aktarma)). **Bakım** penceresinde ve **Eşleşme adayları** penceresinde bulunur. |
| **Özel uygulama ekle** | Katalogda olmayan bir uygulamayı ekler ([Özel uygulamalar](ozel-uygulamalar.md)). |
| **Şimdi yayınla ve dağıt** | Yayından hemen sonra seçili gruplara atama yapar ([Şimdi yayınla](simdi-yayinla.md)). |
| **Süresini doldur** | Uygulamanın atamalarını kaldırır; istemciler artık bu sürümü almaz. Uygulama Intune'da kalır, gerekirse yeniden gönderilebilir. |
| **Uygulamayı Intune'dan kaldır** | Uygulamayı Intune'dan siler. Geri alınamaz. |
| **Dağıtımı Intune'dan kaldır** | Yalnız atamaları kaldırır. Dağıtılmış ürünlerde görünür. |

## Eşitle ve eşleşme adayları

**Eşitle** düğmesi Intune'daki Easy2Patch Win32 uygulamalarının listesini yeniden okur ve Easy2Patch'in kayıtlarını Intune'daki gerçek durumla eşitler. Easy2Patch damgası taşıyan uygulamalar kendiliğinden takip kaydına alınır. Eşitleme bittiğinde, damgası olmayan ama Easy2Patch izi taşıyan uygulamalar varsa bildirimde **N eşleşme adayı** yazar; bildirimdeki düğmeden ya da durum kartındaki **N eşleşme adayı** rozetinden **Eşleşme adayları** penceresi açılır.

Penceredeki liste ürün bazındadır: aynı katalog ürününe düşen takipsiz Intune uygulamaları tek satırda toplanır. Her aday için uygulamanın adı, sürümü, yayımcısı, iz gücü, atama sayısı, hangi yayın kolundan (Uygulamalar ya da Güncellemeler) açıldığı ve adayın neden listelendiği görünür.

| İz | Ölçüt |
|---|---|
| **Güçlü iz** | Easy2Patch damgası, `Easy2Patch` yayımcısı, E2PDTTool kurulum komutu ya da katalogla birebir aynı açıklama. |
| **Zayıf iz** | Yalnız ad katalogla tutar. Uyarıyla gösterilir; yalnız tek tek ve açık onayla sahiplenilir. |
| **Başka kurulum damgası** | Uygulama başka bir Easy2Patch kurulumunun damgasını taşır. Uyarıyla gösterilir; yalnız tek tek ve açık onayla sahiplenilir, damga bu kuruluma çevrilir. |
| **Damgalı kopya** | Bu kurulumun damgasını taşır ama ürünün takipli uygulaması zaten vardır. Sahiplenilemez; yalnız **Benim değil** seçilebilir. |

Açık onay şu durumlarda da istenir: uygulamanın hangi yayın kolundan (Uygulamalar ya da Güncellemeler) açıldığı belirlenemediğinde, sürüm satırı doğrulanamadığında (sürüm, katalogdaki sürüm satırıyla eşleşmediğinde) ve uygulama birden çok ürüne uyduğunda. Bu adaylar satırda uyarıyla gösterilir; onay penceresi nedeni ayrıca yazar ve yalnız tek tek sahiplenilir.

Her aday için iki karar vardır:

| İşlem | Ne yapar |
|---|---|
| **Sahiplen** | Uygulamayı ürünün takip kaydına yazar ve uygulamanın notlarına Easy2Patch damgasını ekler. Sonraki yayınlar bu uygulamayı günceller; ikinci uygulama oluşmaz. Uygulamanın sürümü katalogdaki bir sürümle aynıysa takip kaydına o paket yazılır, değilse sonraki yayın uygulamayı günceller. Atamalara dokunulmaz. |
| **Benim değil** | Uygulamayı yok sayar; bu ürünün adaylarında artık gösterilmez. |

Pencerede silme işlemi yoktur: hiçbir uygulama Intune'dan silinmez ve atamaları değişmez. Aynı üründe takipli bir uygulama varsa başka bir aday sahiplenilemez. Bir yayın sürerken karar verilemez; Easy2Patch **Bu kanalda yayın sürüyor** uyarısını gösterir, yayın bitince yeniden deneyin. **Eşitle** de yayın sürerken çalışmaz.

Intune uygulama listesi okunamazsa (ör. kimlik doğrulama başarısız, Graph izni eksik, vekil sunucuya ya da Graph'a ulaşılamıyor) **Eşitle** başarılı demez: bildirim nedeni ve yapılacak işi söyler, örneğin "Intune uygulama listesi okunamadı: kimlik doğrulama başarısız. Takip kayıtları değiştirilmedi. Intune bağlantı ayarlarını (kiracı, uygulama kimliği, gizli anahtar) kontrol edin." Takip kayıtları değişmez; nedeni giderip **Eşitle**'ye yeniden basın. Ayrıntılı Graph metni olay günlüğündeki **5165** olayındadır.

Uygulaması Intune'da durduğu halde takip kaydı silinmiş bir ürün varsa (eski 4.0.x sürümlerinde geçici bir Graph hatası boş liste sayılıp kayıtları silebiliyordu) **Eşitle** ve yayın kaydı aynı Intune uygulaması ve aynı yayın koluyla kendiliğinden geri getirir; bir şey yapmanız gerekmez ve ikinci uygulama oluşmaz. Geri getirilen kayıt sayısı **3167** olayında yazar.

Gereksinimler:

* **İzin:** Eşitle düğmesi, rozet ve pencere kanalın yazma izniyle (`sw.iapp.write`) görünür; izin yoksa aday listesi de okunmaz.
* **Intune erişimi:** Yayında olduğu gibi Intune bağlantısı tanımlı olmalı ve uygulamaya **DeviceManagementApps.ReadWrite.All** izni verilmiş olmalıdır ([Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md)).

Kararlar olay kataloğuna (**1169** sahiplenme, **1170** Benim değil; içe aktarma için **1171**) ve denetim kayıtlarına kullanıcı ve istemci IP'siyle yazılır ([Olay kataloğu](../kayitlar/olay-katalogu.md)). Aynı pencere SCCM kanalında da vardır ([Easy2Patch 3 ve eski 4.x'ten kalan SCCM uygulamaları](sccm-eski-uygulamalar.md)).

## Easy2Patch 3 Intune takip dosyasını içe aktarma

Easy2Patch 3, Intune'da açtığı uygulamaları hangi ürüne ve hangi yayın koluna (Uygulamalar ya da Güncellemeler) ait olduklarıyla birlikte `intuneTrackingFile.json` dosyasında tutar. Bu dosyayı 4.2'ye aktarırsanız Easy2Patch 3'ün uygulamaları doğrudan ürünlere bağlanır: sonraki yayın bu uygulamayı günceller, kopya oluşturmaz. Eşleşme adaylarını tek tek onaylamaktan daha güvenilirdir, çünkü eşlemeyi Easy2Patch 3'ün kendi kaydı söyler. Dosya iki yayın kolunu birlikte taşıdığı için **Intune Uygulamaları** ve **Intune Güncellemeleri** aynı içe aktarmayı paylaşır; satırlar kendi kollarına yazılır.

### Dosyayı bulma

Dosya, Easy2Patch 3 sunucusunda Easy2Patch 3 ayarlarındaki veri klasöründedir (**DataPath**); varsayılan yer `<kurulum klasörü>\Data\intuneTrackingFile.json`. Dosyayı 4.2'ye erişen bilgisayara kopyalayın. Dosya en çok 5 MB olabilir.

### İçe aktarma

1. **Yazılım Yönetimi › Intune Uygulamaları** (ya da **Intune Güncellemeleri**) sayfasını açın.
2. Durum kartındaki **Bakım** düğmesine tıklayın ve pencerenin üstündeki **Easy2Patch 3 Intune takip dosyasını içe aktar** düğmesini seçin. Aynı düğme **Eşleşme adayları** penceresinin üstünde de vardır.
3. **Takip dosyası (intuneTrackingFile.json)** alanında dosyayı seçin. Dosya önce denetlenir ve her satırın durumu, Intune uygulaması, yayın kolu ve ürünü listelenir; bu aşamada hiçbir şey yazılmaz.
4. Listeyi inceleyin ve **İçe aktar** düğmesiyle onaylayın. Yalnız **İçe aktarılacak** satırlar yazılır: ürünün takip kaydı oluşturulur ve Easy2Patch damgası uygulamanın notlarına eklenir.
5. Sonuç listesi gösterilir; her iki Intune listesi ve aday listeleri yenilenir, ürünün **Eşleşme bekliyor** durumu varsa kalkar.

Her satır şöyle doğrulanır: uygulama Intune'da bulunmalı ve bir Win32 uygulaması olmalıdır (Store uygulamaları içe aktarılmaz). Ürün Easy2Patch kataloğunda önce **SoftwareId**, bulunamazsa **PackageId** ile aranır. Aynı ürün için dosyada birden çok satır varsa en sondaki geçerli satır kullanılır.

**Denetleyin** işareti taşıyan satırlar da içe aktarılır, ama dikkat ister: bu uygulamalar **Eşleşme adayları** penceresinde yalnız açık onayla sahiplenilirdi (zayıf iz, başka kurulum damgası, belirsiz eşleşme ya da doğrulanamayan yayın kolu / sürüm satırı). Dosya açık bir eşleme olduğu için satır yazılır; onay penceresi bu satırların sayısını ayrıca bildirir. İçe aktarmadan önce bu satırları gözden geçirin.

### Satır durumları

| Durum | Anlamı |
|---|---|
| **İçe aktarılacak** | Önizlemede: onaylayınca takip kaydı yazılacak ve damga eklenecek. |
| **İçe aktarıldı** | Takip kaydı yazıldı ve Easy2Patch damgası uygulamanın notlarına eklendi; sonraki yayın bu uygulamayı kullanır. |
| **Zaten takipte** | Ürünün bu yayın kolunda ya da uygulamanın takip kaydı zaten var, ya da dosyada aynı ürün için daha yeni bir satır var. Mevcut kaydın üzerine yazılmaz. |
| **Intune'da yok** | Bu kimlikle Intune'da uygulama yok; uygulama silinmiş olabilir. |
| **Katalogda yok** | Ürün Easy2Patch kataloğunda bulunamadı. |
| **Geçersiz** | Satırda kimlik alanları eksik ya da biçimsiz, uygulama Win32 değil, bir Store uygulaması ya da başka bir ürünün Easy2Patch damgasını taşıyor. |
| **İzin yok** | Satırın yayın kolu için (Intune Uygulamaları ya da Intune Güncellemeleri) yazma izniniz yok; satır atlanır. |
| **Yazılamadı** | Intune notları ya da takip kaydı yazılamadı; açıklamadaki nedeni giderip dosyayı yeniden içe aktarın. |

İçe aktarma güvenle yinelenebilir: içe aktarılmış satırlar ikinci seferde **Zaten takipte** olarak görünür. Hiçbir uygulama silinmez, atamalara dokunulmaz ve takipli bir ürünün ya da uygulamanın kaydının üzerine yazılmaz. Bir Intune kanalında yayın sürerken içe aktarma yapılmaz (**Bu kanalda yayın sürüyor**); önizleme yine çalışır. Dosya 5 MB sınırını aşarsa, Easy2Patch 3 Intune takip dosyası biçiminde değilse ya da Intune bağlantısı tanımlı değilse Easy2Patch nedenini yazar ve hiçbir şey içe aktarmaz.

Her içe aktarma olay kataloğuna özet olarak (**1171**) yazılır ve denetim kaydına işlenir. Dosyada olmayan uygulamalar için **Eşleşme adayları** penceresini kullanın.

Gereksinimler: iki Intune kanalından en az birinin yazma izni (`sw.iapp.write` ya da `sw.iupd.write`) ve Intune erişimi (yukarıdaki **Intune erişimi** maddesi). Düğme izin yoksa görünmez.

## Ürün özel ayarları

**⋯ › Özel ayarlar** penceresinde **Genel** ve **Intune** bölümleri bulunur: görünen ad, simge, kurulum / kaldırma komutları, kurulum davranışı, Company Portal'da öne çıkarma, otomatik atama, atama amacı, hedef gruplar, son kullanıcı bildirimleri ve **Varolan atamaları koru**. Ayrıntı: [Özel ayarlar](ozel-ayarlar.md).

## İlgili ayarlar

Durum kartındaki **İlgili ayarlar** menüsü: **Dağıtım Ayarları · Intune**, **Bağlantı Ayarları · Intune** ve **Genel Ayarlar · Bakım**.
