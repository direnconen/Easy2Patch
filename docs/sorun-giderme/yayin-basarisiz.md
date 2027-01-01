# Yayın başarısız oluyor

[English](../../docs-en/sorun-giderme/yayin-basarisiz.md)

Bir ürünün durumu **Başarısız** olduğunda nedeni üç yerde görebilirsiniz:

* ürün satırında durumun üzerine gelince görünen son ileti,
* ürün ayrıntısındaki **Yayın geçmişi**,
* **Kayıtlar › Yayın** sekmesinde ilgili biletin **Biletteki ürünler** listesi ([Yayın kayıtları](../kayitlar/yayin-kayitlari.md)).

## Sık nedenler

| İleti / durum | Neden | Çözüm |
|---|---|---|
| İndirme hatası, "İçerik indirmede yeniden deneme" uyarıları | Easy2Patch sunucusu üretici adresine ulaşamıyor. | İnternet erişimini ve **Proxy** ayarını kontrol edin ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |
| SSL / sertifika hatası | Üretici adresinin sertifikası sunucuda güvenilir değil ya da proxy SSL denetimi yapıyor. | Proxy'nin kök sertifikasını sunucuya güvenilir olarak ekleyin; **Yalnızca güvenilir SSL siteleri**'ni kapatmak son çaredir ([Genel](../ayarlar/genel-ayarlar/genel.md)). |
| İndirme süre sınırı aşıldı / işlem zaman aşımına uğradı | Paket büyük ya da bağlantı yavaş. | **Dosya indirme süre sınırı (dk)** ve **İşlem başına zaman aşımı (sn)** değerlerini artırın. |
| "İçerik özeti tutmadı", yeniden indirme | İndirilen dosya katalogdaki SHA-256 değeriyle eşleşmedi (bozuk indirme ya da araya giren bir cihaz dosyayı değiştiriyor). | Easy2Patch dosyayı otomatik yeniden indirir. Sürerse ağdaki içerik filtreleme / antivirüs ağ geçidini kontrol edin. |
| Disk dolu | İndirme sürücüsünde yer kalmadı. | **Bakım** sayfasından geçici klasörü temizleyin ya da indirme sürücüsünü değiştirin ([Bakım](../ayarlar/genel-ayarlar/bakim.md)). |
| İçerik paylaşımına yazılamadı (SCCM) | Hizmet hesabının içerik kaynak paylaşımında yazma izni yok. | Paylaşım ve NTFS izinlerini verin ([Uygulama dağıtımı](../ayarlar/dagitim-ayarlari/uygulama.md)). |
| Dağıtım hedefi bulunamadı | Ayarlardaki koleksiyon / grup hedef sistemde yok (silinmiş ya da yeniden adlandırılmış). | Dağıtım ayarlarında veya ürünün özel ayarlarında hedefleri yeniden seçin. |
| "WSUS'ta x64 mimari algılayıcısı yok" / "… x86 mimari algılayıcısı yok" (WSUS) | Paketin ön koşulu olan Microsoft algılayıcısı (**CPU Architecture: X64 Based** / **X86 Based**) WSUS'ta yok; WSUS hiç ya da tam eşitlenmemiş. WSUS bu durumda bütün x64 (x86) paketlerini reddeder. | WSUS'u Microsoft Update ile (alt sunucuysa üst WSUS ile) eşitleyin; eşitleme bitince yayını yeniden başlatın. WSUS'un (ya da yayın öncesi denetimin) özgün metni satırdaki **Özgün ileti** bölümünde durur. |
| "Bu paketin bağlı olduğu paket WSUS'ta yayımlanmamış" (WSUS) | Ürünün ön koşul olarak bağlı olduğu paket WSUS'ta yok. Satırda bağımlı paketin adı ve ürün sayfasına bağlantı görünür. | Önce bağımlı paketi aynı kanalda yayımlayın, ardından bu ürünü yeniden yayımlayın; bağımlılık ürünün özelleştirmesindeki **Ön koşullar**'dan da kaldırılabilir. |
| CAB boyutu sınırı (WSUS) | Kurulum dosyası **Yerel yayın en büyük CAB boyutu**'ndan büyük. | WSUS bağlantı sayfasında değeri artırın (en çok 2047 MB) ([WSUS](../ayarlar/baglanti-ayarlari/wsus.md)). |
| İmza sertifikası yok / süresi dolmuş | WSUS imza sertifikası veya yayın imza sertifikası eksik ya da süresi dolmuş. | **Sertifika** sayfasında sertifikayı ayarlayın veya yenileyin ([Sertifika](../ayarlar/yonetim/sertifika.md)). |
| "… bağlantısı yapılandırılmamış." | Hedef sistemin bağlantısı tanımlı değil. | [Bağlantı yapılandırılmamış](baglanti-yapilandirilmamis.md) |
| HTTP 500 (SCCM / WSUS) | Yardımcı uygulama havuzu sorunu. | [SCCM/WSUS yardımcısı](sccm-wsus-yardimcisi.md) |
| "Ön koşul sağlanmadı" | Çalışma başlamadan bir ön koşul eksik (ör. bağlantı, sertifika, ayar); iletide neden ve öneri yazar. | İletideki öneriyi uygulayın. |
| Pasif özel uygulama | "Özel uygulama pasif; plana eklemek veya yayınlamak için önce etkinleştirin." | Satır menüsünden **Etkinleştir**. |
| "Yayın başarısız: SCCM uygulamayı oluşturmadı" / "… mevcut uygulamanın üzerine yazmadı" — ardından SCCM'in hata metni (SCCM) | SCCM uygulamayı oluşturmayı ya da üzerine yazmayı reddetti (ör. izin, nesne kilidi, içerik kaynağı, bağlantı kopması). Ürün dağıtılmaz; üzerine yazma reddinde mevcut uygulama ve dağıtımları değişmez. | Satırdaki SCCM hata metnine göre nedeni giderip yeniden yayınlayın. Ayrıntı **Kayıtlar › Olaylar**'da olay **5101**'dedir (adım, neden, hata). |
| "Yayın başarısız: bir hata bu ürünün yayınını durdurdu" — ardından hata metni (SCCM) | Yayın sırasında beklenmeyen bir hata oluştu. Ürün dağıtılmaz. | Hata metnine göre nedeni giderip yeniden yayınlayın; sürerse olay **5101** ayrıntısıyla destek ekibine başvurun. |
| "Yayın tamamlanmadı: uygulama SCCM'de var ama sonraki bir adım başarısız oldu" — ardından hata metni (SCCM) | Uygulama SCCM'de oluşturuldu ya da üzerine yazıldı, ama sonraki bir adım (takip, içerik dağıtımı, eşitleme) düştü. Ürün dağıtılmadı. | Nedeni giderip yeniden yayınlayın; dağıtmak için **Yayınla ve dağıt** kullanın. Sonraki yayın SCCM'deki aynı uygulamayı kullanır, kopya oluşturulmaz. |
| "Yayın tamamlanmadı: uygulama SCCM'de var ama Easy2Patch takip kaydını tamamlayamadı" (SCCM) | Uygulama SCCM'e yayınlandı ama takip kaydı yazılamadı ya da içerik paketi henüz bulunamadı. İçerik dağıtılmadı ve ürün dağıtılmadı. | Bir işlem gerekmez: sonraki yayın ya da SCCM eşitlemesi kaydı tamamlar, kopya oluşturulmaz. Sürerse SCCM veritabanı bağlantısını denetleyin; ayrıntı olay **5121**'dedir. |
| "Dağıtım atlandı: ürün bu koşuda yayınlanamadı" — ardından yayın hatası (SCCM) | Dağıtım adımı, yayını başarısız olan ürünü dağıtmaz; asıl neden satırda yazan yayın hatasıdır. | Yayın hatasını giderip ürünü yeniden yayınlayın. |
| "Yayın başarısız: Intune uygulamayı oluşturmadı" — ardından Intune / Graph hata metni (Intune) | Intune uygulamayı oluşturmayı reddetti (ör. izin, geçersiz uygulama tanımı, içerik depolama ya da işleme hatası). Ürün dağıtılmaz. | Satırdaki hata metnine göre nedeni giderip yeniden yayınlayın ([ayrıntı](#intune-yayınındaki-iletiler)). |
| "Yayın başarısız: Intune mevcut uygulamayı güncellemedi" — ardından hata metni (Intune) | Intune mevcut uygulamanın içeriğini yenilemeyi reddetti. Mevcut uygulama ve atamaları korunur. | Hata metnine göre nedeni giderip yeniden yayınlayın. |
| "Yayın durduruldu: … mevcut Intune uygulaması bu koşuda doğrulanamadı" (Intune) | Intune uygulama listesi eksiksiz okunamadı (geçici Graph hatası); kopya oluşmasın diye yeni uygulama oluşturulmadı. | Genellikle bir işlem gerekmez, sonraki yayın yeniden dener. Sürerse Intune bağlantısını sınayın ([Intune bağlantısı](../ayarlar/baglanti-ayarlari/intune.md)). |
| "Yayın durduruldu: takip edilen Intune uygulamasının durumu okunamadı" (Intune) | Takip edilen uygulamanın durumu okunamadı; kopya oluşmasın diye yeniden yayınlanmadı. | Genellikle bir işlem gerekmez, sonraki yayın yeniden dener. Sürerse Intune bağlantısını sınayın. |
| "Yayın başarısız: önceki Intune uygulaması kaldırılamadı" (Intune) | **Yeni sürüm geldiğinde** "önceki uygulamayı sil" seçiliyken önceki uygulama Intune'dan silinemedi (ör. başka bir uygulama ona bağlı ya da onun yerine geçiyor). İkinci uygulama oluşturulmadı. | Önceki uygulamanın ilişkilerini Intune'da denetleyip kaldırın ve yeniden yayınlayın. |
| "Atlandı: Intune'da bu ürüne ait olabilecek, Easy2Patch izi taşıyan ama takibe alınmamış bir uygulama var" (Intune) | Damga öncesi bir sürümün yayınladığı uygulama olabilir; yayın karar bekliyor, yeni uygulama açılmadı. Ürün **Eşleşme bekliyor** görünür; hata değildir. | **Eşleşme adayları** penceresinden karar verin ([Eşleşme bekliyor: yayın kapısı](../yazilim-yonetimi/intune-uygulamalari.md#eşleşme-bekliyor-yayın-kapısı)). |
| "Koşu bu ürün bitmeden sona erdi" | Ürün süre sınırı içinde bitmedi ya da yayın süreci kesildi (zaman aşımı / yeniden başlatma). Yalnız bu durumda yazılır; başarısız bir yayın kendi nedeniyle görünür. | Sonraki koşuda yeniden denenir. Sık oluyorsa **İşlem başına zaman aşımı (sn)** değerini artırın. |

### SCCM yayınında başarısızlık nasıl sayılır

* SCCM'in uygulamayı oluşturmayı ya da üzerine yazmayı reddetmesi ve yayında oluşan bir hata ürünü **Başarısız** yapar; ürün **Yayınlandı** sayılmaz ve **Yayınla ve dağıt**'ta dağıtım adımına geçmez. Bilette ürünün satırında çevrilmiş neden ve ardından SCCM'in kendi hata metni görünür (paket kimliği yazılmaz).
* **Yayınla ve dağıt**'ta dağıtım adımı yalnız bu koşuda yayını başarılı olan (yayınlanan ya da zaten yayınlı) ürünleri dağıtır ve yayını yeniden denemez; ikinci bir yayın kaydı oluşmaz.
* SCCM yanıtı kaybolsa bile (uygulama oluştu ama Easy2Patch'e "başarılı" yanıtı ulaşmadı) sonraki yayın aynı ürün damgası ve sürümüyle takip dışı kalan uygulamayı bulup yeniden kullanır; ikinci bir kopya oluşturulmaz ve hiçbir uygulama silinmez.

### Intune yayınındaki iletiler

* Intune'un uygulamayı oluşturmayı ya da güncellemeyi reddetmesi ürünü **Başarısız** yapar; ürün **Yayınlandı** sayılmaz. Bilette ürünün satırında çevrilmiş cümle (Türkçe, İngilizce ya da Almanca; ne yapılmadığını söyler) ve ardından Intune'un ya da Graph'ın kendi hata metni görünür. Aynı metin olay günlüğündeki ilgili olayda da bulunur.
* Hata metni yerine nedeni anlatan bir ifade görünebilir: Intune isteği reddetti ya da yanıt vermedi, içerik Intune'un depolama alanına yüklenemedi, Intune yüklenen içeriği işleyemedi, takip kaydı yazılamadı ya da okunamadı, Intune uygulama listesi eksiksiz okunamadı, uygulamanın Intune'da ilişkili bir uygulaması var, Intune paketleme araçları geçersiz ya da eksik, gerekli lisans bilgisi eksik. İfade neden olarak iletinin sonunda yazar.
* Microsoft Graph'ın geçersiz istek (400) yanıtı kalıcı bir hata sayılır: sonraki turda kendiliğinden düzelmez. Özel uygulamada uygulama tanımını (kurulum / kaldırma komutları, algılama kuralı) denetleyin; katalog ürününde hata sürerse Easy2Patch desteğine (support@easy2patch.com) Graph hata metniyle başvurun.
* "… doğrulanamadı", "… durumu okunamadı" ve "… kaldırılamadı" iletilerinde Easy2Patch bilerek ikinci bir uygulama oluşturmaz; bu iletiler uygulamanın Intune'da zaten var olabileceği durumlarda kopyayı önler.

### WSUS ön koşul denetimi

* Easy2Patch, kurulum dosyasını indirmeden ve paketi WSUS'a göndermeden önce ön koşullarının (mimari algılayıcısı ve bağımlı paketler) WSUS'ta bulunup bulunmadığını WSUS veritabanından salt okuyarak denetler. Eksik ön koşulu olan ürünün kurulum dosyası indirilmez, paket imzalanmaz ve WSUS'a gönderilmez; ürün **Başarısız** olur; satırda neden ve yapılacak iş yazar.
* WSUS'ta bulunan ön koşullar ve eksik mimari algılayıcıları aynı koşuda yeniden sorulmaz; eksik bağımlı paket her üründe yeniden sorulur (aynı koşuda yayımlanmış olabilir). WSUS veritabanı okunamazsa (bağlantı tanımlı değil, uzak sunucudaki Windows Internal Database) denetim atlanır ve ürün her zamanki gibi WSUS'a gönderilir; WSUS reddederse aynı neden yine gösterilir.
* Denetim kaydında (**Kayıtlar › Denetim**) bilet sonucu, ilk başarısız ürünün nedeni tanınıyorsa nedeni ve yapılacak işi yazar. Ayrıntı olay **5101**'dedir (neden "paketin ön koşulu WSUS'ta yok", öneri eşitleme ya da bağımlı paketi önce yayımlamak); WSUS paketi kendisi reddettiyse olay **5149** de yazılır.

## Yayın başarılı ama istemcide kurulmuyor

Bu durumda sorun yayında değil dağıtım veya istemci tarafındadır. Ürün ayrıntısındaki **Dağıtım durumu** bölümünde **En sık hata kodları**na bakın ([Ürün detayı](../yazilim-yonetimi/urun-detayi.md)):

* `0x800B0109` / `0x800B0004` — WSUS imza sertifikası istemcide güvenilir değil.
* `0x87D00324` — kurulum bitti ama algılama kuralı karşılanmadı (özel uygulamalarda algılama kuralını kontrol edin).
* `0x87D00607` — dağıtım noktasında içerik yok (içerik dağıtımını kontrol edin).
* `0x87D00325` — kaldırma bitti ama uygulama hâlâ algılanıyor (aşağıdaki "Kaldırma tamamlanmıyor" bölümüne bakın).
* `0x80070652` — istemcide başka bir kurulum sürüyor; sonraki denemede düzelir.
* `0x80070BC2` — kurulum tamamlandı, yeniden başlatma bekliyor.

## Kaldırma tamamlanmıyor

Katalog ürünlerinin kaldırması SCCM ve Intune'da Easy2Patch dağıtım aracıyla (`E2PDTTool.exe /u`) yapılır. Araç ürünün kaldırma komutunu istemcinin kayıt defterindeki kaldırma girdisinden alır ve şu sırayla seçer:

1. Ürünün özel ayarında kaldırma komutu bir **şablonsa** (ör. `{UninstallString} /S`) önce şablon cihazdaki değerlerle çözülüp çalışır ([Kaldırma komutu şablonu](../yazilim-yonetimi/ozel-ayarlar.md#kaldırma-komutu-şablonu)). Çözülemezse ya da kaldırıcı yanıt bekleyip kapatılırsa aşağıdaki sıraya geçilir.
2. Ürünün sessiz kaldırma komutu (`QuietUninstallString`) varsa o çalışır.
3. Ürün MSI ise `msiexec /x {ürün kodu} /qn` çalışır.
4. Yalnız normal kaldırma komutu (`UninstallString`) varsa araç kaldırıcının türünü dosyadan tanır ve sessiz anahtarı ekler: NSIS `/S`, Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`, WiX `/uninstall /quiet /norestart`, MSI tabanlı kaldırıcılar `msiexec /x`.
5. Tür dosyadan tanınmazsa ve kaldırıcı ayrı bir kaldırma dosyasıysa, katalogdaki sessiz kurulum anahtarından çıkarılan kurucu türünün tek sessiz anahtarı eklenir (install4j `-q` ve BitRock `--mode unattended` yalnız bu adımla gelir; özel ayardaki **Katalogdan sessiz kaldırma anahtarı** ile kapatılabilir). Bu da yoksa komut olduğu gibi çalışır; birçok kaldırıcı anahtarsız da sessiz çalışır.
6. Kayıt defterinde girdi bulunamazsa paketteki kaldırma parametresi kurulum dosyasıyla birlikte kullanılır.

Araç kaldırıcının başlattığı bütün süreçleri bekler; kendini geçici klasöre kopyalayıp hemen çıkan kaldırıcılarda (ör. NSIS) da kaldırma bitene kadar sonuç dönmez. Kaldırıcı başarılı döndükten sonra kaldırma girdisinin gerçekten silindiği denetlenir. Kaldırıcı yeniden başlatma isterse (`3010`, `1641`) kod olduğu gibi döner; girdi yeniden başlatmada silinebileceği için denetlenmez.

| Durum | Çıkış kodu (Intune biçimi) | Günlükte |
|---|---|---|
| Kaldırıcı yanıt bekledi: pencere gösterip 60 saniye boyunca (pencere yoksa 5 dakika) hiçbir işlem yapmadı ve ürün hâlâ kayıtlı. Bu denetim yalnız cihazda kaldırma kaydı varken ve komut msiexec değilken yapılır | `19301` (`0x80074B65`) | "waiting for user input"; kaldırıcı ve başlattığı süreçler kapatılır |
| Kaldırıcı başarılı döndü ama ürün hâlâ kayıtlı (ör. açık bir uygulama dosyayı kilitledi) | `19302` (`0x80074B66`) | "the application is still registered" |
| Kaldırma üst sürede bitmedi: 30 dakika; msiexec ile kaldırmada 60 dakika | `19303` (`0x80074B67`) | süre ve süreç adları; kaldırıcı ve başlattığı süreçler kapatılır. msiexec'te işlem kapatılmaz ("the process was NOT closed"), Windows Installer çalışmayı sürdürüyor olabilir |
| Özel ayardaki şablon bu cihazda çözülemedi. Kaldırma kaydı varsa aracın kendi sırası denendi ve o da başarısız oldu; kayıt yoksa başka bir şey denenmez | `19304` (`0x80074B68`) | "template (product setting) skipped" ve nedeni |
| Kaldırma komutu başlatılamadı ya da boş | `1603` | başlatma hatası |

Windows Installer işlemi sürerken (`msiexec`) ya da kaldırıcı işlemci veya disk kullanırken bekleme kesilmez; yavaş ama çalışan kaldırma yarıda bırakılmaz. Bu kurallar yalnız kaldırmada geçerlidir; kurulum en çok 60 dakika bekler ve kurucu süreci kapatılmaz.

Ne yapılır:

* Sebep ürün ayrıntısındaki **Dağıtım durumu** bölümünde kodun yanında yazar; cihaz sayısına tıklayınca o sebeple süzülmüş cihaz listesi açılır ([Ürün ayrıntısı](../yazilim-yonetimi/urun-detayi.md)). Aynı kodlar SCCM'de **Uygulama Deployment Durumu** raporunun hata kodları grafiğinde ve hatalı makineler tablosunda, Intune'da **Uygulama Kurulum Durumu** raporunda anlamı ve önerilen işlemle görünür; birden çok ürünü birlikte görmek için raporu kod ya da uygulama süzgeciyle açın ([Rapor kataloğu](../raporlar/rapor-katalogu.md)). Ayrıntı istemcideki dağıtım aracı günlüğündedir ([Günlük dosyalarının yeri](gunluk-dosyalari.md)).
* Kaldırıcı yanıt bekliyorduysa (`19301`) ürünün özel ayarlarında **Kaldırma komutu** alanına bir şablon yazın (ör. `{UninstallString} /S` ya da `"{InstallLocation}\uninst.exe" /quiet`). Şablon her cihazda o cihazın kaldırma kaydıyla çözülür, kurulum klasörü değişse de tutar ([Kaldırma komutu şablonu](../yazilim-yonetimi/ozel-ayarlar.md#kaldırma-komutu-şablonu)). `~` ile başlayan doğrudan komut da kullanılabilir; ancak yolu sabittir ve dağıtım aracının süreç kapatma ve "kaldırıldı mı" denetimi çalışmaz.
* Şablon çözülemediyse (`19304`) günlükteki "template (product setting) skipped" satırı nedenini yazar (değer yok, joker birden çok anahtara uydu, anahtar korunmuyor ya da kaldırıcı dosyası yok).
* Ürün açıkken kaldırma yarıda kaldıysa ürünün süreç adlarını süreç çakışması ayarına ekleyin ya da kullanıcının ürünü kapatmasını isteyin ([Process Çakışması](../yazilim-yonetimi/process-cakismasi.md)).
* Kaldırma girdisi silindiği halde `0x87D00325` sürüyorsa kaldırıcı ürün dosyalarını yerinde bırakmış ve algılama kuralı dosyaya bakıyor olabilir; istemcide ürün klasörünü denetleyin.

Ayrıntılı analiz için raporları kullanın: "Uygulama Deployment Durumu", "Update Kurulum Hataları ve Hata Kodları" (SCCM) veya "Kurulum Hataları ve HRESULT Analizi" (WSUS) ([Rapor kataloğu](../raporlar/rapor-katalogu.md)).

## Bildirim almak

"Yayın başarısız", "Ürün yayınlanamadı" ve "Dağıtım başarısız" hazır uyarı kurallarıyla başarısız yayınlardan e-posta veya Teams ile haberdar olun ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).
