# Halkalı dağıtım

[English](../../docs-en/yazilim-yonetimi/halkalar.md)

**Yazılım Yönetimi › Halkalı dağıtım** sayfası, bir ürünün yeni sürümlerini tüm cihazlara aynı anda göndermek yerine önce küçük bir cihaz grubuna, ölçülen sonuca göre sonra sıradaki gruplara dağıtır. Her gruba **halka** denir. Bir halka ancak önceki halkanın sonucu geçiş şartlarını sağlayınca açılır; hata oranı eşiği aşarsa **devre kesici** dağıtımı durdurur ([Devre kesici ve durdurma](devre-kesici.md)).

Halkalı dağıtım, ürün bazında açılır. Halkaya alınmamış ürünlerin yayını değişmez.

Acil durdurma varsayılan olarak yalnız halkalı koşuları durdurur. Halkasız ürünlerin de durması için acil durdurma penceresinde **Tüm dağıtımlar** seçilir ya da tek bir ürün durdurulur; ayrıntılar ve tek tıkla çıkış için [Devre kesici ve durdurma › Acil durdurma](devre-kesici.md#acil-durdurma) bölümüne bakın.

## Kanal desteği

| Kanal | Halka hedefi | Ölçüm kaynağı | Durum |
|---|---|---|---|
| **Uygulamalar (SCCM)** | Cihaz koleksiyonu | SCCM dağıtım durumu | Kullanılabilir (Advanced, Enterprise, Demo lisansı) |
| **Intune** (Uygulamalar ve Güncellemeler) | Entra ID grubu (dahil ve hariç) ve atama filtresi | Intune cihaz ve uygulama kurulum raporu | Kullanılabilir (Enterprise, Demo lisansı) |
| **Güncellemeler (WSUS)** | WSUS bilgisayar grubu | WSUS güncelleme durumu | Sonraki sürümde |
| **SCCM yazılım güncellemesi** | Cihaz koleksiyonu | SCCM güncelleme uyumluluğu | Sonraki sürümde |

WSUS kanalında halka seti tanımlanabilir; ürünler WSUS halkasına alınamaz.

## Sayfa

Sayfanın üstündeki kanal seçici yalnız lisansınızın kapsadığı ve görüntüleme iznine sahip olduğunuz kanalları gösterir. Altında **durdurma çubuğu** ve üç sekme bulunur:

| Sekme | Ne yapılır |
|---|---|
| **Halka setleri** | Halka setlerini oluşturma ve düzenleme: halkalar, hedefler, geçiş şartları, kurulum pencereleri, önizleme ve denetimler. **Pencereler** düğmesi adlandırılmış pencereleri yönetir. |
| **Ürün atamaları** | Ürünü bir halka setine alma ve çıkarma, teslim biçimi, ürüne özel ayarlar. |
| **Koşular** | Her sürümün halkalar boyunca ilerleyişi, kapı ve kesici tabloları, elle geçiş. |

Onay gerektiren geçişler ve sürdürme talepleri **Onay bekleyenler** sayfasında toplanır ([Onay akışı](../ayarlar/yonetim/onay-akisi.md)).

## Halka seti

Bir halka seti, bir kanalın halkalarını ve geçiş kurallarını tanımlar. Set kanal başınadır; bir set birden çok ürüne atanabilir.

* **Halka sayısı:** en az 3, en çok 8. Varsayılan şablon **Canary / Pilot / Prod** üç halkasıdır; **Şablondan oluştur** bu şablonu kaydeder, hedefleri sonra seçersiniz. **Halka ekle** son halkadan (Prod) önce yeni halka ekler.
* **Hedef:** her halkada en az bir dahil edilen hedef (koleksiyon, Entra grubu, bilgisayar grubu) bulunmalıdır; hedefsiz halkası olan set bir ürüne atanamaz. İlk halka tüm cihazları kapsayamaz; 5 cihazdan azsa önizleme uyarır ama kayıt engellenmez. Tüm cihazlara yakın hedefler yalnız son halkada kullanılabilir: adı ya da yerleşik kimliği "tüm cihazlar" olan hedef (ör. SCCM "All Systems", Intune "Tüm cihazlar") son halka dışında kaydedilemez ve önizlemede **hata** olarak görünür; yalnız büyüklüğüyle (SCCM'de filonun yarısı ya da daha fazlası) geniş sayılan hedef kaydı engellemez, önizlemede **uyarı** olarak görünür.
* **Devre kesici:** her halkada hata oranı, hatalı cihaz sayısı ve geri dönmeyen cihaz ölçütleri onay kutusuyla ayrı ayrı açılıp kapatılır (varsayılan üçü açık); hata oranı için **Sabit oran** ya da **Cihaz sayısına göre otomatik tolerans** kipi seçilir. Kart, önizlemedeki cihaz sayısıyla "Bu halkada kesici N. hatalı cihazda açılır" özetini gösterir. Ayrıntı: [Devre kesici ve durdurma](devre-kesici.md#devre-kesici).
* **İlerleme modu:** **Otomatik** (şartlar sağlanınca sonraki halka kendiliğinden açılır), **Onaylı** (şartlar sağlanınca onay talebi açılır, onaylanınca sonraki halka açılır) ya da **Elle** (şartlar sağlanınca yönetici **Sonraki halkaya geç** der). Şablonda Canary ve Pilot otomatik, Prod onaylıdır.
* **Halka açma penceresi:** setin hangi saatlerde yeni halka açabileceği. Varsayılan **Her zaman**. SCCM bakım penceresiyle ilişkisi: [Bakım penceresi ve kurulum zamanı](bakim-penceresi-ve-kurulum-zamani.md).
* **Onaylayan rol** ve **bildirimler** (kapı geçti, onay bekliyor, devre kesici açıldı, en çok bekleme doldu; e-posta, Teams, uygulama içi).

Setin altındaki **Kontroller** paneli halka başına cihaz sayısını, halkalar arası çakışmayı, hiçbir halkada olmayan doğrudan dağıtım hedeflerini, geniş hedefleri, küçük filo uyarısını (100 cihazın altında Canary ve Pilot zayıftır), pilot halkaların filoyu temsil gücünü ve SCCM bakım penceresi notlarını gösterir. Cihaz sayıları, rapor yetkiniz varsa ilgili raporu açan bağlantılardır. Birden çok halkada olan cihaz yalnız en erken halkasında sayılır; hedeflemesi için bkz. [Halkalar arası çakışma ve otomatik hariç tutma](halka-cakismasi.md).

Kontroller panelinde ayrıca şu uyarılar çıkar (hiçbiri kaydı engellemez): **Bu halkada devre kesici kapalı** (üç kesici ölçütü de kapalı); başarı eşiği cihaz sayısı türünde ve halkada sayılan cihazın %5'inden küçük (ör. 500 cihazlı Pilot'ta "en az 1 başarılı cihaz" — en az 25 önerilir; geçiş şartı değişmez, halka kartında da gösterilir); filo 100 cihaz ya da daha büyükken **Raporlayan uygulanabilir cihaz** ya da cihaz sayısı türündeki başarı eşiği önerilen 5'in altında. Intune halkasının cihaz sayısı çalışma anındaki kuralla hesaplanır: dahil grupların üyeleri, eksi hariç grupların üyeleri; sonra **dahil** atama filtresiyle eşleşmeyen ve **hariç** filtreyle eşleşen cihazlar düşülür. Hedef satırında grubun kendi üye sayısı görünür; "ilk halka 5 cihazdan az", küçük filo, çakışma ve temsil gücü filtreli halka sayısıyla değerlendirilir. Bir filtrenin üyeliği okunamazsa o filtre sayıya uygulanmaz.

Sayıların kaynağı: SCCM'de koleksiyonun güncel üyeleri (`v_FullCollectionMembership`, cihaz kimliği ResourceID; koleksiyon seçicideki üye sayısı ile aynı veri), WSUS'ta bilgisayar grubu üyeleri (SUSDB, bilgisayar kimliği), Intune'da Entra grubu üyelerinin yönetilen cihazları (Entra cihaz kimliği ya da birincil kullanıcı ile eşlenir; boş ya da sıfır kimlik eşleme anahtarı sayılmaz). Aynı cihaz iki hedefte de varsa "benzersiz" sayıda bir kez sayılır. Üyelik satırları okunup cihaz kimliği çözülemezse sayı yerine **Okunamadı** gösterilir. Seçicideki üye sayısı SCCM'in koleksiyon üye sayısıdır; önizleme bilinmeyen bilgisayar kayıtlarını ("x64 Unknown Computer" gibi, cihaz değil) saymaz. Bunun dışında fark varsa koleksiyon değerlendirmesi yeni değişmiş olabilir (önizleme üyeliği 2 dakika önbellekte tutar); **Önizle** ile yenileyin.

### Geçiş şartları ve varsayılanlar

Sonraki halkanın açılması için halkada şunların tümü sağlanmalıdır. Değerler halka başına değiştirilebilir; alt sınırların altına inilemez.

| Şart | Varsayılan | Alt sınır |
|---|---|---|
| **Başarı oranı** (başarılı / hesaptaki uygulanabilir hedef) | Tüm halkalarda en az %90 | %80 (altı kaydedilmez; %80 – %90 arası kaydedilir ama uyarı çıkar) |
| **Raporlama kapsamı** | En az %80 | %80 |
| **Raporlayan uygulanabilir cihaz** | En az 5 | 1 |
| **Veri yaşı** | SCCM en çok 30 dk, Intune en çok 120 dk, WSUS en çok 24 sa | Kanalın varsayılanı |
| **En az bekleme** | SCCM 24 sa, Intune ve WSUS 48 sa | 1 saat; en çok 28 gün |
| **Devre kesici açılmamış** (halka durdurulmamış) | — | — |

Başarı eşiği yüzde ya da başarılı cihaz sayısı olarak verilebilir. Yüzde %90'ın altındaysa halka kartı ve **Kontroller** paneli uyarı gösterir; mevcut setlerdeki değerler kendiliğinden değişmez. Hesap dışı bırakılan cihazlar (görülmeyen ya da el ile çıkarılan) başarı ve raporlama paydasında sayılmaz; ayrıntı ve %30 onay tavanı: [Hesap dışı cihazlar](../ayarlar/dagitim-ayarlari/halkali-yayin.md#hesap-dışı-cihazlar). Şartlar sağlanmazsa halka **en çok bekleme** süresi dolana kadar bekler (SCCM 7, Intune 14, WSUS 28 gün); süre dolunca halka **Beklemede** kalır ve bildirim gider.

Cihaz sayısı olarak verilen eşikler (**Başarılı cihaz sayısı** ve **Raporlayan uygulanabilir cihaz**) halkanın **uygulanabilir** hedef cihaz sayısını (hedeflenen − uygulanamaz) aşamaz: etkin eşik, ayarlanan eşik ile uygulanabilir cihaz sayısından küçük olandır (ör. 1 cihazlı halkada "en az 5" yazılı olsa da 1 ile; **Yalnız güncelle** halkasında 20 cihazdan yalnız 3'ünde ürün kuruluysa 3 ile değerlendirilir). Halkadaki hiçbir cihaza ürün uygulanamıyorsa (hepsi "uygulanamaz" ya da halka boş) başarı, raporlama ve cihaz sayısı şartları aranmaz: veri taze ve devre kesici açılmamışsa halka **en az bekleme** dolunca "uygulanabilir cihaz yok" notuyla geçer (kapı tablosunda not; karar kaydında neden ve olay 2521'de: halkada cihaz varsa "uygulanabilir cihaz yok", halkada hiç cihaz hedeflenmediyse "halkada cihaz yok"). Onaylı ve elle halkada yine onay ya da tetik gerekir.

Oranlar yuvarlanmadan karşılaştırılır: %94,99 başarı %95 şartını sağlamaz (ekranda bir ondalıkla %95,0 görünse de); %79,95 kapsam %80'i sağlamaz.

Veri yoksa kapı geçilmez: ölçüm alınamayan halka "şartı sağladı" sayılmaz. Kanal verisi okunamasa da en çok bekleme denetlenir: süre dolunca halka **Beklemede** olur, bildirim gider ve olay 4520 nedeni "halkanın sonucu kanaldan okunamadı" diye yazar; veri yeniden okununca şartlar sağlanırsa halka geçer.

Halkanın ölçümü, hedefleme anındaki **üyelik görüntüsünü** payda alır (koleksiyon / grup üyeleri). Üyelik okunamazsa (SCCM veritabanı ya da Entra okunamadı) halka ölçüme geçmez, **Hedeflendi** kalır ve kapı tablosu **Veri yok** gösterir; görüntü her turda yeniden denenir, okununca ölçüm başlar. Böylece ilk okumada durum bildiren birkaç cihaz paydayı dondurmaz. En çok bekleme bu sürede dolarsa halka **Beklemede** olur (olay 4520: "halka üyeliği okunamadı"). Bir cihaz yalnız en erken halkasında sayılır: önceki halkanın görüntüsünde (satırında) olan cihaz o halkada kalır; önceki halkanın görüntüsünden **sonra** o halkanın koleksiyonuna da eklenen cihaz bu halkada sayılır (SCCM'de sonucu önceki halkanın dağıtımından okunur).

Sonraki halkanın gönderimi başarısız olursa (kanal hatası; çok koleksiyonlu SCCM halkasında koleksiyonlardan birine gönderim yapılamadıysa) halka ölçüme geçmez ve **Hedeflendi** kalır; halka ilerletme turu önce kanalda var olan dağıtımları okur, eksik koleksiyona (Intune'da atamaya) yeniden gönderir. Yeniden gönderim bir takvime göre yapılır: 5 dakika, 15 dakika, 1 saat, 4 saat ve 12 saat sonra birer kez. Takvim, en son "yeniden başlatma" anından sayılır: halkanın açılışı, acil durdurmanın (ya da koşunun durdurmasının) sürdürüldüğü an, aynı sürümün yeniden yayınlandığı an ya da bir koleksiyonun "atlandı" işaretinin kalktığı an (hangisi en geçse). Sürdürme anı o turda okunamazsa (veritabanı geçici hatası) deneme hakkı bitti sayılmaz; sonraki tur yeniden değerlendirir. Halka açıldıktan sonra yapılan gönderimin (takvimli deneme, işaret kalkınca gönderim, yeniden yayından sonra turun gönderimi) son tarihi geçmişte kalmaz: halkanın ilk son tarihi ile "şimdi + halkanın son tarih ofseti" (kurulum penceresine hizalı) arasından geç olanıdır; koleksiyonun cihazları dağıtımı ilk kez aldığı için kullanıcıya tanınan süre yeniden işler. Aynı kural yayının kendi gönderiminde de geçerlidir: aynı sürümün yeniden yayınında eksik koleksiyona (Intune'da atanmamış gruba) açılan yeni dağıtım ve askıdaki eski dağıtımın yerine açılan yeni dağıtım. Zaten dağıtımı olan koleksiyonun (atanmış grubun) son tarihi ise değişmez: **Tekrar gönder (üzerine yaz)** halkalı üründe mevcut dağıtımlara dokunmaz; Intune'da turun eksik gruba gönderimi de atanmış grubun son tarihine dokunmaz. Korunacak son tarih yoksa yeni dağıtımın kuralı uygulanır: SCCM'de kullanılabilir dağıtım zorunluya geçiyorsa ya da zorunlu dağıtımın son tarihi yoksa; Intune'da atamanın amacı değişiyorsa. Intune'da son tarihi olmayan zorunlu atama olduğu gibi kalır (Intune bu atamayı en kısa sürede kurar). Pencerede tek seferlik son tarih seçildiyse o yazılır. Bu andan 24 saat sonra gönderim hâlâ tamamlanmadıysa deneme hakkı biter: halka hemen **Beklemede** olur (rozet "Gönderim tamamlanamadı · deneme hakkı bitti"; karar kaydında kural "Halkaya gönderim deneme hakkı içinde tamamlanamadı"), yeniden denenmez ve bir kez olay yazılır (SCCM: 5201 "halkanın bu koleksiyona gönderimi deneme sınırına kadar tamamlanamadı", Intune: 4526). Halka kendiliğinden geçmez; gönderim tamamlanmadıkça ölçülmez. 24 saat içinde başka bir nedenle Beklemede olan halka (ör. en çok bekleme doldu) takvime göre denenmeye devam eder. İş biletinde halka başına bir not görünür, arayüz dilinde: gönderim bu turda tamamlanamadı, sonraki deneme takvimde, deneme hakkı bitti ya da Intune hedefi yazılamıyor.

**Deneme hakkı bitince yapılacak:** gönderimi engelleyen nedeni (koleksiyon, SCCM hesabının yetkisi, Intune grubu ya da atama filtresi) giderin, sonra **aynı sürümü yeniden yayınlayın** (**Yayınla** ya da **Dağıt**). Aynı sürüm yeni koşu açmaz, koşu sürer; yayın açık halkalara (Beklemede olan dahil) gönderir ve takvim yeniden başlar. Gönderim tamamlanınca halka **Ölçülüyor**'a döner ve şartlar sağlanınca geçer. Zamanlanmış yayın, CVE otomatik yayın ve halka ilerletme turunun kendi gönderimi takvimi yeniden başlatmaz. Halka setinde yapılan değişiklik açık koşuyu etkilemez (koşu açıldığı andaki kopyayla sürer); bu yüzden Intune'da birden çok atama filtresi olan halka bu koşuda yeniden gönderilmez, filtre düzeltmesi yeni koşulardan itibaren geçerlidir. Elle ilerletme bu durumda "deneme hakkı bitti; düzeltin ve aynı sürümü yeniden yayınlayın" iletisiyle reddedilir.

SCCM'de halkanın bir koleksiyonunda aynı uygulamanın **kaldırma** dağıtımı varsa halka açılırken o dağıtım kaldırılır ve kurma dağıtımı gönderilir (**Kayıtlar**'da 1203); koleksiyon diğerleri gibi ölçülür. Intune'da halkanın dahil grubunda aynı uygulamanın kaldırma ataması varsa kurma atamasıyla değiştirilir (1203). Aşağıdaki "atlandı" kuralı, bu sürümden önce açılmış koşularda kaldırma dağıtımı yüzünden atlanmış koleksiyonlar içindir. Böyle bir koleksiyon "gönderildi · atlandı" sayılır: yeniden gönderilmez ve halka kalan koleksiyonlarla ölçülür. Yalnız atlanan koleksiyonda olan cihazlar hedeflenmemiş sayılır; halkanın paydasına (kapı, devre kesici, karar kaydı ve ekrandaki sayılar) girmez. Gönderilen bir koleksiyonda da bulunan cihaz paydada kalır. Halkanın üyesi olan bütün koleksiyonları atlandıysa (ör. koleksiyonlardan biri boş, diğeri atlandı) halka ölçülmez ve "halkada cihaz yok" diye geçmez; iş biletinde "koleksiyonlarda kaldırma dağıtımı var" notu görünür, elle ilerletme aynı nedenle reddedilir ve en çok bekleme dolunca halka **Beklemede** olur (olay 4520: "koleksiyonlarda kaldırma dağıtımı var, gönderilmedi; koleksiyondaki kaldırma dağıtımını kaldırın"). Yapılacak: ürünü **Şimdi yayınla** ile **Kur** olarak gönderin (kaldırma dağıtımı değiştirilir; tur kurma dağıtımını bulur ve işaret kalkar), koleksiyondaki kaldırma dağıtımını kaldırın ya da halka hedefini değiştirin (hedef değişikliği yeni koşulardan itibaren geçerlidir). Hiçbir koleksiyonun üyesi yoksa halka boş halka olarak değerlendirilir. Üyelik okunamazsa halka o turda ölçülmez.

İşaret kalıcı değildir; halka ilerletme turu her turda SCCM veritabanından yeniden okur (salt okuma):

* Kurma dağıtımını açtıysanız (ör. **Şimdi yayınla** penceresinde gönderim kaldırma dağıtımını değiştirdi), tur kurma dağıtımını bulur ve kimliğini kaydeder. İşaret kalkar, koleksiyonun cihazları paydaya döner ve sonuçları ölçülür. Halkanın gönderimi eksik başka bir koleksiyonu varsa onun yeniden deneme takvimi bu andan baştan işler.
* Kaldırma dağıtımını SCCM'de sildiyseniz ve kurma dağıtımı da yoksa işaret kalkar. Koleksiyon yeniden gönderilecekler arasına girer. İşaretin kalktığı an bir yeniden başlatma anıdır: yeniden deneme takvimi baştan işler (ilk deneme 5 dakika sonra) ve halka aynı turda "deneme hakkı bitti"ye düşmez; yeniden yayın gerekmez.
* Kaldırma dağıtımı sürüyorsa işaret kalır; olay 3206 yeniden yazılmaz.
* SCCM veritabanı okunamazsa hiçbir şey değişmez. Halkanın üyeliği okunamadığında da işaret o turda kalkmaz; sonraki tur yeniden dener.

## Koşular ve sürüm akışı

Bir **koşu**, bir ürünün bir sürümünün halka seti boyunca yolculuğudur. Halka durumları: **Bekliyor**, **Hedeflendi**, **Ölçülüyor**, **Geçti**, **Durduruldu**, **Beklemede**, **Yerini aldı**.

* Yeni sürüm gelince halka k, halka k−1'de geçiş şartlarını sağlamış **en yeni** sürümü alır.
* Ölçümü süren ara halka yeni sürümü bekletir; mevcut sürüm geçince ya da durunca bekleyenlerin en yenisini alır, aradaki sürümler atlanır.
* Son halka doğrulanmış yeni sürümü hemen alır; önceki sürümün son halka koşusu **Yerini aldı** olarak kapanır.
* Devre kesici yalnız ilgili sürümün koşusunu durdurur; önündeki doğrulanmış sürüm ilerlemeye devam eder.
* Ürün halkaya alındığında yayındaki sürüm için yeni koşu açılmaz; halka bir sonraki sürümle ya da **Dağıt** ile başlar (bkz. [Koşu ne zaman başlar](#koşu-ne-zaman-başlar)).
* Halkalı üründe yeni sürüm, özelleştirme değişikliği, algılama ya da betik değişikliği, yeniden imzalama ve yeniden yayın aynı şekilde halkadan geçer.
* **İlk halkada ikinci onay** (yalnız **Onay ilkesi › Etki eşiği aşılınca onay iste** açıkken; varsayılan kapalıdır ve kapalıyken eşik aşımı yalnız bilgi olayı yazar, ilk halka bekletilmez, gönderim ve geçiş otomatik sürer — [Onay akışı](../ayarlar/yonetim/onay-akisi.md#etki-eşiği-aşılınca-onay)): ilk halkanın gönderimi etki eşiğini aşarsa (ya da etki hesaplanamazsa) hiçbir şey gönderilmez; halka **Beklemede** kalır, zaman çizelgesinde **Onay bekliyor** rozeti ve halka ayrıntısında **Gönderim onay bekliyor** ile **Bekleyen onaylar** bağlantısı görünür. Bu sürede ölçüm yapılmaz, bekleme süresi başlamaz. Rozet talebin o anki durumunu gösterir: **Onay bekliyor**, **Onaylandı · gönderiliyor**, **Onay reddedildi**, **Onay süresi doldu**, **Onay geri çekildi**; **Bekleyen onaylar** bağlantısı talebi seçili açar. İstek onaylanınca halka ilerletme turu (birkaç dakika içinde) onaylanan planla gönderir; halka **Hedeflendi** olur ve bekleme gönderim anından sayılır (yayın / **Dağıt** beklenmez). Onay ilkesinde etki onayı kapatılırsa bekleyen talep hemen geri çekilir ve tur halkayı onaysız gönderir. İstek reddedilirse halka **Onay reddedildi** ile bekler; talep kendiliğinden yeniden açılmaz — **Yeniden onay iste** (koşu ayrıntısı) ya da yeni sürüm gerekir. Süresi dolan ya da geri çekilen istekte de **Yeniden onay iste** görünür. Yeni sürüm ilk halkayı alınca koşu **Yerini aldı** olur ve bekleyen talebi geri çekilir. Sonraki halkalarda aynı durumda halka açılmaz (**Bekliyor** kalır) ama zaman çizelgesi, halka ayrıntısı ve ürün paneli ilerleme kipi **Otomatik** olsa da talebin durumunu (**Onay bekliyor** …) ve Onaylar bağlantısını gösterir; Onaylar sayfasındaki talep koşuyu ve halkayı (ör. "Pilot") taşır. Aynı metin ve bağlantı Yazılım sayfasında da görünür: ürün satırının halka hücresi ve ayrıntı çekmecesinin **Halkalar** bölümü, açılışı etki onayına düşen halkayı **Bekliyor** değil talebin durumuyla (**Onay bekliyor**, **Onay reddedildi** …) yazar; acil durdurma bekletmesi her ekranda **Acil durdurma** olarak görünür. Karar kaydında kural `impact-approval-pending` olarak görünür.
* **Koşu sürerken set değişirse:** koşu, açıldığı andaki halka tanımının kopyasıyla sürer — halkalar, sıraları ve adları, hedefleri (koleksiyon, dahil / hariç grup, filtre), ilerleme kipi, geçiş ve kesici eşikleri, halkanın dağıtım ayarları, hangi kurulum ve açma penceresinin kullanılacağı, onaylayan rol. Pencerenin kendisi kopyalanmaz: **Pencereler** ekranında bir pencerenin saatleri değiştirilirse açık koşular da o andan itibaren yeni saatleri kullanır. Setin düzenlenmesi (halka ekleme, silme, sıra değiştirme, hedef ya da eşik değişikliği) ve ürünün başka bir sete alınması yalnız **yeni sürümün koşusunu** etkiler. Örnekler: sırası öne alınan geniş halka, koşunun kendi sırasındaki önceki halkası geçmeden açılmaz; açık halkaya sonradan eklenen hedef bu koşuda gönderilmez; silinen halka koşuda kopyasıyla ölçülür ve geçer; sona eklenen halka açık koşuya girmez, koşu kendi son halkası geçince **Tamamlandı** olur. **Tamamlanmış** koşu da kopyasını kullanmaya devam eder: zamanlanmış kendini onarma ve doğrulanmış sürümün yayını, dağıtımı kanalda kalan tamamlanmış koşunun kopyasındaki hedeflere gider; sete eklenen hedef ürünü yeni sürümle alır; setten çıkarılan hedefe kendini onarma, yeni sürümün koşusu o halkayı alana kadar göndermeye devam eder (kanalda elle kaldırılan dağıtım bu sürede yeniden oluşabilir). Kayıt engellenmez; halka seti düzenleyicisinde "Bu set N koşuda kullanılıyor (açık + tamamlanmış); değişiklik yeni sürümden itibaren geçerli", ürün panelinde başka set seçilince "Bu ürünün N koşusu eski setle sürüyor (açık + tamamlanmış); yeni set yeni sürümden itibaren geçerli" yazar. N; etkin, durdurulmuş ve dağıtımı kanalda kalan tamamlanmış koşuların sayısıdır (yeni sürüm halkayı alıp eski sürümün dağıtımı kaldırılınca tamamlanmış koşu sayılmaz). Koşu ayrıntısındaki halka adları, sırası, ilerleme kipi, kapı ve devre kesici eşikleri koşunun kopyasındandır (ürünün güncel ayarı değil); ürün panelindeki "Halka x/y" sayısı koşunun halka sayısıdır. Bu özellikten önce açılmış koşu, halka ilerletme işinin ilk turunda (ya da ilk gönderiminde) kendi setinin o anki hâlinden kopyalanır — yalnız koşunun halkaları alınır; karar kaydında kural `ring-set-copy-backfill` görünür. O ana kadar setten silinmiş bir halkanın tanımı artık olmadığından bu halka işlenmez, iş biletinde `ring_missing_from_copy:<halka>` notu yazar; böyle bir koşuyu kapatmak için ürünü halkadan çıkarın ya da yeni sürümü bekleyin. Kopyası hiç alınamayan durdurulmuş eski koşu (ürün halkadan çıkarılmış ya da koşunun açıldığı set silinmiş) için bir kez `ring-set-copy-unavailable` kuralıyla karar kaydı yazılır ve iş biletinde `ring_set_copy_unavailable:<sürüm>` görünür; bu koşu tek başına artık tur bileti açtırmaz.
* Önceki sürümde gönderimi onaya düştüğü hâlde **Ölçülüyor** görünen ilk halka, halka ilerletme işinin bir sonraki turunda kanalda dağıtımı bulunmazsa ve bağlı onay isteği beklemedeyse **Beklemede** olur (etki onayı kapalıyken bu bekletme yapılmaz). Kanalda dağıtım bulunursa halka **Hedeflendi** olur ve ölçüm sürer.

### Koşular sekmesi

Soldaki liste ürünü, sürümü, durumu ve açılış zamanını gösterir. **Durum** süzgeci:

* **Açık koşular** (varsayılan): **Sürüyor** ve **Durduruldu** durumundaki koşular.
* **Geçmiş**: kapanmış koşular — **Tamamlandı**, **Yerini aldı**, **İptal edildi** (halkadan çıkarılan ürünün koşusu dahil). Kapanmış koşu silinmez; denetim ve geçmiş için burada kalır.
* **Tüm durumlar** ya da tek bir durum.

Her seçeneğin yanında koşu sayısı yazar. Seçim adres çubuğunda taşınır (`?tab=runs&status=history`); varsayılan süzgeçte `status` yazılmaz. Liste sekme açılırken ve sekmeye dönüldüğünde yeniden okunur; açık koşu gösteren süzgeçte 30 saniyede bir yenilenir (tarayıcı sekmesi arka plandayken yenilenmez). **Halkayı şimdi başlat** ya da bir yayın (pencere kapatılıp arka planda sürse de) bitince Koşular, Ürün atamaları ve Onaylar sayısı sayfa yenilenmeden güncellenir. Bağlantıyla açılan koşu (`?run=`) listede yoksa (ör. süzgeç dışında) doğrudan okunup ayrıntısı gösterilir.

Kapanmış koşunun ayrıntısında halkaların başında kapanış satırı yazar: neden · zaman · kapatan, ör. "Koşu iptal edildi — ürün halkadan çıkarıldı · 05.11.2026 14:10 · CONTOSO\ayse". Zamanlanmış turun kapattığı koşuda kapatan **Sistem** yazar. Kapanmış koşunun ölçülmemiş halkalarında "henüz açılmadı" iletisi gösterilmez.

Bir koşu seçildiğinde:

* **Halka zaman çizelgesi:** her halkanın durumu ve hedeflenme zamanı.
* **Seçili halkanın sayıları:** hedeflenen, raporlayan, başarılı, sürüyor, hatalı, uygulanamaz, doğrulanamadı, çevrimdışı ve geri dönmeyen cihaz sayıları ile başarı, raporlama kapsamı, hata ve geri dönmeyen oranları. Sayılar son ölçümün sonucudur; ölçümün zamanı ve yaşı halkanın başlığında yazar.
* **Sonraki halkaya geçiş şartı** tablosu: ölçüt, ölçülen değer, eşik ve sonuç (**Tamam**, **Bekleniyor**, **Veri yok**).
* **Devre kesici** tablosu: hata oranı, hatalı cihaz ve geri dönmeyen oranı; eşiğe ulaşmak kesiciyi açar. Oranların paydası halkanın uygulanabilir cihazıdır. Halkada kapalı ölçüt **Kapalı** görünür; otomatik tolerans kipinde hata satırı hatalı cihazı izinle karşılaştırır.
* Sunucunun kapı sonucu "yeniden deneme bekliyor" diyorsa (SCCM'de geçici hatalı cihaza yeniden kurulum bildirimi gönderildi ve sonucu bekleniyor) kapı tablosunda **Yeniden deneme bekliyor** satırı görünür; ölçütler tutsa da halka bu sürede geçmez, **Sonraki halkaya geç** de reddedilir.
* Geçmiş (Geçti) halkalarda cihaz sayısı eşikleri etkin değerle gösterilir: ayarlanan eşik ile halkanın uygulanabilir cihazından küçük olan (ör. 3 cihazlı halkada "en az 5" eşiği 3 diye).
* Koşu ya da halka **Durduruldu** iken ölçüm yapılmaz; kapı tablosunda tutmayan satırların sonucu **Bekleniyor** yerine **Durduruldu** yazar (veri yaşı bu sürede büyür).
* Kapı kararının karar numarası.

Halkanın cihaz sonuçları (cihaz listesi ve CSV) son ölçümden 180 gün sonra **Saklama temizliği** görevinde silinir; açık koşunun (sürüyor ya da durdurulmuş — sürdürme bekleyen koşu ölçülmez) ve izlenen gönderimin sonuçları koşu kapanana kadar silinmez. Paylaşılan cihazda Intune aynı cihaz için kullanıcı başına birden çok satır döndürürse cihazın en iyi durumu alınır (kurulu > sürüyor > hata > bilinmiyor > uygulanamaz; SCCM ile aynı); SCCM'de cihazın birden çok hata kaydı varsa en yeni dağıtımın kodu gösterilir.

**Sonraki halkaya geç** düğmesi yalnız ilerleme modu **Elle** ya da **Onaylı** olan ve şartları sağlanmış halkada, `rollout.advance` izni ve kanalın yazma iznine sahipseniz görünür. Düğme taze ölçümle şartları yeniden denetler ve bu ölçümü halkanın sayılarına yazar (ekrandaki sayılar kararınkilerle aynıdır); şartlar tutmuyorsa tutmayan ölçütler değerleri ve eşikleriyle listelenir. Taze ölçüm alınamazsa (kanal ya da halka üyeliği okunamadı) ya da halkanın gönderimi henüz tamamlanmadıysa "şartlar tutmuyor" değil, "Halkanın güncel ölçümü alınamadı" yazar (kod `measurement_failed`); birazdan yeniden deneyin. Onaylı halkada düğme bir onay talebi açar ve **Onay bekleyenler** bağlantısı gösterilir. Talebin sahibi her zaman Sistem'dir (düğmeye basan yalnız tetikleyen olarak kaydedilir); ayrıntı: [Onay akışı](../ayarlar/yonetim/onay-akisi.md). Halka ilerletme başarısız olursa bildirim iletiyi, kodu ve isteğin kimliğini birlikte gösterir (ör. "(kod: rollout_unavailable · kimlik: …)").

Halka ilerletme görevinin her turu **Kayıtlar › Yayın** sekmesinde bir halka turu bileti olarak görünebilir. Bilette halka setine atanmış ürünler yer alır: açık halkası olanlar ve son 14 gün içinde gönderimi yapılmış, beklenmeyen yayılım için izlenenler. Halkaya alınmamış ürünün gönderimi izlenmez ve bu yüzden tura girmez (yalnız askıya alınmış dağıtımının sürdürmesi gibi bir durdurma işi varsa girer); bir ürünün denetlenmesini istiyorsanız onu bir halka setine atayın. Bileti okumak için bkz. [Halka turu bileti nasıl okunur](../kayitlar/yayin-kayitlari.md#halka-turu-bileti-nasıl-okunur).

### Veri gecikmesi

Kanalların durum verisi anlık değildir:

* **Intune** kurulum raporu en sık 30 dakikada bir okunur.
* **SCCM** durumu, istemcilerin durum iletisi ve değerlendirme döngüsüne bağlıdır; dağıtımın etkisi cihazlarda hemen görünmez.
* Ölçüm işi 5 dakikada bir çalışır.

Bu yüzden her halkanın veri zamanı gösterilir ve veri yaşı eşiği aşılırsa kapı geçilmez. Durdurma sunucuda hemen uygulanır; cihazlara ulaşması gecikebilir (Intune'da en çok 8 saat).

## Ürünü halkaya alma

**Ürün atamaları** sekmesinde soldaki listeden ürünü seçin (Intune'da Uygulamalar ve Güncellemeler ayrı listelerdir).

1. **Halka seti** seçin. Her halkasında hedefi olmayan setler seçilemez.
2. **Teslim biçimi**ni seçin (yalnız Uygulamalar (SCCM)).
3. **Halkaya al**'a basın.

Yazılım sayfasındaki **Halkaya al** penceresi önce halka setini (SCCM'de teslim biçimini) sorar. Ürünün halkaya taşınacak **doğrudan hedefi** (halka dışında, ürüne doğrudan yapılmış SCCM dağıtımı / Intune ataması) yoksa ikinci adım açılmaz: ürün halkaya alınır, "Halkaya alındı: <ürün> — <set>" bildirimi görünür ve pencere kapanır. Doğrudan hedef varsa ikinci adımda her hedef için **Halkaya taşı** (halka seçilir), **Kapat** ya da **Dokunma** seçilip **Uygula** ile tek seferde uygulanır.

Ürünün yayın kipi halkaya alınırken değişiyorsa **Kipi değiştir ve halkaya al** düğmesi görünür ve bir onay penceresi değişikliklerin neler olduğunu listeler. Onaylayan kişi ve zaman kayda geçer.

| Kanal | Kipte değişen |
|---|---|
| SCCM | Uygulamanın üzerine yazma yerine **emekliye ayır + yeni** kullanılır; eski sürümün dağıtımları yeni sürüme kopyalanmaz; yeni sürüm yalnız halka hedeflerine dağıtılır. |
| Intune | Uygulamanın üzerine yazma yerine her sürüm ayrı uygulama olarak oluşturulur; sürümler bir arada yaşar. |
| Tüm kanallar | Saklanan sürüm sayısı **halka sayısı + 1** değerinin altındaysa bu değere yükselir. Halkada kullanılan sürüm, tüm halkalar geçene kadar silinmez. |

### Halkadan çıkarma

Sağdaki panelde **Halkadan çıkar**'a basıp kısa onay iletisini onaylayın. Ürün halkasız yayına döner ve:

* Ürünün **açık** halka koşusu (etkin ya da **durdurulmuş**) kapanır; Koşular sekmesinde durumu **İptal edildi — halkadan çıkarıldı** olur, açık halkaları **İptal edildi** görünür (geçmiş halkalar olduğu gibi kalır). Koşunun karar geçmişine "Koşu iptal edildi — halkadan çıkarıldı" satırı (girdilerde silinecek dağıtımlar), olay günlüğüne 2535 *Halka koşusu iptal edildi* olayı (silinecek dağıtım sayısıyla; Syslog / SIEM iletimi açıksa oraya da gider) ve denetim kaydına halka ataması değişikliği (iptal edilen koşu ve geri çekilen talep sayısıyla) yazılır.
* O koşuya bağlı **bekleyen** onay talepleri (ilk ve sonraki halkaların etki onayı, halka geçişi onayı, devre kesici sürdürme talebi) sistem tarafından geri çekilir; Onaylar sayfasında talep **İptal edildi** olur, neden "ürün halkadan çıkarıldı". Durdurulmuş koşunun **onaylanmış ama henüz uygulanmamış** sürdürme talebi de geri çekilir. Diğer karara bağlanmış talepler ve koşuya bağlı olmayan talepler (ör. halka dışı kural dışı gönderim) değişmez.
* Durdurulmuş koşunun devre kesici / beklenmeyen yayılım durdurması **İptal edildi** ile kapanır (durdurma çubuğunda kalmaz). Bu koşu için sürdürme talebi açılamaz; hiçbir sürdürme ya da çıkış — devre kesici sürdürmesi, acil durdurmadan çıkış, geri getirme yeniden denemesi — koşunun dağıtımlarını geri açmaz.
* **Durdurma kapsamındaki dağıtımlar silinmez, kapalı kalır.** Koşunun kapatılmış dağıtımları (SCCM'de devre dışı, Intune'da “hiçbir cihaza uymayan” filtreli) ve çıkarma anında etkin bir durdurmanın — acil durdurma, koşunun devre kesicisi ya da beklenmeyen yayılım durdurması — kapatması gerekip henüz kapatamadığı dağıtımlar kapalı bırakılır. Ürün artık halkada olmadığı için bunlar hiçbir sürdürmede ve acil durdurmadan çıkışta açılmaz; gerekirse SCCM konsolundan ya da Intune'dan elle açılır ya da silinir. Uygulama ve görev dizileri değişmez. Eski yolla (filtre izni olmadan) kaldırılmış Intune ataması geri eklenmez. Durdurma çubuğunun askı satırında bu dağıtımlar "N halkadan çıkarıldı (dağıtımı kapalı kaldı)" diye görünür. Bu sürümden önce silinmek üzere bekleyen kayıtlar da silinmez, kapalı kalır.
* **Durdurma kapsamı dışındaki dağıtımlara dokunulmaz:** durdurulmamış (etkin) koşunun ve sürdürülmüş durdurmanın dağıtımları — SCCM / Intune / WSUS'ta — yerinde kalır; kaldırılmaları gerekiyorsa kanalın kendi ekranından yönetilir. Aynı dağıtımı başka bir açık halka koşusu kaydetmişse ya da başka bir etkin durdurma tutuyorsa o dağıtım da silinmez.
* **SCCM'de silme başarısız olursa** (SCCM'e ya da yardımcıya ulaşılamadı) dağıtım "silinecek" kalır ve halka ilerletme turu yeniden dener — her turda değil, artan aralıklarla: 5 dakika, 15 dakika, 1 saat, 4 saat ve 12 saat sonra (en çok 6 deneme; sonuncusu ilkinden yaklaşık 17 saat sonra). Dağıtım SCCM'de zaten yoksa (ör. elle silindi) hata sayılmaz, silindi sayılır. Son deneme de başarısız olursa bir daha denenmez ve olay günlüğüne bir kez 6525 *Halkadan çıkarılan ürünün dağıtımı silinmedi* yazılır (ürün, halka, koleksiyon, dağıtım kimliği; yapılacak: dağıtımı SCCM konsolunda elle silin). Kayıtlı dağıtım kimliği ya da uygulama kaydı olmayan dağıtım denenmeden aynı olayla bildirilir. **Intune'da** atama yalnız çıkarma anında kaldırılmaya çalışılır, sonradan yeniden denenmez (bu arada aynı gruba yeniden yapılmış bir atamayı silmemek için); kaldırılamazsa 6525 "halka grubunun atamasını Intune yönetim merkezinde denetleyip gerekirse kaldırın" der. Durdurma çubuğunun askı özetinde bu dağıtımlar "halkadan çıkarıldı (silindi ya da siliniyor)" diye, silinemeyenler "silinemedi" diye ayrı sayılır.
* Koşu Koşular sekmesinin varsayılan (**Açık koşular**) listesinden kalkar, **Geçmiş** süzgecinde kalır.
* Ürün **Halkalı ürünler** listesinden kalkar; panel **Halkasız** görünür ve Halka seti alanı boştur. Yeniden **Halkaya al** ile alınabilir (kip değişikliği onayı gerekiyorsa yeniden sorulur). Yeniden alınan ürünün mevcut sürümü **Halkayı şimdi başlat** ya da **Dağıt** ile yeni koşuda ilk halkadan başlar; yeni sürüm gelirse o sürümle başlar. Durdurma kapsamındaki eski dağıtımlar silindiği için yeni koşu halkalara olağan yoldan, kendi halka ayarlarıyla (amaç, son tarih, kullanıcı bildirimi, bakım penceresi, yeniden başlatma) yeni dağıtım açar; eski dağıtım eski ayarlarıyla açılmaz. Silme henüz tamamlanmadıysa aynı uygulamaya yapılan kurma gönderimi — yeni koşunun halka gönderimi, yayınla gelen ilk halka ya da halkasız **Dağıt** — önce bu dağıtımı silmeyi dener (hiç denenmemişse ya da son başarısız denemenin geri çekilme süresi dolduysa; deneme hakkını gönderim sıklığı tüketmez); silinirse koleksiyona yeni dağıtım açılır. Yine silinemezse koleksiyon SCCM'in kuralıyla "zaten dağıtılmış" sayılır ve yeni koşu bu (devre dışı) dağıtımı kaydedebilir; kaydettiyse Easy2Patch onu artık silmez (başka koşunun dağıtımıdır): bekleyen silme kapanır ve olay günlüğüne bir kez 6525 yazılır — dağıtımın SCCM'de etkin olduğunu denetleyin; devre dışıysa silip aynı sürümü yeniden yayınlayın. Halkadan çıkarılırken etkin kalan (durdurma kapsamı dışındaki) dağıtımlar aynı uygulama nesnesinde olduğundan yeni koşunun olur; eski sürüm temizliği bunları kaldırmaz. Yeni sürüm bir halkayı alınca o halkadaki bu dağıtımlar bir kez kaldırılır.

4.2.0.1366 ve öncesinde halkadan çıkarılmış, koşusu etkin kalmış ürünlerin koşuları, zamanlanmış halka ilerletme turunda (rollout-advance) aynı biçimde kendiliğinden iptal edilir; beklemek istemezseniz paneldeki **Halkadan çıkar** düğmesine yeniden basabilirsiniz (atama kapalı ama etkin koşusu kalmış üründe görünür).

### Hedeften kaldırma ve açık koşu

**Hedeften kaldır** (Uygulamalar listesi, bakım penceresi, ürün panelindeki eski sürüm kaldırma) açık bir halka koşusundaki ürünü hedeften silecekse onay penceresi uyarır: "Google Chrome 157.0.8103.79 'Prod' halkasında açık koşuda. Kaldırırsanız koşu iptal edilir; ürünün halka ataması korunur. Yeni sürüm yayınlanınca ürün yeniden halkaya girer; Plandan da çıkar seçilmezse sonraki plan koşusu aynı sürümü yeniden yayınlar ve ürün ilk halkadan yeniden başlar. Emin misiniz?" Birden çok ürün varsa ürün başına bir satır listelenir (aynı ürünün iki koşusu tek satırdır: "Ürün — halka: Pilot, Prod"). Koşular okunurken **Kaldır** düğmesi bekler.

* **Onaylarsanız** kaldırma başlar. Koşu, ürün hedeften **gerçekten kaldırıldıktan sonra** (ürünün kalemi "kaldırıldı" olunca) **İptal edildi — hedeften kaldırıldı** ile kapanır; bağlı bekleyen onaylar geri çekilir (neden: "ürün hedeften kaldırıldı, halka ataması korunuyor"), karar geçmişine ve olay günlüğüne 2535 *Halka koşusu iptal edildi* olayı yazılır.
* **Koşusu iptal edilenler:** hedeften kaldırılan ya da zaten hedefte olmayan (kalem "Hedefte bulunamadı.") ürünün koşusu iptal edilir — uygulama hedefte yoksa koşusu da anlamsızdır, hayalet koşu kalmaz.
* **Koşusu iptal edilmeyenler:** görev dizisinde kullanıldığı için korunan, kaldırılamayan (hata) ya da meşgul olduğu için atlanan ürünün koşusu sürer; ürün hedefte kaldığı için koşusu da açık kalır. **Nesne bazlı:** bakım penceresinden / sürüm satırından aynı ürünün birden çok nesnesi seçildiyse (biri silinir, biri görev dizisi yüzünden korunur) iptal yalnız **silinen nesnenin** koşusuna uygulanır; korunan nesnenin koşusu açık kalır. Silme tek çağrıyla yapılır; SCCM yardımcısı hangi uygulamaları gerçekten sildiğini bildirir ve iptal yalnız bu nesnelere uygulanır (ürün düzeyindeki kaldırmada da kısmi sonuçta böyle). Yardımcı silinen nesneleri bildirmezse (eski yardımcı) seçili nesnelerin / ürünün tümü kaldırılmış sayılır. **Kısmen kaldırma:** bazı uygulamalar silinip bazıları silinemediyse kalem "başarısız" kalır ama "Kısmen kaldırıldı" işaretini taşır; silinen nesnenin koşusu iptal edilir, silinemeyenin edilmez. Hedefte zaten bulunmayan ürün "Atlandı: uygulama hedefte zaten yok" olarak görünür ve koşusu iptal edilir.
* **Kaldırma yarıda kesilirse:** kaldırma kısmen yapıldıktan sonra beklenmedik bir hata oluşursa (ör. SCCM bağlantısı koptu) o ana kadar hedeften gerçekten kaldırılan ürünlerin onaylı koşuları yine iptal edilir; hata alan ürünün koşusu sürer.
* **İptal edilemezse:** koşu aynı anda başka bir işlem tarafından değiştirilmişse bir kez yeniden denenir; yine olmazsa (ya da iptal sırasında hata olursa) kaldırma sonucu değişmez, **4532 *Halka koşusu iptal edilemedi*** olayı yazılır ve koşu açık kalır. Ürünün halka ataması açık olduğundan otomatik süpürme bu koşuyu görmez: ürünü **Halkalı dağıtım** sayfasından halkadan çıkarıp yeniden halkaya alın (açık koşu iptal edilir).
* **Vazgeçerseniz** hiçbir şey silinmez, koşu sürer.
* Ürünün **halka ataması korunur**. Halkadan tümüyle çıkarmak için ürünün **Halkadan çıkar** işlemini kullanın.
* Yalnız **dağıtımı sil** işlemi uygulamayı hedefte bıraktığı için koşuyu iptal etmez. **Süresini doldur** da koşuya dokunmaz.
* **Sunucu da korur:** istek, penceredeki listeye bağlı onay taşır (görülen koşu kimlikleri). Sunucuda onaylanmamış bir açık koşu varsa (liste arada değiştiyse de) kaldırma başlamaz; hata 409 `open_rollout_runs` ve güncel liste döner, pencere listeyi yeniden okur. Açık koşular okunamazsa hata 503 `open_runs_unverified` döner ve kaldırma başlamaz.
* **Özel uygulama silme aynı kuralı izler:** açık halka koşusundaki bir özel uygulamayı **Sil** derseniz silme penceresi aynı listeyi gösterir ("... Silerseniz koşu iptal edilir ve ürünün halka ataması kapatılır; uygulama Easy2Patch'ten tamamen silinir. Emin misiniz?"; [Özel uygulamalar](ozel-uygulamalar.md)). Hedeften kaldırmadan farkı: uygulama Easy2Patch'ten tamamen kalktığı için ürünün halka ataması **korunmaz**, kapatılır ve koşular "İptal edildi — halkadan çıkarıldı" kapanır.
* **Servis hesapları (otomasyon):** Servis rolü `sw.*.write` izniyle çalışır. Açık koşusu olan ürünün kaldırma isteği onay kimliklerini taşımıyorsa 409 alır; otomasyon önce `POST software/{kanal}/remove/open-runs` (ya da `targets/open-runs`) ile listeyi okuyup `ConfirmedRunIds` ile yeniden göndermelidir. Koşuyu iptal etmek ayrıca `rollout.manage` gerektirmez.

### Teslim biçimi (SCCM)

Uygulamalar (SCCM) kanalında halka iki biçimde gidebilir:

| Biçim | Anlamı |
|---|---|
| **Yalnız güncelle** (varsayılan) | Ürünün eski sürümü kurulu cihazlarda uygulanır; diğer cihazlar "uygulanamaz" görünür. |
| **Uygulama ve güncelle** | Ürün kurulu olmayan cihaza da kurulur. Halkalı üründe Uygulama seçeneği yeni sürümü halka seti tamamlanınca alır. |

**Yalnız güncelle** seçeneği şu durumlarda açılamaz; neden seçicinin altında yazar:

* katalog ürünü güncelleme olarak sunmuyorsa,
* katalog şablonu **4.1.0** sürümünden eskiyse,
* katalog betiği okunamıyor ya da tanınmıyorsa,
* özel uygulamanın şablonu desteklemiyorsa.

Bir görev dizisinde kullanılan üründe **Uygulama** seçeneği kapatılamaz; Güncelleme eklenebilir. Görev dizilerine hiçbir zaman dokunulmaz.

### Ürüne özel ayarlar

Atanmış ürün için seçili halkanın ayarları bir tabloda listelenir: **Ayar**, **Genel** (halkanın değeri), **Bu ürün** (girdiğiniz değer) ve **Etkin** değer ile kaynağı (**Genel** ya da **Bu ürün**). Alan boşken ürün halkanın değerini kullanır.

Ürüne özel değer halkanınkinden **yalnız sıkı** olabilir: daha uzun bekleme, daha yüksek başarı ve kapsam eşiği, daha çok raporlayan cihaz, daha kısa veri yaşı, daha düşük kesici eşikleri. Gevşek değer kaydedilemez; kayıtlı bir değer halka sonradan değişince gevşek kalırsa uygulanmaz ve tablonun üstünde uyarı çıkar. Ürün için ayrıca bir **kurulum penceresi** seçilebilir. Hedef ürün bazında değişmez; farklı hedef için farklı halka seti kullanılır.

Başarı eşiği, girildiği türle (yüzde ya da cihaz sayısı) saklanır: halkanın türü sonradan değişirse (ör. %97 girilmişken halka "cihaz sayısı" türüne alınırsa) ürüne özel değer uygulanmaz ve aynı uyarıyla listelenir; yeniden girmeniz gerekir. Bu satır **Bu ürün** sütununda girildiği birimle "Uygulanmıyor" diye gösterilir; gevşek sayılmaz ve diğer ürün ayarlarının kaydını engellemez (**Genel ayarı kullan** ile kaldırılır). Bu özellikten önce kaydedilmiş, türü yazılmamış değer halkanın bugünkü türüyle okunur; cihaz sayısı türündeki halkada ondalıklı değer uygulanmaz. Ürüne özel kesici hata oranı da halka gibi %1 – %10 aralığında olmalıdır. Halkada kapalı bir kesici ölçütünün ürüne özel değeri girilemez ve uygulanmaz (ürün katmanı kapalı ölçütü açamaz).

## Koşu ne zaman başlar

Ürünü bir halka setine atamak koşu açmaz. Koşu, o ürün için bir yayın ya da dağıtım çalıştığında açılır:

| Ne olur | Koşu |
|---|---|
| Katalog eşitlemesinden sonra ürünün **yeni sürümü** yayınlanır (zamanlanmış plan ya da elle) | Yeni sürüm için açılır; ilk halka **Hedeflendi** olur. |
| Kullanıcı **Halkayı şimdi başlat**, **Şimdi yayınla ve dağıt** ya da **Dağıt** çalıştırır | Mevcut sürümün koşusu yoksa açılır; yalnız ilk halka hedeflenir. |
| Zamanlanmış plan, hedefte zaten yayınlı aynı sürümü yeniden görür | Koşu açılmaz. Halkaya alınmadan önce yayınlanmış sürüm halka hedeflerine gönderilmez. |
| **Acil durdurma** sürerken yeni sürüm yayınlanır | Koşu açılır ama ilk halka **Beklemede · acil durdurma** kalır: gönderim yok, hedeflenme zamanı ve en az bekleme başlamaz, önceki sürümün koşusu kapatılmaz. Acil durdurmadan çıkılınca (**Evet** ya da **Hayır**) ilk halka sonraki halka ilerletme turunda (5 dakika içinde) normal kurallarla — halka açma penceresi, onay, etki koruması — kendiliğinden hedeflenir; bekleme o andan sayılır ve önceki sürümün koşusu (ilk halkayı geçmemişse) o anda **Yerini aldı** olur. |

Bir ürünün bir sürümü için tek koşu vardır: aynı sürümde başlatma yeniden yapılırsa ikinci koşu açılmaz. Durdurulmuş koşu açık sayılır (sürdürme talebiyle devam eder). Koşusu **Tamamlandı** ya da **Yerini aldı** olan sürüm için yeni koşu açılmaz; halka bir sonraki sürümle başlar. Koşusu ürün halkadan çıkarıldığı için **İptal edildi** olan sürüm, ürün yeniden halkaya alındıktan sonra **Halkayı şimdi başlat**, **Dağıt** ya da yeni sürüm yayınıyla yeni koşuda ilk halkadan başlar; zamanlanmış plan aynı sürümü yeniden gördüğünde koşu açmaz (halkaya yeni alınan ürünle aynı). **Hedeften kaldır** ile iptal edilen sürümde ise uygulama hedefte olmadığından, ürün planda kaldıysa sonraki plan koşusu aynı sürümü hedefte yeniden oluşturur ve yeni koşu ilk halkadan açılır.

Katalogda yeni bir sürüm olsa da yayınlanmadıysa koşu açılmaz; Yazılım sayfasında halkalı ürünün **Halka** hücresi "Yeni sürüm X yayınlanmadı — halkaya girmesi için yayınlayın" der (açık koşu o sürümden eskiyse ya da ürünün açık koşusu yoksa; koşu durdurulmuşsa yazmaz — önce sürdürülür). Sürüm yayınlanınca koşu o sürüm için açılır.

### Bekleme nedeni nerede görünür

Koşu **Beklemede** iken neden Yazılım sayfasında da görünür: **Halkalı dağıtım** şeridindeki koşu çipi durumu (**İlerliyor**, **Beklemede**, **Durduruldu**) ve ilk nedeni yazar (ör. "Beklemede · başarı oranı %88,9 < %90"); tam cümle çipin ipucunda (fare ya da klavye odağı) görünür ve ekran okuyucuya okunur; uzun ürün adı çipte kısaltılır, ipucunda tam yazar. Ürün satırının **Halka** hücresi ve ayrıntı çekmecesinin **Halkalar** bölümü aynı nedeni (kapıda tutmayan eşikler ve **en çok bekleme süresi doldu** işareti; kanaldan veri alınamıyorsa yalnız veri nedeni) yazar; tam cümle orada da ipucunda görünür. Metinler iş biletindeki halka turu satırıyla aynıdır; yüzdeler kesilerek gösterilir (88,96 → 88,9). Bekleyen halka ilerlemesi için **Halkalı dağıtım › Koşular**'dan karar verilir.

### Ürün atamaları sekmesinde koşu durumu

Halkalı ürünün kartında ve sağdaki panelde **Koşu durumu** görünür:

* **Açık koşu varsa:** sürüm, açık halkanın sırası ve adı ile durumu, ör. "153.0.1 · Halka 2/3 · Pilot · Ölçülüyor". **Koşulara git** bağlantısı Koşular sekmesinde o koşuyu açar. Durdurulmuş koşu sayısı rozetle gösterilir.
* **Koşu yoksa:** "Koşu yok · yeni sürüm gelince başlar · sonraki katalog eşitleme: <tarih saat>". Zaman tarayıcının yerel saatiyle yazılır. Otomatik katalog eşitleme kapalıysa (katalog eşitleme işi kapalı ya da katalog kaynağında otomatik eşitleme kapalı) "Otomatik katalog eşitleme kapalı" yazar. Sonraki eşitleme zamanı `about.view` izni ister; izin yoksa zaman gösterilmez.

### Halkayı şimdi başlat

Yeni sürüm beklemeden ürünün **mevcut katalog sürümünü** halkaya sokmak için kartta **Şimdi başlat**, panelin başlığında **Halkayı şimdi başlat** düğmesini kullanın. Düğme şu koşullarda görünür:

* kanal Uygulamalar (SCCM) ya da Intune'dur (Güncellemeler (WSUS) listesinde halka koşusu yoktur),
* ürün halkaya alınmış ve etkindir,
* halka setinin her halkasında hedef vardır,
* kanalın yazma izniniz vardır (ör. `sw.app.write`, `sw.iapp.write`, `sw.iupd.write`),
* ürünün mevcut sürümü için açık koşu yoktur. Mevcut sürümün koşusu açıksa düğmenin yerinde **Koşu açık · Koşulara git** görünür; açık koşu eski bir sürüme aitse ve katalogda yeni sürüm varsa düğme yeni sürüm için görünür.

Mevcut sürümün en son koşusu **Tamamlandı** ya da **Yerini aldı** ise onay penceresi bunu yazar ve **Başlat** kullanılamaz; halka bir sonraki sürümle başlar. Koşu ürün halkadan çıkarıldığı için **İptal edildi** ise sürüm kapanmış sayılmaz: ürün yeniden halkaya alındıktan sonra **Başlat** mevcut sürümü yeni koşuda ilk halkadan başlatır.

Onay penceresi ürünü, mevcut katalog sürümünü, halka setini, ilk halkayı ve hedeflerini (biliniyorsa cihaz sayısıyla), Uygulamalar (SCCM) kanalında teslim biçimini ve yapılacak işlemi gösterir:

| Ürünün kanaldaki durumu | İşlem |
|---|---|
| Hiç yayınlanmamış, son yayını başarısız, süresi dolmuş, hedeften kaldırılmış ya da katalogda daha yeni sürüm var | **Yayınla ve dağıt** |
| Mevcut sürüm hedefte yayınlı ya da dağıtılmış | **Yalnız dağıt** |

**Başlat**'a basınca gönderim kanalın normal yayın işi olarak çalışır (kanal kilidi, kayıtlar ve olaylar aynıdır); ilerleme pencerede görünür. Pencereyi **Arka planda sürdür** ile kapatabilirsiniz; iş sunucuda sürer ve üst çubuktan izlenir. Gönderim yalnız ilk halkanın hedeflerine gider; tek seferlik hedef seçilmez.

Halkaya giden öğe teslim biçimine göredir ve pencerede yazar:

| Teslim biçimi | Halkaya giden öğe |
|---|---|
| **Yalnız güncelle** | Ürünün **Güncelleme** uygulaması ("(Update)" sonekli): yalnız ürünün zaten kurulu olduğu cihazlara uygulanır, yeni kurulum yapmaz. Ürünün Uygulama öğesi bu gönderimde dağıtılmaz; halka seti tamamlanınca (bütün halkalar geçince) alır. Yayın geçmişinde Uygulama için "ertelendi" satırı görünür, bu bir hata değildir. |
| **Uygulama ve güncelle** | Ürünün **Uygulama** öğesi: ürünün kurulu olmadığı cihazlara da kurulur. Bu yüzden ilk halkada ürün yoksa yeni kurulum oranı yüksek olur ve etki eşiği ikinci onay isteyebilir. |

Sonuç:

* **Koşu açıldı:** ilk halka hedeflendi; **Koşulara git** koşuyu açar.
* **Gönderim bitti; koşu açılmadı:** halka hedefi çözülemedi, halka verisi okunamadı ya da sürümün koşusu bu sırada kapandı; ayrıntı olay 4526'da ve yayın biletindedir. **Kayıtları aç** yayın biletini yeni sekmede açar (`logs.view`).
* **İkinci onay bekleniyor** (yalnız etki onayı açıkken): gönderim etki eşiğini aştı (ör. yeni kurulum oranı) ya da etki hesaplanamadı; hiçbir şey gönderilmedi ve **Bekleyen onaylar** ekranında istek oluştu. Bu bir başarısızlık değildir: ürün ve yayın geçmişinde sarı **Onay bekliyor** görünür. Başka bir yetkili onaylayınca gönderim bir sonraki çalışmada yapılır; reddedilirse yapılmaz. Pencere nedeni ve **Bekleyen onaylar** bağlantısını gösterir.
* **Gönderim başarısız:** pencere kalemin nedenini gösterir; **Kayıtları aç** başarısız kalemleri yeni sekmede gösterir.
* Kanalda başka bir yayın sürüyorsa istek kabul edilmez; yayın bitince yeniden deneyin.

## İzinler ve lisans

| İzin | Ne sağlar |
|---|---|
| `rollout.view` | Sayfayı, halka setlerini, atamaları, koşuları ve durdurma durumunu görme |
| `rollout.manage` | Halka seti, pencere ve ürün ataması oluşturma, değiştirme, silme |
| `rollout.advance` | Elle ya da onaylı halkada geçiş, acil durdurma ve acil durdurmadan çıkış, sürdürme talebi |
| `approvals.decide` | Onay taleplerini onaylama ve reddetme |

Her işlem ayrıca ilgili kanalın yazılım izni ve lisansı ister (ör. Uygulamalar (SCCM) için `sw.app.write`). Administrator ve kanal yöneticileri (Application Manager, Update Manager, Intune Manager) dört izni de taşır; Read-Only yalnız görüntüler. Lisans kanal başınadır: yeni bir lisans katmanı yoktur.

## Gereksinimler

* **Intune halkaları:** Entra ID grup üyeliğinin okunabilmesi için Easy2Patch'in Entra uygulama kaydına `GroupMember.Read.All` uygulama izni verilmeli ve yönetici onayı tamamlanmalıdır ([Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md)). İzin yoksa önizlemede cihaz sayıları gösterilmez ve üyelik okunamadı uyarısı çıkar.
* **SCCM halkaları:** SCCM bağlantısı tanımlı olmalı; bakım penceresi bilgisi SCCM veritabanından salt okunur okunur. Önceki halkaları otomatik hariç tutma açıkken (varsayılan) SCCM hesabının **Collection: Read / Create / Modify** yetkisi ve **All Systems** erişimi olmalıdır: [Halkalar arası çakışma ve otomatik hariç tutma](halka-cakismasi.md).
* **Güncelleme seçeneği:** katalog şablonu 4.1.0 ve üzeri olmalıdır.

Ayrıntılı ayar referansı: [Halkalı yayın ayarları](../ayarlar/dagitim-ayarlari/halkali-yayin.md). Destek için support@easy2patch.com adresine yazabilir, belgelere docs.easy2patch.com adresinden ulaşabilirsiniz.
