# Giriş sorunları

[English](../../docs-en/sorun-giderme/giris-sorunlari.md)

Önce **Kayıtlar › Girişler** sekmesinde ilgili denemenin **Mesaj** sütununa bakın; neden çoğunlukla orada yazar ([Girişler ve hatalar](../kayitlar/girisler-ve-hatalar.md)).

| Belirti | Neden | Çözüm |
|---|---|---|
| "Kullanıcı adı veya parola hatalı" | Yanlış parola, yazılan etki alanı adı (`ETKİALANI\`) tanımlı etki alanının adı değil ya da yerel hesap yerine etki alanı hesabı denendi. | Kullanıcı adını kabul edilen biçimlerden biriyle yazın: `root` (tek yerel hesap), `ETKİALANI\kullanıcı`, `kullanici@alanadi.com` ya da yalnız `kullanıcı` ([İlk giriş](../baslarken/ilk-giris.md)). `ETKİALANI\root` yerel hesap değil, etki alanı hesabıdır. |
| "Çok fazla başarısız deneme. Hesap N dakika kilitlendi." | Hatalı giriş sınırı aşıldı. | Süre dolmasını bekleyin ya da yönetici **Ayarlar › Yönetim › Kullanıcılar ve 2FA** sayfasında **Kilidi aç**'a tıklasın. Sınır ve süre **Ayarlar › Genel Ayarlar › Genel** sayfasındadır. |
| "Hesabınız doğrulandı ancak Easy2Patch'te tanımlı bir rolünüz yok" | Kullanıcı (veya grubu) hiçbir role üye değil. | Yönetici kullanıcıyı ya da grubunu **Roller** sayfasında bir role eklesin ([Roller](../ayarlar/yonetim/roller.md)). |
| "Etki alanı tanımlanana kadar yalnızca root hesabıyla giriş yapılabilir" | Dizin bağlantısı tanımlanmamış. | Yerel `root` hesabıyla girip **Kimlik** sayfasında etki alanını ekleyin ([Kimlik](../ayarlar/genel-ayarlar/kimlik.md)). |
| **Microsoft Entra ID ile devam et** düğmesi görünmüyor | Entra ID kaydı yapılandırılmamış. | Düğme yalnız **Kimlik** sayfasında Entra ID kaydı tanımlıyken görünür ([Kimlik](../ayarlar/genel-ayarlar/kimlik.md)). |
| Etki alanı girişi tümden çalışmıyor | Dizin sunucusuna ulaşılamıyor, TLS sertifikası güvenilir değil ya da servis hesabının parolası değişmiş. | **Kimlik** sayfasında bağlantıyı **Sına** ile deneyin; acil erişim için yerel `root` hesabını kullanın. |
| "Entra ID girişi tamamlanamadı" / "Entra ID oturumu doğrulanamadı" | Uygulama kaydında yönlendirme adresi eksik ya da yanlış, gizli anahtarın süresi dolmuş. | Uygulama kaydında **Tek sayfalı uygulama** yönlendirme adresini (`https://<adres>/login/entra`) kontrol edin; gizli anahtarı yenileyin. |
| "Doğrulama kodu hatalı" (2FA) | Kod süresi geçti ya da telefonun saati yanlış. | Uygulamadaki güncel kodu girin; telefonun saatini otomatik ayara alın. |
| **Bu cihaza 30 gün güven** işaretli olduğu hâlde kod yine soruluyor | Tarayıcı çerezleri engelliyor ya da siliyor, başka bir tarayıcı / gizli pencere kullanılıyor, 30 gün doldu ya da yönetici **2FA sıfırla** / **Oturumları sonlandır** yaptı. | Easy2Patch adresi için çerezlere izin verin, aynı tarayıcıdan girin ve kodu girerken kutuyu yeniden işaretleyin ([Bu cihaza 30 gün güven](../baslarken/ilk-giris.md#bu-cihaza-30-gün-güven)). Güvenin verildiği **Kayıtlar › Etkinlik** sekmesinde görülür. |
| Kimlik doğrulayıcı uygulamasına erişim yok | Telefon değişti veya kayboldu. | **Kurtarma kodu kullan** ile kurtarma kodlarınızdan birini girin. Kod yoksa yönetici **Kullanıcılar ve 2FA** sayfasında **2FA sıfırla**'ya tıklasın. |
| "Görseldeki kod hatalı; yeni görsel üretildi" | Captcha yanlış girildi. | Yeni görseldeki kodu girin (büyük/küçük harf fark etmez). |
| "Görselin süresi doldu; yeni görsel üretildi" | Captcha süresi doldu. | Yeni görseldeki kodu girin. Süre **Giriş (Captcha / 2FA)** sayfasında ayarlanır. |
| "Sunucuya ulaşılamıyor; giriş seçenekleri yüklenemedi" | Web uygulaması yanıt vermiyor. | [Sorun giderme](README.md) sayfasındaki kurulum ve açılış hatalarına bakın. |
| Giriş sonrası hemen **Parola değiştir** sayfası açılıyor | Hesap için ilk girişte parola değişikliği zorunlu. | Yeni parolayı belirleyin (en az 8 karakter, mevcut paroladan farklı). |

## Root parolası unutuldu

Yerel `root` hesabının parolasını başka bir yönetici **Ayarlar › Genel Ayarlar › Giriş (Captcha / 2FA) › Yerel hesap** kartından değiştirebilir. Başka yönetici hesabı da yoksa destek ekibine başvurun.

## Şüpheli girişler

"Giriş başarısız (5+ / 10 dk)", "Şüpheli giriş etkinliği", "Hesap kilitlendi" ve "Yönetici hesabı kilitlendi" hazır uyarı kurallarıyla saldırı girişimlerinden haberdar olabilirsiniz ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)). Captcha'yı **Başarısız denemelerden sonra** moduna almak da otomatik denemeleri yavaşlatır ([Giriş ve 2FA](../ayarlar/genel-ayarlar/giris-ve-2fa.md)).
