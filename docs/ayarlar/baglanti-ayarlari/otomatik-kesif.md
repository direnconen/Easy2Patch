# Otomatik keşif

[English](../../../docs-en/ayarlar/baglanti-ayarlari/otomatik-kesif.md)

**Otomatik keşif**, SCCM ve WSUS bağlantıları için gereken sunucu ve veritabanı bilgilerini ortamınızdan bulmaya çalışır; bulduğu her adayı doğrular ve tek tıkla forma uygulamanızı sağlar. Keşif şu yerlerde **Keşfet** düğmesiyle açılır:

* **Ayarlar › Bağlantı Ayarları › SCCM** — **SMS Provider sunucusu** alanının yanında,
* **Ayarlar › Bağlantı Ayarları › WSUS** — **Sunucu** alanının yanında,
* **Ayarlar › Bağlantı Ayarları › Veritabanı** — **SCCM veritabanı** ve **WSUS veritabanı** kartlarının başında.

## Keşfi çalıştırma

1. **Keşfet**'e tıklayın. **Otomatik keşif · SCCM** (veya **WSUS**) penceresi açılır: "Veritabanı ve sunucu bilgileri Site Server ve WSUS rollerinden okunur; her aday doğrulanır, tek tıkla forma uygulanır."
2. **Keşfi çalıştır**'a tıklayın.
3. Sol tarafta **Keşif adımları** listelenir: her kaynak için "bulundu" veya "bulunamadı" ve ayrıntı.
4. Sağ tarafta **Adaylar** listelenir. Her adayda sunucu ve veritabanı adı, kaynak, örnek adı, **Güven** (**Yüksek**, **Orta**, **Düşük**) ve "doğrulandı" / "doğrulanamadı" bilgisi bulunur. Yeşil nokta adayın doğrulandığını gösterir.
5. Kullanmak istediğiniz adayın yanındaki **Forma uygula**'ya tıklayın. Değerler forma yazılır ("Keşif sonucu forma uygulandı"); **Kaydet**'e tıklamadan hiçbir şey kaydedilmez.

Pencerenin altında bulunan SMS Provider ve site kodu ya da WSUS sunucusu, portu ve SSL bilgisi de gösterilir. WSUS keşfinde port ve SSL tercihi de forma uygulanır.

## Gerekli yetkiler

Keşfin çalışabilmesi için Easy2Patch hizmet hesabının uzak kayıt defteri / WMI okuma yetkisi ve SQL bağlantısı olmalıdır ("Gerekli yetkiler: uzak registry/WMI okuma ve SQL bağlantısı"). Yetki yoksa adaylar "doğrulanamadı" olarak listelenir ya da hiç aday bulunamaz ("Aday bulunamadı"); bu durumda bilgileri elle girin.

Keşif bu sunucuda kullanılamıyorsa "Bu işlev bu sunucuda kullanılamıyor" yazar.
