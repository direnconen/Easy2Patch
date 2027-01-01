# Veritabanı

[English](../../../docs-en/ayarlar/baglanti-ayarlari/veritabani.md)

**Ayarlar › Bağlantı Ayarları › Veritabanı** sayfası SCCM site veritabanına ve WSUS veritabanına (SUSDB) bağlantıyı tanımlar. Bu bağlantılar raporlar, envanter, kurulu cihaz sayıları ve dağıtım durumları için okunur; Easy2Patch SCCM veritabanına yazmaz. SUSDB'de yalnız bir alanı günceller: WSUS Easy2Patch ile aynı sunucudaysa, yayından sonra güncellemenin yerel yayın durumu (`tbUpdate.IsLocallyPublished`).

![SCCM ve WSUS veritabanı bağlantıları](../../.gitbook/assets/ayarlar-veritabani.png)

Sayfada iki kart bulunur: **SCCM veritabanı** (Advanced ve üstü lisanslarda) ve **WSUS veritabanı**. Her kartın sağ üstündeki **Keşfet** düğmesi sunucu ve veritabanı adını sizin yerinize bulmaya çalışır ([Otomatik keşif](otomatik-kesif.md)).

## Alanlar

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Sunucu sertifikasına güven** | Kapalı | Veritabanı sunucusu şifreli bağlantıda kendinden imzalı ya da Easy2Patch sunucusunun güvenmediği bir sertifika kullanıyorsa açın. Açıkken sertifika doğrulanmaz; mümkünse sertifikayı güvenilir hâle getirip kapalı tutun. |
| **Sunucu adı** | — | SQL Server sunucusu ve varsa örnek adı (ör. `SQL01` veya `SQL01\SCCM`). Zorunlu. |
| **Veritabanı** | — | Veritabanının adı: SCCM için genellikle `CM_<site kodu>`, WSUS için `SUSDB`. Zorunlu. |
| **Pipe bağlantısı** | Kapalı | Yalnız WSUS kartında. WSUS veritabanı Easy2Patch sunucusundaki Windows Internal Database (WID) ise açın. Bağlantı yerel kanal üzerinden Windows kimliğiyle kurulur; SQL hesabı kullanılmaz. |
| **SQL kimlik doğrulaması** | Kapalı | Açıkken aşağıdaki SQL hesabıyla bağlanılır. Kapalıyken Easy2Patch hizmetinin çalıştığı Windows hesabı kullanılır (önerilen). |
| **Kullanıcı** / **Parola** | — | Veritabanında okuma yetkisi olan SQL hesabı ve parolası. Şifreli saklanır; ekranda maskeli görünür. |

Kaydetmeden önce **Sına** ile bağlantıyı deneyin; sonuç kartın altında gösterilir.

## Gerekli izinler

* Windows kimliğiyle bağlanılıyorsa Easy2Patch web uygulaması ve servis hesaplarına (veya hesap verilmediyse sunucunun bilgisayar hesabına) `CM_<site kodu>` ve `SUSDB` üzerinde `db_datareader`.
* SQL kimlik doğrulaması kullanılıyorsa aynı izin SQL hesabına.
* WSUS Easy2Patch ile aynı sunucudaysa ayrıca `Easy2Patch` havuzunun Windows hesabına `SUSDB` içinde `dbo.tbUpdate (IsLocallyPublished)` üzerinde `UPDATE`. SQL kimlik doğrulaması seçili olsa da bu güncelleme Windows hesabıyla yapılır.

Yetkileri düzeninize göre (tek sunucu, dağıtık, LocalSystem, gMSA, etki alanı hesabı) veren betik: [SCCM ve WSUS veritabanı yetkileri](../../kurulum/sccm-wsus-veritabani-yetkileri.md).

## Sık görülen sorunlar

| Belirti | Olası neden |
|---|---|
| Sınama "Bağlantı ayarlarını kontrol edin" ile başarısız | Sunucu / örnek adı yanlış, SQL portu güvenlik duvarında kapalı ya da hesabın oturum açma izni yok. |
| Sertifika hatası | SQL Server'ın sertifikası güvenilir değil. Sertifikayı güvenilir hâle getirin ya da geçici olarak **Sunucu sertifikasına güven**'i açın. |
| Kayıtlar'da olay 3827 (SCCM veritabanı ile SMS Provider farklı siteyi gösteriyor) | SCCM veritabanı başka bir sitenin (ör. merkezi yönetim sitesi) veritabanı. Veritabanını SMS Provider'ın bağlı olduğu sitenin `CM_<site kodu>` veritabanına çevirin ([Takip eşitlemesi ve kopya koruması](../../yazilim-yonetimi/uygulamalar-sccm.md#takip-eşitlemesi-ve-kopya-koruması)). |
| Panel ve raporlar boş | Bağlantı başarılı ama envanter henüz toplanmadı; Easy2Patch servisinin çalıştığını ve **Envanter anlık görüntüsü** görevinin başarılı olduğunu kontrol edin ([Görevler](../../kayitlar/gorevler.md)). |
