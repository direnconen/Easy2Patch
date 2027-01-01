# Şimdi yayınla

[English](../../docs-en/yazilim-yonetimi/simdi-yayinla.md)

**Şimdi yayınla** seçili ürünleri plana eklemeden, **tek seferlik** ve **hemen** hedef sisteme gönderir. Zamanlanmış planı değiştirmez; sonuç satırın durumunda "elle" olarak işaretlenir.

![Seçili ürünler için toplu işlem çubuğu](../.gitbook/assets/yazilim-toplu-islem.png)

## Bir ürünü hemen yayınlamak için

1. Kanal sayfasında ürünü bulun.
2. Satırın **⋯** menüsünü açın (veya satıra sağ tıklayın) ve **Tek seferlik · hemen gönderilir** grubundaki **Şimdi yayınla**'ya tıklayın. Birden çok ürün için ürünleri seçip toplu işlem çubuğundaki **Şimdi yayınla** düğmesini kullanın.
3. **Şimdi yayınla · tek seferlik** penceresinde gönderilecek ürünler listelenir: "N ürün HEMEN … hedefine gönderilecek." **Uygulamalar (SCCM)** ve **Intune Uygulamaları** kanallarında pencerede **Ne yapılsın?** seçimi de vardır (aşağıya bakın).
4. **Hemen gönder → hedef** düğmesine tıklayın.
5. Pencerede ilerleme gösterilir. İsterseniz **Arka planda sürdür** ile pencereyi kapatıp çalışmaya devam edebilirsiniz ([Yayın penceresi ve kilit](yayin-penceresi-ve-kilit.md)).

**Şimdi yayınla** yalnız henüz yayınlanmamış, son yayını başarısız olmuş ya da süresi doldurulmuş ürünlerde görünür. Hedefte zaten bulunan bir ürünü yeniden göndermek için **Yeniden gönder**'i kullanın.

## Şimdi yayınla ve dağıt

**Uygulamalar (SCCM)** ve **Intune Uygulamaları** kanallarında ayrıca **Şimdi yayınla ve dağıt** bulunur:

