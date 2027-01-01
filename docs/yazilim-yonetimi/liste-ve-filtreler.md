# Liste ve filtreler

[English](../../docs-en/yazilim-yonetimi/liste-ve-filtreler.md)

Her kanal sayfasındaki ürün listesi, katalogdaki ürünleri (ve varsa özel uygulamalarınızı) kanalın hedefine göre gösterir. Liste varsayılan olarak ürün adına göre, sayfa başına 25 satır gösterir.

![Bir ürün satırının işlem menüsü](../.gitbook/assets/yazilim-satir-menusu.png)

## Filtre çubuğu

| Filtre | Seçenekler |
|---|---|
| **Ara…** | Ürün adı, üretici veya sürümde arar. Yazmayı bıraktığınızda liste süzülür. |
| **Kategori** | Katalog kategorileri (ör. tarayıcılar, yardımcı araçlar). |
| **Üretici** | Üretici listesi; liste içinde arama yapılabilir. |
| **Risk** | **Kritik**, **Yüksek**, **Orta**, **Düşük**, **Yok** — ürünün en yüksek CVSS skoruna göre. |
| **Durum** | **Dağıtıldı**, **Yayınlandı**, **Başarısız**, **Süresi doldu**, **Yayınlanmadı**. |
| **Plan** | **Tümü**, **Planda**, **Elle**, **Planda değil**. |
| **Kaynak** | **Tümü**, **Katalog**, **Özel** (yanında özel uygulama sayısı) ve **Özel ayarlı** (ürün düzeyinde özel ayarı olan ürünler). **Katalog** ve **Özel** seçenekleri yalnız özel uygulama desteklenen kanallarda (Uygulamalar (SCCM), Intune Uygulamaları) görünür. |

Çubukta ayrıca üç **hızlı süzgeç** düğmesi bulunur (yanındaki **?** ne yaptıklarını anlatır); düğmeye yeniden basınca süzgeç kalkar:

| Düğme | Gösterdiği ürünler |
|---|---|
| **Cihazı olanlar** | Herhangi bir hâlde (son sürüm kurulu, gerekli ya da eski sürüm) en az bir bilgisayarda görülen ürünler. |
| **Etkilenen cihazı olanlar** | Son sürüme ihtiyacı olan ya da eski sürümü yüklü en az bir bilgisayarı olan ürünler. |
| **Eski sürümü olanlar** | Eski sürümü en az bir bilgisayarda görülen ürünler. |

Cihaz kapsamı henüz hesaplanmamış bir ürün bu süzgeçlerde listelenmez.

Herhangi bir filtre etkinse çubukta **Temizle** düğmesi görünür ve tüm filtreleri sıfırlar.

Sütun başlıklarından ayrıca sıralama ve sütun süzgeçleri uygulanabilir (ör. **Boyut** için MB aralığı, **Risk (CVSS)** için 0–10 aralığı). Süzgeçler tüm ürünlere uygulanır, yalnız görünen sayfaya değil ([Tablolar ve filtreler](../arayuz/tablolar-ve-filtreler.md)).

## Cihaz kapsamı sütunları

Dört kanalın listesinde de aynı üç sütun bulunur. Sayılar ürüne aittir ve her kanalda aynıdır: **SCCM, WSUS ve Intune birlikte okunur**, aynı bilgisayar kaç kaynakta görünürse görünsün **bir kez** sayılır.

| Sütun | Anlamı |
|---|---|
| **Kurulu (son sürüm)** | Katalogdaki son sürümün kurulu olduğu bilgisayarlar. |
| **Gerekli** | Bir dağıtımın ya da güncellemenin (SCCM, WSUS, Intune) son sürüme ihtiyacı olduğunu söylediği ve son sürümü henüz kurulu olmayan bilgisayarlar. Yalnız **zorunlu** atamalar ve dağıtımlardan gelir: "kullanılabilir" olarak sunulan ya da kullanıcıya bırakılan kurulumlar bu sayıya girmez. SCCM'de dağıtım durumunu henüz bildirmemiş (**Bilinmiyor** / Unknown) bilgisayarlar da girmez; bunlar hücrenin ayrıntısında ayrı satırda yazar ve istemci durum bildirince sayıya geçer. |
| **Eski sürüm yüklü** | Envanterin ürünün daha eski bir sürümünü gördüğü ve son sürümün kurulu olmadığı bilgisayarlar. |

Nasıl sayıldığı:

* **Aynı bilgisayar bir kez:** Kaynaklardaki kayıtlar önce **Entra cihaz kimliğine**, bulunamazsa **seri numarasına**, o da yoksa **ada** göre aynı bilgisayar sayılır. Ad ile eşleşme en zayıf olandır.
* **Son 60 günde görünmeyen** bilgisayarlar sayılmaz; hücrenin ayrıntısında kaç bilgisayarın bu yüzden dışarıda kaldığı yazar. "Görülme" WSUS'ta son durum bildirimi, Intune'da son eşitleme, SCCM'de istemci sağlığının (client health) son etkinlik zamanıdır: SCCM'de "etkin" işaretli kalsa da 60 gündür politika istemeyen ya da envanter göndermeyen istemci sayılmaz.
* **Gerekli** ile **Eski sürüm yüklü** örtüşebilir: son sürüme ihtiyacı olan bir bilgisayar eski sürümü de taşıyabilir ve iki sayıda da yer alır. Örtüşen bilgisayar sayısı hücrenin ayrıntısında yazar.
* **Sürümü okunamayan** kurulumlar üç sütuna da girmez; ayrıntıda ayrıca belirtilir.
* **0**, gerçek bir sıfırdır; veri yoksa hücre **—** gösterir.

