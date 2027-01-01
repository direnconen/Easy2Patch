# Uyarı kuralları

[English](../../../docs-en/ayarlar/uyarilar/uyari-kurallari.md)

**Ayarlar › Uyarılar › Uyarı Kuralları** sayfasında, olay kataloğundaki olaylara göre kimlere, hangi kanaldan ve ne zaman bildirim gönderileceğini tanımlarsınız. Olay kataloğundaki her olay bir kural tetikleyicisi olabilir; koşul, alıcı, kanal, teslim ve mesaj şablonu kural başına ayarlanır.

![Uyarı kuralları sayfası](../../.gitbook/assets/ayarlar-uyari-kurallari.png)

Kural oluşturmadan önce **Bildirim Kanalları** sayfasında bir e-posta sunucusu veya Teams web kancası ve bir alıcı listesi tanımlayın ([Bildirim kanalları](bildirim-kanallari.md)).

## Kural listesi

| Sütun | Anlamı |
|---|---|
| **Durum** | Kural etkin mi; anahtarla hemen açıp kapatabilirsiniz. Kapalı kurallar saklanır ama tetiklenmez. |
| **Kural** | Kuralın adı ve açıklaması. |
| **Tetikleyici** | Belirli bir olay, "Seviye ≥ …" ya da bir kategori. |
| **Koşul** | Eşik ve zaman penceresi (ör. "≥ 5 / 15 dk") ile CVSS, kanal, ürün ve hedef süzgeçleri. |
| **Alıcılar** / **Kanallar** | Bildirimin gönderileceği alıcı listeleri ve kanallar (e-posta, Teams). |
| **Teslim** | Anında ya da özet; yeniden bildirim, sessiz saatler ve yükseltme. |
| **Önem** | **Bilgi**, **Uyarı** veya **Kritik**. |
| **Son tetiklenme** | Kuralın en son tetiklendiği zaman ("Hiç"). |
| **30 günde** | Son 30 günde kaç kez tetiklendiği ve gönderim sonuçları ("N gönderildi · M başarısız"). |

Satırdaki işlemler: **Düzenle**, **Test gönder**, **Etkinleştir** / **Devre dışı bırak**, **Sil** (tetiklenme geçmişi korunur).

## Hazır kurallar

**Hazır kurallar** düğmesi sık ihtiyaç duyulan kuralları listeler. İstediklerinizi işaretleyip alıcı ve kanalları seçin, **N kural ekle**'ye tıklayın; kurallar aynı alıcı ve kanallarla eklenir, sonra her birini düzenleyebilirsiniz. Daha önce eklenmiş kurallar **Ekli** olarak işaretlenir.

![Hazır kurallar penceresi](../../.gitbook/assets/ayarlar-hazir-kurallar.png)

