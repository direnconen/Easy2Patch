# Bağlantı yapılandırılmamış

[English](../../docs-en/sorun-giderme/baglanti-yapilandirilmamis.md)

## Belirti

* Kanal sayfasında, ürün listesinin üstünde sarı bir **Bağlantı tanımlı değil** kutusu görünür: "SCCM bağlantısı tanımlanmadığı için bu bilgi gösterilemiyor. SCCM bağlantısını tanımladığınızda liste burada görünür." (WSUS ve Intune için aynı ileti ilgili hedefin adıyla). Durum kartında hedef sistem için kırmızı **Bağlantı sorunu** etiketi bulunur.
* **Bakım** penceresinde (hedefteki nesneler) nesne listesi yerine aynı **Bağlantı tanımlı değil** kutusu görünür.
* **Raporlar** sayfasında rapor kataloğunun altında "SCCM raporları, SCCM veritabanı bağlantısı tanımlandığında listelenir." (WSUS için de aynı biçimde) iletisi görünür; bir rapor açıldığında filtrelerin altında "WSUS veritabanı bağlantısı tanımlanmadığı için bu bilgi gösterilemiyor." gibi bir kutu çıkar.
* **Dağıtım Ayarları** sayfalarının üstünde **Bağlantı tanımlı değil · SCCM** (veya WSUS, Intune) şeridi görünür; koleksiyon, dağıtım noktası veya Entra ID grubu seçicileri liste yerine aynı uyarıyı gösterir.
* **Hakkında** sayfasında **SCCM bağlantısı**, **WSUS bağlantısı** veya **Intune** bileşeni **Yapılandırılmadı** durumundadır.
* Yayın, yeniden gönderme, süre doldurma veya kaldırma denendiğinde işlem "Hedef sistemin bağlantısı tanımlı değil; işlem başlatılmadı. Önce bağlantı ayarlarını tanımlayın." iletisiyle reddedilir.
* **Uygulamalar (SCCM)** yayını (elle ya da zamanlanmış; yayın adımını çalıştıran **Dağıt** dahil) SCCM bağlantısı tanımlı olsa bile **SCCM veritabanı** bağlantısı tanımlı değilken başlamaz: ürün satırlarında "SCCM veritabanı bağlantısı yapılandırılmamış. Ayarlar → Bağlantı Ayarları → Veritabanı sayfasından tanımlayın." iletisi, **Kayıtlar**'da olay **3109** görünür. Bu bağlantı olmadan oluşturulan uygulamanın içerik paketi bulunamaz ve kopya uygulama korumaları çalışmaz. Güncellemeler (WSUS) ve Intune kanalları etkilenmez; **Yalnız dağıt** işlemi ise başlar.

![SCCM bağlantısı tanımlı değilken Uygulamalar (SCCM) sayfasının Bakım penceresi](../.gitbook/assets/yazilim-bakim.png)

## Neden

İlgili kanalın hedef sistemine (SCCM, WSUS veya Intune) ya da rapor veritabanına bağlantı bilgisi girilmemiş veya eksik. Easy2Patch tanımlı olmayan bir hedefe hiç istek göndermez; ekranlar hata vermeden açılır ve eksik bağlantıyı yukarıdaki kutularla bildirir, yalnız sizin başlattığınız işlemler reddedilir.

Kutulardaki **Bağlantı ayarlarını aç** bağlantısı sizi doğru bağlantı sayfasına götürür. Bu bağlantı yalnız ilgili bağlantı sayfasını görme yetkisi olan rollerde görünür.

## Çözüm

1. Kanalı kullanıyorsanız ilgili bağlantı sayfasını doldurun:
   * **Uygulamalar (SCCM)** → **Ayarlar › Bağlantı Ayarları › SCCM** ([SCCM](../ayarlar/baglanti-ayarlari/sccm.md))
   * **Güncellemeler (WSUS)** → **Ayarlar › Bağlantı Ayarları › WSUS** ([WSUS](../ayarlar/baglanti-ayarlari/wsus.md)). "WSUS bağlantısı tamamlanmamış: sunucu ve API adresi girilmelidir." iletisi sunucu adının veya API adresinin boş olduğunu gösterir.
   * **Intune Uygulamaları / Güncellemeleri** → **Ayarlar › Bağlantı Ayarları › Intune** ([Intune](../ayarlar/baglanti-ayarlari/intune.md))
   * **Raporlar** → **Ayarlar › Bağlantı Ayarları › Veritabanı** ([Veritabanı](../ayarlar/baglanti-ayarlari/veritabani.md))
   * **Uygulamalar (SCCM) yayını** → SCCM bağlantısına ek olarak **Ayarlar › Bağlantı Ayarları › Veritabanı** sayfasındaki **SCCM veritabanı** kartı ([Veritabanı](../ayarlar/baglanti-ayarlari/veritabani.md))
2. **Sına** ile bağlantıyı deneyin ve **Kaydet**'e tıklayın.
3. Kanal sayfasına dönüp **Bağlantıyı sına**'ya tıklayın; **Bağlantı sağlıklı** görünmelidir.

Kanal sayfasındaki **İlgili ayarlar** menüsü ve dağıtım ayarları sayfalarının üstündeki şeritteki **Bağlantı ayarları** bağlantısı sizi doğrudan doğru sayfaya götürür.

## Kanalı kullanmıyorsanız

Kullanmadığınız bir kanalın bağlantısını yapılandırmanız gerekmez; **Bağlantı tanımlı değil** ve "Yapılandırılmadı" durumları bir hata değildir. Örneğin yalnız WSUS kullanıyorsanız **Ayarlar › Bağlantı Ayarları › WSUS** sayfasında **Bağımsız WSUS** seçeneğini açarak SCCM sayfalarını menüden kaldırabilirsiniz. Lisansınızın kapsamadığı kanallar zaten görünmez ([Lisans türleri](../baslarken/lisans-turleri.md)).

## Bağlantı yapılandırılmış ama sorunlu

Bilgiler girilmiş ama sınama başarısızsa:

| Hedef | Kontrol edin |
|---|---|
| SCCM | SMS Provider adı, hesabın SMS Admins üyeliği ve WMI / DCOM izinleri, 135/TCP ve RPC portları; yardımcı hizmet ([SCCM/WSUS yardımcısı](sccm-wsus-yardimcisi.md)). |
| WSUS | Sunucu adı, port ve SSL tercihi (8530 / 8531), hesabın WSUS Administrators üyeliği, WSUS yönetim API'si kurulumu; yardımcı hizmet. |
| Intune | Tenant ID, Client ID, gizli anahtarın **değeri** ve süresi, uygulama kaydının izinleri ve yönetici onayı, proxy. |
| Veritabanı | Sunucu / örnek adı, veritabanı adı, hesabın okuma izni, SQL sertifikası. |

"Hedef sistem erişilemez", "SCCM/WSUS bağlantısı başarısız", "Veritabanı bağlantısı başarısız" ve "Intune oturumu açılamadı" hazır uyarı kurallarıyla bu sorunlardan otomatik haberdar olabilirsiniz ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).
