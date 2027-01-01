# WSUS

[English](../../../docs-en/ayarlar/baglanti-ayarlari/wsus.md)

**Ayarlar › Bağlantı Ayarları › WSUS** sayfası Easy2Patch'in güncellemeleri yayınlayacağı WSUS sunucusunu tanımlar. SCCM ortamında bu sunucu, yazılım güncelleştirme noktası (SUP) rolünü taşıyan WSUS sunucusudur.

![WSUS bağlantı ayarları](../../.gitbook/assets/ayarlar-wsus.png)

## Alanlar

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Sunucu** | — | En çok 253 karakter | WSUS sunucusunun adı ya da IP adresi (ör. `wsus01.sirket.local`, `10.0.0.5`, `WSUS01`). Güncellemeler bu sunucuya yayınlanır. `http://` gibi bir adres başı, `:8531` gibi bir port, boşluk ve alt çizgi (`_`) yazılamaz; `999.999.1.1` gibi geçersiz bir IP adresi kabul edilmez, geçersiz değer alanın altında bildirilir, **Kaydet** kapalı kalır ve **Sına** isteği reddedilir. Port için **Sunucu Port** alanını kullanın. Alanın sağındaki **Keşfet** WSUS bilgilerini bulmaya çalışır. Zorunlu. |
| **API adresi** | Otomatik | — | Easy2Patch'in WSUS işlemleri için çağırdığı yardımcı web hizmetinin adresi. Varsayılan adres, Easy2Patch'i açtığınız adres ile `/ConfigMgr` yolundan oluşur (ör. `https://e2p.sirket.local/ConfigMgr`); SCCM ve WSUS aynı yardımcıyı kullanır. **otomatik** / **düzenlendi** etiketi, **Otomatik adrese dön** ve **Adresi sına** simgeleri SCCM sayfasındakiyle aynıdır. |
| **Sunucu Port** | 8531 | 1–65535 | WSUS yönetim portu: SSL ile genellikle 8531, SSL olmadan 8530. **SSL kullan** kutusu değişince port da buna göre güncellenir. |
| **Yerel yayın en büyük CAB boyutu (MB)** | 384 MB | 128–2047 | Yerel yayında oluşturulan paket (CAB) dosyasının en büyük boyutu. Daha büyük kurulum dosyaları yayınlanamaz; üst sınır CAB biçiminin 2 GB sınırından gelir. Kaydedildiğinde değer WSUS sunucusuna da uygulanır. |
| **SSL kullan** | Açık | — | Açıkken WSUS sunucusuna şifreli (HTTPS) bağlanılır. WSUS sunucusunda SSL yapılandırılmış olmalıdır. |
| **Bağımsız WSUS** | Kapalı | — | SCCM olmadan WSUS'u tek başına kullanıyorsanız açın; SCCM sayfaları menüden kalkar. Açıkken kurulum envanteri kullanılmaz: [CVE tabanlı otomatik yayın](../dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#envanter-yok) pasif kalır ve SCCM uygulaması kanalı kutusu görünmez (kayıtlı ayar silinmez). Kaydedince oturum bilgileri yenilenir. |

**Sına** düğmesi WSUS bağlantısını dener, **Kaydet** değerleri saklar.

> [!NOTE]
> Büyük kurulum dosyası olan bir ürün "CAB boyutu" nedeniyle yayınlanamıyorsa **Yerel yayın en büyük CAB boyutu (MB)** değerini artırın. Değer WSUS sunucusuna uygulanamazsa "Ayarlar kaydedildi, ancak yerel yayın en büyük CAB boyutu WSUS sunucusuna uygulanamadı" uyarısı görünür.

## Gerekli izinler ve ön koşullar

* WSUS işlemlerini yapan hesabın WSUS sunucusunda **WSUS Administrators** grubunun üyesi olması gerekir.
* Easy2Patch sunucusu WSUS sunucusu değilse **WSUS yönetim API'si** (UpdateServices-API) özelliği Easy2Patch sunucusuna kurulmalıdır.
* Yerel yayın için WSUS sunucusunda bir imza sertifikası bulunmalı ve istemcilere dağıtılmış olmalıdır ([Sertifika](../yonetim/sertifika.md)).
* Ağda WSUS portuna (8530 / 8531) erişim açık olmalıdır.
* WSUS en az bir kez Microsoft Update ile (alt sunucuysa üst WSUS ile) eşitlenmiş olmalıdır. x64 ve x86 paketleri Microsoft'un **CPU Architecture: X64 Based** / **X86 Based** algılayıcılarını ön koşul olarak taşır; bu algılayıcılar WSUS'a yalnız eşitlemeyle gelir. Eksiklerse WSUS paketi reddeder ([Yayın başarısız oluyor](../../sorun-giderme/yayin-basarisiz.md)).
* Yayından önce ön koşulların WSUS'ta bulunup bulunmadığı WSUS veritabanından (SUSDB) salt okunarak denetlenir; bunun için WSUS veritabanı bağlantısı tanımlı olmalıdır. Veritabanı okunamazsa denetim atlanır ve yayın her zamanki gibi denenir.

## İlgili sayfalar

* Yayın sonrası eşitleme ve temizlik: [Güncelleme](../dagitim-ayarlari/guncelleme.md)
* WSUS veritabanı (gerekli / kurulu / hatalı sayıları ve raporlar): [Veritabanı](veritabani.md)
* Yardımcı hizmet hataları: [SCCM/WSUS yardımcısı ve API adresi](../../sorun-giderme/sccm-wsus-yardimcisi.md)
