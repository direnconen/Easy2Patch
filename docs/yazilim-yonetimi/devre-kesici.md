# Devre kesici ve durdurma

[English](../../docs-en/yazilim-yonetimi/devre-kesici.md)

Halkalı dağıtımda hatalı giden bir sürümün yayılmasını üç mekanizma durdurur: **devre kesici**, **beklenmeyen yayılım koruması** ve elle verilen **acil durdurma**. Üçü de ilerlemeyi dondurur ve ilgili dağıtımları kapatır. Durdurma kendiliğinden kalkmaz: devre kesici ve beklenmeyen yayılım durdurması onaylı sürdürme talebiyle, acil durdurma tek tıkla çıkışla kalkar.

Durum her zaman **Halkalı dağıtım** sayfasının üstündeki durdurma çubuğunda görünür. Genel ya da ürün acil durdurması etkinken her sayfanın üstünde de bir durum şeridi çıkar.

## Devre kesici

Kesici, ölçümü süren her halkada şu eşikleri izler. Eşiğe **ulaşmak** kesiciyi açar (eşitlik de açar).

| Ölçüt | Varsayılan eşik | İzin verilen değer |
|---|---|---|
| **Hata oranı** (hatalı cihaz / halkanın uygulanabilir cihazı) | %5 ve üzeri | %1 – %10 |
| **Hatalı cihaz sayısı** | 10 ve üzeri | 1 – 10 |
| **Geri dönmeyen cihaz oranı** (geri dönmeyen / halkanın uygulanabilir cihazı) | %2 ve üzeri | %0,1 – %2 |

* **Payda halkanın kendi cihazıdır.** Oranlar halkanın uygulanabilir cihazına göre hesaplanır: halkada hedeflenen cihazlar (önceki halkalarda da bulunan cihaz yalnız en erken halkasında sayılır) eksi ürünün uygulanamadığı cihazlar. Henüz rapor vermeyen cihaz da paydadadır; bu yüzden ilk raporlar gelirken tek bir hata halkayı durdurmaz. Örnek: 33 cihazlı Pilot'ta 8 cihaz rapor verdi, 1'i hatalı → hata oranı 1 / 33 = %3, kesici açılmaz; 2. hatalı cihazda (%6,1) açılır. Oran yuvarlanmadan karşılaştırılır. Koşu ayrıntısındaki **Hata oranı** aynı paydayla gösterilir.
* **Ölçütler halka başına açılıp kapatılır.** Halka setinde her halkanın **Devre kesici** bölümünde üç ölçütün her biri onay kutusuyla açılır ya da kapatılır (varsayılan üçü açık; Canary dahil her halkada aynı). Kapalı ölçüt kesiciyi açmaz ve başka bir ölçütü de etkilemez; değeri saklanır, yeniden açılınca kullanılır. Üç ölçüt de kapalıysa halka kartında ve önizlemede **Bu halkada devre kesici kapalı** uyarısı çıkar; kayıt engellenmez ve set kaydının denetim satırına kesicisi kapalı halkaların adları (`BreakerOffRings`) yazılır. İlk halkadaki **paket bütünlüğü** (bozuk paket) ve **algılama sağlığı** denetimleri ayrı bir alan değildir; ölçütler kapalı olsa da çalışır.
* **Hata oranı kipi:**
  * **Sabit oran** (varsayılan): hatalı / halkanın uygulanabilir cihazı eşiğe ulaşınca kesici açılır. Koşu ayrıntısında gösterilen oran bir ondalığa yuvarlanır; tamam / tutmadı sonucu kesici gibi yuvarlanmamış orandan çıkar.
  * **Cihaz sayısına göre otomatik tolerans:** halkada izin verilen hatalı cihaz = halkanın uygulanabilir cihazı × oran, aşağı yuvarlanır; en az 1. **Hatalı cihaz sayısı** ölçütü açıksa izin en çok o sınırın bir eksiğidir (sınır 1 ise 0); ölçüt kapalıysa üst sınır yoktur. Hatalı cihaz bu izni **aşınca** kesici açılır. Örnek (%5): 33 cihaz → izin 1, 2. hatada açılır; 60 cihaz → izin 3, 4. hatada; 1.000 cihaz → sayı ölçütü açık ve sınır 10 iken izin 9, 10. hatada; sayı ölçütü kapalıyken izin 50, 51. hatada.
