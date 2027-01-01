# Özel uygulamalar

[English](../../docs-en/yazilim-yonetimi/ozel-uygulamalar.md)

Katalogda bulunmayan bir uygulamayı (kurum içi bir araç, sektörünüze özel bir yazılım, bir betik paketi) Easy2Patch'e **özel uygulama** olarak ekleyebilirsiniz. Özel uygulamalar katalog ürünleri gibi listelenir, plana eklenir, yayınlanır ve dağıtılır.

![Yeni özel uygulama sihirbazının Kaynak adımı](../.gitbook/assets/yazilim-ozel-uygulama.png)

Özel uygulama ekleme **Uygulamalar (SCCM)** ve **Intune Uygulamaları** kanallarında kullanılabilir ve özel uygulama yönetme yetkisi gerektirir (Administrator, Application Manager, Intune Manager).

## Yeni özel uygulama eklemek için

Kanal sayfasındaki durum kartında **Özel uygulama ekle**'ye tıklayın. **Yeni özel uygulama** sihirbazı altı adımdan oluşur; **İleri** ve **Geri** ile adımlar arasında gezinirsiniz. Zorunlu alanlar doldurulmadan sonraki adıma geçilemez: "Devam etmek için eksik alanları doldurun".

### 1. Kaynak

Kurulum dosyasının nereden alınacağını seçin:

| Kaynak | Kullanım |
|---|---|
| **Dosya yükle** | Kurulum dosyasını alana sürükleyip bırakın ya da **Dosya seç** ile seçin. Kurulum dosyası **MSI** ya da **EXE** olmalıdır; en fazla **2 GB**. **ZIP** yalnız kap olarak kabul edilir: içinde tek bir MSI ya da EXE bulunmalıdır, Easy2Patch bu dosyayı ZIP'ten çıkarır ve uygulamanın kurulum dosyası olarak kullanır (ZIP'teki diğer dosyalar alınmaz). ZIP'te hiç MSI / EXE yoksa ya da birden çok varsa yükleme hata verir. Yükleme sırasında ilerleme yüzdesi gösterilir. |
| **URL'den indir** | **İndirme adresi**ni yazıp **Doğrula**'ya tıklayın. Adres bir **MSI** ya da **EXE** dosyasını göstermelidir (ZIP bu kaynakta kullanılamaz); en fazla **2 GB** — sunucu boyutu bildiriyorsa doğrulamada, bildirmiyorsa indirme 2 GB'ta durdurulur. Dosya Easy2Patch sunucusu tarafından indirilir; tanımlı proxy kullanılır. İsteğe bağlı **SHA-256** alanı doldurulursa indirilen dosya bu özetle karşılaştırılır. Dosyanın bilgilerini de okumak için **İndir ve bilgileri oku**'yu kullanın (aşağıda). |
| **Ağ yolu (UNC)** | **Paylaşım yolu**nu yazıp **Erişimi sına**'ya tıklayın (ör. `\\sunucu\paylaşım\klasör\setup.msi`). Kurallar **Dosya yükle** ile aynıdır: MSI, EXE ya da içinde tek MSI / EXE bulunan ZIP; en fazla 2 GB. Easy2Patch hizmet hesabının bu paylaşımı okuma yetkisi olmalıdır. |

Kaynak doğrulandığında dosyanın boyutu, içerik türü, son değişiklik zamanı ve SHA-256 değeri gösterilir. Yüklenen ya da ağ yolundaki kurulum dosyası **çalıştırılmadan** okunur ve **Dosyadan okunan bilgiler** listelenir; bu bilgiler sonraki adımlara **kendiliğinden aktarılır**:

