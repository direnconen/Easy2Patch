# Girişler ve hatalar

[English](../../docs-en/kayitlar/girisler-ve-hatalar.md)

## Girişler

**Kayıtlar › Girişler** sekmesi tüm oturum açma denemelerini listeler.

| Sütun | Anlamı |
|---|---|
| **Zaman** | Denemenin zamanı. |
| **Kullanıcı** | Girilen kullanıcı adı. |
| **Tür** | **Yerel hesap**, **Etki alanı**, **Entra ID**, **İki adımlı doğrulama** veya **Statik kullanıcı**. |
| **İstemci** | Tarayıcı / istemci bilgisi. |
| **Sonuç** | **Başarılı**, **Başarısız** veya **Reddedildi**. |
| **Mesaj** | Örneğin "Giriş yapıldı", "Giriş başarısız", "Erişim reddedildi", "Kullanıcı veya rol üyeliği bulunamadı." |

**Ara…**, sonuç filtresi ve tarih aralığı ile süzebilirsiniz.

### Ne zaman bakılır?

* Bir kullanıcı giriş yapamadığını söylediğinde: **Mesaj** sütunu nedenini gösterir. "Kullanıcı veya rol üyeliği bulunamadı." iletisi kullanıcının hiçbir role eklenmediğini gösterir ([Roller](../ayarlar/yonetim/roller.md)).
* Şüpheli denemeleri izlemek için: kısa sürede çok sayıda başarısız deneme. Bunun için "Giriş başarısız (5+ / 10 dk)", "Şüpheli giriş etkinliği" ve "Hesap kilitlendi" hazır uyarı kurallarını kullanabilirsiniz ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).

Kilitli bir hesabı açmak veya bir kullanıcının iki adımlı doğrulamasını sıfırlamak için **Ayarlar › Yönetim › Kullanıcılar ve 2FA** sayfasını kullanın ([Kullanıcılar ve 2FA](../ayarlar/yonetim/kullanicilar-ve-2fa.md)).

## Hatalar

**Kayıtlar › Hatalar** sekmesi uygulamada oluşan hataları listeler.

| Sütun | Anlamı |
|---|---|
| **Zaman** | Hatanın zamanı. |
| **Bileşen** | Hatanın oluştuğu bileşen (portal, servis, katalog, yayın…). |
| **Olay no** | Olay kataloğundaki kimlik ([Olay kataloğu](olay-katalogu.md)). |
| **Hata türü** | Hatanın teknik türü. |
| **Mesaj** | Hata iletisi. |

Bir satıra tıkladığınızda **Hata detayı** açılır: yerel ve UTC zaman, ileti ve **Yığın izi**. Destek talebinde bu ayrıntıyı paylaşmak sorunun daha hızlı çözülmesini sağlar.

Kayıtlı hata yoksa "Kayıtlı hata yok" yazar. Aynı hatalar sunucudaki `Easy2Patch.Exceptions.log` dosyasına da yazılır ([Günlük dosyaları](../sorun-giderme/gunluk-dosyalari.md)).
