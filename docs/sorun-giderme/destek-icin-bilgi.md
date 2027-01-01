# Destek için toplanacak bilgiler

[English](../../docs-en/sorun-giderme/destek-icin-bilgi.md)

Destek talebi açarken aşağıdaki bilgileri eklemeniz sorunun hızlı çözülmesini sağlar. Destek iletişim bilgileri **Hakkında** sayfasının **Destek** bölümündedir.

## Her talepte

| Bilgi | Nereden |
|---|---|
| Easy2Patch sürümü | **Hakkında › Sürüm** (sol menünün üstünde de yazar) |
| Easy2Patch servisinin sürümü ve "Sürüm farklı" uyarısı olup olmadığı | **Hakkında** |
| Veritabanı şema sürümü | **Hakkında** veya **Ayarlar › Genel Ayarlar › Bakım** |
| Bileşen durumları | **Hakkında › Bileşenler** listesinin ekran görüntüsü |
| Lisans türü ve makine kimliği | **Lisans** sayfası (**Kopyala** düğmesiyle) |
| Sorunun ne zaman başladığı, ne yapıldığında oluştuğu | Siz |
| Sorunu gösteren ekran görüntüsü ve ekrandaki iletinin tam metni | Siz |

## Soruna göre

| Sorun | Eklenecekler |
|---|---|
| Yayın başarısız | **Kayıtlar › Yayın** sekmesinde ilgili biletin ekran görüntüsü ve başarısız ürünlerin iletileri (**Kopyala**); ürün adı ve kanal. |
| Uygulama hatası | **Kayıtlar › Hatalar** sekmesinde ilgili hatanın ayrıntısı (yığın izi dahil). |
| "İşlem tamamlanamadı; ayrıntı sunucu günlüğünde (kimlik: …)" iletisi | İletideki kimlik ve hatanın saati. Hatanın teknik ayrıntısı ekrana yazılmaz; sunucu günlüğünde (**Kayıtlar › Hatalar**, `Easy2Patch.Exceptions.log`) aynı kimlikle bulunur. Kayıt hatalarında ekranda yalnız nedenin türü görünür: değer çok uzun, aynı kayıt zaten var, kayıt başka kayıtlarda kullanılıyor. |
| Zamanlanmış görev sorunu | **Kayıtlar › Görevler** sekmesinde görevin çalışma geçmişi. |
| Bağlantı sorunu | İlgili bağlantı sayfasında **Sına** sonucunun metni (parola ve anahtarları paylaşmayın). |
| Açılış / kurulum sorunu | `Logs\stdout_*.log`, Olay Görüntüleyicisi'ndeki ilgili kayıtlar, kurulum programının çıktısı. |
| Genel | `Logs` klasöründeki kanal günlükleri (`Easy2Patch.Application.log`, `Easy2Patch.Update.log`, `Easy2Patch.IntuneApplication.log`, `Easy2Patch.IntuneUpdate.log`), Microsoft Store günlüğü (`Easy2Patch.Store.log`), `Easy2Patch.General.log`, `Easy2Patch.Exceptions.log` ve servis dosyalarının (`Easy2Patch.Worker.*.log`) sorunun yaşandığı zamanı kapsayan kopyaları. |

## Ayrıntılı günlük gerekirse

Destek ekibi daha ayrıntılı günlük isterse:

1. **Ayarlar › Günlük ve Entegrasyonlar › Günlük ayarları** sayfasında yalnız ilgili bileşenin seviyesini **Debug** yapın (ör. **Yayın (SCCM)**), gerekirse **SQL sorgularını yaz**'ı açın.
2. Sorunu yeniden oluşturun.
3. Günlük dosyalarını kopyalayın.
4. **Ayarları eski hâline getirin** (seviye Information, SQL ayrıntıları kapalı). Açık bırakılan ayrıntılı günlükler sistemi yavaşlatır ([Yavaşlık](yavaslik.md)).

> [!WARNING]
> Günlüklerde hassas değerler varsayılan olarak maskelenir. **Hassas alanları maskele** ayarını kapatmayın ve parola, gizli anahtar, lisans hesabı parolası gibi bilgileri destek talebine yazmayın.
