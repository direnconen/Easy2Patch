# Günlük dosyalarının yeri

[English](../../docs-en/sorun-giderme/gunluk-dosyalari.md)

## Klasör

Günlük dosyaları varsayılan olarak Easy2Patch site klasöründeki **`Logs`** alt klasörüne yazılır (IIS Yöneticisi'nde `Easy2Patch` sitesinin fiziksel yolunun altındaki `Logs` klasörü). Klasör **Ayarlar › Günlük ve Entegrasyonlar › Günlük ayarları › Günlük klasörü** alanından değiştirilebilir ([Günlük ayarları](../ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)). Web uygulaması ve Easy2Patch servisi aynı klasörü kullanır, ancak her biri kendi dosyalarına yazar.

## Dosyalar

| Dosya | Yazan | İçerik |
|---|---|---|
| `Easy2Patch.Application.log` | Web uygulaması | Yalnız **SCCM uygulama** kanalı: yayın, dağıtım, özelleştirme, kaldırma, SCCM yardımcısı çağrıları. |
| `Easy2Patch.Update.log` | Web uygulaması | **WSUS güncelleme** kanalı. |
| `Easy2Patch.IntuneApplication.log` | Web uygulaması | **Intune uygulama** kanalı. |
| `Easy2Patch.IntuneUpdate.log` | Web uygulaması | **Intune güncelleme** kanalı. |
| `Easy2Patch.Store.log` | Web uygulaması | **Microsoft Store uygulamaları**: Store kataloğu eşitlemesi, Store yayınları, Store planı, CVE / KEV kurallarıyla yayınlanan Store uygulamaları ve [Store Uygulamaları](../yazilim-yonetimi/store-uygulamalari.md) sayfasının istekleri. Store yayını Intune'a ya da SCCM'e gitse de satırları bu dosyadadır. Sayfanın beklenmeyen hataları, öteki sayfalarda olduğu gibi `Easy2Patch.Exceptions.log` dosyasındadır. |
| `Easy2Patch.General.log` | Web uygulaması | Kanal dışı her şey: giriş, ayarlar, katalog, envanter, CVE, raporlar, zamanlayıcının genel satırları, uyarılar. |
| `Easy2Patch.Exceptions.log` | Web uygulaması | İşlenmeyen hatalar ve yığın izleri. |
| `Easy2Patch.Performance.log` | Web uygulaması | İstek ve yayın çalışması süreleri; yavaş işlemler. |
| `Easy2Patch.Worker.Application.log`, `.Update.log`, `.IntuneApplication.log`, `.IntuneUpdate.log` | Easy2Patch servisi | Servisin kanal günlükleri (zamanlanmış yayınlar ve kanal görevleri, kanal başına ayrı dosya). |
| `Easy2Patch.Worker.Store.log` | Easy2Patch servisi | Servisin Microsoft Store günlüğü (katalog eşitlemesindeki Store adımı, zamanlanmış Store planı, CVE / KEV ile Store yayınları). |
| `Easy2Patch.Worker.General.log` | Easy2Patch servisi | Servisin genel günlüğü (katalog, envanter, diğer görevler). |
| `Easy2Patch.Worker.Exceptions.log` | Easy2Patch servisi | Servisin hataları. |
| `Easy2Patch.Worker.Performance.log` | Easy2Patch servisi | Görev süreleri. |
| `stdout_*.log` | Web uygulaması | Uygulamanın açılış çıktısı; uygulama hiç açılmıyorsa ilk bakılacak dosya. |
| `Reporting\` alt klasörü | Raporlama | Rapor çalıştırma ve dışa aktarma günlükleri. |

Olay kataloğu satırları `[E1234]` kimliğini taşır ve olayın kanalının dosyasına yazılır. Microsoft Store işinin satırları ve olayları (SCCM ya da Intune kanallı olanlar dahil) `Easy2Patch.Store.log` dosyasına yazılır. Her satır yalnız bir dosyaya yazılır; Windows Event Log ve SIEM gönderimi bu ayrımdan etkilenmez.

Bu sürümden önce tüm kanallar `Easy2Patch.Application.log` dosyasına yazılıyordu. Yükseltmeden sonra bu dosyaya bir kez "bu sürümden itibaren yalnız SCCM uygulama kanalı; diğer kanallar ayrı dosyalarda" notu eklenir; eski satırlar ve döndürülmüş kopyalar (`Easy2Patch.Application-*.lo_`) silinmez, olağan saklama süresiyle temizlenir.

Önceki sürümlerden kalan `E2P*.log` adlı dosyalar artık yazılmaz; yükseltmede silinmez.

## Nasıl açılır?

Varsayılan biçim **CMTrace**'tir: dosyaları Configuration Manager araçlarındaki **CMTrace** veya **OneTrace** ile açın; bileşen, iş parçacığı ve tarih-saat sütunları ayrı görünür, hatalar renklendirilir. **Düz metin** biçimi her düzenleyicide, **JSON** biçimi günlük toplama araçlarında okunur.

## İstemci tarafı

Özel uygulamalar için Easy2Patch'in ürettiği kurulum betikleri istemcide `%ProgramData%\Easy2Patch\Logs\<uygulama adı>.log` dosyasına yazar. Katalog ürünlerini istemcide kuran ve kaldıran Easy2Patch dağıtım aracı (`E2PDTTool.exe`) çalıştığı hesabın geçici klasöründeki `E2P` klasörüne paket başına bir dosya yazar: `E2P\<paket kimliği>.log`. Hangi dosyanın aradığınız kurulum olduğunu değiştirilme saatinden ve içindeki ürün adından bulabilirsiniz. SCCM ve Intune aracı SYSTEM hesabıyla çalıştırdığı için dosya `C:\Windows\SystemTemp\E2P` (eski Windows sürümlerinde `C:\Windows\Temp\E2P`) altındadır; açmak için yönetici yetkisi gerekir. Dosyada çalıştırılan komut (`Run Command = …`), kaldırıcının çıktısı, süreç çakışması kararları ve dönülen çıkış kodu yer alır. Kaldırmada seçilen kural (`Uninstall command rule : …`), özel ayardaki şablonun atlanma nedeni (`template (product setting) skipped`), katalogdan eklenen sessiz anahtar (`catalog hint`) ve dosyadan tanınan kaldırıcı türünün katalogla çeliştiği durum (`type conflict`) da bu dosyadadır. [Masaüstü kısayolu](../yazilim-yonetimi/ozel-ayarlar.md#masaüstü-kısayolu) işlemleri "Desktop shortcut :" ile başlayan satırlardadır. SCCM ve Intune'un kendi istemci günlükleri (ör. `AppEnforce.log`, `IntuneManagementExtension.log`) ve Windows Update günlükleri de dağıtım sorunlarında yararlıdır.

## Diğer kayıt yerleri

* **Kayıtlar** sayfası (Etkinlik, Yayın, Girişler, Hatalar, Görevler, Canlı akış) — arayüzden, kullanıcının dilinde ([Kayıtlar ve Denetim](../kayitlar/README.md)).
* **Windows Olay Görüntüleyicisi › Uygulamalar ve Hizmet Günlükleri › Easy2Patch** — Windows Event Log gönderimi açıksa ([Windows Event Log](../ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)).
* SIEM sisteminiz — SIEM gönderimi açıksa.

> [!NOTE]
> Günlük dosyaları **Saklama (gün)** süresinden (varsayılan 14 gün) eski olduğunda silinir. Bir sorunu destek ekibine iletecekseniz ilgili dosyaları sorun oluştuktan kısa süre sonra kopyalayın.
