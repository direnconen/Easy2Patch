# Ayarlar

[English](../../docs-en/ayarlar/README.md)

**Ayarlar** menüsü Easy2Patch'in tüm yapılandırmasını gruplar hâlinde toplar. **Ayarlar** başlığına tıkladığınızda açılan ana sayfada her grup bir başlık altında kartlar olarak listelenir; her kartta sayfanın kısa açıklaması ve gerekiyorsa gerektirdiği lisans yazar. Yalnız rolünüzün erişebildiği ve lisansınızın kapsadığı sayfalar görünür.

![Ayarlar ana sayfası](../.gitbook/assets/ayarlar.png)

| Grup | Sayfalar |
|---|---|
| [Genel Ayarlar](genel-ayarlar/README.md) | [Genel](genel-ayarlar/genel.md) · [Kimlik (LDAP / Entra ID)](genel-ayarlar/kimlik.md) · [Proxy](genel-ayarlar/proxy.md) · [Bakım](genel-ayarlar/bakim.md) · [Giriş (Captcha / 2FA)](genel-ayarlar/giris-ve-2fa.md) |
| [Dağıtım Ayarları](dagitim-ayarlari/README.md) | [Process Çakışması](dagitim-ayarlari/process-cakismasi.md) · [Güncelleme](dagitim-ayarlari/guncelleme.md) · [Uygulama](dagitim-ayarlari/uygulama.md) · [Intune](dagitim-ayarlari/intune.md) · [CVE tabanlı otomatik yayın](dagitim-ayarlari/cve-tabanli-otomatik-yayin.md) |
| [Bağlantı Ayarları](baglanti-ayarlari/README.md) | [Veritabanı](baglanti-ayarlari/veritabani.md) · [SCCM](baglanti-ayarlari/sccm.md) · [WSUS](baglanti-ayarlari/wsus.md) · [Intune](baglanti-ayarlari/intune.md) · [Otomatik keşif](baglanti-ayarlari/otomatik-kesif.md) |
| [Yönetim](yonetim/README.md) | [Roller](yonetim/roller.md) · [Kullanıcılar ve 2FA](yonetim/kullanicilar-ve-2fa.md) · [Sertifika](yonetim/sertifika.md) · [WSUS SSL](yonetim/wsus-ssl.md) |
| [Uyarılar](uyarilar/README.md) | [Bildirim Kanalları](uyarilar/bildirim-kanallari.md) · [Microsoft 365 ve Teams ayarları](uyarilar/microsoft-365-ve-teams.md) · [Uyarı Kuralları](uyarilar/uyari-kurallari.md) |
| [Zamanlama](zamanlama.md) | Dört kanalın planları, zamanlanmış görevler ve Easy2Patch servisi |
| [Günlük ve Entegrasyonlar](gunluk-ve-entegrasyonlar/README.md) | [Günlük ayarları](gunluk-ve-entegrasyonlar/gunluk-ayarlari.md) · [Windows Event Log](gunluk-ve-entegrasyonlar/windows-event-log.md) · [SIEM / Syslog](gunluk-ve-entegrasyonlar/siem-syslog.md) · [Olay kataloğu](gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md) |

Ayarların tamamını bir dosyaya aktarmak, başka bir sunucuya taşımak veya Easy2Patch 3 ayarlarını içe aktarmak için [Ayarları dışa / içe aktarma](ayarlari-disa-ice-aktarma.md) sayfasına bakın.

## Ayar sayfalarında ortak davranışlar

* Her alanın yanındaki **?** simgesi alanın etkisini, sınırlarını ve varsayılanını açıklar.
* **Kaydet** yalnız bir değişiklik yapıldığında etkinleşir. Geçersiz alanlar kırmızıyla işaretlenir ve düzeltilmeden kaydedilemez.
* Bağlantı ve entegrasyon sayfalarındaki **Sına** düğmesi değerleri kaydetmeden dener.
* Parolalar, gizli anahtarlar ve web kancası adresleri sunucuda şifreli saklanır, ekranda maskeli görünür; değiştirmediğiniz sürece korunur.
* Her ayar değişikliği önceki ve sonraki değerleriyle **Kayıtlar › Etkinlik** sekmesine yazılır (hassas değerler maskelenir).
* Dağıtım ayarları sayfalarının üstündeki şerit ilgili hedef sisteme bağlantının durumunu gösterir (ör. "Bağlantı başarılı · SCCM · PS1 · CM01") ve **Bağlantı ayarları** bağlantısı içerir.
