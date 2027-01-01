# Easy2Patch 3 ve eski 4.x sürümlerinden kalan SCCM uygulamaları

[English](../../docs-en/yazilim-yonetimi/sccm-eski-uygulamalar.md)

Easy2Patch 3'ten ya da damga öncesi 4.x sürümlerinden geçtiyseniz SCCM'de aynı ürün için daha önce oluşturulmuş uygulamalar bulunabilir. Easy2Patch bunları kendi uygulaması saymıyorsa aynı ürün için ikinci bir uygulama oluşturmak yerine yayını durdurur ve eşleştirmenizi ister. Bu sayfa nedenini, **Eşleşme adayları** penceresini ve mükerrerleri SCCM veritabanında nasıl listeleyeceğinizi anlatır.

## Neden yabancı görünür?

Easy2Patch 4.2 bir SCCM uygulamasını yalnız iki durumda kendi uygulaması sayar:

* Uygulamanın kendi veritabanında **takip kaydı** vardır.
* Uygulamanın açıklamasında `[E2P-SWID:…]` **damgası** vardır.

Easy2Patch 3 ve damga öncesi 4.x sürümlerinin oluşturduğu uygulamalarda bunların ikisi de yoktur. Adı ve sürümü aynı olsa bile 4.2 bu uygulamaları **yabancı** sayar. Adı tutan her uygulamayı otomatik sahiplenmez; böylece sizin elle oluşturduğunuz bir uygulamaya yanlışlıkla dokunulmaz.

## Easy2Patch izi

Damgasız bir uygulamanın Easy2Patch tarafından oluşturulmuş olabileceğini gösteren işarete **Easy2Patch izi** denir.

| İz | Ölçüt |
|---|---|
| **Güçlü** | Açıklamada `Published by Easy2Patch` geçer. |
| **Güçlü** | Açıklama, katalogdaki ürünün açıklamasıyla birebir aynıdır. |
| **Güçlü** | Yayımcı `Published by Easy2Patch`'tir. |
| **Zayıf** | Yalnız ad, sürüm ve yayımcı katalogla tutar (büyük/küçük harf, boşluk ve "(x64)", "(MSI)" gibi ekler dikkate alınmaz). |

Hiçbir ölçüt tutmuyorsa uygulama sizindir; Easy2Patch ona dokunmaz.

## Yayında ne olur?

Bir ürünü SCCM'ye yayınlarken aynı ürün için takipsiz ve izli bir uygulama bulunursa:

* Yeni uygulama **oluşturulmaz**.
* Ürünün durumu **eşleşme bekliyor** olur (olay kodu `sccm.adoption_pending`) ve ekranda **Eşleşme adayları** penceresine giden bağlantı görünür.
* Yayın, aday sahiplenilince ya da **Benim değil** seçilince devam eder.

## Ürün listesindeki "Eşleşme bekliyor" rozeti

**Uygulamalar (SCCM)** listesinde ve panodaki kanal durumunda bu ürün kırmızı **Başarısız** yerine sarı **Eşleşme bekliyor** rozetiyle görünür. Bu bir hata değildir: başarısız sayılarına, uyarı kurallarına ve e-postalara girmez.

* Rozete tıklayınca **Eşleşme adayları** penceresi açılır (yazma izniniz varsa).
* Panoda ürünün **Yayına al** menüsünde SCCM satırı sarı **Eşleşme bekliyor** yazar; satıra tıklayınca **Uygulamalar (SCCM)** listesi yalnız bu ürünlerle süzülmüş açılır ve (yazma izniniz varsa) **Eşleşme adayları** penceresi de açılır.
* Ürünün adaylarına **Sahiplen**, **Emekliye ayır** ya da **Benim değil** kararını verin. Ürün için bekleyen aday kalmayınca rozet kendiliğinden kalkar.
* Karar, aynı anda süren bir yayınla çakışırsa rozet bir sonraki yayına kadar yeniden görünebilir; bu bir hata değildir.
* Karardan sonra ürünü yeniden yayınlayın ya da bir sonraki zamanlanmış yayını bekleyin; ürün normal durumunu alır.
* Durum süzgecinde **Eşleşme bekliyor** seçeneğiyle bu ürünleri ayrıca listeleyebilirsiniz.

## Eşleşme adayları penceresi

Pencereye iki yoldan ulaşırsınız:

* **Yazılım Yönetimi › Uygulamalar (SCCM)** sayfasında **Eşitle** sonrasındaki bildirimden,
* aynı sayfadaki **N eşleşme adayı** rozetinden.

