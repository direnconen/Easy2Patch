# Zamanlanmış raporlar

[English](../../docs-en/raporlar/zamanlanmis-raporlar.md)

Bir raporu belirli aralıklarla otomatik çalıştırıp e-posta ve / veya Teams ile gönderebilirsiniz. Her rapor için farklı parametre ve zamanlamalarla birden çok plan oluşturulabilir. Zamanlanmış rapor oluşturmak için **Report Operator** veya **Administrator** rolü gerekir.

![Zamanlanmış raporlar sayfası](../.gitbook/assets/raporlar-zamanlanmis.png)

## Ön koşullar

* E-posta ile gönderim için **Ayarlar › Uyarılar › Bildirim Kanalları** sayfasında en az bir e-posta sunucusu tanımlı olmalıdır; tanımlı değilse "E-posta gönderimi yapılandırılmamış." uyarısı görünür.
* Teams ile gönderim için aynı sayfada Teams web kancası tanımlı olmalıdır.
* Teslim seçeneklerindeki e-posta sunucusu, Teams web kancası ve alıcı grubu listeleri **rapor zamanlama** (`reports.schedule`) izniyle okunur; bildirim ayarlarını görme izni gerekmez (ör. **Rapor Operatörü**). Listeler yalnız adları, sunucu adını ve varsayılan işaretini içerir; parola ve web kancası adresi gösterilmez.
* Alıcı listelerini (alıcı grupları) aynı sayfada önceden tanımlayabilirsiniz ([Bildirim kanalları](../ayarlar/uyarilar/bildirim-kanallari.md)).
* Rapor bağlantılarının (**aç** ve ek dosya indirme) hangi adresle gittiği ve açılmadığında ne yapılacağı için [Bildirim bağlantıları hangi adresle gider](../ayarlar/uyarilar/bildirim-kanallari.md#bildirim-bağlantıları-hangi-adresle-gider) bölümüne bakın.

## Zamanlanmış raporlar sayfası

Sayfaya **Raporlar** kataloğundaki **Zamanlanmış raporlar** düğmesinden ya da komut paletinden ulaşılır. Listede her planın adı, raporu, etkin olup olmadığı, tekrarı, **Sonraki çalışma**sı, **Son çalışma**sı ve çalışma sayısı görünür. Satır işlemleri:

| İşlem | Etki |
|---|---|
| **Şimdi çalıştır** | Planı beklemeden hemen çalıştırır; sonuç çalışma geçmişine yazılır. |
| **Düzenle** | Plan sihirbazını açar. |
| **Kopyala** | Planın bir kopyasını oluşturur. |
| **Sil** | Planı siler. Çalışma geçmişi ve üretilmiş dosyalar saklama süresi dolana kadar korunur. |
| **Çalışma geçmişi** | Planın çalışmalarını, durumlarını ve gönderim sonuçlarını gösterir. |

Zamanlayıcı hizmeti kapalıysa sayfada "Zamanlayıcı hizmeti kapalı: zamanı gelen raporlar başlatılmaz ('Şimdi çalıştır' kullanılabilir)." uyarısı görünür.

## Yeni zamanlama oluşturma

İki yoldan başlayabilirsiniz:

* **Zamanlanmış raporlar** sayfasında **Yeni zamanlama**, **veya**
* Bir rapor sayfasında **Zamanla** — rapor ve sayfadaki geçerli filtreler plana kopyalanır.

Sihirbaz dört adımdan oluşur.

### 1. Rapor ve parametreler

| Alan | Açıklama |
|---|---|
| **Plan adı** | Listede ve e-posta konusunda görünen ad (ör. "Haftalık yönetici özeti – Pazartesi"). Zorunlu. |
| **Rapor** | Çalıştırılacak rapor. Rapor sayfasından açıldıysa değiştirilemez. |
| **Açıklama** | İsteğe bağlı not. |
| **Parametreler** | Raporun her çalışmada hangi filtrelerle çalışacağı. Boş bırakılan parametreler raporun varsayılan değeriyle çalışır. |

Tarih parametreleri için **göreli dönem** seçmeniz önerilir: **Son N gün**, **Bugün**, **Dün**, **Bu hafta**, **Geçen hafta**, **Bu ay**, **Geçen ay**, **Geçen çeyrek** (önceki tam takvim çeyreği), **Bu yıl**, **Geçen yıl** veya **Rapor varsayılanı**. Göreli dönem çalışma anına göre hesaplanır; yanındaki "bugünkü karşılığı" bugün hangi tarihlere denk geldiğini gösterir. **Sabit tarihler** her çalışmada aynı dönemi raporlar.

### 2. Zamanlama

| Alan | Açıklama |
|---|---|
| **Tekrar** | **Saatlik**, **Günlük**, **Haftalık** veya **Aylık**. |
| Saatlik aralık | "Her … saatte bir". |
| **Haftanın günleri** | Haftalık planda günler; **Hafta içi** tek tıkla iş günlerini seçer. Gün seçilmezse bugünün haftalık günü kullanılır. |
| **Ayın günü** / **Haftanın günü** | Aylık planda günün nasıl seçileceği: **Ayın günü** ayın belirli bir tarihinde, **Haftanın günü** ayın belirli bir haftanın gününde (ör. üçüncü çarşamba) çalıştırır. |
| **Ayın günü** | Aylık planda gün. 31 her ayın son günüdür; 29 ve 30 bu günü olmayan aylarda çalışmaz. |
| **Sıra** ve **Gün** | **Haftanın günü** seçildiğinde ayın kaçıncı (**1.**, **2.**, **3.**, **4.** veya **Son**) hangi günü (Pazartesi … Pazar) çalışacağı. **Son**, o günün ayın içindeki son tekrarıdır; ayda o günden dört tane de olsa beş tane de olsa sonuncusu seçilir. |
| **Gün kaydırma** | İsteğe bağlı, 0–30 gün. Çalışmayı seçilen günden bu kadar gün sonraya alır; 0 seçilen günün kendisidir. Kaydırma ayın sonunu aşarsa çalışma sonraki aya geçer. |
| **Saat** | Çalışma saati; yerel saat diliminizle girilir. |

Adımın altında planın özeti ve **Sonraki N çalışma** zamanları gösterilir. **Haftanın günü** ile örnek özetler:

* "Her ayın 3. çarşambası 03:00" — **Sıra** 3., **Gün** Çarşamba.
* "Her ayın son cuması 22:00" — **Sıra** Son, **Gün** Cuma; ayda beş cuma varsa beşincisinde çalışır.
* "Her ayın 2. salısından 1 gün sonra 03:00" — **Sıra** 2., **Gün** Salı, **Gün kaydırma** 1. Microsoft aylık güvenlik güncellemelerini her ayın ikinci salısı yayımlar; bu ayarla rapor, güncellemelerin yayımlandığı günün ertesinde gelir.

### 3. Gönderim

| Alan | Açıklama |
|---|---|
| **Kanallar** | **E-posta**, **Teams (webhook)** veya ikisi. En az bir kanal seçilmelidir. |
| **E-posta sunucusu** | Boş bırakılırsa varsayılan sunucu kullanılır. |
| **Alıcı grupları** | **Bildirim kanalları** sayfasında tanımlı alıcı listeleri. |
| **Kime (ek adresler)**, **Bilgi (Cc)**, **Gizli (Bcc)** | Doğrudan adresler; Enter, virgül veya noktalı virgül ile eklenir. İzinli alan adları tanımlıysa yalnız bu alan adlarına gönderilebilir. |
| **Teams webhook'ları** | Rapor özetinin gönderileceği Teams kanalları. |
| **Ek tipi** | **PDF**, **Excel (.xlsx)**, **CSV** veya **Özet e-posta gövdesinde (ek yok)**. |
| **E-posta gövdesinde rapor özeti** | Açıkken parametreler, gösterge değerleri, ana tablonun ilk satırları ve canlı rapor bağlantısı e-posta gövdesine yazılır. **Bilgisayar Güncelleme Özeti** (SCCM / WSUS) raporlarında ana tablonun yerine **en sorunlu ilk 20 bilgisayar** listelenir (dönemde başarısız, şu an gerekli ve yeniden başlatma sayısına göre azalan); ekler değişmez. |
| **Boyut sınırı aşılırsa** | **Tek zip dosyası, sığmazsa bağlantı** veya **Yalnızca indirme bağlantıları**. Ek, izin verilen boyutu aşarsa sıkıştırılır; yine aşarsa indirme bağlantısı gönderilir. |
| **Konu** ve **Mesaj** | Yer tutucular tıklayınca eklenir: `{ReportTitle}`, `{RunTime}`, `{RunDate}`, `{StartDate}`, `{EndDate}`, `{ScheduleName}`, `{Total}`, `{ReportUrl}`. Varsayılan konu: `{ReportTitle} – {RunTime}`. |
| **Gönderim koşulu** | **Her zaman gönder**, **Yalnızca veri varsa** (raporun ilk tablosu boşsa ileti gönderilmez) veya **KPI koşulu sağlanırsa** (ör. "Başarısız > 0" — yalnız hata olduğunda uyarı iletisi). Koşul sağlanmazsa rapor yine çalışır ve geçmişe "Koşul sağlanmadı" olarak yazılır. |

### 4. Özet ve kaydet

Planın özeti gösterilir. **Planı etkinleştir** kapalıyken plan saklanır ama çalışmaz. Kaydettiğinizde "Zamanlama oluşturuldu" iletisi görünür.

## Çalışma geçmişi

Her çalışma için durum, tetikleyici, deneme sayısı ve gönderim sonucu tutulur:

| Durum | Anlamı |
|---|---|
| **Çalışıyor** | Rapor hazırlanıyor. |
| **Başarılı** | Rapor üretildi ve gönderildi ("e-posta gönderildi", "Teams iletisi gönderildi"). |
| **Uyarılarla tamamlandı** | Rapor gönderildi ama bazı parçalar eklenemedi. |
| **Koşul sağlanmadı** | Gönderim koşulu sağlanmadığı için ileti gönderilmedi. |
| **Başarısız** | Rapor üretilemedi ya da gönderilemedi; ayrıntı satırda yazar. |

Tetikleyici **Zamanlanmış**, **Elle başlatıldı** veya **Kaçırılan çalışma** (sunucu kapalıyken kaçırılan çalışma sonradan yapıldı) olabilir. Zamanlanmış çalışmalar her zaman veritabanından güncel veriyi okur ve hata durumunda yeniden denenir.

## Güncellemeden sonra mevcut zamanlamalar

Bir güncelleme rapor varsayılanlarını ya da bir seçeneğin anlamını değiştirdiğinde ([Ortak tanımlar](ortak-tanimlar.md)), mevcut zamanlamalarınız **oluşturuldukları kapsamla çalışmaya devam eder**; gönderdiğiniz rakamlar sessizce değişmez. Easy2Patch uygulama açılışında (ve ayarlar içe aktarıldıktan sonra) önceki varsayılanı, zamanlamada o parametre boşsa açık değer olarak zamanlamaya yazar. Sizin seçtiğiniz değerlere dokunulmaz. Yeni zamanlamalar yeni tanımı kullanır.

Zamanlama düzenleyicisinde görebileceğiniz değerler:

| Rapor | Zamanlamada görünen değer | Anlamı |
|---|---|---|
| Makine Uyumluluk Listesi | Makine durumu = "Eksiği yok (durumu bilinmeyen dahil)" | Eksik güncellemesi olmayan tüm makineler (eski "Compliant") |
| WSUS Temizlik Adayları | Aday türü = "Hiçbir bilgisayarda gerekmiyor (yeniler dahil, tümü)" | Son 90 günde gelenler dahil (eski "Gerekmiyor") |
| SCCM uyum raporları, Makine listesi, WSUS temizlik | **Gönderim koşulu** KPI'ı sonunda **(önceki tanım)** yazan bir sütun | Eski formülle hesaplanan sütun; koşulunuz değişmeden çalışır |
| Patch Risk Karnesi | Eski puan modeli | Eski puan formülü ve seviyeler |
| Disk Şifreleme (Intune) | Eski hazırlık tanımı | macOS cihazlar eski hazırlık değeriyle sayılır |
| WSUS: Kurulu Update Ürünleri ve 3rd-party Sürümleri | E-posta konusu ve dosya adı eski başlıkla ("Software Inventory (WSUS)") | Konuya göre çalışan posta kurallarınız bozulmaz |

**Yeni tanıma geçmek için** zamanlamayı açın, ilgili süzgecin değerini seçin (ör. yeni varsayılan seçeneği) ve kaydedin. Gizli tanım parametreleri (puan modeli, hazırlık tanımı) düzenleyicide görünmez; bunlar için zamanlamayı yeniden oluşturun.

### Zamanlama yedekleri

Eski değerler yazılmadan **önce** zamanlamaların bir kopyası alınır:

* **Klasör:** web uygulamasının içerik kökü altında `App_Data\Reporting\Backups`.
* **Gereksinim:** IIS uygulama havuzu kimliğinin (`IIS AppPool\<havuz adı>`) bu klasörde **Değiştir (Modify)** izni olmalıdır: klasörü oluşturma, dosya yazma ve eski kopyaları silme ([Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md#2-klasörler-ve-dosyalar)). `App_Data` için havuz kimliğine Değiştirme izni verilmişse bu klasör de kapsanır.
* **Saklama:** her yedek türü için en yeni 10 kopya tutulur; eskileri yeni kopya alınırken silinir.
* **Gizlilik:** yedekler zamanlamaları olduğu gibi içerir; **alıcı e-posta adresleri açık metindir**. Klasörü yalnız yöneticilerin okuyabildiği yerde tutun. Klasör teslimi parolası şifreli kalır.
* **Geri dönüş:** bir zamanlamayı eski haline döndürmek için destek ekibiyle ([support@easy2patch.com](mailto:support@easy2patch.com)) iletişime geçin.

Yedek alınamazsa hiçbir zamanlama değiştirilmez; zamanlamalar yine de önceki kapsamla çalışır.

| Olay | Düzey | Anlamı |
|---|---|---|
| **1367** | Bilgi | Kaç zamanlamaya hangi değerin yazıldığı ve yedek dosyasının yolu bildirildi. |
| **3367** | Uyarı | Yazma yapılamadı; iletideki nedeni ve yapılacak adımı izleyin (çoğunlukla yedek klasörüne yazma izni). Geçiş bir sonraki açılışta yeniden denenir. |

> [!NOTE]
> Zamanlanmış raporlar ayarlarla birlikte dışa aktarılabilir (**Ayarları dışa aktar › Zamanlanmış raporlar** bölümü). Teams web kancası adresleri yalnız gizli bilgiler dahil edildiğinde dosyaya yazılır.
