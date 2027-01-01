# Özel ayarlar

[English](../../docs-en/yazilim-yonetimi/ozel-ayarlar.md)

**Özel ayarlar**, tek bir ürün için genel dağıtım ayarlarının yerine geçen değerler tanımlamanızı sağlar. Örneğin bir ürünün kurulum komutuna ek bir parametre eklemek, yalnız o ürünü farklı bir koleksiyona dağıtmak ya da o ürün için Process çakışması kontrolünü kapatmak.

![Bir ürünün Özel ayarlar penceresi](../.gitbook/assets/yazilim-ozel-ayarlar.png)

Pencereyi açmak için satırın **⋯** menüsünden veya ürün ayrıntısının altındaki düğmeden **Özel ayarlar**'ı seçin. Özel ayarı olan ürünlerin adının yanında kaydırıcı simgesi görünür; listeyi **Kaynak › Özel ayarlı** filtresiyle bu ürünlere süzebilirsiniz.

## Pencerenin yapısı

| Kanal | Sekmeler ve bölümler |
|---|---|
| **Uygulamalar (SCCM)** | **Kurulum** sekmesi (**Genel** ve **SCCM** bölümleri) ve **Process çakışması** sekmesi |
| **Intune Uygulamaları**, **Intune Güncellemeleri** | **Kurulum** sekmesi (**Genel** ve **Intune** bölümleri) ve **Process çakışması** sekmesi |
| **Güncellemeler (WSUS)** | **Kurulum**, **Dönüş kodları**, **Algılama kuralları**, **Ön koşullar** ve **Process çakışması**. **Ad** bölümü yoktur: WSUS güncellemesinin başlığı değiştirilmez; sekmenin üstünde katalogdaki başlık salt okunur **Görünen ad** olarak gösterilir. **Kurulum** bölümünde yalnız **Kurulum komutu** vardır; burada güncelleme paketindeki kurucunun sessiz kurulum bağımsız değişkenleri yazılır (kaldırma ve onarım komutu WSUS'ta kullanılmaz). |

Her kanal sekmesinin üstündeki **Bağlantılar** kartı katalogdaki adresleri ve paketin özetlerini (**Beklenen SHA-1**, **Beklenen SHA-1 (Base64)**, **Beklenen SHA-256**, **Beklenen boyut**) kopyalama düğmeleriyle salt okunur gösterir; **İndirme adresinden canlı denetle** dosyayı üreticinin adresinden okuyup katalogla karşılaştırır ([Paket özetini canlı denetleme](urun-detayi.md#paket-özetini-canlı-denetleme)). Bu değerler kaydedilmez, yayına girmez.

**Genel** bölümündeki değerler ürünün hem SCCM hem Intune yayınlarında geçerlidir. **SCCM** bölümü yalnız **Uygulamalar (SCCM)** kanalından, **Intune** bölümü yalnız Intune kanallarından düzenlenir; bir kanaldan kaydetmek diğer kanalın değerlerini değiştirmez. **Process çakışması** ayarı ürünün tüm kanallarındaki yayınlarda geçerlidir; aynı bölümün üstündeki **Süreç çakışmasını kim yönetsin?** seçimi (Easy2Patch / SCCM) ise kanal sekmesi başınadır ([Process çakışması](process-cakismasi.md)).

## Değerler nasıl görünür

Her alan, ürüne **geçerli olan değeri** gerçek metin olarak gösterir; gri bir yer tutucu değildir, doğrudan yazıp değiştirebilirsiniz. Alanın yanındaki rozet değerin nereden geldiğini söyler:

| Rozet | Anlamı |
|---|---|
| **Katalog** | Değer katalogdan gelir. |
| **Özel uygulama değeri** | (Özel uygulamada) Değer, uygulamayı **Özel uygulama ekle** ile oluştururken girdiğiniz ve yayında SCCM / Intune'a gönderilen değerdir. |
| **Genel ayar** | Değer Ayarlar › Dağıtım Ayarları'ndaki genel ayardan gelir. |
| **Özelleştirildi** | Bu ürün için kendi değerinizi yazdınız. |
| **Özelleştirildi · boş** | Bu ürün için alanı bilerek boş bıraktınız; yayında bu ürün için boş değer kullanılır (katalog ya da genel ayar değeri kullanılmaz). |
| **Değer yok** | Alan hiçbir yerde tanımlı değil. |

**Özel uygulamalar.** **Özel uygulama ekle** ile eklenen uygulamada pencerenin tabanı katalog değil, uygulamanın kendi değerleridir: ad, simge, kurulum / kaldırma komutu, çalışma bağlamı, en uzun ve tahmini çalışma süresi, kullanıcı etkileşimi, içeriği istemcide tutma, algılama, mimari, otomatik dağıtım ve yavaş ağ davranışı. Bu değerler **Özel uygulama değeri** rozetiyle görünür; burada yaptığınız değişiklik bunların üstüne yazılır. Uygulamanın kendisini **⋯ › Özel uygulama › Düzenle**'den değiştirirsiniz. Pencerede yalnız uygulamanın oluşturulduğu kanalların sekmeleri görünür (yalnız SCCM için oluşturulduysa Intune sekmeleri yoktur); bir kanalda daha önce kaydedilmiş özelleştirme varsa o sekme de görünür kalır. Uygulamanın kullanmadığı bir kanala kayıt yapılamaz (`channel_not_used_by_custom_app`).
- İçerik üretme (kurulum betiği) açıkken **Kurulum komutu** alanında SCCM'e giden betik komutu (`powershell … Install.ps1`) görünür; girdiğiniz komut betiğin içinde çalışır.
- Sihirbazda girilen bazı değerler bugün yayına gitmez ve pencerede de görünmez: en uzun çalışma süresi yalnız betiğin zaman aşımıdır (SCCM'e 120 dk gider), başarı / yeniden başlatma kodları dönüş kodu olarak gönderilmez; açıklama, yayıncı, kategori, dil, en düşük işletim sistemi / disk, kaynak, process çakışma kipi için bölüm yoktur.

**WSUS güncellemesi** sekmesindeki katalog değerleri, güncelleme paketinin katalog önbelleğindeki SDP dosyasından (kurulum bağımsız değişkenleri, dönüş kodları, ön koşullar) ve katalog algılama kurallarından okunur; bu nedenle katalog güncellemesinin en az bir kez tamamlanmış olması gerekir. MSI ve MSP kurucularında dönüş kodları Windows Installer'ın sabit kodlarıdır ve katalog değeri olarak listelenmez.

**Görünen ad** (WSUS güncellemesi sekmesi): güncellemenin WSUS'ta görünen adıdır ve **Katalog** rozetiyle salt okunur gösterilir. Değer, güncelleme paketinin SDP dosyasındaki başlıktan okunur; yayında WSUS'a giden ad tam olarak budur. Güncelleme adları değiştirilmediği için bu alan düzenlenemez, kayda girmez ve yayında değiştirilmez. Katalog değeri okunamazsa alan boş kalır ve **Değer yok** rozeti görünür.

**Algılama kuralları** (Kurulu mu / Kurulabilir mi / Yerini aldığı sürümler) katalogdaki kural ağacından gösterilir. Katalog paket (zip) kipinde güncelleniyorsa bu ağaç önbellekte bulunmaz; kurallar o zaman güncelleme paketinin SDP dosyasındaki uygulanabilirlik kurallarından okunur — WSUS'a giden kurallar zaten bunlardır. Düzenleyicide bir karşılığı olan kural (dosya, kayıt defteri, MSI ürün kodu, Windows sürümü, WQL, kayıt defteri döngüsü, gruplar, Değil) normal satır olarak görünür ve düzenlenebilir. Karşılığı olmayan bir kural öğesi (ör. düzenleyicinin desteklemediği bir kayıt defteri karşılaştırması ya da HKEY_LOCAL_MACHINE dışındaki bir kök) **Katalog kuralı (XML)** satırı olarak XML'iyle olduğu gibi gösterilir: kilitlidir, taşınabilir ve silinebilir ama düzenlenemez; hiçbir kural atlanmaz. Kurallara dokunmadan kaydederseniz WSUS'a aynı kurallar gider. Boş **Yerini aldığı sürümler** kapsamı katalogda da boştur.

Bir kanalın katalog değerleri okunamazsa (ör. güncelleme paketinin SDP dosyası önbellekte yok ya da açılamıyor, ya da algılama kuralları ne önbellekte ne SDP dosyasında bulunabildi) sekmenin üstünde **Katalog değeri okunamadı** uyarısı nedeniyle birlikte görünür; alanlar boş değer yerine bu uyarıyla birlikte gösterilir. Aynı anda **4367** numaralı olay kaydedilir (ürün, kanal, neden ve öneri ile). Katalog güncellemesini yeniden çalıştırıp pencereyi yeniden açın.

Açılır listeler de seçili değeri adıyla gösterir (ör. **Kapalı**); "Devral" diye bir seçenek yoktur. Bir alana **özelleştirildi** durumundayken **Devralınana dön** düğmesi görünür; tıklayınca alan katalog ya da genel ayar değerine döner.

Boş olması anlamlı olan isteğe bağlı metin alanlarında (**Kaldırma komutu**, **Onarım komutu** ve Algılama betiği şablonunun isteğe bağlı parametreleri) ayrıca **Boş bırak** düğmesi bulunur. Alanın kutusunu silmek değeri boşaltmaz: kutu boşken alandan çıkınca devralınan değer yeniden görünür. Devralınan değeri gerçekten boşaltmak için **Boş bırak**'ı kullanın; alan **Özelleştirildi · boş** olur, pencerenin tek **Kaydet** düğmesiyle kaydedilir ve yayın bu ürün için boş değerle yapılır. **Devralınana dön** alanı yeniden katalog ya da genel ayar değerine bağlar. Zorunlu alanlarda (ör. **Kurulum komutu**) **Boş bırak** yoktur.

**Algılama betiği şablon parametreleri.** Sabit değer kümesi olan üç alan açılır listedir; listede betiğin beklediği İngilizce değer saklanır:

| Alan | Seçenekler |
|---|---|
| **Mimari** | `Both` (x86 ve x64), `x86`, `x64` |
| **Kayıt defteri kökü** | `HKLM` (tüm kullanıcılar), `HKCU` (geçerli kullanıcı) |
| **Kurucu türü** | `MSI`, `EXE`, `ANY` (hepsi) |

Katalogdan listede olmayan bir değer gelirse alan **geçersiz değer** işaretiyle görünür ve geçerli bir seçenek seçilene kadar **Kaydet** engellenir (büyük/küçük harf farkı hata sayılmaz). **MSI ürün kodu** `{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}` biçiminde bir GUID olmalıdır; aksi halde kayıt engellenir. **Hariç tutulacak sürüm**, algılama betiğinde bulunduğunda uygulamanın kurulu sayılmayacağı sürümdür (eski adı "Sürüm karşılaştırması"ydı). **Kayıt defteri kökü** seçimi hem SCCM hem Intune algılama betiğine yayında aktarılır.

Yalnız gerçekten değiştirdiğiniz alanlar bu ürün için kaydedilir. Dokunmadığınız bir alan, ya da yazdığınız değer devralınanla aynıysa özelleştirme sayılmaz; **Sonraki sürümlere de uygula** açıkken sonraki sürümlerde katalog değişikliklerini almaya devam eder. Bir kutuyu boşaltıp başka yere geçerseniz alan devralınan değere döner. Parola ve anahtar alanları bu düzenin dışındadır: kayıtlı değer gösterilmez, maskeli **kayıtlı** durumu korunur.

## Kaydetme ve çıkış

Düzenlemeler **kaydedilene kadar taslaktır**. Pencerenin alt şeridinde:

* Solda **Tümünü varsayılana döndür**.
* Sağda **N değişiklik kaydedilmedi**, **Değişiklikleri geri al**, **Kaydet** ve **Kapat**. **Kaydet** değişiklik yokken pasiftir; **Ctrl+S** de kaydeder.

**Kaydet**, dört kanal sekmesindeki tüm bölümlerin (ve **Sonraki sürümlere de uygula** anahtarının) değişikliklerini **tek seferde** kaydeder; ya hepsi yazılır ya hiçbiri. Bir bölümde hata varsa (ör. yinelenen dönme kodu, boş özel liste, geçmeyen algılama kuralı denetimi) hiçbir şey yazılmaz, ilk hatalı sekme ve bölüm açılır ve ilgili alan işaretlenir. Algılama kurallarının denetimi **Kaydet** sırasında kendiliğinden yapılır.

Sekmeler ve bölümler arasında kaydetmeden gezebilirsiniz; değişiklikler kaybolmaz. Değişikliği olan sekme ve bölümün yanında nokta görünür. Kaydedilmemiş değişiklik varken **Kapat**, **Esc** ya da pencerenin dışına tıklama "Kaydedilmemiş değişiklikler var. Çıkmak istediğinize emin misiniz?" diye sorar: **Evet** kaydetmeden çıkar, **Hayır** pencerede bırakır.

**Yapılandırma dosyaları** bölümü bunun dışındadır: dosya eklemek, kaldırmak ve kanal işaretlerini değiştirmek sunucudaki dosyayı ilgilendirdiği için hemen uygulanır; **Kaydet** düğmesiyle kaydedilmez.

Tek **Kaydet** penceresinin diğer kuralları:

* Sayfadan ayrılırken (yan menü, tarayıcının Geri düğmesi) kaydedilmemiş değişiklik varsa "Çıkmak istediğinize emin misiniz?" (**Evet** / **Hayır**) sorulur. Tarayıcı sekmesini yenilerken ya da kapatırken tarayıcının kendi sorusu çıkar.
* Kaydetme sürerken **Kapat** ve **Esc** devre dışıdır.
* **Ctrl+S** yalnız özelleştirme penceresinin içindeyken kaydeder.
* Bir bölümde **Varsayılana dön** yapıldıktan sonra bölüm kayıtlı değerleriyle yeniden yüklenir; silinen değerler **Kaydet** ile geri yazılmaz.
* Siz pencereyi açıkken ürünün özelleştirmesini başka biri değiştirdiyse **Kaydet** reddedilir ("başka biri tarafından değiştirildi"); **Yeniden yükle** düğmesi kaydedilmemiş değişikliklerinizi bırakıp güncel değerleri yükler.

### Gereksinimler

Bir bölümü kaydetmek için ilgili kanalın yazma izni ve lisansı gerekir (WSUS her lisansta, SCCM Advanced ve üzeri, Intune Enterprise ya da Demo). **Kaydet**'te değişiklik yaptığınız her kanal için yetkiniz denetlenir; biri eksikse hiçbir şey yazılmaz. **Sonraki sürümlere de uygula** ve **Tümünü varsayılana döndür** için ürünün göründüğü her kanalda yazma izni gerekir.

## Kurulum sekmesi

### Genel

| Alan | Açıklama |
|---|---|
| **Görünen ad** | İstemcide kullanıcıya gösterilen uygulama adı (Software Center / Company Portal). Boş bırakılamaz. |
| **Simge** | İstemcide gösterilen simge; PNG biçiminde, en fazla 256 KB. **Simge seç** ile değiştirilir, **Seçimi geri al** ile vazgeçilir. |
| **Kurulum komutu** | Ürün kurulurken çalıştırılan komut satırı. Değer katalogdan gelir; değiştirirseniz bu ürünün sonraki yayınlarında sizin komutunuz kullanılır. Boş bırakılamaz. |
| **Kaldırma komutu** | Ürün kaldırılırken DT Tool'a verilen değer. Şablon olarak yazılabilir (ör. `{UninstallString} /S`): değer cihazdaki kaldırma kaydından okunur ve alanın altında cihazda nasıl okunacağı görünür; bkz. [Kaldırma komutu şablonu](#kaldırma-komutu-şablonu). **Boş bırak** ile boşaltılırsa (ya da katalogda yoksa) kaldırma yine "E2PDTTool.exe /u" ile gider ve DT Tool komutu kayıt defterinden bulur; yalnız boş bir doğrudan komut (`~`) bu üründe **Dağıtım eylemi** **Kaldır** olmasını engeller; bkz. [Dağıtım eylemi ve kaldırma komutu](#dağıtım-eylemi-ve-kaldırma-komutu). Değiştirirseniz ürünün bir sonraki yayın koşusunda uygulama yeni değerle yeniden yazılır. |
| **Katalogdan sessiz kaldırma anahtarı** | Yalnız SCCM ve Intune. Açıkken (varsayılan) DT Tool, kaldırıcıyı dosyasından tanıyamazsa katalogdaki sessiz kurulum anahtarından çıkarılan kurucu türünün tek sessiz kaldırma anahtarını ayrı kaldırıcı dosyasına ekler (ör. Inno Setup için `/VERYSILENT`). **Kapalı** seçilirse eklenmez, kaldırma komutu olduğu gibi çalışır. Bkz. [Kaldırma komutu şablonu](#kaldırma-komutu-şablonu). |
| **Masaüstü kısayolu** | Uygulamanın masaüstü kısayoluna ne yapılacağı: **Değiştirme**, **Kaldır** veya **Oluştur**; değiştirmezseniz kanalın genel dağıtım ayarı geçerlidir. Bkz. [Masaüstü kısayolu](#masaüstü-kısayolu). |
| **Kısayolu oluşturulacak uygulama** | Yalnız **Masaüstü kısayolu** **Oluştur** iken görünür. Kısayolu konacak .exe dosyaları, kurulum klasörüne göreli yol olarak (ör. `app.exe`, `bin\app.exe`); en çok 10. Boşsa uygulama kendiliğinden seçilir. |
| **Kurulum davranışı** | **Sistem için kur** (kurulum sistem hesabıyla çalışır); değiştirmezseniz katalog değeri geçerlidir. |

### SCCM

| Alan | Açıklama |
|---|---|
| **Yayından sonra otomatik dağıt** | Açıkken bu ürün yayınlandığında hedef koleksiyonlara dağıtım oluşturulur. Kapalıyken genel dağıtım ayarı geçerlidir. |
| **Dağıtım amacı** | **Kullanılabilir (Software Center'da sunulur)** veya **Zorunlu**; değiştirmezseniz genel ayar geçerlidir. **Dağıtım eylemi** **Kaldır** iken amaç **Zorunlu** olarak kilitlenir. |
| **Dağıtım eylemi** | **Kur** (varsayılan) veya **Kaldır (yalnız zorunlu)**; değiştirmezseniz SCCM dağıtım ayarı geçerlidir. Bkz. [Dağıtım eylemi ve kaldırma komutu](#dağıtım-eylemi-ve-kaldırma-komutu). |
| **Hedef koleksiyonlar** | Genel ayardaki koleksiyonlar listelenir; listeyi değiştirirseniz bu ürün için ayrı bir liste olur (en az bir koleksiyon). Hedefte duran sürümde listeyi değiştirmek ürünün özelleştirmesini değiştirir; sonraki koşu uygulamanın üzerine yazar (ya da emekliye ayır + yeni kipinde yeni uygulama oluşturur) ve dört kural geçerlidir: **Varolan dağıtımları koru** kapalıyken mevcut dağıtımların hepsi kaldırılır, otomatik dağıtım açıksa (ya da **Şimdi yayınla ve dağıt** ile) uygulama yalnız yeni listeye dağıtılır; açıkken hiçbir dağıtım eklenmez, açık istekte kalem "The requested target collections were not applied because keep existing deployments is on. Use Deploy (deploy only) to add the deployment." der. Yeniden yayınlamadan yalnız yeni koleksiyonlara dağıtım eklemek için **Kurma dağıtımına geri dön** kullanılır: yeni koleksiyonlara dağıtım **eklenir**, listeden çıkardığınız koleksiyondaki dağıtım **silinmez** — bilet kalemi korunan koleksiyonları adlarıyla belirtir ("Deployments on collections no longer in the target list were kept (…); remove them with Remove deployment."); kaldırmak için **Dağıtımı sil** kullanılır. Ayrıntı: [Uygulama dağıtımı › Üzerine yazma ve emekliye ayırmada dağıtımlar](../ayarlar/dagitim-ayarlari/uygulama.md#üzerine-yazma-ve-emekliye-ayırmada-dağıtımlar). |
| **Varolan dağıtımları koru** | Uygulamanın üzerine yazıldığı her yayında: açıkken mevcut dağıtımlara dokunulmaz ve hedef koleksiyonlara dağıtım eklenmez (pencerede seçilen tek seferlik hedefler dahil); kapalıyken mevcut dağıtımların hepsi kaldırılır, otomatik dağıtım açık ve hedef koleksiyon varsa uygulama yalnız onlara yeniden dağıtılır, yoksa dağıtımsız kalır. Değiştirmezseniz SCCM dağıtım ayarı geçerlidir. Seçenek yalnız üzerine yazma kipinde geçerlidir; **Emekliye ayır + yeni** kipinde devre dışıdır (değer korunur). O kipte eski sürümün dağıtımlarını **Eski sürümün dağıtımlarını yeni sürüme kopyala** seçeneği taşır. |
| **Eski sürümün dağıtımlarını yeni sürüme kopyala** | Yalnız ürünün etkin kipi **Emekliye ayır + yeni** iken görünür. Açıkken önceki sürüm emekliye ayrılmadan önce tüm dağıtımları yeni sürümde aynı ayarlarla oluşturulur ve hedef koleksiyonlar eklenmez (geçmişte kalan son tarih "şimdi" olur, kopyalanamayan koleksiyon varsa önceki sürüm etkin kalır). Kapalıyken önceki sürüm emekliye ayrılır ve dağıtımları kapatılır; yeni sürüm otomatik dağıtım açıksa yalnız hedef koleksiyonlara dağıtılır, kapalıysa dağıtımsız kalır. Değiştirmezseniz SCCM dağıtım ayarı geçerlidir (varsayılan açık). Ayrıntı: [Uygulama dağıtımı](../ayarlar/dagitim-ayarlari/uygulama.md#emekliye-ayırırken-dağıtımların-kopyalanması). |
| **İçerik klasörü** | Kurulum dosyalarının bulunduğu paylaşım yolu. |
| **Kaldırma içeriği** | **Kurulum içeriğiyle aynı**, **İçerik gerekmez** veya **Farklı klasör** (bu durumda **Kaldırma içeriği klasörü** zorunludur). |
| **Kullanıcı kurulumu görebilir ve etkileşebilir** | Kurulum penceresi oturum açmış kullanıcıya gösterilir. |
| **İçeriği istemci önbelleğinde kalıcı tut** | Kurulum dosyaları istemci önbelleğinden silinmez; yeniden kurulum ve onarım için hazır bekler. |
| **En fazla çalışma süresi (dk)** | Kurulumun en uzun süresi (15–720 dk, varsayılan 120). Bu süreyi aşan kurulum başarısız sayılır. |
| **Tahmini kurulum süresi (dk)** | Software Center'da kullanıcıya gösterilen tahmini süre (0–720 dk). |

### Intune

| Alan | Açıklama |
|---|---|
| **Company Portal'da öne çıkar** | Uygulama Company Portal'da öne çıkan uygulamalar arasında gösterilir. |
| **Yayından sonra otomatik ata** | Açıkken bu ürün yayınlandığında hedef gruplara atama oluşturulur. |
| **Atama amacı** | **Kullanılabilir (Company Portal)** veya **Zorunlu**; değiştirmezseniz genel ayar geçerlidir. **Dağıtım eylemi** **Kaldır** iken amaç **Zorunlu** olarak kilitlenir. |
| **Dağıtım eylemi** | **Kur** (varsayılan) veya **Kaldır (yalnız zorunlu)**; değiştirmezseniz Intune dağıtım ayarı geçerlidir. Bkz. [Dağıtım eylemi ve kaldırma komutu](#dağıtım-eylemi-ve-kaldırma-komutu). |
| **Son kullanıcı bildirimleri** | **Tüm bildirimleri göster**, **Yeniden başlatma bildirimlerini göster** veya **Bildirimleri gizle**; değiştirmezseniz genel ayar geçerlidir. |
| **Hedef gruplar** | Genel ayardaki gruplar listelenir; listeyi değiştirirseniz bu ürün için ayrı bir Entra ID grup listesi olur (en az bir grup). Hedefte duran sürümde listeyi değiştirmek ürünün özelleştirmesini değiştirir; uygulama yeniden yayınlanınca **Varolan atamaları koru** karar verir: kapalıyken mevcut atamaların hepsi kaldırılır, otomatik atama açıksa (ya da **Şimdi yayınla ve dağıt** ile) uygulama yalnız yeni listeye atanır; açıkken hiçbir atama eklenmez ve kalem iletisi yapılacak işi yazar ("Use Deploy (deploy only)": **Kurma dağıtımına geri dön**, yalnız atama, yeniden yayınlamaz: yeni gruplara atama **eklenir**, listeden çıkardığınız gruptaki atama **silinmez** — bilet kalemi korunan grupları adlarıyla belirtir, "Assignments on groups no longer in the target list were kept (…); remove them with Remove deployment."; kaldırmak için **Dağıtımı sil**). Bu listedeki bir grup Entra ID'de bulunamazsa o grup atlanır ve kalan gruplara atama yapılır; listedeki hiçbir grup bulunamazsa atama yapılmaz. Gönderim penceresinde seçilen tek seferlik grubun kuralı farklıdır: bulunamazsa ürünün dağıtım adımı açık bir iletiyle başarısız olur ve **Kayıtlar**'da 3260 yazılır ([Şimdi yayınla](simdi-yayinla.md#bu-gönderim-için-ayarlar-tek-seferlik)). |
| **Varolan atamaları koru** | Uygulamanın yerinde güncellendiği her yayında: açıkken mevcut atamalara dokunulmaz ve hedef gruplara atama eklenmez (pencerede seçilen tek seferlik gruplar dahil); kapalıyken mevcut atamaların hepsi kaldırılır, otomatik atama açık ve hedef grup varsa uygulama yalnız onlara yeniden atanır, yoksa atamasız kalır. |

### Dönüş kodları

**Dönüş kodları** bölümündeki tablo, yayının hedefe göndereceği listeyi gösterir; özel liste bu listeden başlar.

* **SCCM**: ürün özelleştirilmemişse Easy2Patch varsayılanı (0, 1707, 3010 ve 1641 başarı, yeniden başlatma yok) katalogdaki dönüş kodlarıyla birlikte gider; aynı kodda katalog geçerlidir. Katalog kodu yoksa tablo **Varsayılan (Easy2Patch)** etiketini taşır.
* **Intune**: ürün özelleştirilmemişse Easy2Patch varsayılanı gider.
* **WSUS**: güncelleme paketinin kendi kodları (SDP) gider.
* Özel liste olduğu gibi gönderilir; sildiğiniz kod silinmiş kalır. Yalnız 1618 ve 1602 ([Process çakışması](#process-çakışması-sekmesi)) listede yoksa yeniden dene olarak eklenir.
* Zaten yayınlı uygulamalara yeni varsayılan bir sonraki sürümleriyle gider.

### Dağıtım eylemi ve kaldırma komutu

**Dağıtım eylemi** **Kaldır** seçilen üründe (SCCM ve Intune) şu kurallar geçerlidir:

* Kaldırma her zaman "E2PDTTool.exe /u" ile gönderilir. Komut **Kurulum** bölümündeki değerdir: ürün değeri katalog ve genel değeri ezer. Değer boşsa (**Boş bırak** dahil) DT Tool ürünün kaldırma komutunu (UninstallString) kayıt defterinden bulup çalıştırır. Değer bir şablonsa önce şablon çözülüp çalıştırılır ([Kaldırma komutu şablonu](#kaldırma-komutu-şablonu)). Şablon olmayan düz bir değer (ör. `/S`) yalnız ürünün kaldırma kaydı bulunamazsa kurulum dosyasına argüman olarak verilir; kayıt bulunursa DT Tool kayıttaki komutu kendi kurallarıyla çalıştırır ve düz değeri kullanmaz. Yalnız `~` ile başlayan ham komut (DT Tool'suz) boşsa (yalnız `~`) çalıştırılacak bir şey yoktur: **Dağıtım eylemi** alanının altında nedeni yazan bir uyarı görünür ve **Kaydet** engellenir; kaydetmek için `~` sonrasına komut yazın, `~` işaretini kaldırın ya da eylemi **Kur** yapın. Kurulum bölümünde aynı **Kaydet** ile yaptığınız değişiklik de hesaba katılır.
* Intune: kaldırma komutu boş bir doğrudan komutsa (`~`) **Kaldır** ataması gönderilmez (SCCM'deki gibi atlanır, 3207 olayı). Intune Win32 uygulamasının kaldırma komutu boş değerde de "E2PDTTool.exe /u" olur; yalnız boş `~` komutunda hiçbir şey yapmayan ve başarısız olan bir yer tutucu (`cmd.exe /c exit 1`) yazılır.
* **Dağıtım amacı** (SCCM) ve **Atama amacı** (Intune) **Zorunlu** olarak kilitlenir; kaldırma dağıtımı yalnız zorunlu gönderilir. Alanın **?** açıklaması aynı kuralı anlatır. Ürün değerinde daha önce **Kullanılabilir** seçilmişse **Kaldır** seçildiğinde bu seçim temizlenir. API üzerinden kaldırma ile **Kullanılabilir** birlikte gönderilirse sunucu amacı açıkça **Zorunlu** olarak kaydeder ve denetim sonucunda "amaç Zorunlu olarak kaydedildi" uyarısı döner.
* Genel ayardaki eylem **Kaldır** olup ürünün kaldırma komutu boş bir doğrudan komutsa (`~`), yayın ya da zamanlanmış çalışma bu ürünü kaldırma dağıtımı göndermeden **atlar** (her iki kanalda da **Kayıtlar**'da 3207 olayı, geçmişte "atlandı"); Intune'da kaldırma ataması da gönderilmez, mevcut atamalara dokunulmaz.

### Kaldırma komutu şablonu

**Kaldırma komutu** alanına, cihazdaki kaldırma kaydından okunan değerlerle bir şablon yazılabilir (DT Tool 4.1.5.0 ve sonrası). Şablon her cihazda o cihazdaki değerle çözülür; böylece kurulum klasörü ya da kaldırıcı adı sürümden sürüme değişse de komut tutar. Alanın altında komutun cihazda nasıl okunacağı yazar (ör. "Cihazda: ‹kayıttaki kaldırma komutu› /S").

| Yer tutucu | Cihazdaki değer |
|---|---|
| `{UninstallString}`, `{QuietUninstallString}` | Kaldırma kaydındaki kaldırma / sessiz kaldırma komutu |
| `{InstallLocation}` | Kurulum klasörü (sondaki `\` atılır; `"{InstallLocation}\uninst.exe"` doğru birleşir) |
| `{DisplayVersion}`, `{DisplayName}` | Kayıttaki sürüm ve ad |
| `{ProductCode}`, `{KeyName}` | Kayıt anahtarının adı (`{ProductCode}` yalnız GUID biçimindeyse) |
| `{Entry:DeğerAdı}` | Aynı kaldırma kaydındaki herhangi bir değer |
| `{Reg:HKLM\yol\*\...\|DeğerAdı}` | Serbest bir HKLM yolundaki değer; `*` tek seviyelik joker, `\|` sonrası boşsa varsayılan değer. Yolda `{DisplayVersion}` kullanılabilir. |

Örnekler: `{UninstallString} /S`, `"{InstallLocation}\uninst.exe" /quiet`, `{Entry:UninstallerPath} --silent`, `{Reg:HKLM\SOFTWARE\Üretici\Uygulama\*\Setup|UninstallCmd} /S`.

Kurallar:

* En az bir bilinen yer tutucu içeren değer şablondur. GUID biçimindeki süslü parantez (ör. `msiexec /x {23170F69-...}`) yer tutucu sayılmaz.
* Bilinen yer tutucu içermeyen değerdeki süslü parantez (ör. `/S /D={app}`) şablon sayılmaz; değer cihazda düz parametre olarak kullanılır ve kayıtta yalnız uyarı verilir. Parantez içindeki ad bilinen bir yer tutucuya çok benziyorsa (ör. `{UninstalString}`) yazım hatası sayılır ve kaydedilmez. Şablon olan değerde ise her süslü parantez bilinen bir ad olmalıdır: `{UninstallString} /D={app}` gibi bir değeri cihaz çözemez (bilinmeyen yer tutucu yüzünden şablon atlanır), bu yüzden kaydedilmez.
* **Kaydet**'e basıldığında sunucu şablonun yazımını denetler: bilinmeyen yer tutucu, kapanmayan `{`, HKLM dışı ya da boş yol, `|` ayırıcısı olmayan ya da `|` sonrasında yer tutucu bulunan `{Reg:}` ve `~` ile birlikte yazılmış şablon kaydedilmez; nedeni bölümün bulgu listesinde yazar. `~` ile başlayan değer tam komuttur, DT Tool çalışmaz.
* `{Reg:}` ve `{Entry:}` ile okunan anahtara SYSTEM, Administrators ve TrustedInstaller dışında biri yazabiliyorsa değer kullanılmaz (sıradan bir kullanıcı oraya komut koyamasın). Joker birden çok anahtara uyarsa tahmin yapılmaz; yola `{DisplayVersion}` ekleyin.
* Şablon bir cihazda çözülemezse (değer yok, anahtar korunmuyor, kaldırıcı dosyası yok) çalıştırılmaz; cihazda kaldırma kaydı varsa DT Tool kendi kaldırma sırasına geçer, o da başarısız olursa çıkış kodu 19304 olur. Kaldırma kaydı yoksa başka bir şey denenmez ve çıkış kodu doğrudan 19304 olur.
* Şablonla çalışan kaldırıcı pencere gösterip 60 saniye boyunca (pencere yoksa 5 dakika) hiçbir iş yapmazsa (kullanıcı yanıtı bekliyorsa) kapatılır ve DT Tool kendi kaldırma sırasına geçer. Bu denetim cihazda kaldırma kaydı varken ve komut msiexec değilken yapılır.

**Katalogdan sessiz kaldırma anahtarı.** Kaldırıcı dosyasından tanınamazsa (Inno Setup, NSIS, WiX Burn gibi bilinen işaretler yoksa) DT Tool, katalogdaki sessiz kurulum anahtarından çıkarılan kurucu türünün tek sessiz kaldırma anahtarını ekler: Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`, NSIS ve Mozilla `/S`, WiX Burn `/uninstall /quiet /norestart`, install4j `-q`, BitRock `--mode unattended`. Anahtar yalnız ayrı bir kaldırma dosyasına (ör. `unins000.exe`, `uninst.exe`, `uninstall\helper.exe`, Package Cache içindeki kaldırıcı) verilir; `setup.exe` gibi kurulum dosyasına verilmez. Dosyadan tanınan tür katalogla çelişirse kaldırma dosyadan tanınan türe göre yapılır; çelişki cihazdaki DT Tool günlüğüne yazılır ("type conflict" satırı; günlüğün yeri: [Günlük dosyaları](../sorun-giderme/gunluk-dosyalari.md)). Özel ayardaki **Katalogdan sessiz kaldırma anahtarı** **Kapalı** ise bu adım atlanır.

**Sonucu nereden görürsünüz.** Kaldırma sessiz çalışmadıysa DT Tool ayrı bir çıkış koduyla döner: 19301 (kaldırıcı yanıt bekledi ve kapatıldı), 19302 (başarı döndü ama kayıt duruyor), 19303 (süre doldu), 19304 (şablon çözülemedi); Intune aynı kodları 0x80074B65–0x80074B68 olarak gösterir. Ürün ayrıntısındaki **Dağıtım durumu** bu kodların yanında sebebi yazar, cihaz sayısı o sebeple süzülmüş cihaz listesini açar; bkz. [Yayın başarısız oldu](../sorun-giderme/yayin-basarisiz.md).

### Masaüstü kısayolu

Seçenek bütün kanallarda vardır. Genel değer kanalın dağıtım ayarındadır ([SCCM](../ayarlar/dagitim-ayarlari/uygulama.md), [Intune](../ayarlar/dagitim-ayarlari/intune.md), [WSUS](../ayarlar/dagitim-ayarlari/guncelleme.md)); ürünün özel ayarındaki değer genel değeri ezer. İşi cihazda DT Tool yapar (4.1.6.0 ve sonrası).

| Değer | Kurulum, güncelleme ve onarımda | Kaldırmada |
|---|---|---|
| **Değiştirme** (varsayılan) | Kurucu ne yapıyorsa o olur. | Kaldırıcı ne yapıyorsa o olur. DT Tool'un daha önce **Oluştur** ile koyduğu kısayol varsa silinir. |
| **Kaldır** | Kurucunun masaüstüne koyduğu kısayollar silinir. Önceki sürümden ortak masaüstünde kalan kısayol da silinir. | Uygulamanın geride kalan, artık çalışmayan kısayolları silinir; kullanıcının kopyaladığı ya da adını değiştirdiği kısayollar dahil. |
| **Oluştur** | Kurucu kısayol koymadıysa ortak masaüstüne (bütün kullanıcıların gördüğü) bir kısayol konur. Kısayol zaten varsa ikincisi konmaz. | DT Tool'un koyduğu kısayol silinir. |

Kurallar:

* Bakılan yerler ortak masaüstü ve cihazdaki kullanıcıların masaüstleridir (OneDrive'a yönlendirilmiş masaüstü dahil). Başlat menüsüne, görev çubuğuna ve web kısayollarına (.url) dokunulmaz.
* Yalnız bu uygulamanın dosyasını açan kısayol silinir; başka ürünün kısayolu kalır. Uygulamaya ait olduğu kesinleşmeyen kısayol da kalır, nedeni günlüğe yazılır.
* Kullanıcının kendi masaüstünde önceden duran, çalışan kısayola kurulum sırasında dokunulmaz.
* Ortak masaüstünde önceden duran ve uygulamayı kendi parametresiyle açan kısayol (ör. tarayıcıyı bir adresle açan kurumsal kısayol) silinmez; aynı kısayol Başlat menüsünde de varsa kurucunun sayılır ve silinir.
* OneDrive'da yalnız çevrimiçi duran kısayol dosyası indirilmez ve silinmez.
* Kurulum başarısız olursa hiçbir kısayola dokunulmaz. Kısayol işleminin başarısız olması kurulumun sonucunu değiştirmez.
* Uygulama kısayolunu sonradan kendisi koyuyorsa (ör. ilk açılışta ya da kendi güncelleyicisiyle) kısayol bir sonraki kurulum ya da onarıma kadar kalır.
* Değişiklik yeni yayınlarda ve yeni sürümlerde geçerlidir. Yayınlanmış ürüne uygulamak için ürünü **Tekrar gönder** ile yeniden yayınlayın.

**Oluştur kipinde uygulama nasıl seçilir.** **Kısayolu oluşturulacak uygulama** yazılmışsa yalnız onlar kullanılır. Boşsa ürünün Başlat menüsündeki uygulamalarına bakılır: tek uygulama varsa o, birden çoksa yüklü programlar listesinde simgesi görünen uygulama seçilir. Seçim yapılamazsa kısayol oluşturulmaz, kurulum başarılı sayılır ve adaylar günlüğe yazılır; oradaki dosya adını bu alana yazabilirsiniz. Yazılan dosya cihazda bulunamazsa o satır atlanır.

**Kurucunun kendi parametresi.** Bazı kurucular kısayolu bir parametreyle hiç koymaz; bu parametre **Kurulum komutu** alanına eklenebilir. Örnekler (kurucunun belgesinden doğrulayın): Inno Setup `/MERGETASKS="!desktopicon"`, MSI `DESKTOPSHORTCUT=0` ya da `DESKTOP_SHORTCUT=0`. Parametre adı üreticiye göre değişir; **Kaldır** seçeneği parametre gerektirmez.

**Uygulanmadığı durumlar.**

* WSUS ile kaldırma yapılmadığı için WSUS'ta seçenek yalnız kurulumda uygulanır.
* DT Tool'un çalışmadığı kurulumlarda uygulanmaz: `~` ile başlayan ham komut ve kurulumu betikle yapan özel uygulamalar.
* Algılama kuralınız ya da elle yazdığınız algılama betiği masaüstü kısayoluna bakıyorsa **Kaldır** ile uygulama kurulu görünmez; kuralı dosya, kayıt ya da MSI koduna göre yazın.

**Sonucu nereden görürsünüz.** Cihazdaki DT Tool günlüğünde "Desktop shortcut :" ile başlayan satırlar hangi kısayolun silindiğini, oluşturulduğunu ya da neden bırakıldığını yazar. Günlüğün yeri: [Günlük dosyaları](../sorun-giderme/gunluk-dosyalari.md).

### Varsayılana dönme

Her alanın **Devralınana dön** düğmesi tek bir alanı, her bölümün altındaki **Varsayılana dön** düğmesi (özelleştirilmiş bölümlerde) o bölümün tüm özel değerlerini siler; ikisi de onaydan sonra hemen uygulanır. Pencerenin solundaki **Tümünü varsayılana döndür**, ürünün tüm kanallardaki özelleştirmelerini, Process çakışması ayarını ve dağıtım hedeflerini siler; yapılandırma dosyaları ve **Sonraki sürümlere de uygula** seçeneği korunur. Ürün sonra katalog değerleri ve genel dağıtım ayarlarıyla yayınlanır.

## Process çakışması sekmesi

| Alan | Açıklama |
|---|---|
| **Process çakışması ayarı** | **Genel ayarı kullan** (Process Çakışması sayfasındaki değerler geçerlidir), **Özel ayar** (aşağıdaki değerler kullanılır) veya **Kapalı** (bu ürün için kontrol yapılmaz). |
| **Çakışan process'ler** | Kurulumdan önce çalışıp çalışmadığına bakılacak process adları; uzantısız yazılır (ör. `chrome`, `notepad++`). Katalogda tanımlı process'ler alanın altında listelenir. |
| **Process çalışıyorsa** | **Sonlandır** veya **Kullanıcıdan onay iste**. |
| **Zaman aşımı (sn)** | Process'e kapanması için tanınan süre; kapanmazsa zorla sonlandırılır. |
| **Onay bekleme süresi (sn)** ve **Süre dolunca** | Onay istendiğinde geri sayım süresi ve süre dolunca yapılacak işlem (**Sonlandır ve güncelle** / **Bu seferlik atla**). |
| **Oturum kilitliyse kurulumu ertele** | Oturum kilitliyken kullanıcı uyarıyı göremeyeceği için kurulum sonraki denemeye bırakılır. |
| **Kullanıcıya gösterilecek mesaj** | Onay penceresinde gösterilen metin; yer tutucular kullanılabilir. |
| **Ertelemeye izin ver** | Açıkken kullanıcı güncellemeyi belirli sayıda erteleyebilir (**En fazla erteleme sayısı**, **Erteleme süresi (dk)**, **Son ertelemeden sonra**). **Erteleme süresi** 5 ile 60 dakika arasında olmalıdır; eski sürümlerin kaydettiği 60'tan büyük değerler yayında 60 dakika olarak kullanılır ve sayfada uyarı olarak listelenir. |

Ürün Process çakışması API'si sınır dışı değerleri sessizce düzeltmez, `validation_failed` döndürür: zaman aşımı 60–300 sn, onay bekleme süresi 30–3600 sn, erteleme sayısı 1–10, erteleme süresi 5–60 dk. Sınır dışı değer arayüzden olduğu gibi API'den de kaydedilemez.

Alanların ayrıntılı anlamı ve varsayılanları [Process çakışması ayarları](../ayarlar/dagitim-ayarlari/process-cakismasi.md) sayfasındadır; davranışın genel anlatımı için [Process çakışması](process-cakismasi.md) sayfasına bakın.