Liste ürün bazındadır: aynı katalog ürününe düşen tüm SCCM uygulamaları tek satırda toplanır.

| Öğe | Açıklama |
|---|---|
| **Asıl / Kopya** | Easy2Patch'in takip ettiği (ya da önerilen) uygulama **Asıl**, aynı ürünün diğer uygulamaları **Kopya** olarak işaretlenir. |
| **Güçlü / Zayıf iz** | Yukarıdaki tabloya göre izin gücü. Zayıf izli adaylar uyarıyla gösterilir; yalnız tek tek onaylayarak sahiplenin. |
| **Dağıtım ve kurulu cihaz sayısı** | Her uygulamanın dağıtım sayısı ve kurulu olduğu cihaz sayısı. |

Satır başına işlemler:

| İşlem | Ne yapar |
|---|---|
| **Sahiplen** | Uygulamayı takip kaydına yazar ve açıklamasına damga ekler. Bundan sonra sonraki yayınlar bu uygulamayı günceller; ikinci uygulama oluşmaz. |
| **Emekliye ayır** | Kopyayı SCCM'de emekliye ayırır. Yalnız **dağıtımı olmayan** kopyalarda kullanılabilir. |
| **Benim değil** | Uygulamayı yok sayar; yayın kapısı bu uygulama için artık durmaz. |

Hiçbir uygulama kendiliğinden silinmez, emekliye ayrılmaz ya da sahiplenilmez; her işlem sizin onayınızla yapılır. Aynı üründe birden çok aday varsa hangisinin **Asıl** olacağını siz seçersiniz.

## Easy2Patch 3 eşleme dosyasını içe aktarma

Easy2Patch 3, kendi oluşturduğu SCCM uygulamalarını hangi ürüne ait olduklarıyla birlikte `mapSCCMPackageId.json` dosyasında tutar. Bu dosyayı 4.2'ye aktarırsanız Easy2Patch 3'ün uygulamaları doğrudan ürünlere bağlanır: sonraki yayın bu uygulamayı günceller ya da yeni sürümde düzgünce emekliye ayırır, kopya oluşturmaz. Eşleşme adaylarını tek tek onaylamaktan daha güvenilirdir, çünkü eşlemeyi Easy2Patch 3'ün kendi kaydı söyler.

### Dosyayı bulma

Dosya, Easy2Patch 3 sunucusunda Easy2Patch 3 ayarlarındaki veri klasöründedir (**DataPath**). Varsayılan yer Easy2Patch 3 kurulum klasörünün altındaki `Data` klasörüdür (`<kurulum klasörü>\Data\mapSCCMPackageId.json`). Dosyayı 4.2'ye erişen bilgisayara kopyalayın. Dosya en çok 5 MB olabilir; içinde parola ya da gizli bilgi yoktur.

### İçe aktarma

1. **Yazılım Yönetimi › Uygulamalar (SCCM)** sayfasını açın.
2. Durum kartındaki **Bakım** düğmesine tıklayın ve pencerenin üstündeki **Easy2Patch 3 eşleme dosyasını içe aktar** düğmesini seçin. Aynı düğme **Eşleşme adayları** penceresinin üstünde de vardır.
3. **Eşleme dosyası (mapSCCMPackageId.json)** alanında dosyayı seçin. Dosya önce denetlenir ve her satırın durumu listelenir; bu aşamada hiçbir şey yazılmaz.
4. Listeyi inceleyin ve **İçe aktar** düğmesiyle onaylayın. Yalnız **İçe aktarılacak** satırların takip kaydı yazılır.
5. Sonuç listesi gösterilir. Easy2Patch damgası, ürünün sonraki yayınında uygulamanın açıklamasına yazılır.

Her satır şöyle doğrulanır: uygulama SCCM'de `ScopeId/ApplicationId` kimliğiyle aranır; var olmalı, en son revizyonu alınır ve emekliye ayrılmamış olmalıdır. Ürün Easy2Patch kataloğunda önce **SoftwareId**, bulunamazsa **PackageId** ile aranır. Aynı ürün için dosyada birden çok satır varsa en sondaki geçerli satır kullanılır, çünkü Easy2Patch 3 yeni eşlemeyi dosyanın sonuna ekler.

### Satır durumları

