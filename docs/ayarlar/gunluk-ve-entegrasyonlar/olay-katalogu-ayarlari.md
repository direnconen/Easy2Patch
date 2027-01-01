# Olay kataloğu

[English](../../../docs-en/ayarlar/gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)

**Ayarlar › Günlük ve Entegrasyonlar › Olay kataloğu** sayfası, Windows Olay Günlüğü'ne ve SIEM'e gönderilebilecek tüm olayları listeler ve her olayın hangi kanala gönderileceğini belirlemenizi sağlar. Kimlik aralıkları: **Information 1001–3000 · Warning 3001–5000 · Error 5001–7000 · Critical 7001–9000**. Olayların tam listesi ve kategori blokları için [Olay kataloğu](../../kayitlar/olay-katalogu.md) sayfasına bakın.

![Olay kataloğu sayfası](../../.gitbook/assets/ayarlar-olay-katalogu.png)

## Liste

Üstteki araçlar: **Olay ara…** (kimlik, ad veya alan adında arar), seviye seçici (**Tümü**, **Information**, **Warning**, **Error**, **Critical**) ve **Kategori** süzgeci. Yanında görünen ve toplam olay sayısı yazar.

| Sütun | Anlamı |
|---|---|
| **Olay ID** | Olayın sabit kimliği. |
| **Seviye** | **Information**, **Warning**, **Error** veya **Critical**. |
| **Kategori** | Katalog, Yayın, Dağıtım, Zamanlama, Bağlantı, Ayarlar, Kimlik ve oturum, Lisans, CVE, Bakım, Denetim bütünlüğü … |
| **Olay** | Olayın adı ve açıklaması. |
| **Alanlar** | Olayın taşıdığı alanlar (ör. `Channel`, `Ticket`, `SoftwareId`, `Error`). |
| **SIEM'e gönder** | Olay Syslog / SIEM kanalına gönderilsin mi. |
| **Event Log'a yaz** | Olay Windows Olay Günlüğü'ne yazılsın mı. |
| **Uyarı kuralı** | Olay seviye ve kategori tabanlı uyarı kurallarına ve uygulama içi bildirimlere katılsın mı. |

Anahtarları değiştirdikten sonra **Gönderimi kaydet (N)** düğmesine tıklayın; N değişen olay sayısıdır. "Gönderim ayarları kaydedildi" iletisi görünür.

## Olay detayı

Bir satırın sonundaki ok **Olay detayı** penceresini açar:

* olayın adı, seviyesi, kategorisi ve açıklaması,
* kanal anahtarları,
* **Taşınan alanlar**,
* **Event Log biçimi** — olayın Windows olay günlüğünde nasıl görüneceğine dair örnek XML,
* **Syslog (CEF) biçimi** — olayın SIEM'e CEF biçiminde nasıl gideceğine dair örnek ileti,
* **Test olayı gönder · Syslog** ve **Test olayı gönder · Event Log** düğmeleri.

## Gönderim kuralları

* Bir olayın SIEM'e gitmesi için: **SIEM / Syslog** sayfasında gönderim açık ve sunucu tanımlı, olayın **SIEM'e gönder** anahtarı açık ve seviyesi o sayfadaki **En düşük seviye** veya üstünde olmalıdır.
* Windows Olay Günlüğü için aynı kural **Windows Event Log** sayfasındaki ayarlarla geçerlidir.
* **Uyarı kuralı** anahtarı açık olan Warning ve üstü olaylar uygulama içi bildirim zilinde de görünür; seviye ve kategori tetikleyicili uyarı kuralları yalnız bu olayları değerlendirir. Belirli bir olayı hedefleyen kurallar bu anahtardan bağımsızdır.

Aynı liste **Windows Event Log** ve **SIEM / Syslog** sayfalarının altında yalnız o kanalın sütunuyla da gösterilir.
