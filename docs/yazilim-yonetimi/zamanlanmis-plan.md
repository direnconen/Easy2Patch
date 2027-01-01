# Zamanlanmış plan

[English](../../docs-en/yazilim-yonetimi/zamanlanmis-plan.md)

Her kanalın kendi **zamanlanmış yayın planı** vardır. Plana eklediğiniz ürünler, plan her çalıştığında Easy2Patch servisi tarafından otomatik olarak yayınlanır; katalogda ürünün yeni bir sürümü varsa o sürüm hedefe gönderilir. Bir kanalın planı veya elle yayını diğer kanalları etkilemez.

![Planı düzenle penceresi](../.gitbook/assets/yazilim-plan-duzenle.png)

## Plan şeridi

Kanal sayfasının üstündeki **Zamanlanmış yayın planı** şeridi şunları gösterir:

* kanalın adı ve **N üründe plan var**,
* tekrar (ör. "Her gün 03:00", "Her hafta Pzt, Per 02:30", "Her ayın 3. çarşambası 03:00"); plan **katalog eşitlemesinden sonra** kipindeyse tekrar yerine bu ifade yazar,
* **sonraki çalışma** zamanı (plan kapalıysa **—**),
* plan kapalıysa **Otomatik yayın KAPALI — plan çalışmaz** uyarısı.

Şeritteki düğmeler (kanalda değişiklik yetkiniz varsa):

| Düğme | Etki |
|---|---|
| **Otomatik yayın** anahtarı | Açıkken zamanlanmış görev plandaki ürünleri yayınlar. Kapalıyken plan çalışmaz; elle yayın bundan etkilenmez. |
| **Planı düzenle** | Tekrarı ve saati değiştirir. |
| **Planı şimdi çalıştır (N)** | Plandaki tüm ürünleri hemen yayınlar. Kanal kilitliyken veya planda ürün yoksa pasiftir. |

## Ürünleri plana ekleme

1. Listeden bir veya daha çok ürün seçin (ya da tek ürün için satırın **⋯** menüsünü açın).
2. **Zamanlanmış plana ekle**'ye tıklayın.
3. Onay penceresi kaç ürünün ekleneceğini ve bir sonraki planlı çalışmanın zamanını gösterir: "Şu an hedefe hiçbir şey gönderilmez; ürünler bir sonraki planlı çalışmada otomatik yayınlanır."
4. **Planı kaydet**'e tıklayın.

Zaten planda olan ürünler ve pasif özel uygulamalar plana eklenmez; onay penceresi yalnız gerçekten eklenecek ürünleri sayar.

## Ürünleri plandan çıkarma

Ürünleri seçip **Plandan çıkar**'a tıklayın ve onaylayın. Hedefteki mevcut yayınlar **silinmez**; ürünler yalnız sonraki planlı çalışmalara dahil edilmez. Hedefteki nesneyi de kaldırmak istiyorsanız ayrıca **Hedefteki nesne** grubundaki kaldırma işlemlerini kullanın.

### Hedeften kaldırırken plandan da çıkarma

Plandaki bir ürünü **Hedefteki nesne** grubundan kaldırdığınızda (SCCM / Intune uygulaması ya da WSUS güncellemesi) onay penceresinde **Plandan da çıkar** seçeneği görünür; varsayılan olarak seçilidir.

* **Seçili:** ürün hedeften kaldırılır ve plandan çıkarılır; zamanlanmış yayın onu yeniden göndermez.
* **Seçili değil:** ürün planda kalır. Sonraki zamanlanmış yayın ürünü hedefte bulamaz ve yeniden yayınlar (yeni uygulama / güncelleme, otomatik dağıtım açıksa yeni dağıtım).

