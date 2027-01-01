# Etkinlik ve kayıt ayrıntısı

[English](../../docs-en/kayitlar/etkinlik.md)

**Kayıtlar › Etkinlik** sekmesi Easy2Patch'teki tüm denetim kayıtlarını listeler: kim, ne zaman, neyi, nereden yaptı ve sonucu ne oldu.

![Kayıtlar sayfasının Etkinlik sekmesi, Değişiklik süzgeciyle](../.gitbook/assets/kayitlar-etkinlik.png)

## Filtreler

| Filtre | Kullanım |
|---|---|
| **Ara…** | Olay özetinde, hedefte ve parametrelerde arar. |
| Tür | **Görüntüleme**, **Değişiklik**, **Yayın**, **Giriş**, **Hata**, **Görev**. |
| **Kullanıcı** | İşlemi yapan kullanıcı ya da sistem. |
| **Başlangıç** / **Bitiş** | Tarih aralığı. Bu aralık **İmzalı dışa aktar** için de kullanılır. |

**Filtreleri temizle** tüm filtreleri kaldırır, **Yenile** listeyi yeniden yükler.

## Sütunlar

| Sütun | Anlamı |
|---|---|
| **Zaman** | Kaydın zamanı (yerel saat). |
| **Tür** | İşlem türü. |
| **Olay** | İşlemin okunabilir özeti (ör. "Yayın başlatıldı", "Ayarlar değiştirildi"). |
| **Kullanıcı** | İşlemi yapan kullanıcı; zamanlanmış işlerde sistem. |
| **Hedef** | İşlemin uygulandığı nesne (kanal, ürün, ayar sayfası…). |
| **Sonuç** | **Başarılı**, **Başarısız**, **Reddedildi**, **Uyarı**, **Sürüyor**, **İptal edildi**… |
| **Bilet** | İşlem bir yayın biletine bağlıysa biletin kısaltılmış kimliği. |
| **Hash** | Kaydın zincir değerinin kısaltması; kalkan simgesi kaydın bir mühre dahil olduğunu gösterir. |

## Kayıt ayrıntısı

Bir satıra tıkladığınızda **Kayıt detayı** paneli açılır:

| Alan | Anlamı |
|---|---|
| **Zaman (yerel)** / **Zaman (UTC)** | Kaydın zamanı iki biçimde. |
| **Kullanıcı**, **Kaynak IP**, **Tarayıcı** | İşlemi yapan, bağlandığı adres ve kullandığı tarayıcı (örneğin Chrome 158 · Windows). İşlemi Easy2Patch'in arka plandaki bir işi yaptıysa (zamanlanmış yayın gibi) tarayıcı yerine **Sistem bileşeni** satırında o işin adı görünür. |
| **Ne oldu?** | Kaydın düz cümleyle açıklaması: kim, ne zaman, ne yaptı, sonuç ve süre. Yayın, dağıtım ve kaldırma kayıtlarında ürün adı ve sürümü, seçilen hedef ve ürünlerin sonucu da yazılır; örneğin "… Güncellemeler (WSUS) kanalında Microsoft Windows Desktop Runtime 10 (x64) 10.0.1 için yayın başlattı (hedef: All Computers). … Ürün sonuçları: 1 yayınlandı." |
| **Ürünler** | Yayın biletine bağlı kayıtlarda biletteki ürünler: ad ve gönderilen sürüm, sonuç (**Yayınlandı**, **Zaten yayınlıydı**, **Başarısız**…) ve hata nedeni. Başarısız ürünler en üstte; ürün adı ürünün ayrıntısını, **Yayın biletini aç** biletin tamamını açar. |
| **Hedef**, **Süre**, **Bilet** | İşlemin hedefi, ne kadar sürdüğü ve bağlı yayın bileti. Yayın kayıtlarında hedef ürünün kendisidir (ad + sürüm, ürüne bağlantı); birden çok üründe "N ürün" yazar ve bilete bağlanır. |
| **Parametreler** | İşlemin ayrıntıları. Parola ve anahtar gibi hassas değerler maskelenir. |
| **Değişiklik** | Ayar değişikliklerinde **Alan**, **Önce** ve **Sonra** değerleri. |
| **Bütünlük** | **Önceki hash**, **Bu kaydın hash'i** ve **Mühür**. "Kayıt zincirde doğrulandı; içerik mühürlendikten sonra değişmedi." ya da "Kayıt henüz mühürlenmedi; bir sonraki mühürle zincire bağlanacak." |
| **İlgili kayıtlar** | Aynı işlemle ilişkili diğer kayıtlar (ör. aynı yayın biletine ait olanlar). |

**Kopyala** düğmesi kaydı destek talebine eklemek için panoya kopyalar.

## Neler kaydedilir?

* Ayar değişiklikleri (önceki ve sonraki değerlerle),
* yayın, dağıtım, kaldırma, süre doldurma ve plan değişiklikleri,
* özel uygulama ekleme, düzenleme ve silme,
* oturum açma ve kapama, iki adımlı doğrulama işlemleri, kilit açma ve oturum sonlandırma,
* rol üyeliği değişiklikleri, lisans işlemleri, bakım işlemleri,
* zamanlanmış görev çalışmaları,
* sunucu hataları.

Yayın, dağıtım ve kaldırma kayıtlarının özeti ürünü adıyla söyler; örneğin **Yayın başlatıldı · Microsoft Windows Desktop Runtime 10 (x64) 10.0.1 · Güncellemeler (WSUS) · hedef: All Computers** ve bitişte **Yayın tamamlandı · Microsoft Windows Desktop Runtime 10 (x64) 10.0.1 · Güncellemeler (WSUS) · 1 yayınlandı · elle**. İlk üç ürün adıyla yazılır, fazlası "+N ürün daha" diye sayılır. Bitiş özeti sonuçları ayrı ayrı sayar (yayınlandı, zaten yayınlıydı, dağıtıldı, atlandı, başarısız) ve başarısız ürünlerin adlarını verir. Seçeneklerden yalnız varsayılandan farklı olanlar yazılır (yalnız yayın, yeniden gönder, kaldırma eylemi, son tarih…). Syslog / SIEM ve Windows Event Log'a giden satır aynı özeti kendi dilinde taşır. Bu biçimden önce yazılmış kayıtlar eski metinleriyle kalır.

Hangi işlemin hangi olay kimliğiyle yazıldığını [Olay kataloğu](olay-katalogu.md) sayfasında bulabilirsiniz.