| Dosya | Okunan bilgiler | Nereye aktarılır |
|---|---|---|
| **MSI** | ProductName, ProductVersion, Manufacturer, ProductCode, UpgradeCode; simge (`ARPPRODUCTICON` özelliğinin gösterdiği simge, yoksa MSI'daki ilk simge) | **Uygulama adı**, **Sürüm**, **Üretici**, **Simge**; ürün kodu **Algılama › MSI ürün kodu** alanına ve kaldırma komutundaki `{code}` yer tutucusuna |
| **EXE** | Sürüm bilgileri (ürün adı, ürün / dosya sürümü, şirket adı); dosyanın en büyük simgesi (tercihen 256×256) | **Uygulama adı**, **Sürüm**, **Üretici**, **Simge** |

Yalnız boş alanlar ya da önceki dosyadan doldurulmuş alanlar değiştirilir; elle yazdığınız değer korunur. **Ürün bilgilerine uygula** okunan değerleri dolu alanların da üzerine yazar. Okunamayan bilgi boş kalır (hata verilmez). **Doğrula** URL kaynağında dosyayı indirmez, yalnız adresi denetler; bu yüzden bilgiler okunmaz ve alanlar elle doldurulur. URL kaynağında bilgileri okutmak için **İndir ve bilgileri oku**'yu kullanın.

#### URL kaynağında **İndir ve bilgileri oku**

**URL'den indir** kaynağında **İndirme adresi** (ve isterseniz **SHA-256**) yazıldıktan sonra **İndir ve bilgileri oku**'ya tıklayın. Düğmenin yanındaki **?** simgesi özeti gösterir.

- Easy2Patch sunucusu kurulum dosyasını **uygulamanın proxy ayarıyla** (**Genel ayarlar › Proxy**) indirir; internete çıkış başka bir yoldan yapılmaz. Dosya sunucunun indirme klasörüne kaydedilir.
- İndirme sürerken indirilen ve toplam boyut ile ilerleme çubuğu görünür; sunucu toplam boyutu bildirmiyorsa çubuk belirsiz ilerler. **İptal** indirmeyi durdurur ve yarım dosyayı siler.
- Biten dosya **çalıştırılmadan** okunur; **Dosyadan okunan bilgiler** ve dosya kartı (ad, boyut, SHA-256) dosya yükleme ve ağ yolundaki gibi gösterilir, alanlar yukarıdaki kurallarla doldurulur. **SHA-256** girdiyseniz ve değer tutuyorsa kartta **SHA-256 eşleşti** görünür.
- Yalnız **MSI** ya da **EXE** ve en fazla **2 GB**. Adres ZIP gösteremez (ZIP yalnız **Dosya yükle** ve **Ağ yolu** kaynaklarında kullanılır).
- **Kaydet**'te aynı dosya yeniden indirilmez; kaynak **URL** olarak kalır (adres ve SHA-256 tanımda saklanır). Dosya bir kayda bağlanana kadar sunucuda geçici durur.
- **İndirme adresi**ni ya da **SHA-256**'yı indirmeden sonra değiştirirseniz, kaynağı değiştirirseniz ya da sihirbazı kaydetmeden kapatırsanız indirilen dosya silinir; yeniden **İndir ve bilgileri oku** gerekir.
- Aynı anda yalnız birkaç indirme çalışır; sunucu meşgulse biri bitince yeniden deneyin.

İndirme başarısız olursa nedeni düz sözle yazılır (kaynak alanı bu durumda doğrulanmamış kalır, sonraki adıma geçilemez):

| Görünen ileti | Anlamı ve yapılacak |
|---|---|
| Bir indirme adresi girin / Geçerli bir http/https adresi girin | Adres boş ya da http(s) değil. |
| Adres kullanıcı adı ya da parola içeremez | Adresin başındaki `kullanıcı:parola@` kısmını kaldırın. |
| Bu adresten indirme yapılamaz (yerel makine ya da bağlantı-yerel adres) | Adres bu bilgisayarı (`127.x.x.x`, `::1`) ya da bağlantı-yerel / bulut meta veri adresini (`169.254.x.x`, `fe80::`) gösteriyor; yerel ağdaki (özel) adreslerden indirme yapılabilir. Aynı kural kaynak doğrulamasında ve kayıtta yeniden indirmede de uygulanır. |
| Desteklenen kurulum dosyaları: MSI ya da EXE | Adres ya da gelen dosya MSI / EXE değil. Adres bir yönlendirmeyle uzantısız bir yola gidiyor ve sunucu dosya adını bildirmiyorsa dosya türü anlaşılamaz; doğrudan MSI / EXE adresini kullanın. |
| İndirme adresi bir MSI ya da EXE dosyasını göstermeli | Adres bir ZIP gösteriyor; ZIP'i **Dosya yükle** ile yükleyin. |
| Kurulum dosyası 2 GB'ı aşamaz | Dosya sınırı aşıyor; indirme durdurulur. |
| İndirme adresi *kod* yanıtı verdi | Kaynak sunucu hata döndürdü (ör. 404 bulunamadı, 403 yetkisiz); adresi denetleyin. |
| Adres izin verilmeyen bir adrese yönleniyor | Yönlendirme http/https dışına ya da https'ten http'ye gidiyor. |
| Adres 10'dan fazla kez yönlendirildi | Yönlendirme döngüsü olabilir; doğrudan dosya adresini kullanın. |
| İndirme zaman aşımına uğradı | Kaynak süresinde yanıt vermedi ya da toplam indirme süresi doldu (**Dosya indirme süre sınırı (dk)** ayarı tanımlı değilse 120 dakika); sonra yeniden deneyin. |
| Kaynağa ulaşılamadı | Sunucudan adrese erişilemiyor; adresi ve **Proxy** ayarını denetleyin. |
| İndirilen dosyanın SHA-256 özeti girilen değerle uyuşmuyor | Girilen özet yanlış ya da dosya değişmiş; dosya kullanılmaz, silinir. |
| İndirme iptal edildi | **İptal**'e tıklandı. |
| URL kaynağını indirme bu sunucuda kullanılamıyor / Sunucuda çok sayıda kaynak indirmesi sürüyor / İndirme klasörü ayarı okunamadı | Sunucu tarafı: özellik kapalı, sunucu meşgul ya da **Genel ayarlar**'daki indirme klasörü okunamıyor. |

İndirmenin başlaması, bitmesi, iptali ve başarısızlığı **Kayıtlar › Etkinlik** ve olay günlüklerine 2323 (başladı), 2324 (indirildi), 2325 (iptal edildi) ve 4322 (indirilemedi) olarak yazılır; ayrıntı için bkz. [Olay kataloğu](../kayitlar/olay-katalogu.md).

### 2. Ürün bilgisi

**Uygulama adı**, **Sürüm** ve **Üretici** zorunludur. Ayrıca **Mimari**, **Kategori**, **Dil**, **Açıklama** ve **Simge** (PNG / ICO, 256×256 önerilir) girilebilir. Simge kurulum dosyasından çıkarılabildiyse önceden dolu gelir; **Simge seç** ile başka bir simgeyle değiştirebilirsiniz.

### 3. Kurulum

| Alan | Açıklama |
|---|---|
| **Kurucu türü** | **MSI** ya da **EXE (sessiz anahtarlı)**; kurulum dosyasının türüyle aynı olmalıdır (ZIP yüklendiyse içinden çıkan dosyanın türü). Tür seçildiğinde kurulum ve kaldırma komutları hazır şablonla doldurulur; **Şablona dön** şablonu geri yükler. Önceki sürümlerde MSIX / APPX, PowerShell betiği ya da ZIP + betik türüyle kaydedilmiş uygulamalar bu türle düzenlenmeye ve yayınlanmaya devam eder; yeni uygulamada bu türler seçilemez. |
| **Kurulum komutu** | Zorunlu. Yer tutucular: `{file}` (kurulum dosyası), `{code}` (MSI ürün kodu), `{vendor}` (üretici), `{name}` (uygulama adı). |
| **Kaldırma komutu** | Uygulamanın kaldırılması için komut. EXE kurucuda komutta sessiz çalıştırma anahtarı (`/S`, `/VERYSILENT`, `/quiet`, `/qn` vb.) yoksa alanın altında uyarı görünür: sessiz anahtarsız kaldırıcı, istemcide kimsenin göremediği bir onay penceresinde yanıt bekleyebilir. Anahtar kaldırıcının türüne göre değişir: NSIS `/S`, Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`, WiX `/quiet /norestart`. |
| **Çalışma bağlamı** | **Sistem**. (Önceki sürümlerde kaydedilmiş "Kullanıcı" bağlamı bir sonraki kayıtta "Sistem" olarak değiştirilir.) |
| **Yeniden başlatma** | **Gerekmez**, **Gerekebilir (3010)** veya **Bastır**. |
| **Başarılı çıkış kodları** | Virgülle ayrılmış sayılar (ör. MSI için `0,3010,1641`). |
| **Azami çalışma süresi (dk)** | Kurulumun en uzun süresi (5–720 dk). |
| **Kurulum içeriğini otomatik oluştur** | Açıkken Easy2Patch `Install.ps1`, `Uninstall.ps1` ve `Detect.ps1` betiklerini üretir; SCCM dağıtım türü ve Intune paketi bu içerikten oluşturulur. Betikler hazır şablonla gelir ve **düzenlenebilir** (aşağıya bakın). |

#### Betikleri düzenleme

**Install.ps1**, **Uninstall.ps1** ve **Detect.ps1** sekmelerinin her biri bir betik düzenleyicisidir:

* **Düzenle** / **Önizleme** — düz metin düzenleme ya da renklendirilmiş PowerShell önizlemesi.
* **.ps1 içe aktar** — kendi betiğinizi dosyadan yükler (yalnız `.ps1`, en fazla 512 KB).
* **İndir** — betiği `.ps1` dosyası olarak indirir; **Tam ekran** düzenleyiciyi büyütür.
* **Şablona dön** — o betiği hazır şablona geri döndürür.

Şablondan farklı olan betik **özelleştirildi** olarak işaretlenir; **Özet** adımında da bu işaret gösterilir. Özelleştirilen betik uygulamayla birlikte kaydedilir ve yayında şablonun yerine kullanılır: SCCM'de içerik klasörüne yazılırken, betik imzalama yapılandırıldıysa diğer betikler gibi **imzalanır** (içe aktarılan betikteki eski imza bloğu atılıp yeniden imzalanır); Intune'da paket içeriğine girer. Özelleştirilmiş betik, komut, çıkış kodu ya da algılama alanları sonradan değişse de kendiliğinden güncellenmez; değişikliklerin betiğe yansıması için **Şablona dön** kullanın. Ürüne ön / son betik tanımlanmışsa, düzenlediğiniz `Install.ps1` ve `Uninstall.ps1` şablondaki ön / son betik bölümünü korumalıdır; aksi hâlde bu betikler çalışmaz.

Otomatik üretilen betikler istemcide `%ProgramData%\Easy2Patch\Logs\<uygulama adı>.log` dosyasına günlük yazar; kurulum sorunlarında bu dosyaya bakın.

### 4. Algılama

Hedef cihazda uygulamanın kurulu olup olmadığı bu kurala göre belirlenir:

| Yöntem | Alanlar |
|---|---|
| **MSI ürün kodu** | **MSI ürün kodu** (`{XXXXXXXX-XXXX-…}`). |
| **Kayıt defteri** | **Anahtar** (ör. `HKLM:\SOFTWARE\Üretici\Uygulama`), **Değer adı**, **Karşılaştırma** ve **En düşük sürüm**. |
| **Dosya sürümü** | **Dosya yolu** (ör. `%ProgramFiles%\Üretici\Uygulama\app.exe`), **Karşılaştırma** ve **En düşük sürüm**. |
| **PowerShell betiği** | Kurulu olduğunda çıktı yazan ve 0 ile çıkan bir betik. |

### 5. Gereksinimler ve kanallar

| Alan | Açıklama |
|---|---|
| **En düşük işletim sistemi** | Windows 10 21H2'den Windows Server 2022'ye kadar seçenekler. |
| **Gerekli disk alanı (MB)** | Kurulum için gereken boş alan (varsayılan 200 MB). |
| **Process çakışması** | **Genel ayarı kullan**, **Özel ayar** (process adlarını virgülle yazın, ör. `chrome, notepad++`) veya **Kapalı**. |
| **Kanallar** | Uygulamanın hangi kanallarda kullanılacağı: **Uygulamalar (SCCM)**, **Intune Uygulamaları** ve / veya **Intune Güncellemeleri** (lisansınızın kapsadıkları). En az bir kanal seçilmelidir. Silme penceresindeki hedeften kaldırma yalnız seçili kanalların hedeflerinde yapılır. |
| **SCCM: yayından sonra otomatik dağıtım oluştur** | SCCM kanalı seçiliyse görünür. |
| **Intune: yayından sonra gruplara otomatik ata** | Intune kanalı seçiliyse görünür. |
| **Etkin** | Pasif uygulama listede görünür ama plana alınamaz ve yayınlanamaz. |

#### SCCM dağıtım türü

SCCM kanalı seçiliyse görünür. Değerler SCCM'de oluşturulan uygulamanın dağıtım türüne yazılır; yeni bir özel uygulama katalog uygulamalarıyla aynı varsayılanlarla başlar.

| Alan | Açıklama | Varsayılan |
|---|---|---|
| **Yavaş ağda içerik** | İstemci yavaş ya da güvenilmez bir sınır grubundayken içerik **dağıtım noktasından indirilip yerelde çalıştırılır** ya da **hiç indirilmez** (o ağda kurulum yapılmaz). | İndir ve yerelde çalıştır |
| **Varsayılan sınır grubunun dağıtım noktasını kullan** | İstemcinin sınır grubundaki dağıtım noktalarında içerik yoksa, varsayılan site sınır grubunun dağıtım noktasından indirilir. Kapalıyken içeriği bulamayan istemcide uygulama "içerik bekleniyor" durumunda kalır. | Açık |
| **Kurulum programı görünürlüğü** | Kurulum programının cihazda nasıl görüneceği: Gizli, Normal, Simge durumunda, Ekranı kaplamış. Sistem bağlamında çalışan kurulumun penceresini oturumdaki kullanıcı görmez. | Gizli |
| **Dağıtım türü dili** | SCCM dağıtım türüne yazılan dil kodu; en çok 5 karakter (ör. `en`, `en-US`, `tr-TR`). | `en` |

- Yavaş ağ seçimi yalnız bu uygulamaya aittir; **Ayarlar › SCCM** altındaki genel yavaş ağ ayarı özel uygulamanın seçimini değiştirmez. Ürünün **Özel ayarlar** penceresinde yavaş ağ için açıkça bir değer verdiyseniz o değer uygulanır.
- Önceki sürümlerde kaydedilmiş özel uygulamalar bu ayarları sihirbazda varsayılanlarla gösterir. SCCM'deki dağıtım türü, uygulama SCCM'de yeniden oluşturulduğunda ya da **Yeniden gönder** ile üzerine yazıldığında bu varsayılanlarla yazılır (sihirbazda sürüm numarasını değiştirip kaydetmek yalnız uygulama bilgilerini günceller); uygulamayı yeniden kaydetmeniz gerekmez.
- Dağıtım türü SCCM'e her zaman **etkin** gönderilir. Önceki sürümlerde özel uygulamaların dağıtım türü SCCM'e devre dışı olarak yazılıyordu. Bu alan SCCM konsolunda görünmez; yayın başarılı görünse de istemciler uygulamayı görmüyordu. SCCM'de zaten bulunan böyle bir uygulamayı düzeltmek için satır menüsündeki **Hedefteki nesne › Yeniden gönder** ile üzerine yazın (bkz. [Tekrar gönder (üzerine yaz)](gonderim-kurallari.md)); dağıtım türü etkin olarak yeniden yazılır, istemciler uygulamayı yeniden değerlendirir. Yalnız açıklama gibi bilgileri güncelleyen yayın dağıtım türünü değiştirmez.
- Uygulamanın SCCM'deki **Yayımlanma tarihi** kayıt anının yerel saatiyle, 24 saat biçiminde yazılır.

### 6. Özet

Girdiğiniz bilgiler, yer tutucuları doldurulmuş kurulum komutu ve içeriğe girecek betikler (düzenlenenler **özelleştirildi** işaretiyle) gösterilir. Kaydettiğinizde uygulama seçili kanallarda listelenir: "Özel uygulama kaydedildi: …". **Plana ekleme ve yayın ayrı adımlardır**; uygulamayı kaydetmek hiçbir şeyi hedefe göndermez.

## Özel uygulamayı yönetme

Özel uygulamalar listede **ÖZEL** rozetiyle görünür; **Kaynak › Özel** filtresiyle yalnız bunları listeleyebilirsiniz. Özel uygulamalarda **Eski sürüm yüklü** sütunu her zaman "—" gösterir: katalogda karşılaştırılacak bir son sürüm bulunmaz ([Liste ve filtreler](liste-ve-filtreler.md#cihaz-kapsamı-sütunları)). Satır menüsündeki **Özel uygulama** grubunda:

| İşlem | Etki |
|---|---|
| **Düzenle** | Sihirbazı mevcut değerlerle açar (**Özel uygulamayı düzenle**). Ekleyen kullanıcı ve eklenme zamanı gösterilir. |
| **Etkinleştir** / **Pasifleştir** | Pasif uygulama plana alınamaz ve yayınlanamaz; satırı soluk görünür. |
| **Sil** | Uygulamayı listeden kaldırır. Geri alınamaz. |

**Sil** penceresinde iki seçenek bulunur:

* **Hedefteki nesneyi de kaldır (SCCM / Intune)** — uygulama daha önce yayınlandıysa hedef sistemdeki nesnesi de silinir.
* **Yüklenen kurulum dosyasını sil** — sunucuya yüklenmiş kurulum dosyası da silinir.

Uygulama plandaysa "Uygulama planda; plandan da çıkarılacak" uyarısı görünür.

**Açık halka koşusu.** Silinecek özel uygulama bir halka koşusundaysa (**Halkalı dağıtım**) pencerede uyarı çıkar: "Contoso Agent 2.1 'Pilot' halkasında açık koşuda. Silerseniz koşu iptal edilir ve ürünün halka ataması kapatılır; uygulama Easy2Patch'ten tamamen silinir. Emin misiniz?" (birden çok uygulama seçiliyse uygulama başına bir satır). Koşular okunurken **Sil** düğmesi bekler; **Vazgeç** hiçbir şey silmez.

* **Onaylarsanız** uygulama silinir; ardından ürünün her kanaldaki **halka ataması kapatılır** (halka seti artık bu ürünü içermez) ve açık koşuları **İptal edildi — halkadan çıkarıldı** ile kapanır, bağlı bekleyen onaylar geri çekilir, karar geçmişine ve olay günlüğüne 2535 *Halka koşusu iptal edildi* olayı yazılır. Uygulama Easy2Patch'ten tamamen kalktığı için atama ayrıca korunmaz (hedeften kaldırmadan farkı).
* **Sunucu da korur:** silme isteği penceredeki listeye bağlı onay taşır. Sunucuda onaylanmamış açık koşu varsa (liste arada değiştiyse) uygulama silinmez: hata 409 `open_rollout_runs` ve güncel liste döner, pencere listeyi yeniden okur. Açık koşular okunamazsa hata 503 `open_runs_unverified` döner ve uygulama silinmez (hedefteki nesneye de dokunulmaz).
* **Sonradan iptal edilemezse** (koşu o anda başka bir işlemce değiştirildi, veritabanı hatası) silme sonucu değişmez; atama kapandığından zamanlanmış halka ilerletme turu (rollout-advance) kalan açık koşuyu kendiliğinden iptal eder. Kapatılan her atama için **2532 *Ürünün halka ataması değişti*** (uygulama adıyla), bir kanalda atama kapatılamaz ya da iptal edilemezse **4532 *Halka koşusu iptal edilemedi*** olayı yazılır (kanal ve uygulama adıyla). Önerisi: **Halkalı dağıtım › Koşular** sekmesinde uygulamanın koşusunun durumunu denetleyin; atama kapandıysa süren koşuyu zamanlanmış tur kapatır, kapanmıyorsa olay günlüğündeki hatayla destek ile iletişime geçin (silinmiş uygulama **Halkalı dağıtım** listesinde görünmediği için oradan "Halkadan çıkar" yapılamaz).
* **Hedeften de kaldır** seçili olmasa da kural aynıdır: kayıt silindiği için koşu sürdürülemez. Bu seçenek **kapalıyken** uygulama ve dağıtımları hedefte (SCCM / Intune) **kalır**; yalnız Easy2Patch'teki kayıt silinir, açık koşu iptal edilir ve halka ataması kapanır. Kalan dağıtımlar artık halka tarafından yönetilmez; hedef sistemde elle kaldırın ya da silmeden önce **Hedeften de kaldır**'ı seçin.
* **Servis hesapları (otomasyon):** `DELETE custom-applications/{id}` açık koşusu olan uygulamada `confirmedRunIds` taşımıyorsa 409 alır; önce `GET custom-applications/{id}/open-runs` ile listeyi okuyup `?confirmedRunIds=<kimlik>` (tekrarlanabilir) ile yeniden gönderin.

Silinmiş özel uygulamaların kayıt ve dosyalarını kalıcı olarak temizlemek için **Ayarlar › Genel Ayarlar › Bakım › Silinmiş özel ürün dosyalarını temizle** işlemini kullanın.

> [!NOTE]
> Yüklenen kurulum dosyaları (en fazla 2 GB) 4 MB'lık parçalar hâlinde gönderilir. Easy2Patch'in önünde bir ters vekil sunucu veya web uygulama güvenlik duvarı varsa istek boyutu sınırının en az 5 MB olması gerekir; aksi hâlde yükleme "Dosya yüklenemedi" hatasıyla durur.
