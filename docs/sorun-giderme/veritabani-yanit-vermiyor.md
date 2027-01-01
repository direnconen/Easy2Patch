# Veritabanı yanıt vermiyor

[English](../../docs-en/sorun-giderme/veritabani-yanit-vermiyor.md)

Easy2Patch kendi veritabanına (varsayılan adı `Easy2Patch`) ulaşamadığında ya da veritabanı sunucusu aşırı yüklendiğinde arayüz tam sayfa bir durum ekranı gösterir. Bu sayfa belirtiyi tanımayı, nedeni ayırt etmeyi, SQL Server tarafında neye bakılacağını ve kesinti sonrası neleri doğrulayacağınızı anlatır.

## Belirti

* Arayüzde, sayfanın yerine tam sayfa bir durum ekranı çıkar; oturum açma sayfasında da aynı ekran görünür. Ekranda neden ("yanıt vermiyor / aşırı yük", "ulaşılamıyor" ya da "oturum açılamadı"), son deneme zamanı ve otomatik yeniden deneme için geri sayım bulunur. Veritabanı yeniden yanıt verdiğinde ekran kendiliğinden istenen sayfaya döner; sayfayı yenilemeniz gerekmez.
* Oturum açmamış kullanıcılar ekranda sunucu adı ya da hata ayrıntısı görmez. Ayrıntılar sunucudaki `Logs\Easy2Patch.Exceptions.log` dosyasında ve Windows Olay Görüntüleyicisi'ndeki **Easy2Patch** günlüğündedir ([Günlük dosyalarının yeri](gunluk-dosyalari.md)).
* API çağrıları HTTP 500 yerine **HTTP 503** ve `db_unavailable` koduyla yanıtlanır; yanıtta `Retry-After` başlığı bulunur.
* Olay günlüğünde **6488** (Hata, "Easy2Patch veritabanı kullanılamıyor") yazılır; olay nedeni ve bir öneri içerir. Bağlantı düzelince **2490** (Bilgi, "Easy2Patch veritabanı yeniden kullanılabilir") yazılır ve kesinti süresini gösterir. Olay metinleri gerçek nedeni açıkça söyler: "veritabanı sunucusu yanıt vermiyor", "ulaşılamıyor" ya da "oturum açılamadı" ([Olay kataloğu](../kayitlar/olay-katalogu.md)).
* Kesinti sırasında zamanlanmış işler başlamaz; katalog indirme, rapor önbelleği ısıtma gibi işler atlanır.

## Durumu denetleme

Kimlik doğrulaması gerekmeyen şu adres uygulamanın veritabanı durumunu gösterir:

```
GET /api/v2/health/db
```

| Alan | Anlamı |
|---|---|
| `Status` | Genel durum. |
| `CanConnect` | Veritabanına bağlanılıp bağlanılamadığı. |
| `Breaker` | Hızlı hata devresinin durumu (açık ya da kapalı). |
| `Cause` | Son hatanın nedeni. |
| `RetryAfterSec` | Bir sonraki denemeye kalan saniye. |
| `LastCheckUtc` | Son denetimin zamanı (UTC). |

## Neden: aşırı yük, erişilemezlik ya da oturum açma

