# Hangi kurallarla gönderildi? · Dağıtım kayıtları · Tekrar gönder (üzerine yaz)

[English](../../docs-en/yazilim-yonetimi/gonderim-kurallari.md)

Easy2Patch her gönderimde (yayın, dağıtım, tekrar gönderim) ürünün hedefe giden **etkin kurallarını** kaydeder. Böylece bir uygulamanın SCCM'e, WSUS'a ya da Intune'a hangi kurulum komutuyla, hangi algılama kuralıyla, hangi koleksiyona ve hangi amaçla gittiği sonradan görülebilir.

## Neler kaydedilir?

Her gönderimde, ürün özelleştirme penceresinde gördüğünüz kuralların **o anki etkin değeri** ve **kaynağı** saklanır:

| Kaynak rozeti | Anlamı |
|---|---|
| Katalog | Değer Easy2Patch kataloğundan geldi. |
| Genel ayar | Değer Ayarlar › Dağıtım ayarlarındaki genel ayardan geldi. |
| Özelleştirildi | Değer bu ürünün özelleştirmesinden geldi. |
| Bu gönderimde seçildi | Değer "Şimdi yayınla" penceresinde bu gönderim için seçildi (ör. dağıtım eylemi Kur / Kaldır / Onar, amaç, son tarih, hedefler; [Bu gönderim için ayarlar](simdi-yayinla.md#bu-gönderim-için-ayarlar-tek-seferlik)). |
| Gönderim bilgisi | Başlatan, elle / zamanlanmış, hedefteki revizyon ve nesne (karşılaştırmaya girmez). |

Kaydedilen kurallar: kurulum / kaldırma / onarım komutları, içerik klasörü, süreler, dönüş kodları, algılama betiği ya da WSUS algılama ve uygulanabilirlik kuralları (yerine geçme dahil), ön koşullar, ön / son betikler, Process çakışması, süreç çakışmasını yöneten (Easy2Patch / SCCM / Easy2Patch + SCCM / Kapalı; SCCM ve Intune), dağıtım ayarları (otomatik dağıtım, amaç, hedef koleksiyonlar / gruplar, dağıtım noktaları, kullanıcı bildirimi, dağıtım eylemi, yerine geçme, mevcut dağıtımları koru), imza sertifikası (SCCM'de betikleri imzalayan sertifika da), başlatan ve hedefteki revizyon.

- Yalnız **hedefe gerçekten bir şey giden** (yayınlandı / dağıtıldı) ya da **başarısız olan** ürünler kaydedilir. Hiçbir şey değişmediği için atlanan zamanlanmış koşular kayıt yazmaz.
- Uzun değerler (ör. çok uzun betikler, simge) boyut sınırı nedeniyle özet olarak saklanır; farklı içerik yine "değişti" olarak görünür.
- Kayıtlar eski yayın günlükleriyle aynı süre saklanır (Ayarlar › Genel › Bakım › yayın günlüğü saklama süresi, varsayılan 180 gün). Her ürünün en son kaydı süreye bakılmaksızın kalır.
- Bu özellikten **önceki** gönderimlerde kural kaydı yoktur: listede "Kural kaydı yok (bu özellikten önce)" yazar; yalnız zamanı, sonucu, hedef nesnesi, kanalı, başlatanı (elle / zamanlanmış) ve bileti bilinir. Böyle bir satır açıldığında bilinenler gösterilir; "Şimdi gönderilse ne değişir?" şimdiki ayarlarla yine çalışır.
- **Kurulum komutu** iki satırdır: **Kurulum komutu** ayardaki değerdir (çoğu ürün için yalnız kurucuya iletilen parametreler, ör. `/qn REBOOT=ReallySuppress`); **Hedefte çalışan kurulum komutu** hedefteki dağıtım türünün gerçekte çalıştırdığı komuttur (`E2PDTTool.exe /i`; ayar `~` ile başlıyorsa komut aynen).
- **Hedef nesne** uygulamanın adıyla gösterilir; ham tanımlayıcı (SCCM ScopeId/Application, Intune uygulama, WSUS güncelleme kimliği) **Ayrıntı** altında kapalıdır ve kopyalanabilir.
- **Kullanıcı mesajı** (Process çakışması) kayıtlı haliyle gösterilir, arayüz diline göre çevrilmez; `{processes}` gibi yer tutucular işaretlenir — E2PUI bunları çalışan uygulamaların adlarıyla doldurur.

## Uygulamaya özel ekran

Ürün satırının menüsünde (⋯ ya da sağ tık) **Hangi kurallarla gönderildi?** ya da ürün detayında **Gönderim kuralları** düğmesi. Kanalın görüntüleme izni yeterlidir.

- **Gönderim:** son gönderim açılır; listeden önceki gönderimler seçilebilir.
- **Karşılaştır:** ürünün herhangi iki gönderimi arasındaki farklar (eklendi / kaldırıldı / değişti; yalnız kaynağı değişen kural da gösterilir). Kural kaydı olmayan (bu özellikten önceki) gönderimin kuralları **bilinmez**: kayıtlı gönderimin kuralları "Bilinmiyor" karşısında gösterilir. Ürünün en az iki gönderimi varsa sekme açıktır.
- **Şimdi gönderilse ne değişir?:** şimdiki etkin kuralların son kayıtlı gönderimle farkı (değişiklik yoksa "Değişiklik yok"; gönderim penceresinde seçilen dağıtım eylemi gibi o koşuya özgü değerler farka girmez). Bu hesap Easy2Patch'in kendi verisinden yapılır; SCCM / WSUS / Intune'a istek gitmez.

## Dağıtım kayıtları (hedefteki etkin yazılımlar)

Yazılım Yönetimi › **Dağıtım kayıtları**, görüntüleme izniniz olan kanallarda hedef sistemde **şu an bulunan** yazılımları listeler: yayınlanmış ve / veya dağıtılmış, SCCM / WSUS / Intune'da hâlâ duran ürünler. Her satır bir ürünün bir kanaldaki durumudur. Hedeften kaldırılmış ürünler, hiç gönderilmemiş ürünler ve hiçbir şey göndermeden atlanan koşular listede **yer almaz**. **Süresi doldu** (SCCM'de emekliye ayrılmış, Intune'da atamaları kaldırılmış) ürün hedefte durduğu için satırı görünür; böylece **Hedeften kaldır** ve **Dağıtımı sil** ona da uygulanabilir. Uygulaması hedefte duran **başarısız** ürün de listededir.

Satırda: ürün ve kanal, **hedefteki sürüm / katalog sürümü** (katalogda yeni sürüm varsa **Yeni sürüm** işareti), durum (**Dağıtıldı**, **Kaldırma dağıtıldı**, **Yayınlandı**, **Süresi doldu**, **Başarısız**), **Gönderim şekli** (son gönderimin nasıl yapıldığı: **Zamanlanmış** / **Elle** / **Bilinmiyor**; ürün şu an zamanlanmış plandaysa yanında küçük **Planda** işareti), son gönderim (zaman, tür, başlatan, kip), revizyon, özelleştirilmiş kural ve CVE sayısı.

Gönderim şekli kaydedilmeden önceki eski kayıtlarda yalnız gösterim için gönderenden çıkarılır (veri yazılmaz): gönderen bir kullanıcıysa **Elle**, adı `worker:` ile başlıyorsa **Zamanlanmış**, gönderen bilinmiyorsa **Bilinmiyor**. Hedefe yeni bir şey göndermeyen "zaten yayınlı / dağıtılmış" koşusundan gelen bir satırda hedefteki sürüm o koşunun ürün adından alınır ve **Son gönderim** sütununda tarihle birlikte **Zaten yayınlıydı** (ya da **Zaten dağıtılmıştı**) yazar; bu koşular kayıt listesinde ayrı satır olmaz. Pencerede seçilen tek seferlik amaç / son tarihle **yerinde güncellenen** dağıtım ise olağan bir gönderim satırı açar (sonuç **Dağıtıldı**; tür, o koşuda yayın yapılmadıysa **Dağıtım**, yapıldıysa **Yayın**; ayrı bir "güncelleme" türü yoktur). Yerinde güncellemeyi yalnız **Kayıtlar**'daki 1201 olayının SIEM satırı ayırır: `act=deploy-update` (yeni dağıtım `act=deploy`, açık tekrar gönderim `act=republish-overwrite`). Seçilen ayarlar mevcut dağıtımla aynıysa koşu "zaten dağıtılmış" (1206) sonucuyla biter ve bilet kalemi hiçbir şeyin değişmediğini yazar ([Şimdi yayınla › Mükerrer dağıtım](simdi-yayinla.md#mükerrer-dağıtım)).

Üstte kanal sekmeleri (**Tümü** dahil), sayaç düğmeleri (**Aktif**, **Dağıtıldı**, **Yeni sürüm var**, **Başarısız**; her biri süzgeç olarak çalışır), ürün arama, **Gönderim şekli** ve **Plan** (**Planda** / **Planda değil**) süzgeçleri vardır. **Dışa aktar** süzülmüş listeyi CSV olarak kaydeder.

**Eski sürümde** sütunu: ürünün katalogdaki son sürümünden **eski bir sürümü kurulu** olan bilgisayar / cihaz sayısıdır. Yazılım listelerindeki **Eski sürüm yüklü** sütunuyla aynı veridir (aynı bilgisayar SCCM / WSUS / Intune arasında bir kez sayılır, son 60 günde görünmeyenler sayılmaz); ayrı bir hesap ya da ayrı bir kaynak yoktur, bu yüzden SCCM, WSUS ve Intune satırlarında aynı ürün aynı sayıyı gösterir. Sayıya tıklayınca o bilgisayarların listesi açılır, yanındaki **i** düğmesi sayının kaynaklara göre dökümünü gösterir. Eski sürümlü cihaz yoksa düz **0**, envanter verisi yoksa ya da sayı hesaplanamıyorsa **—** görünür (nedeni hover / ipucunda yazar: ilk hesap sürerken de veri henüz yokken de aynı "Hesaplanıyor ya da henüz veri yok." metni görünür). Sütun başlığına tıklayınca sayıya göre çoktan aza, azdan çoğa ve varsayılan sıraya döner; "—" olan satırlar her zaman sonda kalır. CSV dışa aktarımına sütun eklenir (sayı yoksa boş).

**Satırı açınca** iki sekme görünür:

- **Kurallar:** son gönderimin bilgileri ve **Kuralları gör**, **Karşılaştır (önceki gönderimle)**, **Şimdi gönderilse ne değişir?** düğmeleri (yukarıdaki pencere).
- **Geçmiş:** ürünün o kanaldaki bütün gönderimleri, kaldırma ve süresini doldurma işleri; bir satırı açınca o gönderimin kuralları görünür.

### İşlemler

Satırların kutusunu işaretleyin (tek satır, birkaç satır ya da **süzülmüş N yazılımın tümünü seç**); üstte işlem çubuğu çıkar. Aynı işlemler satırın **⋮** menüsündedir. İşlemler ürün sayfası ve Bakım penceresiyle **aynı pencereleri ve aynı kuralları** kullanır (yazma izni, lisans, kanal kilidi, bağlantı, pasif özel uygulama, meşgul ürün, hedefte olmama):

| İşlem | Kanal | Ne yapar |
|---|---|---|
| **Yeni sürümü yayınla** | SCCM, WSUS, Intune | Katalogdaki sürüm hedefteki sürümden farklıysa yeni sürümü yayınlar; ürün dağıtılmışsa yayınla ve dağıt, değilse yalnız yayınla. |
| **Tekrar gönder** | SCCM / Intune: üzerine yaz; WSUS: düz yeniden gönderim | Aşağıdaki bölüm. |
| **Kaldırma dağıtımı gönder** / **Kurma dağıtımına geri dön** | SCCM, Intune | Uygulamayı yeniden yayınlamadan kaldırma ya da kurma dağıtımı gönderir; hedef koleksiyon / gruplar bu gönderim için seçilebilir. Hedefte uygulaması olan satırlarda (**Yayınlandı**, **Dağıtıldı**, **Onay bekliyor**); kaldırma için dağıtımı zaten kaldırma olanlar, kurma için dağıtımı zaten kurma olanlar dışarıda kalır ([Şimdi yayınla](simdi-yayinla.md#kurulu-bir-uygulamayı-kaldırmak-kaldırma-dağıtımı-gönder)). |
| **Dağıtımı sil** | SCCM, Intune | Uygulama kalır; seçtiğiniz koleksiyon / grup dağıtımları silinir ([Hedefteki nesneler](hedefteki-nesneler.md)). |
| **Süresini doldur** | SCCM (emekliye ayır), Intune (atamaları kaldır) | SCCM'de uygulamanın dağıtımları silinmez, kapatılır. WSUS'ta bu işlem yoktur. |
| **Hedeften kaldır** | Hepsi | Ürün planda ise **Plandan da çıkar** seçeneği (başlangıçta seçili) sorulur. |
| **Plana ekle / Plandan çıkar** | Hepsi | Zamanlanmış plan üyeliği. |
| **Özelleştir** | Hepsi | Ürünün özel ayarları penceresi (tek ürün seçiliyken). |

Birden çok kanaldan ürün seçtiyseniz işlem her kanal için ayrı ve sırayla çalışır: işlemin uygun olduğu kanallar için o kanalın penceresi açılır, uygun olmayan kanallar atlanır ("N kanalda uygulanamaz"). Bir kanalda seçilen yazılımların yalnız bir kısmı işleme uygunsa pencere yine açılır: uygun olanlar gönderilir, uygun olmayanlar pencerede **Seçilenlerden gönderilmeyecek olanlar** altında nedeniyle listelenir (hedefte uygulaması yok, yayın tamamlanmadı, süresi dolmuş, dağıtımı zaten kaldırma / kurma, başka bir işlem sürüyor, silinecek dağıtımı yok, süresi zaten dolmuş, özel uygulama devre dışı); işlem çubuğunda düğmenin yanında **N yazılım gönderilmeyecek (nedeni pencerede)** yazar. Hiçbir satır sessizce düşürülmez. Hiçbir kanala uygun değilse düğme pasiftir ve nedeni yanında yazar: yazma izni yok, bu kanalda yok (ör. WSUS'ta süre doldurma ve dağıtım eylemleri), kanalda yayın sürüyor, bağlantı yok, pasif özel uygulama, seçilenlerin durumuna uygun değil (hiçbiri uygun değilse). Plan işlemleri hedef sisteme gitmediği için bağlantı yokken de çalışır.

Sunucu da toplu isteği ürün bazında denetler ve **böler**: uygun ürünler çalışır, uygun olmayanlar bilette **Atlandı** kalemi olarak nedeniyle görünür; istek yalnız hiçbir ürün çalıştırılamayacaksa reddedilir. **Hedeften kaldır** ve **Süresini doldur**'da o anda başka bir işlemde (yayın ya da bakım) olan ürün **Atlandı: ürün başka bir işlemde** kalemiyle bekler, kalanlar çalışır; görev dizisinin kullandığı SCCM uygulaması silinmez ve kalemi **Korundu: uygulamayı bir görev dizisi kullanıyor** olur — başarısız sayılmaz; bilet özeti kaldırılan, korunan (görev dizisi) ve meşgul sayılarını ayrı verir. Görev dizilerine dokunulmaz. İlerleme penceresi atlanan satırları nedeniyle gösterir ve özette **Atlandı N** diye ayrı sayar; işi arka planda izliyorsanız bitiş bildirimi atlanan ürün sayısını söyler.

### Microsoft Store uygulamaları

Hedefte yayınlı Microsoft Store uygulamaları da listelenir. Her yöntem (**SCCM · Kur**, **SCCM · Güncelle**, **Intune · Kur**, **Intune · Güncelle**) kendi kanalının sekmesinde ayrı bir satırdır ve **Microsoft Store** rozeti taşır. Yalnız hedefte bulunan yayınlar görünür: hedeften kaldırılan, hedefte bulunamayan (**Hedefte yok**) ve yerine yeni sürüm gelmiş eski satırlar ile çerçeveler listelenmez. Store satırları Store uygulamalarını görme izniyle görünür.

* **Sütunlar:** Kanal sütununun altında yöntem yazar. Sürüm, durum, gönderim şekli, **Planda**, son gönderim ve **Eski sürümde** klasik satırlardaki gibidir; **Eski sürümde** Store uygulama envanterinden gelir ([Store Uygulamaları › Cihaz sayıları](store-uygulamalari.md#cihaz-sayıları)). Kural, özelleştirme ve karşılaştırma Store uygulamalarında yoktur; bu sütunlar boş kalır.
* **Satır menüsü:** **Store çekmecesini aç** uygulamanın Store ayrıntı penceresini açar. **Dağıtım durumu** aynı penceredeki cihaz sayılarını gösterir. **Tekrar gönder (üzerine yaz)** Store yayın penceresini açar; hedef, kip ve alıcılar orada seçilir, kanal kilidi geçerlidir ve yayın sürerken komut kapalıdır. **Hedeften kaldır** Store kaldırma akışını açar ([Hedeften kaldır](store-uygulamalari.md#hedeften-kaldır)). Son ikisi o hedefe yayın izniniz varsa görünür.
* **Toplu işlem:** Store satırları toplu işlemlere girmez ve kutuları pasiftir; satır menüsünü kullanın.
* **Dışa aktar:** CSV'de Store satırının kanal sütunu "kanal · yöntem · Microsoft Store" biçimindedir; özelleştirme sütunu boştur.

## Tekrar gönder (üzerine yaz) — SCCM ve Intune

Ürün menüsündeki ve Bakım penceresindeki **Yeniden gönder** SCCM ve Intune kanallarında açıkça **üzerine yazar**; ikinci bir düğme yoktur. Bu pencerede hedef koleksiyon / grup seçici yoktur; ürünü başka hedeflere göndermek için **Şimdi yayınla ve dağıt** ya da **Kaldırma dağıtımı gönder** / **Kurma dağıtımına geri dön** penceresindeki seçici kullanılır ([Şimdi yayınla › Yeniden gönder](simdi-yayinla.md#yeniden-gönder)). Onay penceresi şimdi gönderilse değişecek kuralları, her ürün için **mevcut dağıtımlara / atamalara ne olacağını** ve istemcilerin uygulamayı yeniden değerlendireceğini gösterir. Bunu ürünün **Varolan dağıtımları koru** / **Varolan atamaları koru** ayarı belirler (ürün özelleştirmesi, yoksa genel ayar): açıkken mevcut dağıtımlara dokunulmaz ve dağıtım eklenmez; kapalıyken mevcut dağıtımların hepsi kaldırılır, otomatik dağıtım / atama açık ve hedef varsa uygulama yalnız hedeflere yeniden dağıtılır, yoksa dağıtımsız kalır. Penceredeki cümle bu duruma göre ürün başına yazılır; ilk beş üründen fazlası seçildiyse genel (koşullu) cümle gösterilir.

**SCCM**
- Aynı uygulamanın **yeni revizyonu** şimdiki etkin kurallarla oluşturulur (genel ayar "emekliye ayır + yeni" olsa da ikinci uygulama oluşturulmaz).
- **Varolan dağıtımları koru** kapalıyken (varsayılan) mevcut dağıtımların hepsi kaldırılır (1203, kaldırılan sayıyla); otomatik dağıtım açık ve hedef koleksiyon varsa uygulama yalnız hedef koleksiyonlara yeniden dağıtılır, yoksa dağıtımsız kalır. Dağıtımlar kaldırılamazsa hedeflere dağıtım yapılmaz (5220).
- Açıkken mevcut dağıtımlara dokunulmaz, hedef koleksiyonlara dağıtım eklenmez.
- Görev dizilerine dokunulmaz.

**Intune**
- Uygulama silinip yeniden oluşturulmaz; **içerik ve uygulama bilgileri yerinde güncellenir**.
- **Varolan atamaları koru** kapalıyken (varsayılan) mevcut atamaların hepsi kaldırılır (yöneticinin elle eklediği gruplar, tüm kullanıcılar / tüm cihazlar, dışlama grupları dahil); otomatik atama açık ve hedef grup varsa uygulama yalnız hedef gruplara yeniden atanır, yoksa atamasız kalır. Atamalar kaldırılamazsa hedef gruplara atama yapılmaz.
- Açıkken mevcut atamalara dokunulmaz, hedef gruplara atama eklenmez.

**WSUS** kanalında yeniden gönderim eskisi gibidir (seçilen revizyon yeniden yayınlanır).

**Doğruluk kuralları**
- Elle yapılan tekrar gönderim, zamanlanmış koşuların "değişiklik yok, atla" kurallarına takılmaz.
- Kanalda yayın sürüyorsa tekrar gönderim sıraya alınmaz; "kanal kilitli" iletisi gösterilir, yayın bitince yeniden deneyin.
- Yetki: kanalın yayın (yazma) izni. Denetim kaydında "tekrar gönder (üzerine yaz)=True" görünür; SIEM / syslog satırında `act=republish-overwrite`. Ürün geçmişinde "Tekrar gönderildi (üzerine yazıldı)" etiketi.

## Gereksinimler

- SCCM: Easy2Patch hizmet hesabının uygulamayı düzenleme (revizyon) ve mevcut dağıtımları kaldırma ve oluşturma yetkisi (SMS Provider; Application Administrator rolü ya da eşdeğeri) olmalıdır.
- Intune: uygulama yayını için verilen mevcut Graph izinleri yeterlidir (DeviceManagementApps.ReadWrite.All).
- Veritabanı: yükseltmede yeni `t_PublishRuleSnapshots` tablosu eklenir (mevcut tablolar değişmez).
