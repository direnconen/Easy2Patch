# Güncellemeler (WSUS)

[English](../../docs-en/yazilim-yonetimi/guncellemeler-wsus.md)

**Yazılım Yönetimi › Güncellemeler (WSUS)** kanalı, katalogdaki üçüncü parti güncellemeleri WSUS sunucunuza **yerel yayın** (local publishing) olarak yayınlar. Yayınlanan güncellemeler WSUS'ta (veya SCCM ortamında yazılım güncelleştirme noktası üzerinden SCCM'de) Microsoft güncellemeleri gibi onaylanıp dağıtılır. Bu kanal tüm geçerli lisanslarda bulunur; **Free** lisansta yalnız ücretsiz katalog ürünleri listelenir.

![Güncellemeler (WSUS) sayfası](../.gitbook/assets/yazilim-guncellemeler.png)

## Ön koşullar

* **Ayarlar › Bağlantı Ayarları › WSUS** sayfasında WSUS sunucusu, portu ve SSL tercihi tanımlı olmalı ([WSUS bağlantısı](../ayarlar/baglanti-ayarlari/wsus.md)).
* WSUS sunucusunda bir **yerel yayın imza sertifikası** bulunmalı ve bu sertifika istemcilerin **Güvenilir Kök** ve **Güvenilir Yayımcılar** depolarına dağıtılmış olmalı. Sertifika **Ayarlar › Yönetim › Sertifika** sayfasından ayarlanır ([Sertifika](../ayarlar/yonetim/sertifika.md)). İstemciler imzaya güvenmezse kurulum "İmza sertifikası istemcide güvenilir değil" hatasıyla başarısız olur.
* Gerekli / kurulu / hatalı sayıları ve raporlar için **Ayarlar › Bağlantı Ayarları › Veritabanı** sayfasında WSUS veritabanı (SUSDB) tanımlı olmalı ([Veritabanı](../ayarlar/baglanti-ayarlari/veritabani.md)).

## Yayında ne olur?

1. Kurulum dosyası indirilir ve katalogdaki SHA-256 değeriyle doğrulanır.
2. Güncelleme paketi hazırlanır, imzalanır ve WSUS'a yayınlanır. Paket boyutu, WSUS bağlantı sayfasındaki **Yerel yayın en büyük CAB boyutu (MB)** değerini aşamaz.
3. **Ayarlar › Dağıtım Ayarları › Güncelleme** sayfasındaki seçeneklere göre (zamanlanmış ve elle yayın için ayrı ayrı) SCCM eşitlemesi tetiklenir, eskimiş güncellemeler silinir ve WSUS temizliği çalıştırılır ([Güncelleme dağıtımı](../ayarlar/dagitim-ayarlari/guncelleme.md)).

Bu kanalda **Şimdi yayınla ve dağıt** yoktur: güncellemenin onayı ve dağıtımı WSUS'ta ya da SCCM'de, kurumunuzun yama süreciyle yapılır.

## Listedeki sütunlar

Bu kanalda da diğer kanallarla aynı **Kurulu (son sürüm)**, **Gerekli** ve **Eski sürüm yüklü** sütunları bulunur; tanımları ve sayım kuralları [Liste ve filtreler](liste-ve-filtreler.md#cihaz-kapsamı-sütunları) sayfasındadır. Sayılar yalnız WSUS'tan değil, SCCM, WSUS ve Intune birlikte okunarak hesaplanır; hücrenin ayrıntısındaki **WSUS** satırından WSUS'un kendi sayısına ve güncelleme durumu raporuna ulaşırsınız.

| Sütun | Anlamı |
|---|---|
| **Hatalı** | WSUS'a göre bu güncellemenin kurulumu hata veren cihaz sayısı. En sık hata kodları ürün ayrıntısındadır. |
| **CVE kuralı** | Yalnız Advanced, Enterprise ve Demo lisanslarında. Kapalıyken CVE tabanlı otomatik yayın kuralı ürünü bu kanalda yayınlamaz ([CVE kuralı kapsamı](cve-kurali-kapsami.md)). |

Diğer sütunlar (**Ürün**, **Sürüm**, **Boyut**, **Risk (CVSS)**, **Plan**, **Durum**) tüm kanallarda aynıdır. WSUS verisi yoksa sayılar "—" olarak gösterilir.

## Kanala özgü işlemler

| İşlem | Açıklama |
|---|---|
| **Ürünü WSUS'tan kaldır** | Ürünün Easy2Patch tarafından yayınlanmış güncellemelerini WSUS'tan kaldırır. Geri alınamaz. |
| **Eski sürümleri yerine geçilmiş yap** | Ürün ayrıntısında, WSUS'ta hâlâ canlı duran eski sürümleri kapatır ([WSUS'ta eski sürümleri kapatma](wsus-eski-surumler.md)). |

WSUS'ta **Süresini doldur** işlemi bu kanalda bulunmaz; eski bir sürümü istemcilere sunulmaz hâle getirmek için ürün ayrıntısındaki eski sürüm kapatma işlemini ya da **Ürünü WSUS'tan kaldır** işlemini kullanın.

## Ürün özel ayarları

Bu kanalda ürün düzeyinde kurulum ayarı yoktur; **⋯ › Özel ayarlar** penceresinde yalnız **Process çakışması** ayarı yapılır ([Process çakışması](process-cakismasi.md)).

## Bağımsız WSUS

SCCM kullanmadan WSUS'u tek başına kullanıyorsanız **Ayarlar › Bağlantı Ayarları › WSUS** sayfasında **Bağımsız WSUS** seçeneğini açın. Bu durumda SCCM sayfaları menüden kalkar.

## İlgili ayarlar

Durum kartındaki **İlgili ayarlar** menüsü: **Dağıtım Ayarları · Güncelleme**, **Bağlantı Ayarları · WSUS** ve **Genel Ayarlar · Bakım**.
