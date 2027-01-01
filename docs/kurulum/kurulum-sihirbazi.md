# Kurulum sihirbazı

[English](../../docs-en/kurulum/kurulum-sihirbazi.md)

Kurulum programı Easy2Patch dosyalarını sunucuya bıraktıktan sonra **kurulum sihirbazı** Easy2Patch'i çalışır duruma getirir: IIS sitesi, veritabanı, Active Directory bağlantısı, `root` parolası ve yöneticiler. Sihirbaz site klasöründeki `Easy2Patch.Setup.exe` dosyasıdır.

> [!NOTE]
> Veritabanını yükseltmek için sihirbaz gerekmez: yeni sürüm ilk açıldığında veritabanını kendisi yükseltir ([Veritabanı oluşturma ve yükseltme](veritabani.md)). Yükseltmeden sonra sihirbazın **Yükseltme** seçeneği yalnız kurulum bilgilerini günceller.

## Sihirbazı başlatma

* Kurulum programı, kurulum bittiğinde sihirbazı kendiliğinden açar.
* Elle başlatmak için site klasöründeki `Easy2Patch.Setup.exe` dosyasına sağ tıklayın ve **Yönetici olarak çalıştır**'ı seçin.
* Sihirbaz bir tarayıcı penceresinde açılır. Bu sayfa yalnızca aynı sunucudan (`127.0.0.1`) erişilebilir ve her açılışta değişen tek kullanımlık bir anahtarla korunur. Pencereyi kapatırsanız sihirbazı yeniden başlatın.
* Kurulum programı yükseltmeden sonra sihirbazı ekransız da çalıştırabilir: `Easy2Patch.Setup.exe --upgrade` yalnız kurulum bilgilerini günceller ve çıkar.
* Arayüz dili sağ üstten değiştirilebilir (Türkçe, English, Deutsch). Her alanın yanındaki **?** işareti alanın ne işe yaradığını, alabileceği değerleri ve varsayılanını gösterir.

## Senaryolar

İlk adımda senaryoyu seçersiniz:

| Senaryo | Ne zaman | Fark |
|---|---|---|
| **Yükseltme** | Easy2Patch bu sunucuda zaten kurulu ve yeni sürümün dosyaları kopyalandı. Kurulu sistem algılandığında bu seçenek hazır seçili gelir. | Hiçbir şey sorulmaz. Sihirbaz mevcut IIS, veritabanı ve Active Directory bilgilerini okur, kayıt defterindeki kurulum bilgilerini ve yükseltme tarihini günceller ve kapanır. Veritabanına, IIS'e ve ayar dosyalarına yazmaz. Okunamayan bilgi uyarı olarak gösterilir, eski değer korunur. |
| **Yeni kurulum** | Easy2Patch bu sunucuya ilk kez kuruluyor. | Veritabanı yoksa oluşturulur. Active Directory, `root` parolası ve yöneticiler sıfırdan girilir. |
| **Kurtarma** | Easy2Patch yeniden kuruldu ve var olan bir Easy2Patch veritabanı (ör. yedekten geri yüklenmiş) kullanılacak. | Veritabanı oluşturulmaz. Active Directory ayarları ve yöneticiler veritabanından okunur; isterseniz değiştirebilirsiniz. Yeni bir `root` parolası belirlemek zorunludur. |

## Adımlar

### 1. IIS

| Alan | Açıklama | Varsayılan |
|---|---|---|
| **Site adı** | IIS sitesinin adı. | `Easy2Patch` |
| **Ana bilgisayar adı** | Kullanıcıların tarayıcıya yazacağı DNS adı (ör. `e2p.sirket.local`). | Boş |
| **HTTP bağlantı noktası** | 1–65535. | 80 |
| **SSL bağlamasını etkinleştir** | HTTPS bağlaması ekler; HTTP bağlaması da kalır (iki bağlantı noktası farklı olmalıdır). | Kapalı |
| **HTTPS bağlantı noktası** | 1–65535 (SSL açıksa). | 443 |
| **Sertifika** | Yerel bilgisayarın Kişisel deposundaki, özel anahtarı olan sunucu sertifikası. Ana bilgisayar adı sertifikada yoksa uyarı verilir. | — |
| **Sunucu Adı Belirtme (SNI) iste** | Aynı bağlantı noktasında birden çok HTTPS sitesi varsa gerekir. | Ana bilgisayar adı girildiyse açık |
| **Uygulama havuzu kimliği** | **Yerel Sistem** ya da **Özel hesap**. Özel hesap `ETKİALANI\kullanıcı` veya `kullanıcı@alanadi.com` biçiminde yazılır ve parolası sınanır. | Yerel Sistem |

