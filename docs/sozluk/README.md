# Sözlük

[English](../../docs-en/sozluk/README.md)

Easy2Patch ekranlarında ve bu kılavuzda geçen terimlerin kısa tanımları.

> [!NOTE]
> **Terim kuralı:** İşletim sistemi process'leri (çalışan programlar, ör. `chrome`, `notepad++`) için Easy2Patch'te her yerde **process** terimi kullanılır. "Süreç" veya "işlem" bu anlamda kullanılmaz; "işlem" kelimesi kullanıcının yaptığı eylemler (ör. "Bakım işlemi") için kullanılır.

| Terim | Tanım |
|---|---|
| **Atama** | Intune'da bir uygulamanın Entra ID gruplarına **Kullanılabilir** veya **Zorunlu** olarak hedeflenmesi; SCCM'deki dağıtımın Intune karşılığı. |
| **Bakım (hedefteki nesneler)** | Kanal sayfasında, hedef sistemdeki Easy2Patch nesnelerinin listelendiği ve toplu işlem yapılan pencere. |
| **Bilet** | Bir yayın, süre doldurma veya kaldırma çalışmasının kaydı; **Kayıtlar › Yayın** sekmesinde izlenir. |
| **CAB** | WSUS yerel yayınında oluşturulan paket dosyası; en büyük boyutu WSUS bağlantı ayarındadır. |
| **Canlı akış** | Olayların gerçek zamanlı gösterildiği **Kayıtlar** sekmesi. |
| **Captcha** | Giriş ekranında istenen görsel doğrulama kodu; Easy2Patch sunucusunda üretilir. |
| **CVE** | Kamuya açıklanmış bir güvenlik açığının kimliği (ör. CVE-2026-12345). |
| **CVE kuralı kapsamı** | Bir ürünün bir kanalda CVE tabanlı otomatik yayın kuralının dışında tutulup tutulmadığı (Yazılım ekranındaki **CVE kuralı** sütunu). |
| **CVSS** | Bir açığın 0–10 arası önem skoru: Kritik ≥ 9, Yüksek 7–8,9, Orta 4–6,9, Düşük 0,1–3,9. |
| **CWE** | Bir açığın zayıflık sınıfı. |
| **Dağıtım** | SCCM'de bir uygulamanın koleksiyonlara **Kullanılabilir** veya **Zorunlu** amaçla hedeflenmesi; genel anlamda yayınlanan ürünün cihazlara ulaştırılması. |
| **Dağıtım noktası (DP)** | İstemcilerin SCCM içeriğini indirdiği sunucu. |
| **Denetim kaydı** | Easy2Patch'te yapılan her işlemin değiştirilemez kaydı. |
| **Easy2Patch servisi** | Zamanlanmış yayınları ve arka plan görevlerini yürüten zamanlayıcı. 4.1.12'den beri web uygulamasının içinde çalışır; ayrı bir Windows servisi gerekmez (eski `Easy2PatchWorker` servisi varsa devre dışı bırakılır). |
| **Elle (yayın)** | Plan dışında, tek seferlik ve hemen yapılan yayın; satırda mor kenarla gösterilir. |
| **Emekliye ayırma** | SCCM'de bir uygulamanın kullanımdan kaldırılması (silinmeden); yeni dağıtımlarda kullanılmaz. Easy2Patch emekliye ayırırken uygulamanın dağıtımlarını da kapatır (silmez). |
| **Envanter** | SCCM, WSUS ve Intune'dan okunan cihaz ve kurulu yazılım bilgisi. |
| **Hedef** | Bir kanalın yayın yaptığı sistem: SCCM, WSUS veya Intune. |
| **Hedefteki nesne** | Easy2Patch'in hedef sistemde oluşturduğu uygulama, güncelleme veya Win32 uygulaması. |
| **Kanal** | Yayın türü ve hedefi: **Uygulamalar (SCCM)**, **Güncellemeler (WSUS)**, **Intune Uygulamaları**, **Intune Güncellemeleri**. |
| **Kanal kilidi** | Bir kanalda yayın sürerken aynı kanalda ikinci bir yayını engelleyen kilit. |
| **Katalog** | Easy2Patch'in desteklediği üçüncü parti ürünlerin, sürümlerinin ve paket bilgilerinin listesi; düzenli olarak eşitlenir. |
| **Katalog dışı** | Envanterde bulunan ama katalogda karşılığı olmayan kurulum. |
| **Katalog eşitleme** | Yerel kataloğun çevrim içi katalogla güncellenmesi (delta: yalnız değişenler; tam: baştan). |
| **KEV** | CISA'nın aktif sömürülen açıklar listesi (Known Exploited Vulnerabilities). |
| **Kurulu sürüm değerlendirmesi** | Envanterdeki kurulu sürümlerin hangi CVE'lerden gerçekten etkilendiğinin, katalog kaynağındaki CVE sürüm aralıklarına göre hesaplanması (ek ayar gerekmez). |
| **Lisans türü** | Free, Standard, Advanced, Enterprise veya Demo; hangi kanalların açık olduğunu belirler. |
| **Makine kimliği** | Easy2Patch sunucusunun lisansın bağlandığı kimliği. |
| **Mühür** | Denetim kayıt zincirinin güvenilir bir zaman damgasıyla imzalanması. |
| **Olay** | Kimliği sabit, kayda değer bir durum (ör. 5102 "Yayın başarısız"); kayıtlarda, günlüklerde, Event Log'da ve SIEM'de aynı kimlikle yazılır. |
| **Olay kataloğu** | Tüm olayların, seviyelerinin ve gönderim kanallarının listesi. |
| **Özel ayar** | Tek bir ürün için genel dağıtım ayarlarının yerine geçen değer. |
| **Özel uygulama** | Katalogda olmayan, sizin eklediğiniz uygulama. |
| **Plan (zamanlanmış plan)** | Bir kanalın, belirli aralıklarla otomatik yayınlanacak ürün listesi ve tekrar ayarı. |
| **Process** | İşletim sisteminde çalışan program örneği (ör. `chrome`). |
| **Process çakışması** | Güncellenecek uygulamanın process'i çalışırken kurulumun nasıl ele alınacağı: devre dışı, sonlandır veya onay iste. |
| **Rol** | Kullanıcının yetkilerini belirleyen sabit grup (Administrator, Application Manager, Update Manager, Intune Manager, Report Operator, Read-Only, Service). |
| **Süresini doldur** | Hedefteki bir nesneyi, silmeden, istemcilerin artık almayacağı şekilde işaretleme (SCCM'de emekliye ayırma, Intune'da atamaları kaldırma). |
| **Yayın** | Bir ürünün kurulum paketinin hazırlanıp hedef sisteme gönderilmesi. |
| **Yayınla ve dağıt** | Yayından hemen sonra dağıtım (SCCM) veya atama (Intune) oluşturulması. |
| **Yerel yayın (local publishing)** | Üçüncü parti güncellemelerin WSUS'a imzalı olarak yayınlanması. |
| **Yerine geçme (supersede)** | Yeni bir sürümün eski sürümlerin yerini aldığının kaydedilmesi; yerine geçilen sürümler istemcilere sunulmaz. |
| **Yeniden gönder** | Hedefteki bir nesnenin içeriğinin ve meta verisinin yeniden gönderilmesi. |
| **Zamanlanmış (yayın)** | Kanal planı tarafından otomatik yapılan yayın; satırda deniz mavisi kenarla gösterilir. |
| **Zaman damgası sunucusu** | İmzaya ve mühürlere güvenilir zaman ekleyen sunucu (RFC 3161). |
| **2FA (iki adımlı doğrulama)** | Paroladan sonra kimlik doğrulayıcı uygulamadaki tek kullanımlık kodun istenmesi. |