* **Hesaplanmış özet:** halka kartı, önizlemedeki cihaz sayısıyla (bu halkada sayılan cihaz) "Bu halkada kesici N. hatalı cihazda açılır" ve "Geri dönmeyen ölçütü N. cihazda açılır" satırlarını gösterir. Hesap sunucudaki kesiciyle aynıdır (açık ölçütlerin en erkeni). Hata oranı açıkken önizleme yoksa ya da üyelik okunamadıysa özet gösterilmez. Koşuda payda ürünün uygulanamadığı cihazlar düşülerek hesaplanır; sayı önizlemedekinden küçük olabilir.
* Eşikler yalnız izin verilen aralıkta girilebilir; halka için aralıkta herhangi bir değer, ürün için yalnız halka değerinden daha düşük (sıkı) değer girilir. Ürün katmanı halkada kapalı bir ölçütü açamaz ya da kapalı ölçütün eşiğini değiştiremez; böyle bir ürüne özel değer uygulanmaz ve **Ürüne özel ayarlar** tablosunun üstünde "uygulanmıyor" diye listelenir. Ürüne özel hata oranı da %1 – %10 aralığında olmalıdır; aralık dışı değer kaydedilmez. Aralık dışındaki eski kayıt değeri kesicide sınıra çekilir (sıfır ya da tavanın üstü varsayılana, %1'in altındaki hata oranı %1'e); halka kartındaki özet ve koşu ayrıntısı da kesicinin kullandığı bu değerle hesaplanır, önizleme %1'in altındaki halka değerini uyarıyla gösterir. Ürüne özel hata oranı %1 – %10 dışında kayıtlıysa (eski kayıt) ürün panelinin **Ürüne özel ayarlar** tablosu açılınca satırda "%1 ile %10 arasında olmalı" hatası görünür ve değer düzeltilmeden kaydedilemez. Bu denetim halkada hata oranı ölçütü kapalıyken de yapılır (sunucu aralık dışı değeri her durumda reddeder). Hatalı satırı olan halkanın sekmesi tabloda işaretlenir.
* **Geri dönmeyen** cihaz, dağıtımdan sonra 24 saat içinde durum bildirmeyen cihazdır. Hafta sonu (Cumartesi, Pazar) ve halkanın penceresindeki hariç tarihler bu süreye sayılmaz; hafta sonu kapatılan cihazlar kesiciyi açmaz. Kurulum sonrası kaybolan cihaz da geri dönmeyen sayılır.
* Ölçüm alınamıyorsa (veri yok) kesici "veri yok" diye açılmaz; ancak kapı da geçilmez ve ilerleme olmaz.
* Koşu ayrıntısının **Devre kesici** tablosunda kapalı ölçüt **Kapalı** diye, otomatik toleransta hata satırı "Hatalı cihaz (otomatik tolerans) ≤ izin" diye görünür. Bu maddeden önce açılmış koşular kendi kopyalarıyla sürer; kopyada ölçüt alanı yoksa üç ölçüt açık ve sabit oran sayılır.
* Kesici ölçümü 5 dakikada bir yapılır. Kanalların durum verisinin kendi gecikmesi vardır ([Halkalı dağıtım › Veri gecikmesi](halkalar.md#veri-gecikmesi)).

### Algılama sağlığı (yalnız ilk halka)

İlk halkada (Canary) kurulum sonrası algılama sorunları da kesiciye girer:

| Sinyal | Eşik |
|---|---|
| Kurulumdan sonra ürün algılanmadı (SCCM 0x87D00324, Intune 0x87D1041C) | En az 2 cihaz ve en az %2 |
| Aynı cihaza tekrarlanan kurulum | En az 3 cihaz |
| Algılama ile envanter sürümü çelişkisi | En az 3 cihaz ve en az %5 |

### Kesici açılınca ne olur

1. Karar kaydına bir **durdur** kararı yazılır ve uyarı kuralı **Halka durduruldu** tetiklenir. Kararın eşikler alanında ölçüt anahtarları ve kip, girdilerinde otomatik tolerans izni (`failAllowed`) bulunur; olay iletisindeki "hatalı / cihaz" sayısı halkanın uygulanabilir cihazına göredir.
2. Halkanın ilerlemesi donar; yalnız ilgili sürümün koşusu durur, önündeki doğrulanmış sürüm ilerlemeye devam edebilir.
3. Halkanın dağıtımı **askıya alınır**:
   * **SCCM:** dağıtım (atama) devre dışı bırakılır, silinmez; sürdürmede yeniden etkinleştirilir.
   * **Intune:** halka grubunun atamasına “hiçbir cihaza uymayan” filtre konur, eski filtresi saklanır; sürdürmede geri yazılır ([Acil durdurmada Intune filtresi](#acil-durdurmada-intune-filtresi)).
4. Kanal çağrısı başarısız olursa askı **Başarısız** kalır ve ölçüm turlarında yeniden denenir (en çok 20 kez).

Askıya alma sunucuda hemen uygulanır; cihazlara ulaşması gecikebilir (Intune'da en çok 8 saat). Gecikme süresince cihazlar dağıtımı almaya devam edebilir.

## Beklenmeyen yayılım

Gönderimde beklenen yeni kurulum sayısı kaydedilir. Gerçek yeni kurulum sayısı beklenenin **payını** aşarsa dağıtım askıya alınır. Pay, beklenen sayının %50'si ya da 10 cihazdan büyük olandır. Tetiklenince **Beklenmeyen yayılım** uyarısı gönderilir.

Koruma yalnız **halkaya alınmış ürünlerde** çalışır: halkalı koşunun gönderimleri ve halkadaki ürünün koşu dışında yapılan gönderimleri (ör. kural dışı plan gönderimi) izlenir. Halkaya alınmamış ürünün gönderimi izlenmez; bir ürünün denetlenmesini istiyorsanız onu bir halka setine atayın. Ürün halkadan çıkarılırsa ya da halka ataması kapatılırsa açık izlemesi sonraki halka turunda kapanır. Önceki sürümlerin halkasız ürünlerde açtığı izlemeler de güncellemeden sonraki ilk halka turunda kapanır; bu izlemelerin daha önce askıya aldığı dağıtım olduğu gibi kalır ve durdurma çubuğundan sürdürülür.

* **Her gönderim kendi izlemesini alır.** Uygulamanın başka atamaları olsa da yeni gönderim ayrı izlenir; önceki izlemeler değişmez. Kaldırma gönderimleri izlenmez ve diğer izlemeleri etkilemez.
* **Intune'da yalnız gönderilen gruplar sayılır.** Koşu dışı Intune gönderiminin izlemesi, gönderildiği grupların o anki üyelerini sayar; hariç tutulan grupların (uygulamanın portalda tanımlı hariç grupları dahil) üyeleri düşülür. Uygulamaya Intune portalından eklenen başka atamaların cihazları sayılmaz. Grup sonradan büyürse izleme bunu görür; grup üyeliği 30 dakikada bir okunur.
* **Grup üyeliği okunamazsa** son başarıyla okunan üye listesi kullanılır; daha önce hiç okunamadıysa tur "veri yok" yazar ve ölçüm yapılmaz. Okunamayan üyelik tek başına askıya almaya yol açmaz.
* **SCCM'de** koşu dışı gönderimin izlemesi dağıtımın sonradan ulaştığı cihazları da sayar; silinen ya da eskimiş (obsolete) cihazlar sayımdan çıkar.
* **Yeni kurulum** sayısı, cihazın hedeflemeden önce üründe kurulu olup olmadığına göre hesaplanır; Intune ve envanterdeki cihaz kimliği yazım farkı (tireli / tiresiz) sonucu etkilemez.
* **Geç başlayan halka izlemesi:** Intune halka ataması Graph'ta gecikmeyle görünürse izleme sonraki turda bir kez başlar. Envanter bu arada yenilendiyse beklenen yeni kurulum sayısı bilinmez, yalnız hedef cihaz sayısı denetlenir ve bu, bilete not olarak yazılır. Etki önizlemesi o anda okunamazsa o halka için beklenmeyen yayılım izlemesi başlamaz; halka ölçümü ve devre kesici sürer, durum bilete not olarak yazılır.

## Acil durdurma

Acil durdurma iki genel kapsamdan birinde ya da tek bir üründe uygulanır:

| Kapsam | Ne durur |
|---|---|
| **Yalnız halkalı dağıtımlar** (varsayılan) | Tüm halkalı koşular durur; yeni hedefleme, yeni koşu ve kendini onarma yapılmaz. Halkasız ürünler çalışmaya devam eder. WSUS onaylarına ve SCCM güncelleştirme gruplarına dokunulmaz. |
| **Tüm dağıtımlar** | Halkalı koşular ve halkasız ürünler birlikte durur; mevcut dağıtımlar kapatılır. Ayrıntı için [Tüm dağıtımlar](#tüm-dağıtımlar) bölümüne bakın. |
| **Tek ürün** | Yalnız seçilen ürün durur, diğer ürünler çalışmaya devam eder. Ayrıntı için [Ürün acil durdurması](#ürün-acil-durdurması) bölümüne bakın. |

Acil durdurma kendiliğinden kalkmaz; tek tıkla çıkılır ([Acil durdurmadan çıkış](#acil-durdurmadan-çıkış)). Giriş penceresi, seçilen kapsamda kanallarda ne olacağını kısa satırlarla gösterir; yalnız geçerli satırlar çıkar ve her satırın **Ayrıntı** bağlantısı bu sayfaya gelir.

### Genel acil durdurma

1. Durdurma çubuğunda **Acil durdur**'a basın. (`rollout.advance` izni gerekir.)
2. **Kapsam**ı seçin. Varsayılan **Yalnız halkalı dağıtımlar**'dır; halkasız ürünleri etkilemez. Halkasız ürünlerin de durması için **Tüm dağıtımlar**'ı seçin.
3. **Gerekçe**yi yazın; gerekçe boş bırakılamaz.
4. Onaylayın. Gerekçe karar kaydına ve denetim kaydına işlenir.

Acil durdurma etkinken çubukta kimin, ne zaman ve hangi gerekçeyle durdurduğu ve **Acil durdurmadan çık** düğmesi görünür. Askıya alınamayan kanal nesneleri olursa pencere sayıyı bildirir; sistem bunları yeniden dener. Acil durdurma zaten etkinse yeni bir durdurma açılmaz, mevcut durdurma gösterilir. **Yalnız halkalı dağıtımlar** kapsamındaki acil durdurma etkinken çubuktaki **Tüm dağıtımlara genişlet** ile halkasız ürünler de durdurulabilir (gerekçe zorunlu; `rollout.advance` izni gerekir). Daha önce açılmış bir sürdürme talebi varsa genişletmede geri çekilir.

Genel ya da ürün acil durdurması etkinken her sayfanın üstünde bir durum şeridi görünür.

### Kanallarda ne olur

Acil durdurma mevcut dağıtımları silmez, kapatır; çıkışta **Evet** denirse aynı ayarlarla geri açar. Kapsama giren her kanalda:

| Kanal | Durdurmada | Çıkışta (Evet) |
|---|---|---|
| **SCCM uygulama** | Uygulamanın tüm dağıtımları devre dışı bırakılır: Easy2Patch'in ve elle oluşturulanlar, kurma ve kaldırma. Cihaz koleksiyonlarına makine ilkesini yenileme isteği gönderilir; cihazlar değişikliği daha erken görür. | Yalnız bu durdurmanın kapattıkları yeniden etkinleştirilir. Durdurmadan önce zaten kapalı olan dağıtım kapalı kalır. |
| **Intune** | Uygulamanın atamalarına (kaldırma atamaları dahil) Easy2Patch'in “hiçbir cihaza uymayan” filtresi konur. Atama silinmez; eski filtresi saklanır ([Acil durdurmada Intune filtresi](#acil-durdurmada-intune-filtresi)). | Atama hâlâ Easy2Patch'in filtresini taşıyorsa eski filtresi (ya da filtresiz hâli) geri yazılır. Bu arada filtreyi siz değiştirdiyseniz dokunulmaz. |
| **WSUS** (bağımsız WSUS) | Ürünün güncellemelerinin onayları “Onaylanmadı”ya alınır: elle verilenler dahil, kurma ve kaldırma onayları. Reddedilmiş ve süresi dolmuş güncellemelere dokunulmaz. | Onay aynı grup, eylem ve son tarihle geri verilir. Son tarih geçmişse yeni son tarih bir dakika sonrasıdır. Grup silinmişse onay geri verilemez. Bu arada grupta başka bir onay verildiyse (ör. kaldırma) o onay korunur, eski onay geri verilmez. |
| **SCCM güncelleştirme grubu** (SUP kipi) | Ürünün güncellemesini içeren her yazılım güncelleştirme grubunun dağıtımları devre dışı bırakılır; gruptaki diğer güncellemeler de durur. Durdurmadan önce kapalı olan grup dağıtımına dokunulmaz. | Grup dağıtımı yeniden etkinleştirilir. Aynı dağıtımı başka bir etkin durdurma da kapattıysa (ör. aynı grupta iki ürün) ya da **Hayır** ile çıkılıp kapalı bırakıldıysa, o durdurma da kalkana (ya da **Kapalı bırakılanları şimdi aç** denene) kadar kapalı kalır. |

* WSUS onayları ile güncelleştirme grupları birlikte kapatılmaz: WSUS SCCM'e bağlıysa (SUP kipi) güncelleştirme grupları, bağımsızsa WSUS onayları kapatılır. Ürün durdurma penceresi SUP kipinde grupların adını ve gruptaki diğer güncelleme sayısını gösterir; gruplar okunamazsa durdurma yine uygulanır.
* WSUS ya da SCCM yardımcısına ulaşılamazsa (ya da bağımsız WSUS'ta yardımcı adresi tanımlı değilse) güncelleme satırları **Bekliyor** kalır ve halka ilerletme turlarında yeniden denenir; deneme sınırı dolarsa satır **Kapatılamadı** olur. Yeni yayın ve gönderim yine durur.
* SCCM'de durdurmadan önce zaten kapalı olan dağıtım askıya alınmış sayılmaz; çıkışta açılmaz.
* **Tüm dağıtımlar** durdurması etkinken ürün acil durdurması açılmaz; pencere mevcut durdurmayı gösterir (tüm ürünler zaten durmuştur).
* **Kapatılamayan dağıtımlar:** SCCM'de kullanıcı koleksiyonuna **Kullanılabilir** amaçlı dağıtım kapatılamaz; açık kalır. Çıkış penceresi bunları ürün, koleksiyon ve dağıtım kimliğiyle listeler; gerekiyorsa konsoldan bakın.
* **Yalnız halkalı dağıtımlar** kapsamında yalnız halkalı koşuların dağıtımları kapatılır; WSUS onaylarına ve güncelleştirme gruplarına dokunulmaz.
* Kanal çağrısı başarısız olursa satır **Başarısız** kalır ve halka ilerletme turlarında yeniden denenir.

### Acil durdurmada Intune filtresi

Intune ataması durdurmada silinmez. Easy2Patch kiracıda “hiçbir cihaza uymayan” bir atama filtresi oluşturur ve atamaya bu filtreyi koyar; atama Intune'da görünür kalır ama hiçbir cihaza uygulanmaz. Atamanın önceki filtresi (varsa) saklanır ve çıkışta geri yazılır. Devre kesici ve beklenmeyen yayılım durdurmaları da aynı yolu kullanır. Aynı atamayı iki durdurma birlikte tutuyorsa ikincisi de önceki filtreyi saklar; hangisi son kalkarsa kalksın önceki filtre geri gelir.

* Filtre için uygulama kaydında **DeviceManagementConfiguration.ReadWrite.All** izni gerekir ([Intune bağlantı ayarları](../ayarlar/baglanti-ayarlari/intune.md)).
* İzin yoksa ya da filtre okunamıyorsa atama eski yol gibi kaldırılır; kopyası saklanır ve çıkışta geri eklenir. Durdurma yine uygulanır; olay günlüğüne 6527 *Intune ataması filtreyle kapatılamadı* yazılır (neden başına saatte bir kez).
* Durdurma sunucuda hemen uygulanır; cihazlara ulaşması Intune'da en çok 8 saat sürebilir.

### Tüm dağıtımlar

**Tüm dağıtımlar** seçilirse halkalı koşulara ek olarak halkasız ürünlerde de şunlar olur:

* **Yeni yayın ve dağıtım durur.** Zamanlanmış yayın planı, CVE otomatik yayını, **Dağıt** ve **Şimdi yayınla** durdurulan ürünler için yapılmaz; birden çok ürünle başlatılan ve zamanlanmış işlerde ürün atlanır ve olay günlüğüne 4531 yazılır. Tek bir ürün için elle başlatılan **Şimdi yayınla**, **Dağıt**, hedeflere yeniden gönderme ya da onaylı ilke dışı gönderim hiç başlamaz: ekranda nedeni ve acil durdurmadan çıkılınca yeniden denenebileceğini belirten ileti görünür (kod `rollout-emergency-all`).
* **Mevcut dağıtımlar kapatılır:** lisanslı her kanalda [Kanallarda ne olur](#kanallarda-ne-olur) tablosundaki gibi (SCCM, Intune, WSUS onayları ya da güncelleştirme grupları).
* Durdurma anında süren bir gönderim, sıradaki SCCM koleksiyonuna ya da Intune atamasına geçmeden durur. Durdurmadan sonra açılmış olabilecek dağıtımlar her halka ilerletme turunda (ilk 15 dakikada mevcut nesneler de yeniden taranarak) bulunur ve kapatılır.
* Kapatma sırasında SCCM ya da Intune'a ulaşılamazsa yeni yayın ve dağıtım yine durur. Kapatma ilerletme turunda yeniden denenir; bu da başarısız olursa olay günlüğüne 6526 *Halkasız dağıtım askıya alınamadı* yazılır. Bu durumda SCCM ya da Intune bağlantısını denetleyin.

### Ürün acil durdurması

Bir ürünü, ürün satırının menüsünden ya da ürün ayrıntısındaki **Acil durdur** düğmesiyle tek başına durdurabilirsiniz. (`rollout.advance` izni ve seçilen kanalların yazma izni gerekir.)

1. **Acil durdur**'a basın ve ürünü seçin.
2. **Kanal**ları seçin. Varsayılan ürünün tüm kanallarıdır. Yalnız bir kanalda sorun varsa yalnız o kanalı seçin; örneğin Intune'daki sürüm sorunluysa SCCM dağıtımı sürer. Ürün başka kanallarda zaten acil durdurmadaysa pencere hangi kanallarda durduğunu gösterir ve yeni durdurma açılmaz; başka bir kanal eklemek için önce o durdurmadan çıkın.
3. **Gerekçe**yi yazın; gerekçe boş bırakılamaz.
4. Onaylayın.

Durdurulan ürün için seçilen kanallarda:

* Yeni yayın ve dağıtım durur. Zamanlanmış yayın planı, CVE otomatik yayını, **Dağıt** ve **Şimdi yayınla** o ürünü atlar; atlama olay günlüğüne 4531 *Gönderim atlandı — ürün acil durdurmada* olarak yazılır. Tek bu ürün için elle başlatılan işlem hiç başlamaz; nedeni belirten ileti görünür (kod `rollout-emergency-product`; beklenmeyen yayılım durdurmasında `rollout-spread-stopped`).
* Ürün halkalıysa yeni sürümün ilk halkası **Beklemede · acil durdurma** kalır.
* Mevcut dağıtımlar [Kanallarda ne olur](#kanallarda-ne-olur) tablosundaki gibi kapatılır. Güncellemeler kanalı seçiliyse ürünün güncellemelerinin WSUS onayları (SUP kipinde güncelleştirme grubu dağıtımları) da kapatılır.
* Silme, süresini doldurma ve temizlik gibi kaldırma işlemleri serbesttir.
* Ürün satırında **Acil durdurmada** rozeti görünür.

### Acil durdurma sırasında elle kaldırma

Hatalı bir sürümü cihazlardan kaldırmak için, durdurma sürerken **Kaldır** (uninstall) dağıtımını elle başlatabilirsiniz. Zamanlanmış yollar (plan, CVE otomatik yayını, kendini onarma) bu sürede kapalı kalır.

Durdurulan ürünlerde (genel durdurmada tüm ürünlerde) **Kaldır** dışındaki dağıtım işlemleri yapılmaz. Acil durdurma kendiliğinden kalkmaz; [Acil durdurmadan çıkış](#acil-durdurmadan-çıkış) bölümüne bakın.

Kapsam ve uygulama:

* Etkin koşuların yanında devre kesiciyle **durdurulmuş** koşular da kapsanır: durdurulmuş koşunun geçmiş (Geçti) halkalarının dağıtımları da kapatılır. Kesicinin askıya aldığı halka ikinci kez askıya alınmaz; acil durdurmadan **Evet** ile çıkılınca yalnız acil durdurmanın kapattığı dağıtımlar geri gelir, kesicinin durdurması kendi sürdürme talebini bekler.
* Durdurma anında halka ilerletme turu aynı koşuları güncelliyorsa sistem koşuları yeniden okuyup durdurmayı yeniden uygular. Yine de durdurulamayan koşu kalırsa yeni hedefleme yine durur, pencere "bazı koşular henüz durdurulamadı" uyarısını gösterir, çubukta **Bazı koşular henüz durdurulamadı** satırı görünür ve olay günlüğüne 6524 *Acil durdurma uygulanmayı bekliyor* yazılır. Halka ilerletme turu (5 dakikada bir) kalan koşuları durdurur ve dağıtımlarını kapatır; **Acil durdur**'a yeniden basmak da aynı işi hemen yapar.
* Açık koşu kalmasa da (tüm koşular durmuşken) halka ilerletme turu yapılacak iş varken çalışır: kapatılamayan kanal nesneleri yeniden denenir, onaylanmış sürdürme talebi tur başında kendiliğinden uygulanır ve henüz durdurulamamış koşular durdurulur. Yapılacak iş yoksa tur bileti açılmaz.
* Acil durdurma sürerken yeni bir sürüm yayınlanırsa sürümün koşusu açılır ama ilk halka **Beklemede · acil durdurma** kalır: kanala gönderim yapılmaz, hedeflenme zamanı ve en az bekleme süresi başlamaz, eski sürümün koşusu kapatılmaz. Olay günlüğüne 4526 *Halkalı ürün dağıtılmadı* (neden: acil durdurma) yazılır. Acil durdurmadan çıkılınca bu ilk halka kendiliğinden gönderilir ([Acil durdurmadan çıkış](#acil-durdurmadan-çıkış)); eski sürümün koşusu o anda **Yerini aldı** olur. Ayrıntı: [Halkalı dağıtım › Koşu ne zaman başlar](halkalar.md#koşu-ne-zaman-başlar).

## Acil durdurmadan çıkış

Acil durdurmadan (genel ya da ürün) tek tıkla çıkılır; ikinci bir kişinin onayı gerekmez. İzin girişle aynıdır: `rollout.advance` ve durdurmanın etkilediği her kanalın yazma izni (lisanslı kanallar).

1. **Acil durdurmadan çık**'a basın: genel acil durdurmada durdurma çubuğunda; ürün acil durdurmasında çubuktaki ürün satırında, ürün satırının menüsünde ya da ürün ayrıntısında.
2. Pencere bu durdurmanın kapattıklarını kanal başına sayılarla, bekletilen yeni sürümleri ve kapatılamayan dağıtımları gösterir. Özet okunamazsa da çıkış yapılabilir.
3. **Kapattığım dağıtımları yeniden açayım mı?** sorusunu yanıtlayın:
   * **Evet, yeniden aç:** yalnız bu durdurmanın kapattıkları açılır; durdurmadan önce kapalı olana dokunulmaz. Halka koşuları kaldığı yerden sürer.
   * **Hayır, kapalı kalsın:** dağıtımlar kapalı kalır ve kayıtları saklanır. Halka koşuları **Durduruldu** kalır ve ölçülmez; dağıtımı kapatılamamış halkalar da durdurulmuş kalır. Başka bir durdurmanın sürdürmesi bu halkaları ve dağıtımları açmaz.
4. **Neden**i yazın; boş bırakılamaz. **Çık**'a basın. Neden karar kaydına ve denetim kaydına işlenir; olay günlüğüne 8523 *Acil durdurmadan çıkıldı* yazılır.

İki yanıtta da yeni yayın ve gönderim yeniden serbesttir. Açık bir sürdürme talebi varsa (bekleyen ya da onaylı) geri çekilir. Genel acil durdurma sürerken onaylanmış ve ertelenmiş devre kesici / beklenmeyen yayılım sürdürmeleri çıkışta uygulanır. Açılamayan dağıtım olursa bildirim sayıyı söyler; sistem halka ilerletme turlarında yeniden dener. **Tüm dağıtımlar** durdurması tek çıkışla kalkar: halkalı koşular ve halkasız ürünler aynı anda döner. Halkasız kısmın çıkışı o anda tamamlanamazsa bildirim sarı uyarı verir; sistem sonraki halka ilerletme turunda tamamlar. Çıkış sırasında hâlâ kapatılmakta olan bir dağıtım varsa, kapanınca yanıtınıza göre işlenir: **Evet** ise sonraki turda açılır, **Hayır** ise kapalı bırakılanlara eklenir.

**Kapalı bırakılanları şimdi aç:** **Hayır** ile çıkılan durdurmalar, durdurma kalkmış olsa da durdurma çubuğunda **Kapalı bırakılanlar** altında listelenir (durdurma, kapalı dağıtım sayısı, durdurulmuş halka koşusu sayısı, çıkan kişi ve zaman). **Kapalı bırakılanları şimdi aç**'a basıp neden yazınca dağıtımlar açılır ve halka koşuları kaldığı yerden sürer. İzin çıkışla aynıdır.

**Bekletilen yeni sürümler:** acil durdurma sürerken yayınlanan sürümün ilk halkası, çıkıştan sonraki halka ilerletme turunda (5 dakika içinde) normal kurallarla gönderilir: halka açma penceresi, onay ve etki koruması uygulanır. Bu, **Evet** ve **Hayır** için aynıdır. İş biletinde "İlk halka acil durdurmadan çıkıştan sonra gönderildi" notu görünür.

**Halkadan çıkarılan ürün:** durdurma sürerken halkadan çıkarılan ürünün kapatılmış dağıtımları silinmez, kapalı kalır; çıkışta da açılmaz, çünkü ürün artık halkada değildir. Gerekirse konsoldan elle açın.

Devre kesici ve beklenmeyen yayılım durdurmaları bu yolla kalkmaz; [Sürdürme](#sürdürme) bölümündeki onaylı akış gerekir.

## Sürdürme

Devre kesici ve beklenmeyen yayılım durdurmasını kaldırmak onaylı bir akıştır:

1. Durdurma çubuğunda ya da **Koşular** sekmesinde durdurulan koşuda **Sürdürme talebi**'ne basın ve isterseniz açıklama yazın. Talep **Onay bekleyenler** sayfasına düşer. (`rollout.advance` ve talebin kanalının yazma izni gerekir.)
2. Yetkili bir kullanıcı talebi onaylar. Talebi açan kişi kendi talebini onaylayamaz ([Onay akışı](../ayarlar/yonetim/onay-akisi.md)).
3. Talep onaylanınca çubukta **Sürdürmeyi uygula** görünür; basınca askıdaki dağıtımlar geri getirilir. Basılmazsa onaylı talep sonraki halka ilerletme turunda (5 dakika içinde) kendiliğinden uygulanır. Onay tek seferliktir.

Acil durdurma için sürdürme talebi açılmaz; [Acil durdurmadan çıkış](#acil-durdurmadan-çıkış) kullanılır. Daha önce açılmış bir acil durdurma sürdürme talebi onay bekliyorsa çubukta bağlantısı, onaylanmışsa **Sürdürmeyi uygula** görünmeye devam eder. Böyle bir talep, kapsam **Tüm dağıtımlar**'a genişletilirse sistemce geri çekilir; **Onay bekleyenler**'de iptal nedeni *durdurma “tüm dağıtımlar” kapsamına genişletildi* görünür ve eski talep uygulanmak istenirse kod `emergency_escalated` ile reddedilir.

Bekleyen talep varken çubukta **Sürdürme onay bekliyor** bağlantısı görünür. Onaylı bir sürdürmeden sonra kesici aynı veriyle yeniden açılmaz; yalnız hatalı ya da geri dönmeyen cihaz sayısı artarsa yeniden açılır.

**Aynı koşuda birden çok durdurma** (ör. devre kesici ve acil durdurma) varsa:

* Acil durdurma sürerken hiçbir sürdürme halkalı koşunun kanal dağıtımını geri açmaz. Devre kesicinin (ya da halkalı koşudaki beklenmeyen yayılımın) onaylanmış sürdürmesi bu sürede uygulanmaz; **Sürdürmeyi uygula** "Acil durdurma etkin; bu sürdürme acil durdurma kalkınca kendiliğinden uygulanır" iletisini gösterir. Acil durdurmadan çıkılınca bekleyen onaylı sürdürmeler aynı anda uygulanır; bunlardan biri o anda uygulanamazsa çıkış yine geçerlidir, ekranda yeşil başarı yerine sarı bir uyarı görünür ve kalan sürdürme sonraki halka ilerletme turunda yeniden denenir. Yalnız halkalı kapsamlı acil durdurma etkinse, koşu dışı gönderimdeki (ya da önceki sürümlerden kalan halkasız üründeki) beklenmeyen yayılım durdurmasının sürdürmesi acil durdurma sürerken de uygulanır. **Tüm dağıtımlar** ya da o ürünün acil durdurması etkinse bu sürdürme, durdurma kalkana kadar bekler.
* Geri getirilemeyen bir dağıtım (kanal geçici hata verdi) her turda yeniden denenir; ama acil durdurma sürerken, halkayı başka bir etkin durdurma tutarken ya da aynı dağıtım başka bir durdurma için askıdayken geri getirilmez — bekler ve durdurma kalkınca geri gelir.
* **Kapanan koşunun durdurması:** yeni sürüm durdurulmuş koşunun yerini alınca (yayın ya da halka ilerletme turu) koşunun devre kesici / beklenmeyen yayılım durdurması **Yerini aldı** ile kapanır (kapatılamazsa — ör. karar kaydı yazılamadı — iş biletine "eski koşunun durdurması kapatılamadı" notu düşer ve durdurma çubukta kalır; sürdürme talebi onaylanınca kapanır, yerini almış halkanın askıdaki dağıtımı geri getirilmez); ürün halkadan çıkarılınca da **İptal edildi** ile kapanır ve onaylanmış ama uygulanmamış sürdürme talebi geri çekilir. Kapanan durdurma çubukta görünmez. Halkadan çıkarılan koşunun dağıtımları hiçbir sürdürmede ya da çıkışta (devre kesici, acil durdurma, geri getirme yeniden denemesi) geri açılmaz; bu koşunun durdurması için sürdürme talebi açılamaz (kod `resume_run_closed`). Koşunun kapatılmış dağıtımları silinmez, kapalı kalır; gerekirse konsoldan elle açılır. Çıkarma anında etkin bir durdurmanın henüz kapatamadığı dağıtımlar da kapatılır. Durdurma çubuğundaki askı satırında bu dağıtımlar "N halkadan çıkarıldı (dağıtımı kapalı kaldı)" diye ayrı gösterilir. Ürün yeniden halkaya alınırsa yeni koşu halkalara kendi ayarlarıyla yeni dağıtım açar; eski dağıtım eski ayarlarıyla açılmaz ([Halkalar](halkalar.md)). Halkadan çıkarmada geri çekilen talep sayısına (karar kaydı ve 2535 olayı) bekleyen ve onaylanmış ama uygulanmamış sürdürme talepleri birlikte girer.
* Bir durdurma sürdürülünce, başka bir etkin durdurmanın tuttuğu halka **Durduruldu** kalır ve dağıtımı askıda kalır; o halka, onu tutan durdurma kalkınca önceki durumuna döner ve dağıtımı geri gelir. Koşu, hiçbir etkin durdurması kalmayınca yeniden **Etkin** olur. Durdurmaların hangi sırayla açıldığı ve kaldırıldığı sonucu değiştirmez: son durdurma kalkınca koşu ilerlemeye devam eder.

## Uyarılar ve kayıtlar

Üç hazır uyarı kuralı vardır ve **Ayarlar › Uyarılar** kitaplığından etkinleştirilir; üçü de anında bildirir:

| Kural | Ne zaman |
|---|---|
| **Halka durduruldu** | Devre kesici açıldı |
| **Beklenmeyen yayılım** | Gerçek yeni kurulum sayısı beklenenin payını aştı |
| **Acil durdurma** | Acil durdurma uygulandı |

Genel acil durdurma olayı 8521 ve ürün acil durdurması olayı 8522 Kritik olarak yazılır; acil durdurmadan çıkış ve kapalı bırakılanların açılması 8523, atlanan gönderimler 4531, halkasız askıya alınamayan dağıtımlar 6526, filtreyle kapatılamayan Intune atamaları 6527 ile kayda geçer ([Olay kataloğu](../kayitlar/olay-katalogu.md)).

Acil durdurma bazı koşulara hemen uygulanamazsa olay günlüğüne 6524 *Acil durdurma uygulanmayı bekliyor* yazılır (Syslog / SIEM iletimi açıksa oraya da gider); ilerletme turu kalan koşuları durdurduğunda durdurma çubuğundaki satır kalkar. Koşular veritabanından okunamadıysa iletide sayı yerine "henüz durdurulamamış halkalı koşu sayısı okunamadı" yazar; veritabanı bağlantısını denetleyin.

Halka ilerletme turunun başındaki adımlardan (acil durdurmanın uygulanması, askı / geri getirme yeniden denemesi, onaylı sürdürmeler) biri hata verirse diğerleri yine çalışır; her adımın hatası iş biletinin iletisine ayrı yazılır (`stop_service_failed:<adım>: <hata>`).

Her durdurma, sürdürme ve karar **Kayıtlar** sayfasında **Halkalı dağıtım** kategorisi ve **Onay talebi** / **Halkalı dağıtım** hedef türleriyle süzülebilir.

## Yetkiler

| İşlem | İzin |
|---|---|
| Durdurma durumunu görme | `rollout.view` |
| Acil durdurma (genel ya da ürün), acil durdurmadan çıkış, kapalı bırakılanları açma | `rollout.advance` ve durdurmanın etkilediği her kanalın yazma izni (ürün durdurmasında seçilen kanallar) |
| Devre kesici / beklenmeyen yayılım için sürdürme talebi, sürdürmeyi uygulama | `rollout.advance` ve talebin kanalının yazma izni |
| Sürdürme talebini onaylama | `approvals.decide` ve durdurmanın etkilediği her kanalın yazma izni |
| Intune atamasını filtreyle kapatma | Uygulama kaydında `DeviceManagementConfiguration.ReadWrite.All` ([Intune bağlantı ayarları](../ayarlar/baglanti-ayarlari/intune.md)) |

Destek için support@easy2patch.com adresine yazabilir, belgelere docs.easy2patch.com adresinden ulaşabilirsiniz.
