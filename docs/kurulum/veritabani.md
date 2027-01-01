# Veritabanı oluşturma ve yükseltme

[English](../../docs-en/kurulum/veritabani.md)

Easy2Patch'in kendi veritabanı (varsayılan adı `Easy2Patch`) için kurulumda ya da yükseltmede **hiçbir SQL betiği çalıştırmanız gerekmez**. Veritabanını uygulama, ilk açılışta kendisi oluşturur, yükseltir ve varsayılan verilerle doldurur.

## İlk kurulumda

* Veritabanını [Kurulum sihirbazı](kurulum-sihirbazi.md) oluşturur: sihirbazı çalıştıran hesabın (ya da sihirbaza girilen SQL hesabının) `sysadmin` yetkisi olmalıdır. Veri ve günlük dosyalarının klasörünü sihirbazda seçersiniz. Sihirbaz uygulama havuzu kimliğine veritabanında `db_owner` verir.
* Veritabanı yöneticiniz boş bir `Easy2Patch` veritabanını önceden oluşturduysa yalnız o veritabanında `db_owner` yetkisi yeterlidir.
* Sihirbaz kullanılmadıysa veritabanı uygulamanın ilk açılışında oluşturulur. Bunun için uygulama havuzu hesabının geçici olarak `dbcreator` yetkisine sahip olması gerekir.
* Roller, varsayılan ayarlar, yerleşik `root` hesabı ve zaman damgası sunucu listesi gibi başlangıç verileri yazılır. Bu işlem tekrar çalıştırılabilir; var olan kayıtları çoğaltmaz.

## Geri yüklenmiş veritabanına bağlanma

Easy2Patch'i yeniden kurduysanız ve yedekten geri yüklenmiş bir Easy2Patch veritabanını kullanacaksanız kurulum sihirbazında **Kurtarma** senaryosunu seçin. Sihirbaz veritabanında `db_owner` yetkisi ister, Active Directory ayarlarını ve yöneticileri veritabanından okur ve yeni bir `root` parolası belirlemenizi ister. Veritabanı eski bir sürümdense ilk açılışta yükseltilir ([Kurulum sihirbazı](kurulum-sihirbazi.md#senaryolar)).

## Yükseltmede

Yeni bir sürüm ilk kez açıldığında uygulama şu adımları sırayla uygular:

1. **Tek yükseltme kilidi:** Aynı anda yalnız bir bileşen yükseltme yapar; web uygulaması ve Easy2Patch servisi birbirini bekler.
2. **Eski şemanın tanınması:** 4.0.x şemasından gelen veritabanlarında eksik adımlar tamamlanır.
3. **Şema güncellemeleri:** Bekleyen güncellemeler uygulanır.
4. **Şema doğrulama:** Eksik tablo, kolon veya dizin varsa yalnızca **ekleyerek** onarılır.
5. **Başlangıç verileri:** Yeni sürümle gelen varsayılan ayarlar ve roller eklenir; mevcut değerleriniz değiştirilmez.

Uygulama yükseltmeden önce veritabanının yedeğini **almaz**. Yükseltmeden önce kendi yedeğinizi alın ([Yedekleme önerileri](yedekleme.md)); geri dönüş yolu bu yedektir.

### Veri kaybı olmaz

Easy2Patch yükseltmelerinde şema değişiklikleri **yalnızca eklemelidir**: yeni tablo, yeni kolon, yeni dizin. Mevcut tablolar ve kolonlar silinmez, yeniden adlandırılmaz, boşaltılmaz. Bu yüzden müşteri verileri (ürün planları, yayın geçmişi, ayarlar, kayıtlar) yükseltmeden sonra olduğu gibi kalır.

### İlk açılış süresi

Web uygulaması açılışta hemen yanıt verir; yükseltme arka planda yapılır. Yükseltme ve başlangıç hazırlıkları sürerken tarayıcıda **Easy2Patch güncelleniyor** sayfası görünür ve uygulama hazır olunca kendiliğinden açılır. Normal (yükseltmesiz) açılışlarda bu sayfa görünmez. Uygulamanın hazır olduğu an **2491** olayıyla günlüğe yazılır; açılışın ne kadar sürdüğünü ve bu sürede kaç isteğin bekletildiğini gösterir.