**HSTS** bölümü yalnız SSL açıkken görünür ve önerilen değerlerle gelir; isterseniz değiştirebilirsiniz:

| Alan | Açıklama | Önerilen |
|---|---|---|
| **Etkinleştir** | Tarayıcıya siteyi bir süre yalnız HTTPS ile açmasını bildirir. | Açık |
| **Max-Age** | Tarayıcının bu kuralı hatırlayacağı süre, saniye (0–63072000). Easy2Patch'in kendi gönderdiği değerle aynı olmalıdır; farklıysa uyarı gösterilir. 0, tarayıcıya kuralı unutmasını söyler. | 31536000 (1 yıl) |
| **Alt etki alanlarını dahil et** | Kural, ana bilgisayar adının tüm alt etki alanlarına da uygulanır. Etki alanınızdaki diğer sitelerin hepsi HTTPS değilse açmayın. | Kapalı |
| **Preload** | Tarayıcıların hazır HSTS listesine girmeye izin verir; geri alınması zordur. Alt etki alanları açık ve Max-Age en az 1 yıl olmalıdır. | Kapalı |
| **HTTP'yi HTTPS'e yönlendir** | HTTP ile gelen istekleri HTTPS adresine yönlendirir. | Açık |

IIS sürümünüz HSTS ayarını desteklemiyorsa uyarı gösterilir ve kurulum bu ayar olmadan sürer.

Sihirbaz site, uygulama havuzları (`Easy2Patch` ve SCCM/WSUS yardımcısı için `ConfigMgr`), `/ConfigMgr` ve `/WSUS` uygulamaları ile bağlamaları yoksa oluşturur, varsa günceller. Ayarların tamamı [Site klasörü, IIS ve Easy2Patch servisi](site-klasoru-ve-iis.md) sayfasındaki değerlerdir. Seçtiğiniz bağlantı noktasını başka bir site kullanıyorsa bu adımda hata gösterilir.

### 2. Veritabanı

| Alan | Açıklama | Varsayılan |
|---|---|---|
| **Sunucu adı** | SQL Server örneği (ör. `SQL01` ya da `SQL01\ORNEK`). | — |
| **Bağlantı noktası** | 1–65535. | 1433 |
| **Veritabanı adı** | Easy2Patch veritabanı. | `Easy2Patch` |
| **Kimlik doğrulama** | **Windows** (sihirbazı çalıştıran hesap) ya da **SQL** (kullanıcı adı ve parola). | Windows |
| **Veri dosyası klasörü** / **Günlük dosyası klasörü** | Yalnız yeni kurulumda; veritabanı dosyalarının SQL Server makinesindeki yeri. | SQL Server'ın varsayılan klasörleri |

**Bağlantıyı sına** düğmesi sunucu sürümünü, veritabanının varlığını ve yetkinizi denetler ve gereken yetkiyi ekranda yazar:

| Durum | Gereken yetki |
|---|---|
| Yeni kurulum, veritabanı yok | `sysadmin` (veritabanı oluşturulur) |
| Veritabanı var (yeni kurulum ya da kurtarma) | Veritabanında `db_owner` |

Yeni kurulumda veritabanı zaten varsa ve içinde Easy2Patch tabloları bulunuyorsa uyarı gösterilir; bu durumda **Kurtarma** senaryosunu kullanın. Kurtarmada veritabanı yoksa ilerleyemezsiniz.

