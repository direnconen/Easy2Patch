# Lisansı etkinleştirme

[English](../../docs-en/lisans/etkinlestirme.md)

## Lisans bilgisi

Sayfanın solundaki **Lisans bilgisi** kartı etkin lisansı özetler:

![Lisans sayfası](../.gitbook/assets/lisans.png)

| Alan | Anlamı |
|---|---|
| Lisans türü | Büyük yazıyla lisans türü (**Free**, **Standard**, **Advanced**, **Enterprise**, **Demo** veya **Lisanssız**) ve durumu: **Etkin** ya da **Süresi doldu**. Demo lisanslarda ayrıca **Demo** etiketi. |
| **Müşteri e-postası** | Lisansın bağlı olduğu Easy2Patch hesabının e-posta adresi. |
| **Lisans türü** | Lisans türü kullanılabilen özellikleri belirler ([Lisansa göre görünen özellikler](lisansa-gore-ozellikler.md)). |
| **Bitiş tarihi** | Lisansın bitiş tarihi ve kalan gün; süresiz lisanslarda **Süresiz**. Süresi dolmadan yenileyin. |
| **İstemci sayısı** | Lisanslı istemci sayısı ve kullanımdaki cihazlar ("… kullanımda"). |
| **Makine kimliği** | Bu Easy2Patch sunucusunun kimliği; lisans bu makineye bağlanır. **Kopyala** ile panoya alıp destek ekibiyle paylaşabilirsiniz. |

Lisanslı istemci sayısı tanımlıysa altında **Lisans kullanımı** çubuğu ("N / M cihaz") gösterilir: %90'ın altında normal renkte, %90 ve üstünde sarı, lisanslı sayı aşılırsa kırmızı ve "Lisanslı istemci sayısı aşıldı" uyarısıyla. Kullanılan sayı, envanterdeki **farklı yönetilen cihaz** sayısıdır.

Lisans **Free** ya da tanımsızsa kartın üstünde "Lisanssız kullanım: yalnızca görüntüleme" uyarısı görünür.

## Çevrimiçi etkinleştirme

1. Sayfanın sağındaki **Çevrimiçi lisans** bölümünde **Kullanıcı adı (e-posta)** alanına Easy2Patch lisans hesabınızın e-posta adresini, **Parola** alanına hesabınızın parolasını yazın.
2. **Lisansı etkinleştir**'e tıklayın.
3. Başarılı olursa "Lisans etkinleştirildi: <tür>" iletisi görünür ve kart güncellenir. Lisans bu makineye bağlanır.

Lisans türü değiştiğinde menüler ve ekranlar yeni lisansa göre yeniden düzenlenir ve **katalog yeniden eşitlenir** ("Lisans türü değiştiğinde katalog yeniden eşitlenir.").

Hesabınız yoksa **Hesabınız yok mu? Şimdi kayıt olun** bağlantısını kullanın ([Kayıt, e-posta doğrulama ve demo](kayit-ve-demo.md)).

## Çevrimiçi yeniden kontrol

Kartın sağ üstündeki **Çevrimiçi yeniden kontrol et** düğmesi lisans bilgilerini lisans hizmetinden yeniden alır ("Lisans bilgileri yenilendi"). Lisansınızı yenilediğinizde, istemci sayınızı artırdığınızda ya da türü değiştirdiğinizde kullanın.

## Hata iletileri

| İleti | Neden ve çözüm |
|---|---|
| Kullanıcı adı veya parola hatalı ya da lisans geçersiz | Hesap bilgilerini kontrol edin; lisansınızın geçerli olduğundan emin olun. |
| Lisans sunucusuna ulaşılamıyor | Sunucunun internete erişimi yok veya proxy ayarı eksik ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |
| Bu işlem için yetkiniz yok | Lisans işlemleri için Administrator veya Root rolü gerekir. |

> [!WARNING]
> Lisansın süresi dolarsa Easy2Patch hiçbir kanalı çalıştırmaz; yalnız Lisans, Hakkında ve lisansı yenilemek için gereken genel ayarlar açık kalır. "Lisans süresi yaklaşıyor" uyarı kuralını etkinleştirerek önceden haberdar olun ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).
