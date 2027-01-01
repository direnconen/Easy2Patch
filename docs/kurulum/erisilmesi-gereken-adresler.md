# Erişilmesi gereken adresler

[English](../../docs-en/kurulum/erisilmesi-gereken-adresler.md)

Bu sayfa, Easy2Patch sunucusunun internette erişmesi gereken **bütün** adresleri tek tabloda toplar: adres, port, ne için kullanıldığı, hangi durumda gerektiği ve engellenirse ne olacağı. Vekil (proxy) ya da güvenlik duvarı yöneticisine bu tabloyu verin.

Aynı liste uygulamanın içinde de vardır: **Ayarlar › Genel Ayarlar › [Proxy](../ayarlar/genel-ayarlar/proxy.md) › Erişilmesi gereken adresler**. Ekrandaki liste lisansınıza ve yapılandırdığınız bildirim kanallarına göre oluşur (ör. Intune lisansı yoksa Intune satırları görünmez) ve **Vekili test et** aynı listedeki her adresi dener.

> [!NOTE]
> İnternete giden bağlantıların tamamı Easy2Patch'in vekil ayarını kullanır. Vekil kullanılıyorsa aşağıdaki adreslere vekilde **CONNECT** (HTTPS için 443) izni verin. Yerel ağdaki bağlantılar (SQL Server, SCCM, WSUS, Syslog, LDAP) bu tabloda yoktur; bkz. [Gereksinimler ve izinler](gereksinimler-ve-izinler.md).

## Adres tablosu

| Adres | Port / protokol | Ne için | Ne zaman gerekir | Zorunlu mu | Engellenirse |
|---|---|---|---|---|---|
| `license.arksoft.com.tr` | 443 / HTTPS | Lisans doğrulama, etkinleştirme, sürüm denetimi | Her kurulumda | **Zorunlu** | Lisans doğrulanamaz; çevrim dışı kopya süresi dolunca ücretsiz özellik setine düşülür (olay 3722 / 3721). |
| `license.arksoft.com.tr` (katalog) | 443 / HTTPS | Katalog paketi ve güncellemeleri | Her kurulumda | **Zorunlu** | Katalog güncellenmez (olay 5001). |
| Üretici indirme sunucuları (ör. `dl.google.com`, `download.mozilla.org`; plandaki ürünlere göre değişir) | 443 / HTTPS, bazı üreticilerde 80 / HTTP | Plandaki ürünlerin kurulum dosyalarını indirme | Yayın yapılan her kurulumda | **Zorunlu** (plandaki ürünler için) | O ürünün yayını içerik indirme adımında durur (olay 5103). Ekrandaki listede plandaki ürünlerin en sık kullanılan en çok 10 sunucusu görünür. |
| Zaman damgası sunucusu (Sertifika ayarlarında seçili; varsayılan `timestamp.digicert.com`). Varsayılan listenin diğer adresleri: `timestamp.sectigo.com`, `timestamp.globalsign.com`, `timestamp.acs.microsoft.com`, `timestamp.identrust.com`, `rfc3161timestamp.globalsign.com`, `timestamp.entrust.net` | 80 / HTTP (RFC 3161) | Betik ve paket imzasına zaman damgası, denetim kaydı mührü | İmzalı yayın ve denetim mührü | **Zorunlu** (en az seçili sunucu) | Betik zaman damgasız imzalanır (olay 3130 / 3131); erişilemeyen sunucular 6 saatte bir olay 3960 ile bildirilir. |
| `login.microsoftonline.com` | 443 / HTTPS | Microsoft Entra oturum açma (Intune, Graph, Entra ID ile giriş) | Intune lisansı, Microsoft Graph ile e-posta veya Entra ID ile giriş kullanılıyorsa | **Zorunlu** (o özellik için) | Intune işlemleri ve Entra ID ile giriş çalışmaz. |
| `graph.microsoft.com` | 443 / HTTPS | Intune ve Microsoft 365 işlemleri, Graph ile e-posta, ortam skoru | Aynı koşul | **Zorunlu** (o özellik için) | Intune yayını, Graph e-postası ve ilgili skor ölçütleri çalışmaz. |
| Katalog paketlerinin sunucusu (klasik katalogdaki paket adresleriyle aynı) | 443 / HTTPS | Store uygulamaları kataloğu (`StoreCatalog/latest.json`, `StoreApps.cab`) ve Store uygulaması paketleri | Advanced, Enterprise ve Demo lisansı | **Zorunlu** (Store Uygulamaları için) | Store kataloğu güncellenmez, sayfa nedeni yazar; Store yayını içerik indirme adımında durur ([Store Uygulamaları](../yazilim-yonetimi/store-uygulamalari.md)). |
| `*.blob.core.windows.net` | 443 / HTTPS | Intune uygulama içeriğinin yüklenmesi | Intune lisansı | **Zorunlu** (Intune için) | Intune yayını içerik yükleme adımında durur (olay 3822). |
| `api.securitycenter.microsoft.com` | 443 / HTTPS | Ortam skoru: Microsoft Defender for Endpoint ölçütleri (yayın için değil) | Enterprise / Demo lisansı, Intune bağlantısı ve skor için Defender izinleri verilmişse | İsteğe bağlı (yalnız ortam skoru için) | Ortam skorunun Defender ölçütleri hesaptan çıkar; yayın etkilenmez. |
| SMTP sunucusu (ör. `smtp.office365.com:587`) | Tanımlı port (587 / 465 / 25), vekil üzerinden CONNECT | E-posta bildirimleri | E-posta sunucusu tanımlıysa | **Zorunlu** (e-posta için) | E-posta bildirimleri gönderilemez. |
| Teams webhook sunucuları (ör. `*.webhook.office.com`, `*.logic.azure.com`) | 443 / HTTPS | Teams bildirimleri | Teams kanalı tanımlıysa | **Zorunlu** (Teams için) | Teams bildirimleri gönderilemez. Yalnız sunucu adına izin verin; adresin gizli bölümü listede görünmez. |
| `api.telegram.org` | 443 / HTTPS | Telegram bildirimleri | Telegram kanalı tanımlıysa | **Zorunlu** (Telegram için) | Telegram bildirimleri gönderilemez. |
| `www.cisa.gov` | 443 / HTTPS | CISA'nın aktif sömürülen açıklar listesi (KEV) | Her kurulumda | **İsteğe bağlı** | KEV bilgisi hiçbir ekranda gösterilmez (panel, CVE listesi, ürün CVE penceresi, kurulu sürümler, ortam skoru); başka bir işlev etkilenmez. |