Uygulama havuzu kimliği için SQL Server'da bir oturum açma hesabı yoksa sihirbaz oluşturur ve veritabanında `db_owner` yapar. Yerel Sistem kimliği, SQL Server aynı sunucudaysa `NT AUTHORITY\SYSTEM`, başka sunucudaysa bilgisayar hesabı (`ETKİALANI\SUNUCU$`) olarak eklenir. Bu işlem için yetkiniz yetmezse sihirbaz uyarı verir ve veritabanı yöneticinizin çalıştıracağı komutu gösterir.

Bağlantı dizesi `appsettings.json` dosyasına şifreli yazılır; düz metin olarak hiçbir yerde saklanmaz.

### 3. Active Directory

| Alan | Açıklama | Varsayılan |
|---|---|---|
| **Etki alanı FQDN** | ör. `sirket.local`. | — |
| **Güvenli / Güvenli değil** | Güvenli seçenek LDAPS kullanır. | Güvenli |
| **Bağlantı noktası** | 1–65535. Güvenli için 636, güvenli değil için 389. | 636 |
| **Kimlik doğrulama** | Etki alanını belirli bir hesapla okumak için. Kullanıcı adı `ETKİALANI\kullanıcı` veya `kullanıcı@alanadi.com` biçiminde olmalıdır. | Kapalı |

**Bağlantıyı denetle** etki alanına bağlanır ve NetBIOS adını okur. Kurtarmada değerler veritabanından gelir. Saklı parola gösterilmez; parola alanını boş bırakırsanız saklı parola korunur.

### 4. Yöneticiler

* **Root parolası** ve **Parolayı onayla**: en az 8 karakter; iki alan aynı olmalıdır. `root`, kimlik ve giriş ayarlarını düzeltmek için kullanılan acil durum hesabıdır ([İlk giriş](../baslarken/ilk-giris.md)). Kurtarmada yeni parola zorunludur; eski parola geri getirilemez.
* **AD araması**: arama kutusuna en az bir karakter yazıp **Ara**'ya tıklayın. Sonuçlardan kullanıcı ya da grupları **Ekle** ile seçili listeye alın. En az bir yönetici seçilmelidir.
* Seçilen kullanıcı ve gruplar **Administrator** rolüne eklenir. Kurtarmada liste veritabanından gelir; listeden çıkardığınız kayıt rolden kaldırılır. Diğer roller daha sonra **Ayarlar › Yönetim › Roller** sayfasından yönetilir ([Roller](../ayarlar/yonetim/roller.md)).

### 5. Ön koşullar

Sihirbaz sunucuyu ve girdiğiniz değerleri denetler. Her satırın sonucu üç düzeyden biridir:

| Düzey | Anlamı |
|---|---|
| **Bilgi** | Yalnız bilgi; devam edebilirsiniz. |
| **Uyarı** (sarı) | Önerilen bir ayar eksik; devam edebilirsiniz. |
| **Hata** (kırmızı) | Kurulum bu durumda çalışmaz; düzeltip **Yeniden çalıştır**'a tıklayın. Hata varken ilerleyemezsiniz. |

Denetlenenler: yönetici yetkisi, işletim sistemi sürümü, çalışma zamanı ve IIS modülü, IIS sürümü ve gerekli IIS özellikleri, IIS hizmetinin çalışması, bağlantı noktaları, sertifika, SQL Server sürümü ve yetkiler, veritabanı klasörleri, Active Directory bağlantısı, uygulama havuzu hesabı, paket bütünlüğü (sihirbaz ile uygulamanın sürümleri aynı olmalı) ve ayar dosyaları. Eksik bir Windows ya da IIS özelliği sihirbaz tarafından kurulmaz; adıyla listelenir. Kurmak için [Kurulum ön koşulları](on-kosullar-powershell.md) sayfasına bakın.

### 6. Özet ve uygulama

**Özet** adımı tüm seçimleri gösterir (parolalar gösterilmez). **Uygula** ile sihirbaz şu sırayla çalışır ve her adımın durumunu canlı gösterir:

