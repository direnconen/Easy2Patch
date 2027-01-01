# 4.0 ve 4.x sürümlerinden yükseltme

[English](../../docs-en/kurulum/yukseltme.md)

Easy2Patch 4.0.x ve 4.1.x kurulumları **yerinde** yükseltilir: aynı sunucu, aynı IIS sitesi, aynı veritabanı. Ayarlarınız, ürün planlarınız, yayın geçmişiniz ve kayıtlarınız korunur.

## Başlamadan önce

* Sunucuda **ASP.NET Core 10.0 Hosting Bundle** kurulu olmalıdır. 4.0.x sürümünün kullandığı önceki çalışma zamanını **kaldırmayın**; geri alma gerekirse ona ihtiyaç duyulur.
* Easy2Patch veritabanının ve site klasörünün güncel bir yedeğini alın ([Yedekleme önerileri](yedekleme.md)). Uygulama yükseltme sırasında veritabanı yedeği **almaz**; geri dönüş yolu sizin aldığınız yedektir.
* Yükseltmeyi, sürmekte olan bir yayın olmadığı bir zamanda yapın. Kanal sayfalarında kilit şeridi görünmemelidir.
* Yükseltmenin süresince zamanlanmış planların çalışmayacağını hesaba katın.

## Yükseltme sırasında neler olur?

Easy2Patch kurulum programı yükseltmeyi şu sırayla yapar:

