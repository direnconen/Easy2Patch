# Canlı akış

[English](../../docs-en/kayitlar/canli-akis.md)

**Kayıtlar › Canlı akış** sekmesi, Easy2Patch'te oluşan olayları gerçek zamanlı olarak gösterir: yayın adımları ve ilerlemesi, görev çalışmaları, uyarılar ve hatalar. Bir yayını veya bir sorunu anlık izlemek için kullanılır.

## Bağlantı durumu

Sekmenin üstünde canlı bağlantının durumu yazar: **Bağlı**, **Bağlanıyor**, **Yeniden bağlanıyor**, **Bağlı değil** veya **Bağlantı kurulamadı**. Bağlantı koparsa otomatik olarak yeniden denenir ("Canlı bağlantı kurulamadı; otomatik olarak yeniden denenecek.").

> [!NOTE]
> Canlı akış WebSocket bağlantısı kullanır. Easy2Patch'in önünde bir ters vekil sunucu veya yük dengeleyici varsa WebSocket bağlantılarına izin verildiğinden emin olun. IIS'te WebSocket protokolü özelliği kurulu olmalıdır ([Sistem gereksinimleri](../baslarken/sistem-gereksinimleri.md)).

## Kullanım

| Öğe | Etki |
|---|---|
| Seviye filtresi | **Tümü**, **Bilgi**, **Uyarı**, **Hata**. |
| **Duraklat** / **Devam et** | Akışı dondurur. Duraklatılmışken "Akış duraklatıldı; yeni olaylar arka planda toplanıyor." yazar; devam ettiğinizde biriken olaylar eklenir. |
| **Temizle** | Ekrandaki satırları siler (kayıtlara dokunmaz). |
| **Kopyala** | Görünen satırları panoya kopyalar. |

Ekranda en fazla 500 satır tutulur ("N / 500 satır"); daha eskileri ekrandan düşer ama kayıtlarda kalır. Yayın ilerleme satırlarında kanal, bilet kimliği, ilerleme çubuğu ve yüzde gösterilir.

Akış boşken "Yeni olaylar geldiğinde burada görünür." yazar. Canlı akıştaki metinler her zaman sizin arayüz dilinizde gösterilir.
