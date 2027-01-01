# Easy2Patch nedir?

[English](../docs-en/README.md)

Easy2Patch, kurumunuzdaki Windows bilgisayarlarda kurulu **üçüncü parti yazılımları** (tarayıcılar, PDF okuyucular, sıkıştırma araçları, geliştirici araçları, iş uygulamaları…) güncel tutmak için kullanılan bir güncelleme yönetimi ürünüdür. Easy2Patch, üreticilerin yayımladığı yeni sürümleri hazır bir **katalogdan** alır, kurulum paketlerini indirir, doğrular, imzalar ve mevcut dağıtım altyapınıza **yayınlar**:

| Kanal | Hedef sistem | Ne oluşturulur |
|---|---|---|
| **Uygulamalar (SCCM)** | Microsoft Configuration Manager | SCCM uygulaması, dağıtım türü, isteğe bağlı dağıtım |
| **Güncellemeler (WSUS)** | Windows Server Update Services | İmzalı yerel yayın (üçüncü parti güncelleme) |
| **Intune Uygulamaları** | Microsoft Intune | Win32 uygulaması, isteğe bağlı grup ataması |
| **Intune Güncellemeleri** | Microsoft Intune | Güncelleme amaçlı Win32 uygulaması, isteğe bağlı grup ataması |

Her kanal birbirinden bağımsızdır: kendi zamanlanmış planı, kendi yayın kilidi ve kendi ayarları vardır.

## Easy2Patch ile neler yapabilirsiniz?

* **Yayın:** Katalogdaki ürünleri tek tıkla hemen yayınlayın ya da kanalın **zamanlanmış planına** ekleyin; plan her çalıştığında ürünlerin en yeni sürümleri otomatik yayınlanır.
* **Dağıtım:** SCCM'de koleksiyonlara dağıtım, Intune'da Entra ID gruplarına atama oluşturun; dağıtım amacını (kullanılabilir / zorunlu) ve son kullanıcı bildirimlerini belirleyin.
* **Process çakışması:** Güncellenecek uygulama kullanıcının bilgisayarında açıksa ne olacağını seçin: process'i kapatmak, kullanıcıdan onay istemek ya da kontrol etmemek.
* **Özel uygulamalar:** Katalogda olmayan kendi kurulum dosyalarınızı (MSI ya da EXE; ZIP içinden tek MSI / EXE) ekleyin; Easy2Patch ad, sürüm, üretici, ürün kodu ve simgeyi dosyadan okur, kurulum, kaldırma ve algılama betiklerini üretir — betikleri dilediğiniz gibi düzenleyebilirsiniz.
* **Görünürlük:** Panelde üçüncü parti yazılımların yama uyumu oranını, güvenlik açıklarını (CVE), aktif sömürülen açıkları (KEV) ve envanter durumunu izleyin.
* **Raporlar:** SCCM ve WSUS verisinden üretilen hazır rapor kataloğunu kullanın, raporları cümleyle arayın, PDF / Excel / CSV olarak dışa aktarın ya da e-posta ve Teams ile zamanlayın.
* **Denetim:** Her işlem değiştirilemez, zincirlenmiş ve mühürlenmiş kayıtlarla tutulur; olaylar Windows Olay Günlüğü'ne ve SIEM sisteminize gönderilebilir.

## Nasıl çalışır?

1. **Katalog eşitleme:** Easy2Patch servisi kataloğu düzenli olarak (varsayılan: saatte bir) eşitler. Yeni sürümler ürün listelerinde görünür.
2. **Seçim:** Hangi ürünlerin yayınlanacağını siz belirlersiniz: zamanlanmış plana eklersiniz ya da hemen yayınlarsınız.
3. **Hazırlık:** Kurulum dosyası indirilir, katalogdaki SHA-256 değeriyle doğrulanır, kanala uygun paket hazırlanır.
4. **Yayın ve dağıtım:** Paket hedef sisteme (SCCM, WSUS veya Intune) gönderilir; ayarlarınıza göre dağıtım ya da atama oluşturulur.
5. **İzleme:** Yayın sonucu ürün satırında, ürün ayrıntısında ve **Kayıtlar** sayfasında görünür; envanterdeki kurulu cihaz sayıları ve dağıtım durumları düzenli olarak güncellenir.

## Bu kılavuzu nasıl kullanmalı?

* Easy2Patch'i ilk kez kuruyorsanız **[Başlarken](baslarken/README.md)** ve **[Kurulum ve yükseltme](kurulum/README.md)** bölümleriyle başlayın.
* Günlük kullanım için **[Yazılım Yönetimi](yazilim-yonetimi/README.md)** bölümü yayın, plan ve dağıtım işlemlerini adım adım anlatır.
* Her ayar sayfası **[Ayarlar](ayarlar/README.md)** bölümünde alan alan açıklanmıştır; varsayılan değerler ve güvenli öneriler de oradadır.
* Bir sorunla karşılaştığınızda **[Sorun giderme ve SSS](sorun-giderme/README.md)** bölümüne bakın.
* Ekranlarda geçen terimlerin kısa tanımları **[Sözlük](sozluk/README.md)** bölümündedir.

> [!NOTE]
> Arayüzdeki çoğu alanın yanında bir **?** simgesi bulunur. Simgenin üzerine geldiğinizde alanın ne işe yaradığı, en küçük / en büyük değeri ve varsayılanı gösterilir. Bu kılavuzdaki açıklamalar o metinlerle aynı dili kullanır.