## CISA KEV listesi (www.cisa.gov)

Easy2Patch, CISA'nın aktif sömürüldüğü bilinen açıklar listesini (Known Exploited Vulnerabilities, KEV) şu adresten indirir:

`https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json`

* **Ne zaman:** görev **Aktif sömürülen açıklar listesi (KEV)** (`kev.sync`) günde bir kez, varsayılan olarak 05:30'da çalışır; kurulumdan ya da yükseltmeden sonra liste hiç indirilmemişse ilk indirme birkaç dakika içinde istenir. Görev **Kayıtlar › [Görevler](../kayitlar/gorevler.md)** sekmesinde **Şimdi çalıştır** ile elle de çalıştırılabilir.
* **Ne kadar veri:** liste değişmediyse sunucu "değişmedi" (HTTP 304) yanıtı verir ve hiçbir şey indirilmez; değiştiyse yaklaşık 2 MB indirilir. İndirme en çok 2 dakika ve 32 MB ile sınırlıdır.
* **Vekil:** indirme Easy2Patch'in [Proxy](../ayarlar/genel-ayarlar/proxy.md) ayarını kullanır; vekilde `www.cisa.gov:443` için CONNECT izni gerekir. **Vekili test et** tablosundaki **CISA KEV listesi** satırı bunu dener.
* **Gösterim kuralı:** KEV bilgisi yalnız liste **en az bir kez başarıyla indirildiyse ve son başarılı indirme 7 günden eski değilse** gösterilir. Liste hiç indirilemediyse ya da 7 günden uzun süredir indirilemiyorsa KEV kutuları, sütunları, süzgeçleri ve ortam skorunun G3 ölçütü ekranlardan tamamen kalkar (0 ya da "—" gösterilmez) ve skor KEV'e göre ne artar ne azalır. Erişim düzeldiğinde en geç bir sonraki günlük çalışmada (ya da görev elle çalıştırıldığında) KEV bilgisi yeniden görünür.
* **Olaylar:** erişilemezse hata serisi başına **bir kez** uyarı **4250** "KEV listesi indirilemedi" yazılır (neden: vekil ayarı okunamadı, vekil kimliği reddetti, vekile ulaşılamadı, ad çözümlenemedi, TLS, zaman aşımı, HTTP durumu); 7 gün dolduğunda bir kez **4251** "KEV bilgisi gizlendi"; erişim düzelince **2251** "KEV listesi yeniden indirilebiliyor". Liste değiştiğinde **2250** "KEV listesi güncellendi". Görev, erişilemediğinde "başarısız" sayılmaz (her gün ayrıca görev hatası uyarısı üretmez). Bkz. [Olay kataloğu](../kayitlar/olay-katalogu.md).

> [!NOTE]
> Bu adrese erişim istenmiyorsa hiçbir şey yapmanız gerekmez: KEV bilgisi gösterilmez, diğer bütün işlevler aynen çalışır. Uyarı **4250** bir kez yazılır.

## Denetim

* Uygulamadan: **Ayarlar › Genel Ayarlar › Proxy › Vekili test et** — her adres için vekilin izin verip vermediği, kimlik doğrulamanın geçip geçmediği ve süre.
* Sunucudan (vekil yoksa): `Test-NetConnection www.cisa.gov -Port 443`, `Test-NetConnection license.arksoft.com.tr -Port 443`.