| Grup | Hazır kurallar |
|---|---|
| **Yayın / dağıtım** | Yayın başarısız · Ürün yayınlanamadı · Yayın atlandı: kanal kilitli |
| **Dağıtım** | Dağıtım başarısız |
| **Zamanlama** | Plan çalıştırılamadı · Plan boş |
| **Görevler** | Görev başarısız · Bayat kilit düşürüldü · Zamanlayıcı yanıt vermiyor |
| **CVE** | KEV açığı dağıtılmış durumda · CVE kuralı kanalı atladı (KEV'li ürün) · CVE kuralı kanalı atladı · CVE kuralı ürün yayınlayamadı · Kuru koşu onay bekliyor — N ürün yayınlanırdı · CVE kuralı koşusu bitti · Halkalı üründe KEV açığı · Halkalı üründe kritik açık (son yedisi yalnız **Advanced**, **Enterprise** / **Demo** lisansında listelenir) |
| **Lisans** | Lisans süresi yaklaşıyor · Lisans süresi doldu |
| **Sertifika** | Sertifika süresi yaklaşıyor · İmzalama sertifikası süresi doldu |
| **Bağlantı** | Veritabanı bağlantısı başarısız · SCCM/WSUS bağlantısı başarısız · Hedef sistem erişilemez · Intune oturumu açılamadı · Intune gizli anahtarı bitmek üzere · Intune gizli anahtar rotasyonu başarısız · Intune gizli anahtarının süresi doldu · Intune zorunlu izin eksik · Eski Intune gizli anahtarı silinemedi |
| **Disk / bakım** | Disk alanı düşük · Disk dolu · Geçici klasör büyük · Geçici klasör temizlenemedi · Otomatik temizlik yapıldı (bilgi) |
| **Sistem** | Servis durduruldu · İşlenmeyen hata · Tüm Error ve Critical olaylar (günlük özet) · Tüm Critical olaylar (anında) |
| **Katalog** | Katalog eski · Katalog indirilemedi · Katalog eşitleme tamamlandı |
| **Kimlik** | Giriş başarısız (5+ / 10 dk) · Hesap kilitlendi · Yetkisiz erişim denemesi · Şüpheli giriş etkinliği · Yönetici hesabı kilitlendi |
| **Denetim** | Denetim zinciri bozuk · Denetim mührü gecikti |
| **Bildirim** | SIEM gönderimi başarısız |

> [!NOTE]
> Yeni bir kurulumda en azından "Yayın başarısız", "Lisans süresi yaklaşıyor", "Sertifika süresi yaklaşıyor", "Servis durduruldu", "Disk alanı düşük" ve "Denetim zinciri bozuk" kurallarını eklemeniz önerilir.

### CVE kuralı uyarıları

[CVE tabanlı otomatik yayın](../dagitim-ayarlari/cve-tabanli-otomatik-yayin.md) kuralı için beş hazır kural vardır. Hiçbiri kendiliğinden kurulu gelmez: **Hazır kurallar** penceresinden işaretler, alıcıyı ve kanalı seçip siz eklersiniz. Beşi de `cve.autopublish` lisans yeteneğine (**Advanced**, **Enterprise**, **Demo**) bağlıdır; bu yetenek yoksa pencerede listelenmez ve kurulamaz.

| Hazır kural | Olay | Önem · teslim | Ne zaman |
|---|---|---|---|
| **CVE kuralı kanalı atladı (KEV'li ürün)** | 4226 | Kritik · anında | Bir kanal atlandı ve atlanan ürünler arasında aktif sömürülen (KEV) açığı olan var. Aynı kanal için 24 saatte bir. |
| **CVE kuralı kanalı atladı** | 4226 | Uyarı · günlük özet | Bir kanal atlandı, atlanan ürünlerde KEV yok. Aynı kanal için 24 saatte bir, günlük özette. |
| **CVE kuralı ürün yayınlayamadı** | 6226 | Uyarı · saatlik özet | Bir ürün bir kanala gönderilemedi. |
| **Kuru koşu onay bekliyor — N ürün yayınlanırdı** | 2227 | Bilgi · anında, günde bir | Kural kuru koşuda ve son koşuda yayınlanacak ürün var; **Onayla ve yayına başla**'ya basılana kadar günde bir kez hatırlatır. |
| **CVE kuralı koşusu bitti** | 2227 | Bilgi · günlük özet | Her koşu bittiğinde (kuru koşu ya da gerçek yayın); günlük özet. |
| **Halkalı üründe KEV açığı** | 4228 | Kritik · anında | Halkayla yönetilen üründe aktif sömürülen (KEV) açık var; ürün halka akışında kaldı. Koşu raporundan bu sürüm için acil dağıtım talebi açılabilir. Aynı ürün için 24 saatte bir. |
| **Halkalı üründe kritik açık** | 4228 | Uyarı · anında | Halkayla yönetilen üründe kritik (CVSS ≥ 9.0) açık var, KEV yok; ürün halka akışında kaldı. Aynı ürün için 24 saatte bir. |

İlk ikisi aynı olayı (4226) KEV durumuna göre böler: bir kanal atlandığında KEV'li ürün varsa yalnız Kritik kural, yoksa yalnız Uyarı kuralı tetiklenir; ikisini birlikte eklerseniz çifte bildirim gelmez. Listede teslim sütununda **Yeniden bildirim aralığı 1 gün (kanal başına)** görünür: aralık kural genelinde değil kanal başınadır; WSUS için bildirim gelmişse Intune kanalı yine hemen bildirilir.

Mesajlar seçtiğiniz **Mesaj dili**nde (Türkçe, İngilizce, Almanca) gelir. Kanal atlandı iletisi kanalı, atlanan ürün sayısını, KEV'li ürün sayısını, nedenini, ilk beş ürünü (CVSS ile) ve iki bağlantıyı içerir: **Zamanlama'da planı aç** (Ayarlar › Zamanlama) ve **CVE kuralı ayarları**.

## Yeni kural oluşturma

**Yeni kural** sihirbazı altı adımdan oluşur.

![Yeni kural sihirbazının Tetikleyici adımı](../../.gitbook/assets/ayarlar-uyari-sihirbazi.png)

### 1. Tetikleyici

| Alan | Açıklama |
|---|---|
| **Kural adı** | Listede ve bildirimlerde görünen ad. Zorunlu. |
| **Açıklama** | Kuralın amacını açıklayan isteğe bağlı not. |
| **Önem** | **Bilgi**, **Uyarı**, **Kritik**; bildirim konusunda ve tetiklenme geçmişinde gösterilir. |
| Tetikleyici türü | **Olay** (belirli bir olay; numarası, adı veya kategorisiyle aranır — "Olay ara (ID, ad, kategori)…"), **Seviyeye göre (olay fark etmeksizin)** (seçilen seviye ve üstündeki tüm olaylar) veya **Kategori** (bir kategorideki tüm olaylar). |

Seviye ve kategori tetikleyicileri yalnız olay kataloğunda **Uyarı kuralı** gönderimi açık olan olaylara uyar ([Olay kataloğu ayarları](../gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)).

### 2. Koşullar

| Alan | Açıklama |
|---|---|
| **Eşik (adet)** | Bildirim için zaman penceresi içinde en az kaç olay gerektiği. 1'den büyükse bir zaman penceresi seçilmelidir. |
| **Zaman penceresi** | Eşiğin sayıldığı süre: **Pencere yok (her olay)**, 5 dk, 15 dk, 30 dk, 1 saat, 2 saat, 6 saat, 1 gün. |
| **Kanal** | Seçilirse kural yalnız bu yayın kanallarından gelen olaylarda tetiklenir. |
| **Ürün / aile** | Ürün adlarını yazıp Enter'a basın (ör. "Firefox, 7-Zip"); olay bu ürünlerden biriyle ilgiliyse kural tetiklenir. |
| **En düşük CVSS** | Doluysa CVSS skoru bu değer ve üzerinde olan olaylar tetikler (0–10). |
| **Hedef** | **SCCM**, **WSUS**, **Intune**; olay bu hedeflerden birine aitse tetikler. |

Süzgeç tanımlıysa olayın ilgili alanı bulunmalı ve uymalıdır; boş süzgeçler dikkate alınmaz.

### 3. Alıcılar ve kanallar

**Alıcılar** (alıcı listeleri; en az bir), kanallar (**E-posta**, **Teams (webhook)**; en az bir) ve **E-posta sunucusu** (boşsa **Varsayılan sunucu**). Teams kanalında, alıcı listesine bağlı web kancası yoksa varsayılan web kancası kullanılır.

### 4. Teslim

| Alan | Açıklama |
|---|---|
| **Teslim** | **Anında** (her tetiklenmede hemen), **Saatlik özet** veya **Günlük özet**. |
| **Özet saati** | Günlük özetin gönderileceği saat (SS:dd). |
| **Yeniden bildirim aralığı** | Kural yeniden tetiklendiğinde yeni bildirim için beklenecek en kısa süre: **Her tetiklenmede**, 15 dk, 1 saat, 6 saat, 1 gün. |
| **Sessiz saatler** | Açıkken bu saatlerdeki bildirimler pencerenin sonuna ertelenir. **Başlangıç**, **Bitiş** (başlangıçtan önceyse ertesi güne geçer) ve **Günler** (**Her gün**, **Hafta içi**, **Hafta sonu**). |
| **Yükseltme** | Açıkken bildirim belirtilen **Süre** içinde onaylanmazsa **İkinci alıcı grubu**na da gönderilir (15 dk – 1 gün). |

### 5. Mesaj

**Konu** (e-posta konusu ve Teams kartı başlığı), **Gövde** ve **Mesaj dili**. Yer tutucular tıklanarak eklenir: `{event}`, `{eventId}`, `{severity}`, `{time}`, `{actor}`, `{target}`, `{channel}`, `{product}`, `{cvss}`, `{installs}`, `{ticket}`, `{count}`, `{link}`. Olay yükündeki her alan da `{Alan}` biçiminde kullanılabilir. CVE kuralının hazır kuralları ek olarak `{channelName}` (WSUS / Intune / SCCM), `{reasonText}`, `{suggestionText}`, `{scheduleLink}` ve `{cveRuleLink}` yer tutucularını ve mesaj dilindeki sabit etiketleri kullanır. **Önizleme** mesajın nasıl görüneceğini gösterir; **Test gönder** seçili alıcılara gerçek kanallar üzerinden bir test olayı gönderir.

### 6. Özet

Kuralın özeti gösterilir. **Kuralı etkinleştir** açıkken kaydedilen kural hemen çalışır. **Kaydet** ile kuralı saklayın.

## Tetiklenme geçmişi

**Tetiklenme geçmişi** düğmesi (veya kural satırından) kuralların ne zaman tetiklendiğini ve bildirimlerin akıbetini gösterir: **Zaman**, **Kural**, **Olay**, **Olay sayısı**, **Alıcılar**, **E-posta** ve **Teams** durumları (**Gönderildi**, **Kısmen**, **Başarısız**, **Bastırıldı**, **Atlandı**). Tür: **Anında**, **Özet**, **Ertelenmiş**, **Yükseltme**, **Test**. Bir kaydın ayrıntısında konu, gövde ve olay alanları görülür.

Yükseltmeli kurallarda bildirim **Onayla** ile onaylanabilir ("Onaylandı · kullanıcı"); onaylanmazsa yükseltme zamanı gelince ikinci gruba gönderilir ("Yükseltildi").

## Uygulama içi bildirimler

Uyarı kuralı gönderimi açık olan Warning ve üstü olaylar, e-posta / Teams'e ek olarak arayüzdeki bildirim zilinde de görünür ([Tema, dil ve bildirimler](../../arayuz/tema-dil-bildirimler.md)).

CVE kuralı bir kanalı atladığında ayrıca **CVE kuralı yazma izni** (`settings.deployment.cveautopublish.write`) olanlara zil bildirimi gider; uyarı kuralı kurmanız gerekmez. KEV'li ürün atlandıysa bildirim **Kritik**, değilse **Uyarı** düzeyindedir; kanal planı kapalıysa bağlantısı Zamanlama'ya, diğer nedenlerde CVE kuralı sayfasına gider. Görme izni olup yazma izni olmayan kullanıcılar bu bildirimi görmez. Halkayla yönetilen üründe KEV ya da kritik açık bulunduğunda da aynı kullanıcılara zil bildirimi gider (KEV varsa **Kritik**); aynı ürün sürümü için açık kural dışı talep varsa yazılmaz ([Halkayla yönetilen ürünler](../dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#halkayla-yönetilen-ürünler)).