| Durum | Anlamı |
|---|---|
| **İçe aktarılacak** | Önizlemede: onaylayınca takip kaydı yazılacak. |
| **İçe aktarıldı** | Takip kaydı yazıldı; sonraki yayın bu uygulamayı kullanır. |
| **Zaten takipte** | Ürünün ya da uygulamanın takip kaydı zaten var, ya da dosyada aynı ürün için daha yeni bir satır var. Mevcut kaydın üzerine yazılmaz. |
| **SCCM'de yok** | Bu kimlikle SCCM'de uygulama yok; uygulama silinmiş olabilir. |
| **Emekliye ayrılmış** | Uygulama SCCM'de emekliye ayrılmış; içe aktarılmaz. |
| **Devre dışı** | Uygulama SCCM'de devre dışı; içe aktarılmaz. Uygulamayı SCCM'de etkinleştirip dosyayı yeniden içe aktarın. |
| **Katalogda yok** | Ürün Easy2Patch kataloğunda bulunamadı ya da birden çok kayda karşılık geliyor. |
| **Geçersiz** | Satırda kimlik alanları eksik ya da biçimsiz, veya uygulama başka bir ürünün Easy2Patch damgasını taşıyor. |
| **Yazılamadı** | Takip kaydı Easy2Patch veritabanına yazılamadı; açıklamadaki hatayı giderip dosyayı yeniden içe aktarın. |

İçe aktarma güvenle yinelenebilir: içe aktarılmış satırlar ikinci seferde **Zaten takipte** olarak görünür. Hiçbir uygulama silinmez ya da emekliye ayrılmaz. Her içe aktarma olay kaydına özet olarak yazılır ve denetim kaydına işlenir.

Dosyada olmayan uygulamalar için (ör. 4.0.9'un açtığı kopyalar) **Eşleşme adayları** penceresini kullanın. Easy2Patch 3 ayarlarının aktarımı için bkz. [Ayarları dışa / içe aktarma](../ayarlar/ayarlari-disa-ice-aktarma.md).

## SCCM veritabanında mükerrerleri listeleme

Salt okunur sorgulardır; SCCM sitesinin veritabanında (`CM_<site kodu>`) çalıştırın. Okuma izni için bkz. [Gereksinimler ve izinler](../kurulum/gereksinimler-ve-izinler.md). `1033` yerine site dilinizin LocaleID değerini yazın.

Aynı ad ve sürümde birden çok canlı uygulama:

```sql
SELECT LTRIM(RTRIM(UPPER(a.LocalizedDisplayName))) AS Ad, a.SoftwareVersion, COUNT(*) AS Adet
FROM fn_ListLatestApplicationCIs(1033) a
WHERE a.IsExpired = 0
GROUP BY LTRIM(RTRIM(UPPER(a.LocalizedDisplayName))), a.SoftwareVersion
HAVING COUNT(*) > 1 ORDER BY Adet DESC;
```

Kopyaların ayrıntısı; hangisinin Easy2Patch 3 / 4.2 kaynaklı olduğu yan yana görünür:

```sql
SELECT a.LocalizedDisplayName, a.SoftwareVersion, a.Manufacturer, a.CI_UniqueID, a.ModelName,
       a.DateCreated, a.CreatedBy, a.IsDeployed, a.IsEnabled, a.IsExpired,
       CASE WHEN a.LocalizedDescription LIKE '%[[]E2P-SWID:%' THEN '4.2 (damgali)'
            WHEN a.LocalizedDescription LIKE '%Published by Easy2Patch%' THEN 'E2P3 / damgasiz E2P'
            ELSE 'isaretsiz (musteri?)' END AS Kaynak,
       a.LocalizedDescription
FROM fn_ListLatestApplicationCIs(1033) a
WHERE a.IsExpired = 0 AND EXISTS (
  SELECT 1 FROM fn_ListLatestApplicationCIs(1033) b
  WHERE b.IsExpired = 0 AND b.CI_ID <> a.CI_ID
    AND LTRIM(RTRIM(UPPER(b.LocalizedDisplayName))) = LTRIM(RTRIM(UPPER(a.LocalizedDisplayName))))
ORDER BY a.LocalizedDisplayName, a.DateCreated;
```

## Gerekli izinler

Eşleşme adaylarını görmek, **Sahiplen** / **Emekliye ayır** işlemlerini yapmak ve Easy2Patch 3 eşleme dosyasını içe aktarmak için SCCM uygulamalarını yayınlamak ve eşitlemek için gereken izinler yeterlidir; ek izin gerekmez. Ayrıntı: [SCCM bağlantısı › Gerekli izinler](../ayarlar/baglanti-ayarlari/sccm.md#gerekli-izinler).

## İlgili sayfalar

* [Uygulamalar (SCCM)](uygulamalar-sccm.md)
* [Yayın başarısız oluyor](../sorun-giderme/yayin-basarisiz.md)
* Yardım için: support@easy2patch.com · www.easy2patch.com · docs.easy2patch.com
