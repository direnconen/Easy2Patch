# Yayın penceresi ve kanal kilidi

[English](../../docs-en/yazilim-yonetimi/yayin-penceresi-ve-kilit.md)

## Yayın penceresi

**Şimdi yayınla**, **Şimdi yayınla ve dağıt**, **Yeniden gönder** ve **Planı şimdi çalıştır** işlemleri bir yayın penceresi açar. Başlattıktan sonra pencerede şunlar gösterilir:

* **Yayınlanıyor… %N** — genel ilerleme yüzdesi ve ilerleme çubuğu,
* geçen süre (ör. "2 dk 14 sn"),
* o anda yapılan adım ve üzerinde çalışılan ürün,
* **Sonuçlar** listesi: her ürünün durumu (**Sırada**, **Yayınlandı**, **Dağıtıldı**, **Başarısız**, **Atlandı**) ve iletisi. Üzerinde çalışılan ürünün satırında o anki adım yazar. Bu sürümü hedefte zaten yayınlı olan ürün yeniden gönderilmez; satırı "Atlandı: bu sürüm hedefte zaten yayınlı" der ve özetteki **Atlandı** sayısına girer (yayın kayıtlarında ürünün sonucu yine **Yayınlandı**dır).

> [!NOTE]
> Penceredeki ürün listesi ve sayaçlar yayın sürerken birkaç saniye içinde güncellenir. İlerleme yüzdesi en çok **30 saniye** gecikebilir; yayın sunucuda bundan biraz ilerde olabilir. Yayının sonucu bu gecikmeden etkilenmez.

### Adımlar

Yayının hangi aşamada olduğu şu adlarla gösterilir. Hangi adımların görüleceği kanala göre değişir.

| Adım | Anlamı |
|---|---|
| **Hazırlanıyor** | Ürün ve ayarlar okunuyor. |
| **İndiriliyor** | Kurulum dosyası indiriliyor; yanında indirilen ve toplam MB yazar (ör. "120/356 MB"). |
| **Paket klasörüne kopyalanıyor** | İçerik, paket klasörüne veya içerik paylaşımına kopyalanıyor. |
| **Karşıya yükleniyor** | Paket hedef sisteme (ör. Intune) yükleniyor. |
| **Uygulama oluşturuluyor** | Hedefte uygulama / güncelleme nesnesi oluşturuluyor. |
| **Dağıtım noktalarına gönderiliyor** | SCCM içeriği dağıtım noktalarına gönderiliyor. |
| **Eşitleniyor** | Hedef sistemle eşitleme yapılıyor. |
| **Atamalar yapılıyor** | Intune grup atamaları yapılıyor. |
| **Dağıtım oluşturuluyor** | SCCM dağıtımı oluşturuluyor. |

### Uygulama oluşturuluyor alt adımları

SCCM'de uygulama oluşturulurken bu adım uzun sürebilir (büyük içerikte veya çok sayıda eski sürüm varsa dakikalar). Adımın hemen yanında, o anda yapılan alt adım ve ne kadardır sürdüğü yazar (ör. "SCCM uygulamayı kaydediyor · 2 dk 5 sn"):

| Alt adım | Anlamı |
|---|---|
| **SCCM'e bağlanılıyor** | SCCM sunucusundaki SMS Provider ile bağlantı kuruluyor. |
| **İçerik hazırlanıyor** | Uygulamanın dağıtım türü, içerik konumu ve kuralları hazırlanıyor. |
| **Önceki sürüm okunuyor** | Aynı ürünün önceki sürümü okunuyor; yeni sürüm eskisinin yerini alacaksa (supersede) eski sürümün ayrıntıları da okunur. |
| **SCCM uygulamayı kaydediyor** | Hazırlanan uygulama SCCM'e yazılıyor. Çoğu zaman en uzun süren alt adım budur. |
| **İçerik paketi bekleniyor** | SCCM'in uygulamanın içerik paketini oluşturması bekleniyor; paket görünene kadar kısa aralıklarla denenir. |
| **Konsol klasörüne yerleştiriliyor** | Uygulama SCCM konsolundaki yayın klasörüne taşınıyor. |