* Ürün önce yayınlanır, ardından bu çalışmada yayını başarılı olan her ürün için **SCCM'de dağıtım**, **Intune'da atama** oluşturulur. Bir ürünün yayını başarısız olsa bile diğer ürünlerin dağıtımı yapılır.
* Dağıtımın hedefleri (koleksiyonlar / gruplar), amacı (kullanılabilir / zorunlu) ve bildirimleri, pencerede değiştirmediğiniz sürece **Ayarlar › Dağıtım Ayarları** sayfalarından ya da ürünün özel ayarlarından alınır. Pencerede değiştirdiğiniz değerler yalnız o gönderim için geçerlidir ([Bu gönderim için ayarlar](#bu-gönderim-için-ayarlar-tek-seferlik)).
* Bu işlem henüz dağıtılmamış ürünlerde (ve katalogda yeni sürümü olan ürünlerde) görünür. İkinci onay bekleyen ürün için (katalogda yeni sürümü yoksa) görünmez: o ürün hedefte yayınlıdır, dağıtımı **Kurma dağıtımına geri dön** ile yeniden yayınlamadan gönderilir.

## Bu gönderim için ayarlar (tek seferlik)

**Şimdi yayınla** ve **Şimdi yayınla ve dağıt** aynı pencereyi açar (**Uygulamalar (SCCM)**, **Intune Uygulamaları** ve **Intune Güncellemeleri**; **Güncellemeler (WSUS)** için [aşağıya](#güncellemeler-wsus-onay-verilecek-gruplar-ve-son-tarih) bakın). Pencerenin başındaki **Ne yapılsın?** seçimi basılan düğmeye göre başlar ve pencerede değiştirilebilir:

* **Yalnız yayınla**: ürün hedefe yayınlanır, dağıtım ayarı gösterilmez.
* **Yayınla ve dağıt**: yayından sonra dağıtım yapılır; aşağıdaki alanlar görünür. Pencerenin başlığı ve gönder düğmesi seçime göre değişir (ör. **Kaldırma dağıtımı gönder → SCCM**).

Alanlar ve kuralları:

| Alan | Seçenekler | Kural |
|---|---|---|
| **Dağıtım eylemi** | Kur · Kaldır (yalnız zorunlu) · Onar (yalnız kullanılabilir) | Seçilemeyen seçeneğin nedeni seçimin altında yazar: **kaldırma komutu boş doğrudan komut (~)**, **onarım komutu yok**, **bu kanal desteklemiyor**. **Onar** yalnız SCCM'de vardır (ConfigMgr 2010 ve üstü; son kullanıcı Yazılım Merkezi'nden uygulamayı onarabilir) ve ürünün onarım komutu gerekir; Intune'da görünmez. **Intune Güncellemeleri**'nde yalnız **Kur** vardır (güncelleme uygulaması yalnız kurulu uygulamayı günceller; kaldırma ve onarım listelenmez). |
| **Amaç** | Kullanılabilir · Zorunlu | **Kaldır** seçilince amaç **Zorunlu**'ya, **Onar** seçilince **Kullanılabilir**'e kilitlenir. |
| **Son tarih (yerel saat)** | Tarih + saat | Yalnız amaç **Zorunlu** iken görünür. SCCM'de dağıtımın zorunlu kurulum zamanıdır (kaldırma dağıtımında da seçilebilir); Intune'da (uygulama ve güncelleme) atamanın kurulum son tarihidir (Graph `installTimeSettings.deadlineDateTime`, UTC) ve yalnız **Kur** ile seçilir — Intune kaldırma atamasında son tarih yoktur. Boş bırakılırsa zorunlu dağıtım hemen başlar. Seçilen zaman UTC'ye çevrilerek gönderilir; geçmişte (5 dakikadan eski) bir tarih gönderilemez. |
| **Hedef koleksiyonlar (SCCM)** / **Hedef gruplar (Entra ID)** | Aranabilir çoklu seçim (**Seç…**) | Başlangıçta varsayılan hedefler adlarıyla seçili gelir. Listeyi boşaltırsanız ya da en fazla 50'yi aşarsanız gönderilemez. |

Her alanın altında **Varsayılan: … · kaynak: ürün özelleştirmesi / genel ayar** yazar: değer önce ürünün özel ayarlarından, yoksa **Ayarlar › Dağıtım Ayarları** sayfasından gelir. Değiştirdiğiniz alanın yanında **yalnız bu gönderim** etiketi görünür; **Varsayılanlara dön** bağlantısı tüm seçimleri geri alır.

Önemli noktalar:

* Hiçbir şey seçmezseniz gönderim varsayılan değerlerle yapılır. Yalnız değiştirdiğiniz alanlar sunucuya gönderilir.
* Seçimler **ürüne ve plana kaydedilmez**; zamanlanmış plan kendi ayarıyla çalışmaya devam eder. Ürünün dağıtım eylemini kalıcı kaydetmek yalnız **Kaldırma dağıtımı gönder** / **Kurma dağıtımına geri dön** pencerelerindeki ayrı **kaydet** seçeneğiyle yapılır.
* Hedefleri değiştirdiğinizde önizleme **seçtiğiniz hedefler için** yeniden okunur: seçilen hedeflerden birinde ters eylemli dağıtım varsa pencere, varsayılan hedeflerdeki gibi, o dağıtımın kaldırılıp yenisinin gönderileceğini hedef adlarıyla yazar ([Hedefte ters eylemli dağıtım varsa](#hedefte-ters-eylemli-dağıtım-varsa)). Bir hedefteki mevcut dağıtımlar okunamadıysa pencere bu ürünleri adlarıyla uyarır; ters eylemli dağıtım varsa yine değiştirilir. Yalnız seçilen hedefler için önizleme alınamadığında (eski sunucu) pencere bunu seçicinin altında belirtir.
* Intune'da seçtiğiniz gruplara atama eklenir; seçmediğiniz gruplardaki mevcut atamalar korunur. Son tarih seçildiyse seçilen grupların ataması (aynı amaçla atanmış olsa da) yeni son tarihle yeniden yazılır. Pencerede seçilen bir grup Entra ID'de bulunamazsa ürünün dağıtım adımı açık bir iletiyle başarısız olur ve **Kayıtlar**'da 3260 yazılır; grup sessizce düşürülmez.
* **Onar**, koleksiyonda aynı ürünün kurma dağıtımı zaten varsa yeni dağıtım açmaz. Yalnız onarım seçildiyse mevcut dağıtıma onarım izni eklenir (amaç, son tarih ve bildirimler değişmez). Onarımla birlikte bu gönderim için amaç ya da son tarih de seçtiyseniz mevcut dağıtım **yerinde güncellenir** ve onarım izni de yazılır; seçiminiz sessizce düşmez ([Mükerrer dağıtım](#mükerrer-dağıtım)).
* Denetim kaydı ve SIEM satırı **tek seferlik ayar**, dağıtım eylemi, amaç, son tarih (UTC) ve hedef **adlarını** yazar (kimlik yazılmaz); **Kaldırma dağıtımı gönder** / **Kurma dağıtımına geri dön** penceresinde seçilen hedefler de aynı alanlara girer. Ürün geçmişinin dağıtım satırı sonuna "One-off deployment settings (this send only)" özeti eklenir.

### Güncellemeler (WSUS): onay verilecek gruplar ve son tarih

**Güncellemeler (WSUS)** kanalında **Şimdi yayınla** penceresinde dağıtım eylemi ve amaç yoktur; yalnız bu gönderim için WSUS onayı seçilir:

| Alan | Seçenekler | Kural |
|---|---|---|
| **Onay verilecek bilgisayar grupları (WSUS)** | Aranabilir çoklu seçim (**Seç…**); liste WSUS sunucusundaki bilgisayar gruplarıdır | Varsayılan: **onay yok (yalnız yayınlanır)** — WSUS'ta onay grubu ayarı yoktur. Grup seçilirse ürün yayınlandıktan sonra bu gruplara **kurma onayı** verilir ve düğme **Yayınla ve onayla** olur. En fazla 50 grup. |
| **Onay son tarihi (yerel saat)** | Tarih + saat | Yalnız grup seçildiğinde görünür. Boş bırakılırsa son tarihsiz kurma onayı verilir. Seçilen zaman UTC'ye çevrilerek gönderilir; geçmişte (5 dakikadan eski) bir tarih gönderilemez. |

* Onay yalnız Easy2Patch'in yayınladığı pakete verilir; reddedilmiş (declined) ya da süresi dolmuş paket onaylanmaz, satırda **atlandı** yazar.
* Seçilen grupta aynı kurma onayı zaten varsa (son tarih seçilmediyse herhangi bir kurma onayı, seçildiyse aynı son tarihli onay) yeniden onaylanmaz; satır **dağıtıldı** olur ve grup "already approved" olarak yazılır.
* Seçilmeyen grupların onaylarına dokunulmaz; seçim ürüne ve plana kaydedilmez.
* Yayını bu gönderimde başarısız olan ürün onaylanmaz. Onay verilemezse (WSUS'a ulaşılamadı, grup bulunamadı) satır **başarısız** olur ve neden yazar.
* Satır iletisine "One-off deployment settings (this send only): …" özeti ve grup **adları** ("WSUS approval: approved for …") yazılır; olay günlüğü ve SIEM'e onaylanan gruplar için 1201, zaten onaylı gruplar için 1206, hata için 5201 yazılır.
* Gereksinim: **Ayarlar › Bağlantı › WSUS** yapılandırılmış olmalı (bilgisayar grupları ve onay WSUS yardımcı hizmeti üzerinden yapılır); seçici için WSUS dağıtım ayarlarını görüntüleme (`settings.deployment.update.view`) ya da WSUS güncellemelerini yazma (`sw.upd.write`) izni, gönderim için `sw.upd.write` izni gerekir. Yeni bir bağlantı ayarı yoktur.

### Birden çok ürün seçildiğinde

Aynı ayarlar seçili tüm ürünlere uygulanır. Pencere **her zaman açılır** ve seçimi ikiye ayırır: gönderilecek ürünler ile **Seçilenlerden gönderilmeyecek olanlar** listesi. Gönderilmeyecek her ürünün yanında nedeni yazar (hedefte uygulaması yok, yayın tamamlanmadı, süresi dolmuş, dağıtımı zaten kaldırma / kurma, başka bir işlem sürüyor, özel uygulama devre dışı, kaldırma ya da onarım komutu yok); hiçbir ürün sessizce düşürülmez. Gönderilecek ürün sayısı, ilerleme ve bildirimdeki sayı yalnız gönderilen kümeyi sayar. Seçilen ürünlerden hiçbiri durumuyla işleme uygun değilse işlem düğmesi sunulmaz; uygun ürünlerin hepsi o anda başka bir işlemdeyse pencere açılır, nedenleri listeler ve gönder düğmesi pasif kalır; seçim korunur. Sunucu da her ürünü ayrıca denetler: koşuya girmeyen ürün bilet kaleminde **Atlandı** olarak nedeniyle görünür (örneğin "ürün hedefte yayınlı değil"), kalanlar gönderilir; istek yalnız hiçbir ürün gönderilemeyecekse reddedilir. Ürünlerin kendi eylemleri farklıysa (**Ürünün ayarı (ürüne göre değişir)**), amaç ve son tarihi değiştirmek için önce tek bir eylem seçin; hedefler yine seçilebilir.

## Dağıtım eylemi: Kur / Kaldır

**Şimdi yayınla ve dağıt** penceresinde (**Uygulamalar (SCCM)**, **Intune Uygulamaları**) **Dağıtım eylemi** seçilir:

* Başlangıç değeri ürünün ayarıdır: ürün özelleştirmesindeki **Dağıtım eylemi**, yoksa **Ayarlar › Dağıtım Ayarları** sayfasındaki değer (varsayılan **Kur**). Seçili ürünlerin ayarları farklıysa **Ürünün ayarı (ürüne göre değişir)** seçilidir; her ürün kendi eylemiyle dağıtılır.
* **Kaldır (yalnız zorunlu)** seçilince pencere kırmızı bir uyarıyla ürünlerin hangi koleksiyonlardan / gruplardan kaldırılacağını listeler ve düğme **Kaldırma dağıtımı gönder** olur. Kaldırma dağıtımı her zaman zorunlu amaçla gönderilir (SCCM'de DesiredConfigType = 2, Intune'da uninstall ataması).
* Kaldırma her zaman "E2PDTTool.exe /u" ile gider; kaldırma komutu boşsa DT Tool komutu kayıt defterinden bulur, bu yüzden boş değer **Kaldır**'ı engellemez. Seçili ürünlerin hiçbirinin kaldırma komutu boş doğrudan komut (`~`) değilse **Kaldır** seçilebilir; hepsinde `~` ise seçilemez ve nedeni pencerede yazar; bazılarında `~` ise bu ürünler nedeniyle listelenir ve gönderilmez, diğerleri gönderilir. Komutu ürün özelleştirmesinin **Kurulum** bölümünden değiştirebilirsiniz.

### Hedefte ters eylemli dağıtım varsa

SCCM aynı koleksiyonda aynı uygulama için kurma ve kaldırma dağıtımına birlikte izin vermez; Intune'da bir grubun tek bir ataması olur. Seçtiğiniz eylem kararınızdır: hedefte seçilen eylemin tersi bir dağıtım (atama) varsa **o dağıtım kaldırılır ve yenisi gönderilir**; soru sorulmaz. Örnek: ürünü kurma olarak gönderdiyseniz ve SCCM'den kaldırmadan aynı ürünü kaldırma olarak gönderirseniz, koleksiyondaki kurma dağıtımı kaldırılır, yerine kaldırma dağıtımı açılır ve ürün satırı **Kaldırma dağıtıldı** olur.

* Pencere, değiştirilecek dağıtımı olan hedefleri gönderimden önce adlarıyla listeler ("Bu hedeflerdeki kurma dağıtımı kaldırılacak, yerine kaldırma dağıtımı gönderilecek"; Intune'da "Bu gruplardaki kurma ataması kaldırılacak, …"). Eylem seçmediyseniz her ürün kendi eyleminin başlığı altında listelenir.
* Yalnız gönderimin **hedef** koleksiyon / gruplarındaki ters dağıtım değişir; başka koleksiyon / gruplardaki dağıtımlara dokunulmaz.
* Bilet kalemi değiştirilen hedefleri adlandırır (SCCM: "uninstall deployment replaced the install deployment on …"; Intune: "uninstall assignment replaced the install assignment for …"). **Kayıtlar**'da **Dağıtım kaldırıldı** (1203) yazılır: SCCM'de değiştirilen her koleksiyon için bir kayıt, Intune'da gönderim başına değiştirilen grupları adlandıran bir kayıt. Halka açılırken ya da halka turunda değiştirilen atama da 1203 yazar.
* Ters dağıtım kaldırılamazsa (ör. SCCM hesabının silme yetkisi yok) o hedefe yeni dağıtım gönderilmez ve kalem **başarısız** olur (**Kayıtlar**'da 5201); sessizce atlanmaz.
* Ters dağıtım kaldırıldı ama yeni dağıtım açılamadıysa kalem **başarısız** olur ve ileti koleksiyonun şu an bu uygulamanın hiçbir dağıtımı olmadığını söyler; kaldırma yine 1203 olarak kaydedilir. Sorunu giderip gönderimi yineleyin.

### Zamanlanmış planda

Zamanlanmış plan her ürünü kendi **Dağıtım eylemi** ile dağıtır; hedefte ters eylemli dağıtım varsa elle gönderimdeki gibi değiştirilir (1203). Bu yüzden kaldırma gönderdiğiniz ürünün eylemini kaydetmediyseniz plan, sonraki dağıtımında ürünün kayıtlı eylemiyle (ör. kurma) bu dağıtımı yeniden değiştirebilir; **Kaldırma dağıtımı gönder** penceresindeki **kaydet** seçeneği bunun için varsayılan olarak işaretlidir. Kaldırma komutu boş doğrudan komut (`~`) olan ürün için **Kaldırma atlandı: boş doğrudan komut (~)** (3207) yazılır. Eski sürümlerin yazdığı **Dağıtım atlandı: hedefte ters dağıtım var** (3206) olayları kayıtlarda kalır; bu sürümden itibaren yazılmaz.

Hedefte duran sürümde ürünün **hedef koleksiyon / grup listesini** değiştirmek ürünün özelleştirmesini değiştirir: sonraki koşu (zamanlanmış ya da elle) uygulamayı yeniden yayınlar ve dört kural geçerlidir. Üzerine yazmada **Varolan dağıtımları koru** kapalıyken mevcut dağıtımların hepsi kaldırılır, otomatik dağıtım açıksa uygulama yalnız yeni listeye dağıtılır; açıkken mevcut dağıtımlar kalır, yeni hedefler eklenmez. Yeniden yayınlamadan yeni hedeflere dağıtım eklemek için **Kurma dağıtımına geri dön** kullanın ([Uygulama dağıtımı › Üzerine yazma ve emekliye ayırmada dağıtımlar](../ayarlar/dagitim-ayarlari/uygulama.md#üzerine-yazma-ve-emekliye-ayırmada-dağıtımlar)).

Hedefte yayınlı olmayan bir ürün toplu seçimde kalmışsa koşuya girmez: bilet kaleminde **Atlandı: ürün hedefte yayınlı değil; dağıtım gönderilmedi. Önce yayınlayın.** yazar ve **Kayıtlar**'da **Dağıtım atlandı: ürün yayınlanmamış** (3205) olayı bilet kimliğiyle yazılır; diğer ürünler gönderilir.

### Mükerrer dağıtım

"Zaten dağıtılmış" denetimine eylem dahildir: bir koleksiyondaki kurma dağıtımı kaldırma isteğini karşılamaz (ve tersi). Aynı eylemli dağıtımı olan koleksiyona yenisi açılmaz; pencerede bu gönderim için farklı bir amaç ya da son tarih seçtiyseniz mevcut dağıtım **yerinde güncellenir** ("zaten dağıtılmış" denmez). Kaldırma dağıtımında amaç zaten zorunlu olduğundan yalnız son tarih değişiklik sayılır; onarımla birlikte seçilen amaç / son tarih de yerinde güncellenir.

- Yerinde güncellenen dağıtım **Kayıtlar**'da **Dağıtım oluşturuldu** (1201) olayıyla görünür, ama SIEM satırında `act=deploy-update` taşır: yeni dağıtım (`act=deploy`) ya da açık tekrar gönderim (`act=republish-overwrite`) ile karışmaz. **Dağıtım kayıtları**'nda olağan bir gönderim satırı açılır (sonuç **Dağıtıldı**; tür, o koşuda yayın yapılmadıysa **Dağıtım**, yapıldıysa **Yayın**; ayrı bir "güncelleme" türü yoktur); yalnız ayarları aynı olan koşu (aşağıdaki 1206) satır açmaz ([Gönderim kuralları](gonderim-kurallari.md#dağıtım-kayıtları-hedefteki-etkin-yazılımlar)).
- Seçtiğiniz ayarlar mevcut dağıtımla aynıysa dağıtım "zaten dağıtılmış" sayılır (**Kayıtlar**'da 1206) ve bilet kalemi değişiklik olmadığını yazar: "One-off settings are identical to the existing install deployment on …; nothing changed." Gönderim onaylı bir planla yapılıyorsa plan sonucu **başarısız** değil "unchanged: the requested settings were already in place on N collection(s); nothing was written" olur.
- **Aynı anda iki gönderim** (ör. zamanlanmış plan ile elle **Dağıt**, ya da iki kullanıcı) aynı ürünü aynı koleksiyona gönderirse koleksiyonda tek dağıtım açılır. SCCM yardımcı hizmeti bir koleksiyondaki dağıtımları uygulama + koleksiyon başına sırayla okur ve yazar; Easy2Patch sunucusu da aynı ürünün aynı kanaldaki dağıtım adımlarını sıraya koyar. Sonra gelen gönderim öncekinin açtığı dağıtımı görür ve o koleksiyon için "zaten dağıtılmış" (**Kayıtlar**'da 1206) sonucuyla biter; **Dağıtım oluşturuldu** (1201) yazılmaz. Bu, halkasız ürünlerin düz kurma gönderiminde de geçerlidir (yalnız tekrar gönderim, onarım ve kaldırmada değil). Bazı koleksiyonlara dağıtım açılıp bazılarında dağıtım zaten bulunduysa bilet kalemi bu koleksiyonları ayrıca adlandırır ("already exists on …; no second deployment was created"). Gönderim onaylı bir planla yapılıyorsa ve hiçbir koleksiyona yazılmadıysa plan **başarısız** değil "already: the deployment already exists on N collection(s)" sonucuyla tamamlanır.
- Yardımcıdaki sıra beklemesi 3 dakikayı aşarsa o koleksiyona hiçbir şey yazılmaz: koleksiyon `DEPLOY_BUSY` nedeniyle **başarısız** yazılır (**Kayıtlar**'da 5201; neden "aynı uygulamanın bu koleksiyona süren başka bir gönderimi bitmedi", öneri: sonraki çalıştırma başarılı olursa işlem gerekmez) ve sonraki zamanlanmış koşu ya da yeniden **Dağıt** eksik koleksiyonu tamamlar. Yinelenen dağıtım riski alınmaz.
- Easy2Patch sunucusundaki sıra beklemesi 15 dakikayı aşarsa gönderim sırasız sürer ve **Kayıtlar**'a **Dağıtım sırası beklemesi aşıldı** (3224, uyarı) yazılır; aynı koleksiyonda ikinci dağıtımı yardımcının sırası yine engeller. Sık görülüyorsa uzun süren gönderimi **Kayıtlar**'da inceleyin. Sırada bekleyen bir koşu iptal edilirse bekleme hemen biter; o ürüne hiçbir şey gönderilmez ve kalem iptal edildi olarak kapanır.

### Geçmiş, denetim ve SIEM

* Ürün geçmişinde dağıtım satırları **Kurma dağıtımı** ya da **Kaldırma dağıtımı** olarak görünür.
* **Dağıtım oluşturuldu** (1201) ve ilgili olayların iletisi eylemi yazar ("kurma dağıtımı, zorunlu" / "kaldırma dağıtımı, zorunlu"); kaldırma dağıtımı SIEM satırında `act=deploy-uninstall` taşır (kurma dağıtımında `act=deploy`, tek seferlik amaç / son tarihle yerinde güncellenen dağıtımda `act=deploy-update`).
* Denetim kaydındaki yayın satırı seçilen eylemi içerir; değiştirilen ters dağıtımlar **Kayıtlar**'da **Dağıtım kaldırıldı** (1203) olarak görünür.

> [!NOTE]
> **Şimdi yayınla** da dağıtım oluşturabilir: dağıtım ayarlarında (veya ürünün özel ayarlarında) **Yayından sonra otomatik dağıtım oluştur** / **Yayından sonra gruplara otomatik ata** açıksa, yayınlanan ürün için dağıtım ya da atama otomatik yapılır.

## Kurulu bir uygulamayı kaldırmak: Kaldırma dağıtımı gönder

Uygulama zaten yayınlanmış ve cihazlara kurulmuşsa (durum **Dağıtıldı**) ve artık cihazlardan kaldırılması gerekiyorsa uygulamayı yeniden yayınlamanız gerekmez:

1. Ürün satırının **⋯** menüsünden (ya da sağ tık, toplu seçim çubuğu, ürün ayrıntısı, **Bakım** penceresi, **Dağıtım kayıtları**) **Kaldırma dağıtımı gönder**'i seçin. Seçenek, **hedefte uygulaması olan** ürünlerde (SCCM ve Intune uygulama kanalları) görünür: son durumu **Yayınlandı**, **Dağıtıldı** ya da **Onay bekliyor** olan ürünler (yalnız güncelle kipindeki halkalı üründe hedefteki güncelleme uygulaması da sayılır); dağıtımı zaten kaldırma olan ürün hariçtir. Yayınlanmamış, hedeften kaldırılmış, süresi dolmuş ya da yayını tamamlanmamış üründe görünmez. Hedefte uygulaması olma kuralı sunucuyla ortaktır (sunucu da aynı kuralla denetler); dağıtımı zaten kaldırma olan ürünü dışarıda bırakmak pencerenin kendi süzgecidir.
2. Pencere **Dağıtım eylemi: Kaldır** ile açılır (değiştirilemez), ürünün hangi koleksiyon / gruplardan kaldırılacağını kırmızı uyarıyla listeler. **Hedef koleksiyonlar** / **Hedef gruplar** bu pencerede de bu gönderim için değiştirilebilir ([Bu gönderim için ayarlar](#bu-gönderim-için-ayarlar-tek-seferlik)); hedefler değişince önizleme seçilen hedefler için yeniden okunur. Hedefte kurma dağıtımı varsa pencere onun kaldırılıp yerine kaldırma dağıtımı gönderileceğini hedef adlarıyla yazar (soru sorulmaz); hedef okunamadıysa uyarı gelir. Halkalı üründe hedefler **açık halkaların** koleksiyon / gruplarıdır ve seçici kapalıdır (pencere bunun nedenini yazar); halka dışı tek seferlik hedef verilirse ürün kalemi **Atlandı** olur, kalan ürünler gönderilir.
3. **Ürünün dağıtım eylemini Kaldır olarak kaydet** (varsayılan işaretli): ürünün özel ayarındaki **Dağıtım eylemi** Kaldır yapılır; böylece sonraki zamanlanmış çalışma kaldırma dağıtımıyla çakışmaz. İşareti kaldırırsanız yalnız bu gönderim etkilenir; plan ürünün kayıtlı eylemiyle çalışır ve o eylemle gönderdiği hedefte bu kaldırma dağıtımını da değiştirir.
4. Bu gönderim yeni bir sürüm (revizyon) oluşturmaz ve uygulamayı yeniden yayınlamaz; yalnız dağıtım gönderilir. Kaldırma komutu boş doğrudan komut (`~`) olan ürün (SCCM ve Intune) için gönderim engellenir ve neden yazılır; ürün özelleştirmesinde de böyle bir ürüne **Kaldır** kaydedilemez (boş değer engellemez: DT Tool komutu kayıt defterinden bulur) ([Özel ayarlar](ozel-ayarlar.md#dağıtım-eylemi-ve-kaldırma-komutu)).

**Kurma dağıtımına geri dön**, güncel dağıtımı kaldırma olan ürünlerde **ve** hedefte yayınlı ama dağıtımı olmayan ürünlerde (**Yayınlandı**, **Onay bekliyor**) görünür; aynı pencere Kur eylemiyle açılır (amaç ve son tarih bu gönderim için seçilebilir), hedefteki ters (kaldırma) dağıtımı kurma dağıtımıyla değiştirir (pencere hedefleri adlarıyla yazar) ve uygulamayı yeniden yayınlamaz. Dağıtımı zaten kurma olan ürün bu işleme girmez. Geçmişte ve Kayıtlar'da bu gönderimler **Kaldırma dağıtımı** / **Kurma dağıtımı** olarak (SIEM'de `act=deploy-uninstall` / `act=deploy`) görünür.

Birden çok ürün seçtiyseniz (dağıtılmış ve dağıtılmamış ürünler birlikte olsa da) pencere her zaman açılır: uygun ürünler gönderilir, uygun olmayanlar **Seçilenlerden gönderilmeyecek olanlar** altında nedeniyle listelenir (hedefte uygulaması yok, yayın tamamlanmadı, süresi dolmuş, dağıtımı zaten kaldırma / kurma, başka bir işlem sürüyor, özel uygulama devre dışı). Durumuyla uygun ürün yoksa işlem sunulmaz; uygun ürünlerin hepsi başka bir işlemdeyse pencere nedenleri gösterir ve gönder düğmesi pasif kalır. Sunucu koşuya girmeyen ürünü bilet kaleminde **Atlandı** diye nedeniyle yazar; istek yalnız hiçbir ürün gönderilemeyecekse reddedilir.

## Yeniden gönder

Hedefte zaten bulunan (**Yayınlandı**, **Dağıtıldı** veya **Süresi doldu** durumundaki) bir ürünün içeriğini ve meta verisini yenilemek için **Hedefteki nesne** grubundaki **Yeniden gönder**'i kullanın. Örneğin içerik paylaşımındaki dosyalar silindiyse ya da ürünün özel ayarlarını değiştirdiyseniz. Zamanlanmış plan değişmez.

SCCM ve Intune'da **Yeniden gönder** (üzerine yaz) penceresi de **Dağıtım eylemi** seçimini gösterir: ürünün eylemi Kaldır ise ve hedefte kurma dağıtımı varsa, mevcut dağıtımı kaldırıp yenisini göndermek ya da o hedefi atlamak için aynı açık soru sorulur. Mevcut dağıtımlara / atamalara ne olacağını ürünün **Varolan dağıtımları koru** / **Varolan atamaları koru** ayarı belirler: açıkken dokunulmaz ve hedeflere dağıtım eklenmez; kapalıyken hepsi kaldırılır, otomatik dağıtım / atama açık ve hedef varsa uygulama yalnız hedeflere yeniden dağıtılır, yoksa dağıtımsız kalır. Eski bir sürüm nesnesi seçildiyse güncel katalog sürümünün gönderileceği uyarılır.

**Yeniden gönder** penceresinde **hedef koleksiyon / grup seçici yoktur**: bu pencerede dağıtım adımı kesin değildir (kanala ve otomatik dağıtım ayarına bağlıdır), bu yüzden burada seçilen bir hedef etkisiz kalabilirdi. Ürünü başka koleksiyon / gruplara hedeflemek için **Şimdi yayınla ve dağıt** (ya da yeniden yayınlamadan **Kaldırma dağıtımı gönder** / **Kurma dağıtımına geri dön**) penceresindeki hedef seçiciyi kullanın. API ile yeniden gönderime hedef listesi verilirse istek **Dağıt** işaretli değilse reddedilir.

## Kanal kilitliyken

Bir kanalda yayın sürerken o kanalda yeni yayın başlatılamaz: menüde yayın işlemleri yerine "Bu kanalda yayın sürüyor" yazar. Bu sırada bir işlem denerseniz "Kanal kilitli: yayın sürüyor. İşlem bitince yeniden deneyin." iletisi görünür. Diğer kanallarda yayın yapmaya devam edebilirsiniz.

## Yayın başarısız olursa

* Satırın durumu **Başarısız** olur; imleci durumun üzerine getirince son ileti görünür.
* Ürün ayrıntısındaki **Yayın geçmişi** ve **Kayıtlar › Yayın** sekmesi hangi adımda ve neden başarısız olduğunu gösterir.
* Sık nedenler: hedef sisteme bağlantı yok, kurulum dosyası indirilemedi (proxy, SSL, üretici adresi), indirme süre sınırı aşıldı, içerik paylaşımına yazılamadı, WSUS imza sertifikası yok, CAB boyutu sınırı aşıldı. Ayrıntı: [Sorun giderme](../sorun-giderme/README.md).

Sorunu giderdikten sonra ürünü yeniden **Şimdi yayınla** ile gönderebilirsiniz.

## Pasif özel uygulamalar

Pasif bir özel uygulama yayınlanamaz: "Özel uygulama pasif; plana eklemek veya yayınlamak için önce etkinleştirin." Önce satır menüsünden **Etkinleştir**'e tıklayın.
