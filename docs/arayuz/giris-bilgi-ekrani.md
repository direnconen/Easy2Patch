# Giriş bilgi ekranı

[English](../../docs-en/arayuz/giris-bilgi-ekrani.md)

Portala girdiğinizde, dikkat gerektiren bir durum varsa ekranın ortasında kısa bir **Dikkat gerektiren durumlar** penceresi açılır. Her durum tek satırdır; satırın sonundaki **Aç** bağlantısı ilgili ekranı **yeni bir tarayıcı sekmesinde** açar, böylece pencereyi kapatmadan hatanın ayrıntısına bakabilirsiniz.

## Kimler görür

Pencere, katalog eşitleme izni (`catalog.sync`) olan rollere gösterilir: **Administrator**, **Application Manager**, **Update Manager** ve **Intune Manager**. **Root**, **Report Operator** ve **Read-Only** rolleri görmez. Her yönetici için ayrı değerlendirilir; bir yöneticinin susturması diğerlerini etkilemez.

Yayın satırları yalnız sizin görebildiğiniz ve lisansınızın kapsadığı kanallar için çıkar (ör. Application Manager rolü yalnız **Uygulamalar (SCCM)** kanalını görür).

## Ne zaman açılır

Aşağıdaki koşullardan **en az biri** varsa pencere açılır. Koşulların hiçbiri yoksa pencere çıkmaz.

| Koşul | Ne zaman | Aç bağlantısı |
|---|---|---|
| **Katalog güncellemesi planlanan saatte çalışmadı** | Otomatik katalog eşitlemesi açık, planlanan çalışma saatinin üzerinden 1 saat geçtiği hâlde eşitleme başlamadı ve şu anda çalışmıyor. Satırda plan saati ve son başarılı eşitleme yazar. | **Ayarlar › Zamanlama** (katalog planı) |
| **Son katalog güncellemesi başarısız** | Son zamanlanmış eşitleme hatayla bitti ve sonrasında başarılı bir eşitleme (elle başlatılan dahil) olmadı. Satırda hatanın kısa metni ve son başarılı eşitleme yazar. | **Ayarlar › Zamanlama** |
| **Otomatik katalog güncellemesi kapalı** | Otomatik eşitleme ya da katalog işi kapalı ve son başarılı eşitleme 7 günden eski (veya katalog hiç eşitlenmedi). | **Ayarlar › Zamanlama** |
| **Kanal: N yazılım yayınlanamadı** | SCCM uygulamaları, WSUS güncellemeleri, Intune uygulamaları ve Intune güncellemeleri kanallarının her biri için **son biten** yayın / dağıtım işleminde en az bir yazılım başarısız oldu (ya da işlemin kendisi başarısız bitti). | **Kayıtlar › Yayın** sekmesinde o işlemin yalnız başarısız ürünleri. Kayıtlar görüntüleme izni yoksa kanalın ürün listesi, başarısızlar süzgeciyle. |
| **Son katalog güncellemesinde N sürümde kritik CVE (CVSS ≥ 9)** | Son katalog güncellemesiyle gelen ya da değişen katalog sürümlerinden, **o sürümün kendisine** bağlı en yüksek CVSS puanı 9 veya üzeri olanlar. Satırda ilk üç ürün adı yazar. | **CVE** sayfası, kritik süzgeciyle. CVE izni yoksa ürün listesi, kritik risk süzgeciyle. |

> [!NOTE]
> Katalog koşulu, ürünlerin "çevrim içi sürüm daha yeni" bilgisine bakmaz; **Ayarlar › Zamanlama** sayfasındaki katalog eşitlemesi işinin durumuna (son çalışma, sonuç, sonraki plan) bakar.

CVE koşulunda yalnız katalog eşitlemesinin ürünün **katalogdaki sürümüyle** (CPE + sürüm) eşlediği CVE'ler sayılır. Ürünün eski sürümlerine ait CVE'ler ve sürüm ayırt etmeyen ürün hattı eşlemeleri (Microsoft Defender ürün adı, anahtar kelime) sayılmaz. Katalog kaynağı bir ürün için sürüme bağlı CVE bilgisi vermiyorsa o ürün bu satırda görünmez. "Son güncelleme", katalog eşlemelerinde değişiklik yapan son katalog eşitlemesidir.

## Pencereyi kapatma

* Pencere **Okudum** kutusu işaretlenmeden kapatılamaz; **Kapat** düğmesi o zamana kadar pasiftir. Köşede kapatma düğmesi yoktur; Esc tuşu ve pencerenin dışına tıklamak pencereyi kapatmaz.
* Pencere aynı oturumda bir kez gösterilir: **Okudum** + **Kapat** ile kapatıldıktan sonra sayfayı yenilemek pencereyi yeniden açmaz; pencerenin **Aç** bağlantılarıyla (ya da aynı oturumda) açılan diğer sekmelerde de çıkmaz. Kapatmadan aynı sekme yenilenirse pencere yeniden gelir. Bir sonraki girişte, koşul hâlâ varsa yeniden çıkar.

## 30 gün gösterme

**30 gün gösterme** kutusunu işaretleyip **Kapat** derseniz pencere **sizin için** o andan itibaren 30 gün gösterilmez. Süre sabittir, ayar değildir. Tercih sunucuda saklandığı için başka bir tarayıcıdan ya da bilgisayardan girdiğinizde de geçerlidir.

## Yeniden gösterme

**Ayarlar › Genel Ayarlar › Genel** sayfasının sağındaki **Giriş bilgi ekranı** kartı durumu gösterir:

* Susturulmuşsa bitiş tarihi ve **Yeniden göster** düğmesi görünür. Düğme susturmayı hemen kaldırır; pencere bir sonraki girişinizde (koşul varsa) yeniden açılır.
* Susturulmamışsa kart **Açık** yazar.

Kart yalnız pencereyi alan rollere görünür.

## Denetim kayıtları

Pencereyle ilgili her adım **Kayıtlar › Denetim** sekmesine kullanıcı adınızla yazılır (Event Log / Syslog kopyaları da aynı satırdan gider):

| Olay | Tür | Özet |
|---|---|---|
| Pencere gösterildi | Görüntüleme | Giriş bilgi ekranı gösterildi · katalog uyarısı · başarısız yayın kanalı · kritik CVE'li ürün sayıları |
| Okundu ve kapatıldı | Değişiklik | Giriş bilgi ekranı okundu ve kapatıldı |
| 30 gün susturuldu | Değişiklik | Giriş bilgi ekranı 30 gün susturuldu · bitiş tarihi |
| Susturma kaldırıldı | Değişiklik | Giriş bilgi ekranı susturması kaldırıldı · sonraki girişte yeniden gösterilir |

Koşullar okunamazsa (ör. veritabanına o an erişilemiyorsa) o koşul için satır çıkmaz ve sunucu günlüğüne uyarı yazılır; yanlış bir uyarı gösterilmez.