**Kalan süre** bu adımda sabit ağırlıklarla değil, aynı kanalın son yayınlarındaki uygulama oluşturma sürelerinin **ortancasıyla** hesaplanır: süre çubuğu geçen sürenin beklenene oranını gösterir (en çok %90; adım gerçekten bitince tamamlanır). Easy2Patch yeniden başladıktan sonraki **ilk yayında** ölçülmüş süre olmadığı için kalan süre ve çubuk oranı gösterilmez; çubuk hareketli kalır. Ölçüm başarılı biten yayınlardan alınır; hata ile biten ve birden çok ürünün aynı anda işlendiği çalışmalar ölçüme katılmaz.

Süre beklenen sürenin üstüne çıkarsa kalan süre yerine **beklenenden uzun sürüyor · genelde ~3 dk** yazar. Bu bir hata değildir; yayın sürmeye devam eder. Tarayıcı saatiniz sunucudan farklı olsa da geçen süre doğru görünür; süre sunucu saatine göre hesaplanır.

Yayın bittikten sonra ürün listesinde, SCCM'e yayınlanan her ürünün altında alt adımların süreleri tek satırda yazar (ör. "SCCM'e kaydetme 3 dk 41 sn · önceki sürüm 12 sn · içerik paketi 2 sn · konsol klasörü 4 sn"). Yalnız ölçülebilen süreler, uzundan kısaya sıralı gösterilir. Aynı anda birden çok ürün işlendiğinde ya da süre bir ürüne güvenle bağlanamadığında satır görünmez.

#### Uzun süren kayıtta nereye bakılır

* **Easy2Patch.Performance.log**: `create.helper` satırı SCCM'e kaydetmenin toplam süresini (`ms`) ve ayrıntısını verir. Satırdaki `mode` (new, update, overwrite, resume), `supersede` (eski sürümün yerine geçme istendi mi), `endpoint`, `status` (ok veya fail) alanlarının yanında alt adım süreleri (ms) yer alır: `connect` (bağlantı), `scope`, `build` ve `content` (içerik hazırlığı), `read.*` ve `supersede.*` (önceki sürüm), `serialize` ve `put` (kayıt), `folder.*` (klasör sorguları). Hangi değerin büyük olduğu, zamanın nerede harcandığını gösterir. `create.tracking` satırı içerik paketi beklemesini (`pkgRetries` deneme sayısı), `create.folder` satırı konsol klasörüne yerleştirmeyi gösterir.
* **SCCM sunucusunda `SMSProv.log`**: SMS Provider kaydı yavaşsa (özellikle `put` büyükse) SCCM tarafındaki işlem ve hata satırları bu günlükte, yayının çalıştığı saat aralığında bulunur.

### Store uygulamaları