* Veritabanına bağlanılamıyorsa, uygulama havuzu hesabının yetkisi yetmiyorsa ya da başka bir sunucu aynı anda yükseltme yapıyorsa yükseltme **kendiliğinden yeniden denenir** (15 sn, 30 sn … en çok 5 dk aralıkla; olay **4494**). Sorunu giderdiğinizde uygulamayı yeniden başlatmanız gerekmez.
* Yükseltmenin kendisi hata verirse (olay **8402**) ya da bir arka plan hizmeti başlatılamazsa (olay **8452**) tarayıcıda **Easy2Patch başlatılamadı** sayfası görünür. Ayrıntıyı uygulama günlüğünde inceleyin, sorunu giderip uygulama havuzunu yeniden başlatın.

Açılış sırasında yaşanan sorunlar `Logs\` klasöründeki günlük dosyalarına ve Windows Olay Görüntüleyicisi'ndeki Uygulama günlüğüne yazılır.

### Store deneme paketi ile standart paket arasında geçiş

Aynı veritabanında Store uygulamaları deneme paketinden standart pakete geçmeden önce `01_master-icin_store-migration-kayitlarini-ayir.sql` betiği çalıştırılır. Betik Store tablolarına ve verisine dokunmaz; yalnız Store şema kayıtlarını bir yedek tabloya taşır.

* **Store paketine dönüş:** Paket yedekteki kayıtları açılışta kendisi geri koyar ve yedek tabloyu kaldırır; elle betik gerekmez. Günlük dosyasına bilgi olayı **1689** yazılır.
* **Store tabloları yoksa:** Yedek tablo varken Store tabloları veritabanında yoksa kayıtlar geri konmaz. Yedek tablo göçlerden önce kaldırılır, kayıt adları yükseltme günlüğüne yazılır; Store tabloları yeniden oluşturulur (uyarı olayı **3689**).
* **Geri koyma başarısız olursa:** Açılış **8402** ile durur. İleti nedeni ve `02_storeapp-oncesi_kayitlari-geri-koy.sql` betiğini söyler; betiği çalıştırıp uygulama havuzunu yeniden başlatın. Bağlantı kopması ya da zaman aşımı gibi geçici bir veritabanı hatasında açılış kendiliğinden yeniden denenir.
* **4.2.0.1413 ve daha eski Store paketleri** kayıtları kendisi geri koymaz. Bu paketlerden birini kurmadan önce 02 betiğini çalıştırın; yoksa açılış "There is already an object named 't_StoreCatalogApps'" hatasıyla durur.

## Şemayı denetleme

**Ayarlar › Genel Ayarlar › Bakım** sayfasının altındaki **Veritabanı şeması** bölümü şu bilgileri gösterir:

| Alan | Anlamı |
|---|---|
| **Şema sürümü** | Veritabanına uygulanmış son şema güncellemesi. |
| **Bekleyen güncellemeler** | Henüz uygulanmamış güncellemeler; normalde "Sorun yok" görünür. |
| **Tutarsızlıklar** | Eksik tablo, kolon, dizin ya da tanınmayan güncelleme gibi sorunlar ve ayrıntıları. |

Aynı sayfadaki **Veritabanı şemasını doğrula** işlemi denetimi hemen yeniden çalıştırır. Şema sürümü **Hakkında** sayfasında da gösterilir.

## SQL Server örneğini başka veritabanlarıyla paylaşma

Easy2Patch veritabanı, SCCM (ConfigMgr) site veritabanıyla aynı SQL Server örneğinde bulunabilir. Bu durumda iki ürün aynı işlemci, bellek, disk ve iş parçacığı havuzunu paylaşır; SCCM tarafındaki yoğun bir işlem (envanter işleme, raporlama, bakım görevleri) Easy2Patch'i, Easy2Patch'in raporları da SCCM'i yavaşlatabilir. Örnek aşırı yüklendiğinde Easy2Patch'te veritabanı durum ekranı görünür ve SCCM sorguları da aynı anda zaman aşımına uğrar.

Öneriler:

* Easy2Patch veritabanını mümkünse ayrı bir SQL Server örneğine koyun.
* Ayrı örnek mümkün değilse örnekte **max server memory** değerini işletim sistemine ve diğer hizmetlere pay bırakacak şekilde sınırlayın; gerekirse kaynak yönetimini (Resource Governor) kullanarak iki uygulamanın kaynak payını ayırın.
* CPU, bellek, disk gecikmesi ve `THREADPOOL` beklemelerini izleyin; yedekleme ve bakım işlerini yoğun saatlerin dışına alın.
* Bir kesintide neye bakılacağı: [Veritabanı yanıt vermiyor](../sorun-giderme/veritabani-yanit-vermiyor.md).

## Yükseltmeden sonra eski tablolar

Önceki sürümlerden kalan ve artık kullanılmayan tablolar (ör. eski zamanlayıcının tabloları) silinmez; yalnızca kullanılmaz. Bunlar verilerinize zarar vermez.