1. Uygulama havuzları durdurulur ve site bakım sayfasına alınır.
2. Yeni kurulumda veritabanı verdiğiniz klasörlerde oluşturulur.
3. Ayar dosyaları yazılır; veritabanı şeması kurulur ya da yükseltilir (veritabanı yedeği alınmaz; yükseltmeden önce kendi yedeğinizi alın); Active Directory ayarı, `root` parolası ve yöneticiler kaydedilir.
4. Uygulama havuzu kimliğinin veritabanı yetkisi verilir.
5. IIS sitesi, havuzlar, bağlamalar ve dosya izinleri ayarlanır; Windows olay günlüğü kaynağı kaydedilir.
6. Site başlatılır ve sağlık adresleri yanıt verene kadar beklenir.
7. Kurulum bilgileri kayıt defterine yazılır.

Bir adım başarısız olursa ayrıntısı ve öneri gösterilir; veritabanı hiçbir koşulda silinmez. Sorunu giderip **Geri** ile ilgili adıma dönebilir ve yeniden uygulayabilirsiniz. Başarılı olduğunda sitenin adresi gösterilir; **Bitir** sihirbazı kapatır.

## Kayıt defterine yazılanlar

Sihirbaz kurulum bilgilerini `HKEY_LOCAL_MACHINE\SOFTWARE\Easy2Patch` anahtarına yazar. Kullanıcı adları ve parolalar yazılmaz; anahtardaki diğer değerlere dokunulmaz.

| Değer | İçerik |
|---|---|
| `InstallPath`, `Version`, `SetupMode`, `SchemaVersion` | Site klasörü, kurulu sürüm, son senaryo (New / Recover / Upgrade), veritabanı şema sürümü |
| `InstallDate`, `UpgradeDate`, `RecoverDate` | İlk kurulum, son yükseltme ve son kurtarma zamanı (UTC) |
| `SiteName`, `HostName`, `HttpPort`, `SslEnabled`, `HttpsPort`, `RequireSni`, `CertificateThumbprint`, `AppPoolName`, `AppPoolIdentityType` | IIS ayarları |
| `HstsEnabled`, `HstsMaxAge`, `HstsIncludeSubDomains`, `HstsPreload`, `HttpsRedirect` | HSTS ve HTTP→HTTPS yönlendirme ayarları |
| `SqlServer`, `SqlPort`, `DatabaseName`, `SqlAuthentication`, `DataFilePath`, `LogFilePath` | Veritabanı ayarları |
| `DomainFqdn`, `DomainPort`, `DomainSecure` | Active Directory ayarları |

## Sihirbazın kendi dosyaları

| Dosya | İçerik |
|---|---|
| `Easy2Patch.Setup.json` (site klasörü) | Sihirbazın ayarları: ön koşul eşikleri, varsayılan değerler, sihirbaz sayfasının bağlantı noktası (0 = boş bir bağlantı noktası seçilir), boşta kapanma süresi, varsayılan dil. Müşteriye özgü bilgi içermez; her yeni sürümle güncellenir. |
| `Logs\Easy2Patch.Setup.log` | Sihirbaz günlüğü. Parola ve bağlantı dizesi yazılmaz. |
| `%ProgramData%\Easy2Patch\Setup\history.json` | Her çalıştırmanın kısa kaydı (zaman, senaryo, sürüm, sonuç). |

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| Sihirbaz açılmıyor ya da yetki hatası veriyor | Dosyayı **Yönetici olarak çalıştır** ile başlatın. |
| Tarayıcı açılmadı | Sihirbaz penceresinde yazan adresi aynı sunucudaki tarayıcıya yapıştırın. |
| "Sürümler uyuşmuyor" hatası | Site klasörüne paketin tamamı kopyalanmamış. Paketi yeniden kopyalayın. |
| Veritabanı adımında yetki hatası | Ekranda yazan yetkiyi (`sysadmin` ya da `db_owner`) veritabanı yöneticinizden isteyin ya da SQL kimlik doğrulamasıyla yetkili bir hesap kullanın. |
| Site açılmıyor | [Kurulumu doğrulama](site-klasoru-ve-iis.md#kurulumu-doğrulama) adreslerini açın ve `Logs\` klasöründeki günlüklere bakın. |
