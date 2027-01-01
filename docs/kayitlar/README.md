# Kayıtlar ve Denetim

[English](../../docs-en/kayitlar/README.md)

**Kayıtlar** sayfası Easy2Patch'te yapılan her işlemin, her yayının, her girişin ve her hatanın kaydını tutar. Kayıtlar yalnızca eklenir; silinemez ve değiştirilemez. Denetim kayıtları birbirine zincirlenir ve düzenli olarak güvenilir bir zaman damgasıyla mühürlenir; böylece sonradan yapılan bir değişiklik doğrulamada yakalanır.

Sayfanın üstünde **bütünlük şeridi**, altında altı sekme bulunur. Her sekmenin yanında kayıt sayısı gösterilir. Seçtiğiniz sekme ve filtreler sayfanın adresine yazılır; adresi paylaşarak bir meslektaşınıza aynı görünümü gönderebilirsiniz.

| Sekme | İçerik | Sayfa |
|---|---|---|
| **Etkinlik** | Kullanıcıların ve sistemin yaptığı tüm işlemler (görüntüleme, değişiklik, yayın, giriş, hata, görev) | [Etkinlik ve kayıt ayrıntısı](etkinlik.md) |
| **Yayın** | Yayın biletleri, biletteki ürünler ve dağıtımlar | [Yayın kayıtları](yayin-kayitlari.md) |
| **Girişler** | Başarılı ve başarısız oturum açma denemeleri | [Girişler ve hatalar](girisler-ve-hatalar.md) |
| **Hatalar** | Uygulama hataları ve yığın izleri | [Girişler ve hatalar](girisler-ve-hatalar.md) |
| **Görevler** | Easy2Patch servisinin zamanlanmış görevleri ve çalışma geçmişleri | [Görevler](gorevler.md) |
| **Canlı akış** | Olayların gerçek zamanlı akışı | [Canlı akış](canli-akis.md) |

Bütünlük doğrulama ve imzalı dışa aktarma [Bütünlük doğrulama ve imzalı dışa aktarma](butunluk-dogrulama.md) sayfasında, olay kimlikleri ve kategorileri [Olay kataloğu](olay-katalogu.md) sayfasında anlatılır.

## Kimler görebilir?

**Kayıtlar** sayfası **Administrator** ve **Read-Only** rollerine açıktır; Root kayıtları görmez. İmzalı dışa aktarma yalnız **Administrator** rolündedir. Lisans süresi dolmuş ya da etkin olmayan kurulumlarda sayfa kapanır.

## Kayıtlar başka nerelere yazılır?

Arayüzdeki kayıtlara ek olarak olaylar şu kanallara da yazılabilir:

* **Günlük dosyaları** (CMTrace, düz metin veya JSON) — sunucudaki günlük klasörü ([Günlük ayarları](../ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)),
* **Windows Olay Günlüğü** — "Easy2Patch" günlüğü ([Windows Event Log](../ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)),
* **SIEM / Syslog** — CEF, LEEF, JSON veya RFC 5424 ([SIEM / Syslog](../ayarlar/gunluk-ve-entegrasyonlar/siem-syslog.md)),
* **Uyarı kuralları** — e-posta ve Teams bildirimleri ([Uyarı kuralları](../ayarlar/uyarilar/uyari-kurallari.md)).

Arayüzdeki kayıtlar her zaman sizin arayüz dilinizde gösterilir; dosya ve kanallara yazılan metinlerin dili kanal başına ayrı ayarlanır.