Planın çalışmasında (zamanlanmış ya da **Planı şimdi çalıştır**) plandaki Microsoft Store uygulamaları da aynı pencerede, klasik ürünlerden sonra sırayla gönderilir. Satır başlığı uygulamanın adı, işletim sistemi hattı ve yöntemidir (ör. **Paint (Win11) · Intune Güncelle**); o anki adım Store yayınının adımlarını (hazırlık, indirme, oluşturma, atama ya da dağıtım) gösterir. Pencerenin başındaki ürün sayısı klasik ve Store ürünlerinin toplamıdır. Ayrıntı: [Store Uygulamaları](store-uygulamalari.md#hangi-çalışma-yayınlar).

### Pencereyi kapatmak

Yayın sunucuda çalışır; pencereyi açık tutmanız gerekmez. **Arka planda sürdür** düğmesine tıkladığınızda pencere kapanır ve "Yayın arka planda sürüyor; ilerlemeyi sayfanın üstündeki şeritte izleyebilirsiniz." iletisi görünür. Tarayıcıyı kapatsanız da yayın devam eder.

Yayın tamamlandığında "N ürün … hedefine yayınlandı" iletisi görünür ve pencere kendiliğinden kapanır. Başarısız olursa "Yayın başarısız" iletisi görünür; ayrıntıyı **Kayıtlar › Yayın** sekmesinde bulabilirsiniz. Ayrıca bildirim zilinde yayın sonucu bildirimi oluşur.

## Kanal kilidi

Bir kanalda yayın başladığında o kanal **kilitlenir**. Kilit, aynı kanalda iki yayının üst üste binmesini önler; diğer kanallar etkilenmez.

Kilit varken:

* Durum kartında **Yayınlama sürüyor** yazar; imleci üzerine getirince kimin, ne zaman, kaç ürünle başlattığı görünür.
* Sayfada **kilit şeridi** görünür:
  * 1. satır: "Bu kanalda yayın sürüyor · Zamanlanmış / Elle · N ürün · başlangıç … · başlatan: …"
  * 2. satır: o anki adım, ürün, yüzde ve geçen süre
  * 3. satır: "Yayın bitene kadar bu kanalda yeni yayın başlatılamaz; yayındaki ürünler dışındaki ürünlerde bakım işlemleri yapılabilir."
* Satır menülerinde ve toplu işlem çubuğunda yayın işlemleri yerine "Bu kanalda yayın sürüyor" yazar; **Planı şimdi çalıştır** pasiftir.

Store uygulamalarının yayını da yöntemin kanalını kilitler: **Store Uygulamaları** ekranından başlatılan yayın, planın Store aşaması ve CVE kuralının Store yayını. Kilit şeridi bunları da gösterir; kanal kilitliyken Store ekranındaki yayın da başlamaz (bkz. [Store Uygulamaları](store-uygulamalari.md#yayın-ilerlemesi)).

### Durdur

Yayın penceresinde ve kilit şeridinde **Durdur** düğmesi o kanalın süren yayınını durdurur: zamanlanmış çalışma, **Planı şimdi çalıştır**, elle yayın, CVE kuralının yayını ve Store uygulamaları dahil. Onaydan sonra o anda gönderilen ürün biter, sırası gelmemiş ürünler **Durduruldu** olur ve gönderilmez; kanal kilidi çalışma durunca kalkar. Sonuç bildirimi **Yayın durduruldu**, **Yayın durduruluyor** (gönderilen ürün bitince kilit kalkar) ya da **Bu kanalda durdurulacak bir yayın yoktu** der. Durdurulan ürünleri sonra yeniden yayınlayabilirsiniz.

* **İzin:** Düğme yalnız bakım işlemlerini çalıştırma izni (`settings.maintenance.run`) ve o kanalı görme izni olan kullanıcıya görünür. Yayın penceresinde düğme yalnız yayın kanal kilidini tutarken görünür.
* **Kayıt:** Durdurma kayıtlara **3104** olayıyla yazılır; olay, kilidin **Durdur** düğmesiyle kaldırıldığını belirtir.
* **Bütün kanallar:** Bütün kanalları birlikte durdurmak için **Ayarlar › Genel Ayarlar › Bakım** sayfasındaki **Yayın kilitlerini kaldır**'ı kullanın (bkz. [Takılı kalan kilit](#takılı-kalan-kilit)).

### Yayın sürerken bakım işlemleri

**Hedefteki nesne** grubundaki bakım işlemleri — **Süresini doldur**, **Uygulamayı … kaldır**, **Dağıtımı … kaldır**, **Ürünü WSUS'tan kaldır** — kanal kilidini beklemez; yayın sürerken yayındaki ürünler **dışındaki** ürünlerde kullanılabilir. Bu kural SCCM, WSUS ve Intune kanallarında aynıdır.

* **Yayındaki ürünler**: çalışan yayının bütün ürünleri — henüz sırası gelmemiş ve önden hazırlanan ürünler de dahil; **Planı şimdi çalıştır** / zamanlanmış çalışmada plandaki bütün ürünler. Bu ürünlerin satır menüsünde bakım işlemleri pasiftir ve yanında "süren yayında" yazar. Yayın bitince yeniden kullanılabilir.
* Aynı ürün için aynı anda yalnız bir bakım işlemi çalışır. Başka bir bakım işlemi sürerken o ürünün bakım işlemleri pasiftir ("bakım sürüyor").
* Bakım işlemi ya da Intune eşleşme adayının **Sahiplen** işlemi sürerken bu kanalda yeni bir yayın başlatılırsa, yayın o ürünü **almaz**: ürün sonuçlarda **Atlandı** olarak görünür ve kayıtlara 3116 olayı yazılır. İşlem bitince ürün yeniden yayınlanabilir.
* Toplu seçimde yayındaki ya da başka bir bakım işindeki ürünler gönderilmez; pencere bunları **Seçilenlerden gönderilmeyecek olanlar** altında "başka bir işlem sürüyor" nedeniyle listeler ve işlem yalnız diğer ürünlerde çalışır. Sunucu da ürün bazında denetler: istek yoldayken meşgul olan ürün bilette **Atlandı: ürün başka bir işlemde (yayın ya da bakım); bitince yeniden deneyin.** kalemiyle görünür, kalanlar çalışır; işlem yalnız hiçbir ürün boş değilse başlamaz.
* Bakım işlemleri kanal kilidi şeridinde görünmez; sonuçları bildirim zilinde ve **Kayıtlar › Yayın** sekmesinde yer alır.
* Bakım işleminin "hâlâ çalışıyorum" sinyali 30 dakikadan uzun süre gelmezse ürün yeniden kullanılabilir olur. **Yayın kilitlerini kaldır** bakım işlemlerinin ürün kilitlerini de kaldırır.

Kilit şeridi bütün kullanıcılarda canlı güncellenir. Yayın bittiğinde şerit kaybolur ve liste kendiliğinden yenilenir.

## Takılı kalan kilit

Easy2Patch, yayın sürerken kilide düzenli olarak "hâlâ çalışıyorum" sinyali yazar. Sinyal **30 dakikadan uzun süre** gelmezse (ör. sunucu yeniden başlatıldıysa) kilit bayat sayılır ve bir sonraki yayın kilidi devralır. Bu durum kayıtlara yazılır; "Bayat kilit düşürüldü" hazır uyarı kuralıyla bildirim alabilirsiniz.

Kilidi beklemeden kaldırmanız gerekirse:

1. **Ayarlar › Genel Ayarlar › Bakım** sayfasını açın.
2. **Yayın kilitlerini kaldır**'a tıklayın ve onaylayın.

Bu işlem sürmekte olan yayını (Store aşaması dahil) durdurur; kilit yayın gerçekten durunca kalkar. Hedefte yarım kalan bir işlem (ör. SCCM'de uygulama oluşturma) varsa kilit o bitene dek (en geç 25 dakika) korunur; yayın kesilmesi güvenli olmayan bir adımı (dağıtım adımı, halka turu) bitiriyorsa kilit o adım bitince kalkar. Şerit iki durumu da gösterir. Yanıt vermeyen (süreci kapanmış) yayının kilidi kısa bir beklemeden sonra kaldırılır. İşlem kayıtlara "Kilit zorla kaldırıldı" olarak yazılır. Ayrıntı: [Yayın kilitli kaldı](../sorun-giderme/yayin-kilitli.md).

> [!WARNING]
> Gerçekten çalışan bir yayının kilidini kaldırmayın. Kilit şeridinde ilerleme ve geçen süre değişiyorsa yayın sürüyordur; büyük kurulum dosyalarının indirilmesi ve SCCM içerik dağıtımı uzun sürebilir.

## Süre sınırları

| Ayar | Varsayılan | Etki |
|---|---|---|
| **Zamanlanmış işlem zaman aşımı (saat)** | 6 saat | Bir yayın çalışmasının (zamanlanmış ya da elle) tamamına tanınan en uzun süre. Aşılırsa çalışma durdurulur. |
| **İşlem başına zaman aşımı (sn)** | 900 sn | Tek bir ürünün indirilmesi, paketlenmesi ve yayınlanması için tanınan en uzun süre. Aşılırsa o ürün hata olarak kaydedilir; hedefte başlamış işlemi sürüyorsa kanal kilidi o işlem bitene dek (en geç 25 dakika) korunur. |
| **Dosya indirme süre sınırı (dk)** | 15 dk | Tek bir dosyanın indirilmesine tanınan en uzun süre. |

Bu ayarlar **Ayarlar › Genel Ayarlar › Genel** sayfasındadır ([Genel](../ayarlar/genel-ayarlar/genel.md)). Yayın süresi tanımlı zaman aşımının %80'ini geçtiğinde kayıtlara bir uyarı olayı yazılır.
