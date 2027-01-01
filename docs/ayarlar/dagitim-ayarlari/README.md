# Dağıtım Ayarları

[English](../../../docs-en/ayarlar/dagitim-ayarlari/README.md)

**Ayarlar › Dağıtım Ayarları** grubu, yayınlanan ürünlerin hedef sistemlerde nasıl oluşturulacağını ve dağıtılacağını belirleyen **varsayılan** değerleri içerir. Bu değerler, ürün düzeyinde **Özel ayarlar** ile tek tek ürünler için değiştirilebilir ([Özel ayarlar](../../yazilim-yonetimi/ozel-ayarlar.md)).

| Sayfa | Kanal | Lisans | Ne ayarlanır |
|---|---|---|---|
| [Process Çakışması](process-cakismasi.md) | Tüm kanallar | Tüm geçerli lisanslar | Güncellenecek uygulama açıksa ne yapılacağı |
| [Güncelleme](guncelleme.md) | Güncellemeler (WSUS) | Tüm geçerli lisanslar | Yayın sonrası WSUS eşitleme ve temizlik adımları |
| [Uygulama](uygulama.md) | Uygulamalar (SCCM) | Advanced, Enterprise, Demo | SCCM uygulaması, içerik ve dağıtım varsayılanları |
| [Intune](intune.md) | Intune Uygulamaları / Güncellemeleri | Enterprise, Demo | Intune atama varsayılanları ve kategoriler |
| [CVE tabanlı otomatik yayın](cve-tabanli-otomatik-yayin.md) | WSUS, Intune, SCCM (isteğe bağlı); Advanced'te WSUS ve SCCM | Advanced, Enterprise, Demo | CVE eşiğine ve KEV listesine göre otomatik yayın, canlı etki önizlemesi, kuru koşu |
| [Halkalı yayın](halkali-yayin.md) | Uygulamalar (SCCM), Intune | Advanced / Enterprise, Demo | Halkalı dağıtımda ayarların çözümleme sırası, pencereler, halka başına dağıtım ayarları, etki önizlemesi eşikleri |

Kanal sayfalarının üstündeki şerit hedef sisteme bağlantının durumunu gösterir: bağlantı sınanırken "Bağlantı sınanıyor" (Easy2Patch yeniden başladıktan sonra yanında son bilinen durumla), başarılıysa "Bağlantı başarılı · SCCM · site kodu · sunucu", başarısızsa "Bağlantı kurulamadı · … · Bağlantı ayarlarını kontrol edin". Hedef sistemin bağlantısı henüz tanımlanmamışsa şerit sarı renkte **Bağlantı tanımlı değil · SCCM** (veya WSUS, Intune) yazar; bu durumda SCCM'den ya da Entra ID'den okunan seçiciler de liste yerine aynı uyarıyı gösterir. **Bağlantı ayarları** bağlantısı ilgili bağlantı sayfasını açar ([Bağlantı yapılandırılmamış](../../sorun-giderme/baglanti-yapilandirilmamis.md)).

## Yetkiler

| Sayfa | Değiştirebilen roller |
|---|---|
| Process Çakışması | Administrator, Application Manager, Update Manager, Intune Manager |
| Güncelleme | Administrator, Update Manager |
| Uygulama | Administrator, Application Manager |
| Intune | Administrator, Intune Manager |
| [CVE tabanlı otomatik yayın](cve-tabanli-otomatik-yayin.md) (`settings.deployment.cveautopublish.view` / `.write`; Advanced, Enterprise ve Demo) | Administrator, Application Manager, Update Manager, Intune Manager; her rol yalnız kendi kanalının kutusunu değiştirir (WSUS: Update Manager, Intune: Intune Manager, SCCM kanalı yalnız Administrator); Read-Only yalnız görür |