| Ekranda / olayda | Ne demek | İlk bakılacak yer |
|---|---|---|
| **Yanıt vermiyor / aşırı yük** | SQL Server'a ulaşılıyor ve kimlik doğrulama sürüyor, ancak sunucu isteklere zamanında yanıt veremiyor. Bağlantı el sıkışması ve oturum açma sonrası işlemler saniyelerce uzar; "A severe error occurred on the current command" gibi hatalar görülebilir. | Sunucu yükü, engellenen oturumlar, bekleme türleri (aşağıdaki sorgular) |
| **Ulaşılamıyor** | SQL Server'a hiç bağlanılamıyor: hizmet durmuş ya da yeniden başlıyor, ad çözümlenmiyor, güvenlik duvarı engelliyor. Yeniden başlatma sırasında "Named Pipes ... error 40" gibi hatalar görülür. | SQL Server hizmeti, ağ, 1433/TCP |
| **Oturum açılamadı** | Sunucuya ulaşılıyor ancak hesap kabul edilmiyor ya da veritabanına erişim hakkı yok. | SQL oturumu, `db_owner` hakkı, bilgisayar hesabı ([Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md#6-sql-server)) |

## Kontrol listesi

1. **SQL Server hizmeti:** Veritabanı sunucusunda hizmetin (`MSSQLSERVER` ya da örnek hizmeti) **Çalışıyor** olduğunu doğrulayın. Yeniden başlama zamanını şu sorguyla görün:

   ```sql
   SELECT sqlserver_start_time FROM sys.dm_os_sys_info;
   ```

2. **SQL Server ERRORLOG:** Varsayılan yol `...\MSSQL\Log\ERRORLOG` dosyasıdır (SQL Server Management Studio'da **Yönetim › SQL Server Günlükleri**). Kesinti saatinde yeniden başlatma, bellek yetersizliği, "non-yielding scheduler", disk G/Ç gecikmesi ya da yedekleme iletileri arayın.
3. **Windows günlükleri:** Veritabanı sunucusunda Olay Görüntüleyicisi'nde **Sistem** ve **Uygulama** günlüklerine bakın (disk, bellek, yeniden başlatma, hizmet hataları).
4. **Zamanlanmış bakım ve yedekleme işleri:** Kesinti saatinde tam yedekleme, dizin yeniden oluşturma, bütünlük denetimi (`CHECKDB`) ya da başka bir ağır iş çalışıyor muydu? SQL Server Agent iş geçmişine bakın.
5. **CPU, bellek ve disk:** İşlemci kullanımı, kullanılabilir bellek ve disk gecikmesi (okuma/yazma milisaniye) için sunucunun performans sayaçlarını inceleyin.
6. **Engelleme ve beklemeler:** Aşağıdaki sorgularla sunucunun o anda ne beklediğine bakın.

### Tanı sorguları

Bu sorgular DBA hesabında **VIEW SERVER STATE** (SQL Server 2022 ve sonrasında **VIEW SERVER PERFORMANCE STATE**) izni gerektirir. Easy2Patch'in kendi hesabı için gerekli değildir.

**Çalışan istekler ve engelleme:**

```sql
SELECT r.session_id, r.blocking_session_id, r.status, r.command,
       DB_NAME(r.database_id) AS database_name,
       r.wait_type, r.wait_time, r.cpu_time, r.total_elapsed_time,
       s.program_name, s.host_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process = 1
ORDER BY r.total_elapsed_time DESC;
```

`blocking_session_id` sıfırdan büyükse istek başka bir oturum tarafından engelleniyordur; zincirin başındaki oturumu bulun.

**En çok beklenen bekleme türleri (son yeniden başlatmadan beri):**

```sql
SELECT TOP (15) wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type NOT LIKE N'SLEEP%' AND wait_type NOT LIKE N'%QUEUE%'
  AND wait_type NOT IN (N'LAZYWRITER_SLEEP', N'XE_TIMER_EVENT',
      N'REQUEST_FOR_DEADLOCK_SEARCH', N'DIRTY_PAGE_POLL', N'BROKER_TO_FLUSH')
ORDER BY wait_time_ms DESC;
```

**İş parçacığı havuzu tükenmesi (THREADPOOL):** Bu durumda yeni bağlantılar kabul edilse bile işlenemez; oturum açma uzar ve zaman aşımı olur.

```sql
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, work_queue_count
FROM sys.dm_os_schedulers
WHERE scheduler_id < 255;

SELECT wait_type, COUNT(*) AS waiting_tasks
FROM sys.dm_os_waiting_tasks
WHERE wait_type = N'THREADPOOL'
GROUP BY wait_type;
```

`work_queue_count` sürekli sıfırdan büyükse ya da `THREADPOOL` bekleyen görev varsa işçi iş parçacıkları tükenmiştir.

**Bellek verme (memory grant) beklemeleri:**

```sql
SELECT session_id, requested_memory_kb, granted_memory_kb,
       wait_time_ms, query_cost
FROM sys.dm_exec_query_memory_grants
WHERE granted_memory_kb IS NULL OR wait_time_ms > 0
ORDER BY requested_memory_kb DESC;
```

**Uygulama ve makine başına bağlantı sayısı:**

```sql
SELECT program_name, host_name, COUNT(*) AS connections
FROM sys.dm_exec_sessions
WHERE is_user_process = 1
GROUP BY program_name, host_name
ORDER BY connections DESC;
```

Bir uygulamanın bağlantı sayısı beklenenin çok üstündeyse yükün kaynağı odur. Easy2Patch SQL Server örneğini SCCM site veritabanıyla paylaşıyorsa SCCM bileşenlerini de bu listede arayın ([SQL Server örneğini paylaşma](../kurulum/veritabani.md#sql-server-örneğini-başka-veritabanlarıyla-paylaşma)).

> [!NOTE]
> Bu sorgular yalnızca okuma yapar. Bir oturumu `KILL` ile sonlandırmadan önce neyi çalıştırdığını ve sahibini doğrulayın.

## Kesinti sırasında Easy2Patch ne yapar?

* **Hızlı hata (devre kesici):** Easy2Patch veritabanına art arda 3 bağlantı düzeyinde hata alınırsa uygulama yaklaşık 15 saniye boyunca SQL Server'a istek göndermez; böylece zaten yüklü olan sunucu daha fazla zorlanmaz ve ekranlar uzun süre beklemeden durum ekranını gösterir. Sonrasında yaklaşık 15 saniyede bir tek bir deneme yapılır; başarılı olursa uygulama normale döner. Sıradan sorgu hataları devreyi açmaz.
* **Arka plan işleri** devre açıkken başlatılmaz.
* **Ayarlar varsayılanla değiştirilmez.** Veritabanından okunamayan ayarlar yerine varsayılan değer kullanılmaz; işlem atlanır ve sonra yeniden denenir. Örneğin katalog indirme, kesinti sırasında "lisans kullanıcı adı veya parolası eksik" hatası vermez.
* **Kısa süreli bağlantı hataları** bağlantı kurulurken sınırlı sayıda otomatik yeniden denenir.
* **Kesinti sonrası telafi:** Kaçırılan uyarı değerlendirmeleri ve uygulama içi bildirimler yeniden denenir; kaçırılan bir zamanlanmış rapor turu kesinti bittikten sonra bir kez çalıştırılır.

## Kesinti sonrası doğrulanacaklar

1. **Olay 2490** yazıldığını ve `GET /api/v2/health/db` yanıtında `CanConnect` değerinin doğru olduğunu görün.
2. **Yayın kilitleri:** Kesinti sırasında yayın sürüyorsa kanal kilitli kalmış olabilir. Kilit 30 dakika sinyal gelmezse kendiliğinden kalkar; beklemek istemezseniz [Yayın kilitli kaldı](yayin-kilitli.md) sayfasındaki adımları izleyin.
3. **Başarısız yayınlar:** **Kayıtlar › Yayın** sekmesinde kesinti saatindeki **Başarısız** biletleri bulun ve ürünleri yeniden yayınlayın ([Yayın başarısız oluyor](yayin-basarisiz.md)).
4. **Denetim zinciri:** Bütünlük doğrulamasını çalıştırarak zincirin sağlam olduğunu doğrulayın ([Bütünlük doğrulama](../kayitlar/butunluk-dogrulama.md)).
5. **Lisans ayarları:** **Ayarlar › Lisans** sayfasında lisans hesabının ve ayarların yerinde olduğunu doğrulayın.
6. **Katalog eşitleme ve zamanlanmış planlar:** **Ayarlar › Zamanlama** sayfasında servisin **Çalışıyor** olduğunu, **Kayıtlar › Görevler** sekmesinde işlerin yeniden çalıştığını doğrulayın ([Easy2Patch servisinin durumu](servis-durumu.md)).

## Tekrarlanmasını önleme

* Easy2Patch veritabanını SCCM site veritabanından ayrı bir SQL Server örneğine taşımayı değerlendirin ya da en azından örnekte **max server memory** sınırı koyun ([SQL Server örneğini paylaşma](../kurulum/veritabani.md#sql-server-örneğini-başka-veritabanlarıyla-paylaşma)).
* Yedekleme ve bakım işlerini yoğun saatlerin dışına alın.
* SQL Server'ın CPU, bellek, disk gecikmesi ve `THREADPOOL` bekleme izlemesini kurun.

Sorun sürerse [Destek için toplanacak bilgiler](destek-icin-bilgi.md) sayfasındaki bilgileri, ERRORLOG'un ilgili bölümünü ve `Easy2Patch.Exceptions.log` dosyasını ekleyin.