Seçenek yalnız kaldırılan ürünlerden en az biri plandaysa görünür; ürün listesinden yalnız dağıtım kaldırılırken görünmez (uygulama hedefte kalır). Bakım penceresindeki **Dağıtımı sil** işleminde ise aynı mantık **Plandaki otomatik dağıtımı da kapat** adıyla sunulur ([Hedefteki nesneler](hedefteki-nesneler.md#dağıtımı-sil)). Kaldırma başlayamazsa plan değişmez. Plandan çıkarma başarısız olursa kaldırma yine sürer ve bir uyarı gösterilir; ürünleri bu sayfadan **Plandan çıkar** ile çıkarın.

### Değişiklik yoksa çalışma atlanır

Katalogda, planda, ürün özelleştirmelerinde, ilgili ayarlarda ve hedefteki izleme kayıtlarında önceki çalışmadan beri değişiklik yoksa ve önceki çalışma temiz bittiyse zamanlanmış çalışma hiç başlamaz; **Kayıtlar › Görevler** sekmesinde **atlandı: değişiklik yok** olarak (ayrıntısıyla) görünür; yazılım sayfasındaki plan şeridinde son çalışma nötr renkte **Değişiklik yok · son tam koşu &lt;zaman&gt;** olarak gösterilir. Bir çalışma sürerken gelip atlanan tetik ("zaten çalışıyor") plan şeridinde o çalışmanın sonucunun yerini almaz. Hedef sistemde (SCCM, WSUS, Intune) elle yapılan değişiklikleri yakalamak için en az **Tam yayın denetimi aralığı** (varsayılan 6 saat; **Ayarlar › Genel Ayarlar › Genel**) kadar sürede bir tam çalışma yapılır. Elle başlatılan yayınlar ve **Planı şimdi çalıştır** her zaman tam çalışır. Ayrıntı: [Genel ayarlar](../ayarlar/genel-ayarlar/genel.md#değişmemiş-çalışmaların-atlanması).

Planda hiç ürün yoksa (ör. **Hedeften kaldır** ile **Plandan da çıkar** planı boşalttıysa) çalışma ürünsüz biter ve plan şeridinde son çalışma **Planda ürün yok** olarak görünür. Ürünleri olup hepsi zaten yayında olan çalışma **Gönderilecek yeni şey yok (hepsi zaten yayında)** der.

### Zaten hedefte olan ürünler

Zamanlanmış her çalışma plandaki bütün ürünleri denetler. Ürünün bu sürümü hedefte zaten varsa (aynı paket) hiçbir şey gönderilmez: yeni uygulama, yeni revizyon ya da yeni dağıtım oluşmaz. Ürün detayındaki **Yayın geçmişi** bu çalışmaları **Atlandı** olarak gösterir; art arda atlanan çalışmalar tek satırda toplanır ve satırdaki sayı kaç çalışmada atlandığını gösterir ([Ürün detayı](urun-detayi.md)). "Yayın başarılı" uyarısı yalnız gerçekten bir şey yayınlandığında ya da dağıtıldığında gönderilir.

Dağıtım ayarı (SCCM otomatik dağıtım, Intune otomatik atama) sonradan değiştirilirse zaten hedefte olan sürüm bundan etkilenmez: dağıtımsız yayınlanmış sürüm sonraki çalışmada dağıtılmaz, dağıtılmış sürümün dağıtımı kaldırılmaz. Ayar yalnız yeni sürümlere uygulanır. Ayrıntı: [Uygulama dağıtımı (SCCM)](../ayarlar/dagitim-ayarlari/uygulama.md#dağıtım-ayarı-değişikliği-yalnız-yeni-sürümlere-uygulanır), [Intune dağıtımı](../ayarlar/dagitim-ayarlari/intune.md#atama-ayarı-değişikliği-yalnız-yeni-sürümlere-uygulanır).

## Planı düzenleme

**Planı düzenle** penceresinde:

| Alan | Açıklama |
|---|---|
| **Otomatik yayın** | Planı açar / kapatır. |
| **Katalog eşitlemesinden sonra çalış** | Açıkken plan kendi saatiyle değil katalog eşitlemesi bitince çalışır; tekrar alanları gizlenir ([ayrıntı](#katalog-eşitlemesinden-sonra)). Kapatınca seçtiğiniz tekrar ve saat geçerli olur. |
| **Tekrar** | **Saatlik**, **Günlük**, **Haftalık** veya **Aylık**. |
| **Kaç saatte bir** | Saatlik planda iki çalışma arasındaki saat (1–23). Çalışmalar gece yarısından başlayarak bu aralıkla yapılır. |
| **Saat** | Günlük, haftalık ve aylık planda çalışma saati (SS:dd). Varsayılan 03:00. |
| **Günler** | Haftalık planda çalışılacak günler; en az bir gün seçilmelidir. |
| **Ayın günü** / **Haftanın günü** | Aylık planda günün nasıl seçileceği: ayın belirli bir tarihi ya da ayın belirli bir haftanın günü (ör. üçüncü çarşamba). |
| **Ayın günü** | Aylık planda çalışılacak gün (1–31). Ay bu günü içermiyorsa (ör. 31) plan o ay çalışmaz. |
| **Sıra** ve **Gün** | **Haftanın günü** seçildiğinde ayın kaçıncı (**1.**, **2.**, **3.**, **4.** veya **Son**) hangi günü (Pazartesi … Pazar) çalışılacağı. **Son**, o günün ayın içindeki son tekrarıdır; ayda o günden dört tane de olsa beş tane de olsa sonuncusu seçilir. |
| **Gün kaydırma** | İsteğe bağlı, 0–30 gün. Çalışmayı seçilen günden bu kadar gün sonraya alır; kaydırma ayın sonunu aşarsa çalışma sonraki aya geçer. Örneğin **Sıra** 2., **Gün** Salı, **Gün kaydırma** 1: "Her ayın 2. salısından 1 gün sonra 03:00". |

Pencerenin altındaki özet satırı planın ne zaman çalışacağını yazar ve ayarı değiştirdikçe güncellenir. Aylık tekrar seçeneklerinin örnekleri [Zamanlama](../ayarlar/zamanlama.md) sayfasındadır.

> [!NOTE]
> Plan saatleri **sunucunun saat dilimine** göredir; pencerede sunucunun saat dilimi belirtilir. Son ve sonraki çalışma zamanları ise sizin bilgisayarınızın saatiyle gösterilir.

Aynı ayarlar **Ayarlar › Zamanlama** sayfasında dört kanal için yan yana da düzenlenebilir ([Zamanlama](../ayarlar/zamanlama.md)).

### Katalog eşitlemesinden sonra

Planın zamanlamasını iki yerden aynı şekilde yürütebilirsiniz: kanal sayfasındaki **Planı düzenle** penceresinden ve **Ayarlar › Zamanlama** sayfasındaki kanal kartından. İkisi **aynı bileşeni** kullanır (**Katalog eşitlemesinden sonra çalış** anahtarı, kapalıyken **Tekrar** / **Saat** / **Günler** alanları, aynı doğrulama kuralları ve "?" açıklamaları) ve aynı kaydı yazar (otomatik yayın, katalog eşitlemesinden sonra, tekrar). Birinde kaydettiğiniz değişiklik ötekinde sayfayı yenilemeden görünür; **sonraki çalışma** iki yerde aynı değerdir.

| Anahtar | Plan nasıl çalışır |
|---|---|
| **Açık** | Kanalın kendi saati kullanılmaz; **Tekrar**, **Saat** ve gün alanları pencerede gösterilmez. Plan, katalog eşitlemesi bitince sırayla çalışır: **WSUS → SCCM → Intune Güncellemeler → Intune Uygulamalar**; her kanal bir öncekinin bitmesini bekler. |
| **Kapalı** | Kanal bağımsız çalışır: pencerede seçtiğiniz tekrar ve saat geçerlidir. |

> [!WARNING]
> Anahtar açıkken plana saat girmek, o saatte yayın başlatmaz. Kanalı belirli bir saatte çalıştırmak için önce **Katalog eşitlemesinden sonra çalış** anahtarını kapatın, sonra saati kaydedin.

Plan bu kipteyken şerit **katalog eşitlemesinden sonra · sonraki çalışma: &lt;tarih&gt;** yazar. Gösterilen zaman **katalog eşitlemesinin başlangıç saatidir** (**Ayarlar › Zamanlama** sayfasındaki katalog eşitlemesinin sonraki çalışması); yayın bu saatte değil, eşitleme **bitince** yukarıdaki sırayla başlar, dolayısıyla kanalın fiilen başlayacağı an eşitlemenin süresi ve önceki kanalların yayın süresi kadar sonra olur. Katalog eşitlemesi kapalıysa ya da sonraki çalışması okunamıyorsa şerit **—** gösterir. Plan kapalıysa her iki kipte de **—** gösterilir. Ürün listesindeki **Mod** sütununda planlı ürünlerin altında görünen **sonraki çalışma** da aynı zamandır. Çalışma, zamanlayıcı çalışmadığı için kaçırılırsa şerit gecikmeyi aynı şekilde belirtir.

## Planı şimdi çalıştırma

**Planı şimdi çalıştır** penceresi "Plandaki N ürün … hedefine yayınlanacak. İşlem arka planda sürer." uyarısını gösterir. **Başlat → hedef**'e tıkladığınızda yayın başlar ve yayın penceresinde izlenir ([Yayın penceresi ve kilit](yayin-penceresi-ve-kilit.md)).

Planın çalıştırılması **yayın ve dağıtımı** birlikte yapar: dağıtım ayarlarında (ya da ürünün özel ayarlarında) otomatik dağıtım / atama tanımlıysa yayınlanan ürünler için dağıtım da oluşturulur.

## Plan çalışırken ne olur?

* Plan çalışmaya başladığında kanal kilitlenir; kilit şeridi sayfada görünür ve bu kanalda yeni yayın başlatılamaz. Diğer kanallar etkilenmez.
* Plan, **Ayarlar › Genel Ayarlar › Genel** sayfasındaki **Zamanlanmış işlem zaman aşımı (saat)** süresinden uzun sürerse durdurulur; böylece askıda kalan bir yayın sonraki planları engellemez.
* Plan etkin ama planda ürün yoksa, ya da kanal başka bir yayın tarafından kilitliyse çalışma atlanır ve kayıtlara yazılır. Bu durumlar için hazır uyarı kuralları vardır ("Plan boş", "Yayın atlandı: kanal kilitli").
* Sonuç her ürünün satırına "zamanlanmış" olarak yazılır; ayrıntı **Kayıtlar › Yayın** sekmesindedir.

> [!WARNING]
> Zamanlanmış planlar Easy2Patch servisi tarafından çalıştırılır. Servis durmuşsa planlar çalışmaz. Servis durumunu **Ayarlar › Zamanlama** sayfasındaki **Servis** kartından kontrol edin.