1. **Durdurma:** Eski bir `Easy2PatchWorker` servisi varsa durdurulur, site çevrim dışı moda alınır ve uygulama havuzları durdurulur.
2. **Yedek:** Mevcut site ve yardımcı klasörleri (günlük ve indirme klasörleri hariç, ayar dosyaları dahil) ile IIS yapılandırması yedeklenir.
3. **Dosyalar:** Yeni dosyalar kopyalanır. `appsettings.json`, `appsettings.Production.json`, `Logs\`, `App_Data\` ve indirme klasörü korunur. Önceki sürümlerden kalan kullanılmayan klasörler kaldırılır.
4. **Ayarlar:** Ayar dosyaları korunur; yeni sürümün gerektirdiği eksik anahtarlar eklenir. Önceki sürümün herkesçe bilinen varsayılan oturum anahtarı rastgele bir anahtarla değiştirilir; bu yüzden kullanıcılar yükseltmeden sonra bir kez yeniden oturum açar. `/WSUS` yardımcı uygulaması yoksa eklenir.
5. **Başlatma:** Uygulama ilk açılışta veritabanını yükseltir ([Veritabanı oluşturma ve yükseltme](veritabani.md)). Ardından site başlatılır; zamanlayıcı web uygulamasıyla birlikte başlar.

MSI paketiyle yükseltmede eski sürüm, yeni dosyalar kopyalanmadan önce kaldırılır; `appsettings.json` ve `appsettings.Production.json` bundan önce yedeklenir ve yeni dosyalar kopyalandıktan sonra yerinde yoksa geri konur. Mevcut bir ayar dosyasının üzerine yazılmaz. Ayar dosyaları yedeklenemez ya da geri konamazsa kurulum durur ve yaptığı değişiklikleri geri alır. IIS sitesi ve uygulama havuzlarının oluşturulması bu kurala girmez: o adımda bir hata olursa kurulum tamamlanır, hata MSI günlüğüne yazılır ve adım site klasöründeki `iis-provision.cmd` ile yönetici olarak yeniden çalıştırılabilir.

MSI, eski dosyaları kaldırmadan önce siteyi bakım sayfasına alır ve çalışan uygulamanın kapanmasını en çok 60 saniye bekler; uygulama bu sürede kapanmazsa kurulum yine de sürer. Dosyalar kopyalanınca bakım sayfası kalkar ve uygulama havuzları yenilenir: uygulama ve zamanlanmış işler, kimsenin siteye girmesi beklenmeden arka planda açılır. Bunun için IIS sitesinin adı "Easy2Patch" olmalı ve IIS **Application Initialization** özelliği kurulu olmalıdır; değilse uygulama ilk ziyarette açılır. Sizin durdurduğunuz bir uygulama havuzu durmuş kalır. Kurulum yarıda kalıp geri alınırsa bakım sayfası da kaldırılır.

> [!NOTE]
> Yükseltmeden sonra site hâlâ "Easy2Patch güncelleniyor" sayfasını gösteriyorsa kurulum yarıda kesilmiştir. Kurulumu yeniden çalıştırın. Kurulum tamamlandıysa site klasöründeki ve altındaki `ConfigMgr` klasöründeki `app_offline.htm` dosyasını silin, ardından Easy2Patch uygulama havuzunu geri dönüştürün.

> [!WARNING]
> 4.2.0.1375 MSI paketi yükseltmede "Error 2613: RemoveExistingProducts action sequenced incorrectly" hatasıyla durur ve kurulumu geri alır. 4.2.0.1376 ya da daha yeni bir paketle yükseltin.

Önceki sürümlerden kalan ayrı `Easy2PatchWorker` servisi durdurulur ve devre dışı bırakılır (zamanlayıcı artık web uygulamasında çalışır). Site klasörünün dışında kalan eski servis klasörü silinmez; yedeği alınır, isterseniz elle silebilirsiniz. IIS ayarları için [Kurulum ön koşulları — PowerShell betikleri](on-kosullar-powershell.md) sayfasındaki denetim betiğini çalıştırabilirsiniz.

## Davranış değişikliği: SCCM Kurulum davranışı (process listesi)

Önceki sürümler katalogdaki process adını her SCCM yayınında dağıtım türünün **Kurulum davranışı** sekmesine yazıyordu; E2PDTTool denetimi de aynı anda çalışıyordu. Yükseltmeden sonra **Süreç çakışmasını kim yönetsin?** ayarının varsayılanı **yalnız Easy2Patch**'tir: ürünlerin sonraki yayınında Kurulum davranışı listesi boş yazılır ve Software Center'ın "Save your work…" penceresi çıkmaz. Eski davranışı sürdürmek için **Ayarlar › Dağıtım Ayarları › Process Çakışması** sayfasında SCCM uygulamaları için **SCCM (Kurulum davranışı)** kutusunu da işaretleyin. Ayrıntı: [Process çakışması](../yazilim-yonetimi/process-cakismasi.md).

## Davranış değişikliği: eski (v1) API uçları kapatıldı

Eski programlama arayüzünün (kök yollardaki `/Settings/…`, `/About/…` gibi adresler) tüm uçları artık HTTP 410 ve `endpoint_removed` koduyla yanıt verir; her yanıt, yeni arayüzdeki karşılığı `replacement` alanında bildirir. Easy2Patch arayüzü yalnız yeni arayüzü (`/api/v2/…`) kullandığından arayüz etkilenmez. Eski uçlara bağlı kendi betikleriniz varsa onları yükseltmeden önce taşıyın; taşıma bitene kadar `appsettings.json` içindeki `LegacyApi:Enabled` anahtarı geçici bir geri dönüş sağlar ([Eski (v1) API uçları kaldırıldı](../sorun-giderme/eski-api-kaldirildi.md)).

## SIEM kullanıyorsanız: alan düzeni v2

Easy2Patch SIEM iletilerinde yeni **alan düzeni v2**'yi kullanır; yükseltilen kurulumlar da v2'ye geçer. Aynı bilgi her olayda hep aynı alana yazılır, iç kodlar yerine metin gönderilir ve iletiler nesne adıyla tek cümledir. SIEM ayrıştırıcınızda ya da kurallarınızda `cs1…cs6`, `reason`, `request`, `act` alanlarına veya ileti metnine bağlı bir kural varsa güncelleyin: eski → yeni alan eşlemesi [SIEM alanları (v1 / v2)](../ayarlar/gunluk-ve-entegrasyonlar/siem-alanlari.md) sayfasındadır. Kurallarınızı hemen taşıyamıyorsanız **Ayarlar › Günlük ve Entegrasyonlar › SIEM / Syslog** sayfasında **Alan düzeni**ni **v1** yapın; v1 önceki düzeni korur. Olay kimlikleri değişmez.

## Yükseltmeden sonra kontrol listesi

1. Tarayıcıdan Easy2Patch'e giriş yapın (yeniden oturum açmanız istenir).
2. **Hakkında** sayfasında sürümü, **Veritabanı şema sürümü**nü ve **Bileşenler** listesini kontrol edin. **Zamanlayıcı** satırında "Sürüm farklı" uyarısı görünmemelidir.
3. **Ayarlar › Genel Ayarlar › Bakım › Veritabanı şeması** bölümünde **Bekleyen güncellemeler** ve **Tutarsızlıklar** için "Sorun yok" yazdığını görün.
4. **Ayarlar › Zamanlama** sayfasında zamanlayıcının **Çalışıyor** olduğunu ve kanal planlarının beklediğiniz gibi göründüğünü kontrol edin.
5. Her kanal sayfasında durum kartının **Bağlantı sağlıklı** olduğunu doğrulayın.
6. SCCM/WSUS yardımcısının uygulama havuzunda **"32 bit uygulamaları etkinleştir"** ayarının **False** olduğunu doğrulayın.

## Geri alma

Yükseltme beklendiği gibi gitmezse:

1. Uygulama havuzlarını durdurun (eski `Easy2PatchWorker` servisi varsa onu da).
2. Veritabanını yükseltmeden önce aldığınız yedekten geri yükleyin. **Yükseltmeden sonra yazılan veriler kaybolur.**
3. Site ve yardımcı klasörlerini kurulum programının aldığı yedekten geri açın.
4. IIS yapılandırmasını yükseltmeden önce alınan yedekten geri yükleyin.
5. Uygulama havuzlarını ve siteyi başlatın. 4.0.x sürümü önceki çalışma zamanını kullanır; kaldırmadıysanız sunucuda hazırdır.

> [!NOTE]
> Şema değişiklikleri yalnız eklemeli olduğundan önceki sürümün dosyaları yükseltilmiş veritabanıyla da açılabilir. Yine de desteklenen geri alma yolu yükseltme öncesi yedekten dönmektir.

## Process çakışması ve erteleme ayarları

Yükseltmeden sonraki ilk başlangıçta, kayıtlı genel Process çakışması ayarı "kim yönetsin" seçeneğinden öncekine aitse (SccmManagedBySccm alanı yoksa) ve genel E2PDTTool davranışı **Kapalı** (Devre dışı) ise, yükseltme SCCM kanalı için **SCCM (Kurulum davranışı)** kutusunu açar. Böylece SCCM dağıtım türünün Kurulum davranışı process listesi eskisi gibi yazılmaya devam eder; aksi hâlde çakışmayı kimse yönetmezdi (yeni varsayılan yalnız Easy2Patch'tir). Easy2Patch günlüğünde (Ayarlar) 1520 olayı yazılır ve **Ayarlar › Dağıtım › Process çakışması** sayfasında sayfa kaydedilene kadar bir bildirim görünür.

* Davranış Sonlandır ya da Onay iste ise varsayılanlar yazılır (yalnız Easy2Patch; E2PDTTool korumaya devam eder).
* Kendi process çakışması ayarı **Kapalı** olan ürünler taşınmaz. Bu ürünler, **Özelleştirme › Process çakışması** bölümünde ezmedikçe genel SCCM seçimini devralır.

Önceki sürümlerde kaydedilmiş erteleme bekleme süresi değerleri (eski ekran 1440'a kadar izin veriyordu) 60 dakikadan büyükse yayın sırasında 60 dakika olarak kullanılır; bu durum ürün/değer başına bir kez 3521 olayıyla kaydedilir. Başlangıçta 3522 olayı, 60'ı aşan genel/ürün değerlerinin sayısını ve hangi ürünler olduğunu listeler. Ayar sayfası ürün listesiyle bir uyarı gösterir; alan düzenlenebilir kalır, değeri düzeltebilirsiniz.

## Easy2Patch 3'ten geçiş

Easy2Patch 3 ayarlarını yeni kuruluma taşımak için Easy2Patch 3'ün ayar dosyasını **Ayarlar › Genel Ayarlar › Genel** sayfasındaki **Ayarları içe aktar** penceresinde açın. Dosyanın tamamı uygulanır ve ilgili ayarların üzerine yazılır. Ayrıntı: [Ayarları dışa / içe aktarma](../ayarlar/ayarlari-disa-ice-aktarma.md).