**—** işaretinin anlamları (üzerine gelince ya da **i** düğmesine basınca nedeni yazar):

* **Gerekli** için: ürün henüz yayınlanmamış ya da dağıtılmamıştır; yayından sonra dolar.
* **Eski sürüm yüklü** için: **özel uygulamalarda** her zaman **—**; sürüm karşılaştırması yapılamaz.
* Her sütun için: cihaz kapsamı henüz hesaplanmamıştır ya da bu ürün için bilinmiyor.

Veriler **Kayıtlar › Görevler**'deki **Cihaz kapsamı** görevi ile yenilenir: görev açıksa, lisansınız bu görevi kapsıyorsa ve SCCM, WSUS ya da Intune'dan en az biri okunabiliyorsa ilk hesap kurulum ya da yükseltmeden sonra birkaç dakika içinde yapılır (o zamana kadar sütunlar **—** gösterir; hiçbir kaynak okunamıyorsa **—** kalır), sonrasında **3 saatte bir** ve Intune anlık görüntüsünden sonra; beklemeden yenilemek için görevi **Şimdi çalıştır** ile başlatabilirsiniz ([Görevler](../kayitlar/gorevler.md)). Bir kaynak okunamadığında sayının yanında **saat simgesi** görünür: son başarılı veri gösterilir ve ayrıntıda hangi tarihe ait olduğu yazar.

**i** düğmesi (ya da hücrenin üzerine gelmek) kaynak kırılımını açar: her kaynağın kendi sayısı ve durumu ya da nedeni (örneğin Intune eşitlemesi kapalı), örtüşme, dışarıda kalanlar ve verinin zamanı. **Raporu aç** bağlantısı yalnız raporun tam o bilgisayar kümesini gösterdiği yerde bulunur (WSUS'ta kurulu ve gerekli bilgisayarlar); diğerlerinde sayı yalnız metindir.

## Bilgisayar listesi penceresi

Bir sütundaki **sayıya** tıklamak o sayının bilgisayarlarını bir pencerede listeler. Pencere başlığı ürünü ve sütunu yazar.

* **Kaynak sekmeleri:** **Birleşik** (hücredeki sayı; aynı bilgisayar bir kez), **SCCM**, **WSUS** ve **Intune**. Yalnız bu ürün için veri bildiren kaynaklar görünür; sekmedeki sayı o kaynağın sayısıdır.
* **Arama:** bilgisayar adında ya da seri numarasında arar (en çok 100 karakter); yazmayı bıraktığınızda liste yenilenir.
* **Sütunlar:** **Bilgisayar**, **Seri no**, **Eşleşme** (kayıtların aynı bilgisayar sayılma yolu: **Entra**, **Seri no** ya da **Ad**) ve **Kaynaklar** (bilgisayarın her kaynaktaki adı, kaynağın onu en son gördüğü zaman ve bu üründeki durumu).
* **Toplam**, Birleşik sekmesinde hücredeki sayıya eşittir; liste 50'şerli sayfalanır.
* Cihaz kapsamı ilk kez hesaplanıyorsa pencere "ilk kez hesaplanıyor" der, kendiliğinden yeniden dener ve **Yeniden dene** düğmesi sunar. Sayı bu ürün için bilinmiyorsa nedeni yazar; yetkiniz ya da lisansınız o kaynağı kapsamıyorsa bunu söyler.
* Pencerenin altında verinin zamanı yazar; veri güncel değilse saat simgesiyle belirtilir.

## Ürün seçme

* Satırın başındaki onay kutusu ürünü seçer; başlıktaki onay kutusu **Sayfadaki tümünü seç** işlevini görür.
* Seçimler sayfalar arasında korunur: birinci sayfadan birkaç ürün seçip ikinci sayfaya geçebilir, oradan da seçmeye devam edebilirsiniz.
* Bir veya daha çok ürün seçildiğinde sayfanın altında **toplu işlem çubuğu** açılır. Çubukta "N seçili" yazar ve yalnız seçimin durumuna uyan işlemler gösterilir. **Seçimi bırak** tüm seçimleri kaldırır.

## Satır menüsü

Bir satıra sağ tıklayarak veya satırın sonundaki **⋯** düğmesine tıklayarak o ürünün işlem menüsünü açabilirsiniz. Klavyede satır seçiliyken **Shift+F10** veya menü tuşu da menüyü açar; **Enter** ya da çift tıklama ürün ayrıntısını açar. Menüdeki işlemler [Yazılım Yönetimi](README.md) sayfasında gruplar hâlinde listelenmiştir.

## Filtrelerin korunması

Kanal sayfasındaki arama, filtre, sıralama, sayfa ve seçimler kanal başına saklanır. Ayar sayfalarına gidip döndüğünüzde ya da başka bir kanala geçip geri geldiğinizde liste bıraktığınız gibi açılır.

## Başka sayfalardan gelen bağlantılar

Panel, CVE ve Zamanlama sayfalarındaki bağlantılar kanal sayfasını hazır filtreyle açar: örneğin **Ayarlar › Zamanlama** sayfasındaki **Plandaki ürünler** bağlantısı listeyi **Zamanlanmış** ürünlere süzer; panelden **Yayına al** ürünü seçili ve ayrıntısı açık olarak getirir.

## Boş liste

* "Filtreye uyan ürün yok": filtrelerinizi gevşetin veya **Temizle**'ye tıklayın.
* "Süzgeçlere uyan kayıt yok": sütun süzgeçlerinden biri hiçbir satırla eşleşmiyor; **Süzgeçleri temizle**'ye tıklayın.
* "Veriler yüklenemedi": **Yeniden dene**'ye tıklayın; sorun sürerse [Sorun giderme](../sorun-giderme/README.md) bölümüne bakın.
