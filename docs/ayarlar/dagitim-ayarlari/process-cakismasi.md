# Process Çakışması

[English](../../../docs-en/ayarlar/dagitim-ayarlari/process-cakismasi.md)

**Ayarlar › Dağıtım Ayarları › Process Çakışması** sayfası, güncelleme sırasında ürünün process'i kullanıcının bilgisayarında çalışıyorsa ne yapılacağının **varsayılanını** belirler. Buradaki değerler, ürün düzeyinde özel ayarı olmayan tüm ürünlere ve SCCM ile Intune kanallarına uygulanır (WSUS'un ayrı ayarı vardır, aşağıda). Özel ayarı olan ürünlerde o ayar geçerlidir; bu sayfadaki değerler o ürünlere uygulanmaz. Kavramın genel anlatımı: [Process çakışması](../../yazilim-yonetimi/process-cakismasi.md).

![Process Çakışması ayarları](../../.gitbook/assets/ayarlar-process-cakismasi.png)

## Ayarlar

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Süreç çakışmasını kim yönetsin? · SCCM uygulamaları: Easy2Patch (E2PDTTool)** | Açık | — | Yalnız **Onay iste**'de görünür. Açıkken kurulum betiğindeki E2PDTTool, E2PUI penceresiyle kullanıcıya sorar. |
| **SCCM uygulamaları: SCCM (Kurulum davranışı)** | Kapalı | — | Yalnız **Onay iste**'de görünür. Açıkken process listesi SCCM dağıtım türünün Kurulum davranışına yazılır, kapatmayı SCCM yapar. Easy2Patch ile birlikte seçilirse önce SCCM kapatır, process hâlâ ya da yeniden çalışıyorsa E2PDTTool devreye girer. İki kutudan en az biri seçili olmalıdır. |
| **Çalışan programları otomatik kapat** | Açık | — | Yalnız **Onay iste**'de ve **SCCM** işaretliyken görünür. Dağıtımda "Kurulum davranışında belirtilen çalışan programları otomatik kapat" seçeneği; kapalıyken Software Center kullanıcının kapatmasını bekler. |
| **Intune uygulamaları ve güncellemeleri: Easy2Patch (E2PDTTool)** | Açık | — | Intune'un yerel karşılığı yoktur; **Onay iste**'de her zaman seçilidir ve kapatılamaz. |
| **Varsayılan davranış** | Devre dışı | — | **Devre dışı — process kontrolü yapılmaz** (kullanıcı bir şey görmez), **Sonlandır — process kapatılır, güncelleme sürer** (kullanıcıya hiçbir pencere gösterilmez, sorulmaz), **Onay iste — kullanıcıya mesaj gösterilir**. Her bileşimde kullanıcının ne gördüğü: [Son kullanıcı ne görür?](../../yazilim-yonetimi/process-cakismasi.md#son-kullanıcı-ne-görür) |
| **Onay bekleme süresi (sn)** | 60 sn | 30–3600 | Yalnız **Onay iste**'de. Onay penceresinin geri sayım süresi. Kullanıcı bu sürede yanıt vermezse **Süre dolunca** alanındaki işlem uygulanır. |
| **Süre dolunca** | Sonlandır ve güncelle | — | Yalnız **Onay iste**'de. **Sonlandır ve güncelle** (process kapatılıp güncellenir) veya **Bu seferlik atla** (güncelleme sonraki denemeye bırakılır). |
| **Process sonlandırma zaman aşımı (sn)** | 60 sn | 60–300 | Process'e önce kapanması için nazik bir istek gönderilir; bu süre içinde kapanmazsa zorla sonlandırılır. Kaydedilmemiş veri kaybını azaltmak için çok kısa tutmayın. |
| **Oturum kilitliyse kurulumu ertele** | Kapalı | — | Yalnız **Onay iste**'de. Çakışan process'in oturumu kilitliyse kullanıcı uyarıyı göremez. Açıkken bu durumda process'e dokunulmaz, kurulum yapılmaz ve sonraki denemeye bırakılır; çakışma yoksa kurulum normal yapılır. Kapalıyken seçili davranış kilitli oturumda da uygulanır. |
| **Kullanıcıya gösterilecek mesaj** | Hazır metin | En fazla 500 karakter | Yalnız **Onay iste**'de: onay penceresinde gösterilen metin (Sonlandır kullanıcıya hiçbir şey göstermez). Değiştirmediğiniz varsayılan metin bu ekranın dilinde kaydedilir. |
| **Ertelemeye izin ver** | Kapalı | — | Yalnız **Onay iste**'de. Açıkken kullanıcı güncellemeyi belirli sayıda erteleyebilir. **Sonlandır**'da erteleme yoktur: kullanıcıya hiçbir şey sorulmaz. |
| **En fazla erteleme sayısı** | 3 kez | 1–10 | Kullanıcının güncellemeyi en çok kaç kez erteleyebileceği. |
| **Erteleme süresi (dk)** | 30 dk | 5–60 | Her ertelemeden sonra uyarının yeniden gösterilmesine kadar geçen süre. |
| **Son ertelemeden sonra** | Sonlandır ve güncelle | — | Erteleme hakları bittiğinde: **Sonlandır ve güncelle**, **Bu seferlik atla** veya **Onay iste (ertelemesiz)**. |

Davranışa göre ne olur (SCCM ve Intune):

* **Devre dışı:** iki tarafta da hiçbir şey yapılmaz; SCCM Kurulum davranışı listesi boş yazılır. Diğer alanlar soluk görünür ve değiştirilemez.
* **Sonlandır:** E2PDTTool çalışan process'i hiçbir şey göstermeden ve sormadan kapatır, kurulumu yapar. Kullanıcı yalnız kurulum sürerken uygulamayı yeniden açmaya çalışırsa **Güncelleme sürüyor** penceresini görür. "Kim yönetsin?" kutuları, otomatik kapatma, erteleme ve kilitli oturum seçenekleri gizlenir; SCCM Kurulum davranışına bir şey yazılmaz.
* **Onay iste:** "Kim yönetsin?" kutuları görünür. **Easy2Patch** seçiliyse E2PDTTool, E2PUI penceresiyle sorar; **SCCM** seçiliyse process listesi Kurulum davranışına yazılır, kapatmayı SCCM yapar ve kullanıcı Software Center'ın penceresini görür; ikisi birden seçiliyse ikisi de çalışır. En az biri seçili olmalıdır. Çakışan process bir kullanıcı oturumunda çalışmıyorsa sorulmadan kapatılıp kurulur.

**Erteleme süresi** 5–60 dakikadır. Eski sürümlerin kaydettiği 60'tan büyük değerler yayında 60 dakika olarak kullanılır ve sayfada uyarı olarak listelenir.

Lisans: SCCM ve Intune "kim yönetsin" alanları ilgili lisans yoksa döndürülmez ve değiştirilemez (API 403 `license_capability` yanıtı verir).

Kutuların bileşimleri, iki yöntemin karşılaştırması ve yükseltme notu: [Süreç çakışmasını kim yönetsin?](../../yazilim-yonetimi/process-cakismasi.md). WSUS kanalında çakışmayı her zaman E2PDTTool yönetir; WSUS ayarı ayrı saklanır.

Bu sayfadaki onay süresi ve erteleme değerleri, Store uygulamalarında **Kullanıcıya sor** seçeneği için de geçerlidir ([Store Uygulamaları](../../yazilim-yonetimi/store-uygulamalari.md#uygulama-açıkken)).

## Kaydettikten sonra

Ayarlar **yeni yayınlara** uygulanır. Zaten yayınlanmış SCCM/Intune uygulamalarında değişikliğin geçerli olması için ürün satırında **Yeniden gönder** kullanın. **Kaydet**'ten sonra aynı uyarı bir bildirim olarak gösterilir. WSUS kartı bu kapsamın dışındadır: WSUS'ta değişen ayar yalnız güncel sürümün yeni kimlikle yeniden gönderilmesiyle yansır (aşağıya bakın).

## Pencere neden çıkmadı?

* **Çakışan uygulama açık değilse pencere çıkmaz.** E2PDTTool yalnız çakışan process çalışırken sorar; örneğin 7-Zip kapalıysa kurulum sessiz yapılır.
* **SCCM'de eski Kurulum davranışı listesi kalmışsa** Software Center uygulamayı önce kendisi kapatır ve Easy2Patch penceresi çıkmaz. Çözüm: ürün satırında **Yeniden gönder (üzerine yaz)**. Easy2Patch yalnızken liste boş yazılır ve pencere çıkar. 2026-12-24 düzeltmesinden önceki sürümler, process çakışmasını yalnız Easy2Patch yönetirken de katalogdaki process adını bu listeye yazıyordu; bu yüzden o sürümlerle yayınlanmış uygulamalarda da liste dolu olabilir.

## Kim değiştirebilir?

* SCCM ve Intune değerlerini (sayfanın üstündeki form) **Application Manager**, **Intune Manager** ve **Administrator** değiştirir; **Update Manager** bu formu yalnız görür.
* **WSUS güncellemeleri** kartını **Update Manager** ve **Administrator** değiştirir; **Application Manager** ve **Intune Manager** kartı yalnız görür.
* **Read-Only** iki bölümü de yalnız görür. Değiştiremediğiniz bölümde salt okunur notu görünür ve **Kaydet** düğmesi gösterilmez; sunucu bu bölümü kaydetme isteğini 403 ile reddeder.

## WSUS güncellemeleri

WSUS için ayrı bir ayar vardır; SCCM ve Intune değerlerinden **bağımsız** saklanır ve sayfada **WSUS güncellemeleri** kartında düzenlenir. "Süreç çakışmasını kim yönetsin?" bölümündeki WSUS satırı her zaman **Easy2Patch (E2PDTTool)** gösterir; WSUS'ta SCCM'deki Kurulum davranışı gibi bir alternatif yoktur. Ayarın **Devre dışı** olması "denetim yok" demektir; E2PDTTool yine paketin içindedir ve satıcının kurulumunu çakışma denetimi yapmadan çalıştırır.

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **WSUS davranışı** | Devre dışı | — | **Devre dışı:** denetim yapılmaz; E2PDTTool satıcının kurulumunu doğrudan çalıştırır. **Sonlandır:** çalışan process sormadan kapatılır, kullanıcıya pencere gösterilmez, güncelleme sürer. **Onay iste:** kullanıcıya geri sayımlı mesaj gösterilir; süre dolunca (ya da kullanıcı **Şimdi kapat ve güncelle**'ye basınca) process kapatılıp güncelleme kurulur. |
| **Geri sayım (sn)** | 60 sn | 10–300 | Yalnız **Onay iste**'de. Onay penceresinin geri sayımı. |
| **Kapatma sonrası bekleme (sn)** | 60 sn | 10–300 | Process'e kapanma isteği gönderildikten sonra, kapanmazsa zorla sonlandırılmadan önce beklenen süre. |

**WSUS'ta erteleme yoktur.** Erteleme, kilitli oturumda engelleme ve süreç içi erteleme döngüsü WSUS'ta bilerek sunulmaz; bu alanlar WSUS kartında görünmez ve sunucu, istekte bulunurlarsa reddeder (`wsus_postpone_not_supported`). Nedeni: WSUS'ta güncellemeyi Windows Update Agent kurar; kurulum tek seferdir ve ertelenmiş kurulum, istemcide yarım kalmış bir işlem olarak (zaman aşımı, yeniden deneme çakışması) görünür. 3.x sürümünde de WSUS için erteleme yoktu. Bu nedenle WSUS'ta çakışma çözümü yalnız kapat-ve-kur biçimindedir.

Varsayılan **Devre dışı** olduğundan yükseltmede mevcut genel ve ürün bazlı ayarlar WSUS'ta birden devreye girmez. Her WSUS yayınında (tek istisna: yalnız meta veri yayını, içerik CAB'e girmez) güncelleme paketi (CAB) satıcı kurucusunun yanında E2PDTTool, ayar dosyası (appInfo) ve arayüz bileşenini (E2PUI) içerir; kurulum komutu her zaman E2PDTTool'dur ve satıcının sessiz kurulum parametresi ayar dosyasında taşınır (3.x ile aynı). Davranış ayarı yalnız ayar dosyasının içeriğini belirler: **Devre dışı**nda süreç listesi boş gider, **Sonlandır** / **Onay iste**de süreç listesi ve süreler gider. Yayın öncesi E2PDTTool ve E2PUI dosyalarının varlığı ve (paket kurulumunda) SHA-256 özeti denetlenir; eksik ya da uyuşmayan araçla WSUS yayın turu başlamaz (olay: araç kopyalanamadı, öneri: kurulumu onar). Bu sürümden önce araçsız yayınlanmış WSUS paketleri toplu yenilenmez; ürünün sonraki sürümü ya da özelleştirme değişikliğiyle yeni kimlikle gönderilen paket araçları içerir. Dönüş kodları 0 / 1707 başarı, 3010 / 1641 başarı + yeniden başlatma, 1603 / 1618 hata olarak işlenir. Davranış ya da süre değişince yalnız güncel sürüm yeni kimlikle yeniden gönderilir; WSUS'taki mevcut paketler değişmez. Elle kurulmuş yazılım güncelleştirme grupları yeni kimliği almaz; otomatik dağıtım kuralları (ADR) alır.

**Acil kapatma:** istemcide `HKLM\SOFTWARE\Policies\Easy2Patch\DtTool\Bypass` anahtarı (grup ilkesiyle dağıtılabilir) açıksa E2PDTTool çakışma denetimi yapmadan satıcının kurulumunu çalıştırır. (Anahtar, E2PDTTool'un yeni sürümüyle birlikte gelir.)

Ürün düzeyinde WSUS ayarı: **Ürün özelleştirme › WSUS sekmesi › Process çakışması (WSUS)**; bkz. [Süreç çakışmasını kim yönetsin?](../../yazilim-yonetimi/process-cakismasi.md).

### Mesajdaki yer tutucular

Mesaja aşağıdaki yer tutucuları ekleyebilirsiniz (alanın altındaki etiketlere tıklayarak). Gönderim sırasında gerçek değerlerle doldurulurlar:

| Yer tutucu | Değeri |
|---|---|
| `{product}` | Ürün adı |
| `{version}` | Sürüm |
| `{processes}` | Çalışan process'ler |
| `{deadline}` | Son tarih |
| `{postponesLeft}` | Kalan erteleme hakkı |

Varsayılan Türkçe metin: "{product} güncellenecek. Güncellemeyi engelleyen açık uygulamalar var: {processes}. Çalışmanızı kaydedip uygulamaları kapatın."

## Son kullanıcı diyaloğu önizlemesi

Sayfanın sağındaki önizleme, seçtiğiniz ayarlarla kullanıcının göreceği pencereyi örnek bir ürünle gösterir: ürün adı, mesaj, çalışan process'ler, otomatik işlem geri sayımı ve SCCM / Intune kanalındaki gerçek pencereyle aynı düğmeler: **Uygulamaları kapat** ve (erteleme açıksa) kalan hakla **Ertele (N)**. WSUS penceresinde tek düğme **Şimdi kapat ve güncelle**'dir, Ertele yoktur. Davranış **Devre dışı** ise önizleme yerine "Devre dışı — process kontrolü yapılmaz", **Sonlandır** ise "Sonlandır — process kapatılır, güncelleme sürer" yazar: Sonlandır'da kullanıcıya pencere gösterilmediği için önizlenecek bir pencere yoktur.

## Öneriler

* Kullanıcıların açık belgeleri olabilecek ürünlerde (ofis yazılımları, tarayıcılar) **Onay iste** ve **Ertelemeye izin ver** kullanın.
* Arka planda çalışan, kullanıcının etkileşmediği araçlarda **Sonlandır** yeterlidir.
* Uzun süre kilitli kalan bilgisayarlarda güncellemenin sonsuza kadar ertelenmemesi için **Oturum kilitliyse kurulumu ertele** seçeneğini planlarınızın sıklığıyla birlikte değerlendirin.
* Ayar değişikliği yayın sırasında pakete eklenir; daha önce yayınlanmış SCCM/Intune uygulamalarına yansıması için ürün satırında **Yeniden gönder** kullanın.
