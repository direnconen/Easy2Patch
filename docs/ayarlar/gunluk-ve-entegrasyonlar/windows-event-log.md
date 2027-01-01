# Windows Event Log

[English](../../../docs-en/ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)

**Ayarlar › Günlük ve Entegrasyonlar › Windows Event Log** sayfası, Easy2Patch olaylarının Easy2Patch sunucusunun Windows olay günlüğüne yazılmasını yapılandırır. SIEM toplayıcıları ve izleme araçları olayları buradan toplayabilir.

![Windows Event Log ayarları ve olay listesi](../../.gitbook/assets/ayarlar-event-log.png)

## Ayarlar

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Windows Event Log'a yaz** | Açık | Açıkken olay kataloğunda Event Log'a yönlendirilen olaylar bu sunucunun Windows olay günlüğüne yazılır. |
| **Kaynak** | Easy2Patch | Kayıtların kaynak adı; varsayılan olarak kendi **Easy2Patch** günlüğündeki **Easy2Patch** kaynağıdır. Zorunlu. |
| **En düşük seviye** | Warning | Bu seviye ve üstündeki olaylar yazılır (Information < Warning < Error < Critical). |
| **Kayıt dili** | English | Windows olay günlüğüne yazılan kayıtların dili. Alan adları her dilde aynı kalır. |

## Olaylar nerede görünür?

Olay Görüntüleyicisi'ni açın (`eventvwr.msc`) ve **Uygulama ve Hizmet Günlükleri › Easy2Patch** günlüğüne bakın. Kaynak sütununda **Easy2Patch** yazar; web uygulaması ve Easy2Patch servisi aynı kaynağı kullanır, olayın hangi bileşenden geldiği olayın içinde yazar. Olay kimliği, Easy2Patch olay kataloğundaki kimliktir ([Olay kataloğu](../../kayitlar/olay-katalogu.md)); olay türü (Bilgi, Uyarı, Hata) seviyeye göre verilir. Görev kategorisi kullanılmaz ("Yok" görünür).

Bir kaydın metni şu sırayla yazılır: olayın adı, olay özeti (adla aynıysa tekrar yazılmaz; nesne adıyla tek cümle), kullanıcının bir şey yapması gerekiyorsa önerinin tam cümlesi, kategori · seviye · olay numarası satırı (değerler **Kayıt dili**yle) ve olayın alanları yerel etiketleriyle (ör. "Ürün (Title): …"). Alan anahtarları dilden bağımsızdır. Adı **Utc** ile biten alanlar (ör. **Son mühür (UTC)**) her zaman UTC saatiyle ve sonunda `Z` ile yazılır.

> [!NOTE]
> Önceki sürümlerden kalan **E2P** günlüğü silinmez; o sürümlerin olayları orada okunmaya devam eder. Yeni olaylar **Easy2Patch** günlüğüne yazılır.

## Test olayı yaz

**Test olayı yaz** düğmesi Windows olay günlüğüne 2002 numaralı bir test kaydı yazar. Test, **Windows Event Log'a yaz** anahtarından, **En düşük seviye** ayarından ve olay kataloğundaki gönderimden bağımsızdır: her zaman yazmayı dener ve kaynağın o anki kaydını kullanır.

Sonuç, düğmenin altındaki **Son test sonucu** kutusunda kalır:

| Kutu | Anlamı |
|---|---|
| Yeşil | Test kaydı yazıldı; kutu Olay Görüntüleyicisi'ndeki yolu (ör. Uygulama ve Hizmet Günlükleri › Easy2Patch), kaynağı ve olay numarasını gösterir. |
| Sarı | Test kaydı yazıldı ama beklenen yere değil: kaynak bu sunucuda başka bir günlüğe kayıtlı (ör. eski **E2P**) ya da hiç kayıtlı değil ve kayıt **Windows Günlükleri › Uygulama** günlüğüne yazıldı. Kutu nedenini (ör. "kaydetmek için yönetici yetkisi gerekiyor") ve kaydın yazıldığı yeri söyler. |
| Kırmızı | Test kaydı yazılamadı; kutu nedenini söyler. |

Olay kataloğundaki bir olayın ayrıntısında **Test olayı gönder · Event Log** o olayın numarasıyla bir test kaydı yazar.

## Kaynağın kaydı

Yeni bir olay günlüğü kaynağının kaydı yönetici yetkisi gerektirir:

* Kurulum programı **Easy2Patch** günlüğünü ve **Easy2Patch** kaynağını kaydeder.
* Easy2Patch servisi her açılışta kaynağı denetler: kayıtlı değilse kaydeder, başka bir günlüğe (ör. **E2P** ya da **Uygulama**) kayıtlıysa **Easy2Patch** günlüğüne taşır. Eski günlük ve içindeki olaylar yerinde kalır. Kaynak taşındıktan sonra Windows, yeni günlüğe yazılması için sunucunun yeniden başlatılmasını isteyebilir.
* Web uygulaması kaynak kaydedemez; kaynak kayıtlı değilse olayları **Windows Günlükleri › Uygulama** günlüğüne yazar ve bir kez uyarı (4486) yazar. Servis kaynağı kaydedemezse 4490 numaralı uyarıyı, hizmetin çalıştığı hesabın adıyla yazar.

> [!NOTE]
> Elle kaydetmek için yönetici PowerShell'de: `New-EventLog -LogName Easy2Patch -Source Easy2Patch`. Kaynak başka bir günlüğe kayıtlıysa önce `Remove-EventLog -Source Easy2Patch` (yalnız kaynak kaydını kaldırır; günlük ve olaylar kalır). `Remove-EventLog -LogName E2P` çalıştırmayın: eski olaylar silinir.

## Hangi olaylar yazılır?

Sayfanın altında **Olay kataloğu** listesi bu kanal için gösterilir: her olayın yanında **Event Log'a yaz** anahtarı bulunur. **Tümünü aç** / **Tümünü kapat** görünen olayların tamamını değiştirir; değişiklikler **Gönderimi kaydet (N)** ile kaydedilir. Bir olayın satırındaki ok, alanlarını ve örnek Event Log kaydını gösteren ayrıntıyı açar ([Olay kataloğu ayarları](olay-katalogu-ayarlari.md)).

Bir olayın Windows olay günlüğüne yazılması için hem olayın **Event Log'a yaz** gönderiminin açık olması hem de seviyesinin **En düşük seviye** veya üstünde olması gerekir.

## Denetim mührü uyarısı (4101)

**Denetim mührü gecikti** (4101) uyarısı, mühür bekleyen denetim kayıtları mühür aralığının iki katından uzun süredir mühürlenmediğinde yazılır. Mühürlenecek yeni kayıt yoksa uyarı yazılmaz. Uyarı durum başlayınca bir kez, sürdükçe en çok saatte bir yazılır; mühürleme düzelince 2110 numaralı bilgi olayı yazılır (Bilgi olayları yalnız **En düşük seviye** Information iken Event Log'a gider). Uyarıda bekleyen kayıt sayısı, en eski bekleyen kaydın zamanı, son mühür zamanı ve varsa son hata bulunur. Mühür atılamazsa 6102 numaralı hata olayı nedeni, mührü atmaya çalışan bileşeni ve hesabı söyler ([Bütünlük doğrulama](../../kayitlar/butunluk-dogrulama.md)).
