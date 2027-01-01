# Günlük ve Entegrasyonlar

[English](../../../docs-en/ayarlar/gunluk-ve-entegrasyonlar/README.md)

**Ayarlar › Günlük ve Entegrasyonlar** grubu, Easy2Patch'in olaylarını ve günlüklerini nereye, hangi ayrıntıda ve hangi dilde yazacağını belirler.

| Sayfa | Ne ayarlanır |
|---|---|
| [Günlük ayarları](gunluk-ayarlari.md) | Günlük dosyalarının seviyesi, biçimi (CMTrace / düz metin / JSON), klasörü, döndürme ve saklama, dil, SQL ve HTTP ayrıntıları |
| [Windows Event Log](windows-event-log.md) | Olayların Windows Olay Günlüğü'ne ("Easy2Patch" günlüğü) yazılması |
| [SIEM / Syslog](siem-syslog.md) | Olayların Syslog üzerinden SIEM'e CEF, LEEF, JSON veya RFC 5424 biçiminde gönderilmesi |
| [Olay kataloğu](olay-katalogu-ayarlari.md) | Her olayın hangi kanala (Event Log, SIEM, uyarı kuralı) gönderileceği |

## Kanal başına dil

Günlük dosyalarına, hata günlüğüne, Windows Olay Günlüğü'ne ve SIEM'e yazılan metinlerin dili **her kanal için ayrı** seçilir (**Türkçe**, **English**, **Deutsch**; varsayılan English). Örneğin günlük dosyaları Türkçe, SIEM iletileri İngilizce olabilir. Olay kimlikleri ve alan adları dilden bağımsızdır; SIEM ve toplayıcı kurallarınız dil değişikliğinden etkilenmez. Arayüzdeki kayıtlar her zaman kullanıcının arayüz dilinde gösterilir.

## Hassas verilerin korunması

Parola, istemci gizli anahtarı, erişim belirteçleri ve benzeri hassas değerler tüm kanallarda maskelenir. Günlük dosyaları için maskeleme **Hassas alanları maskele** ayarıyla kapatılabilir (önerilmez); Windows Olay Günlüğü, SIEM ve bildirimler her zaman maskelidir.

Bu sayfaları Administrator değiştirebilir, Read-Only görüntüleyebilir. Root bu sayfaları görmez.
