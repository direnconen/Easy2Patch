# Kartlarda ve listelerde veri durumları

[English](../../docs-en/sorun-giderme/veri-durumlari.md)

Panel kartları, kanal sayfalarının ürün listeleri, CVE, raporlar, ortam skoru ve ayar ekranları veriyi dört durumdan biriyle gösterir. Ekrandaki görünüm, verinin gerçekten boş mu yoksa okunamadı mı olduğunu ayırt eder.

| Durum | Ekranda | Anlamı | Yapılacak |
|---|---|---|---|
| **Yükleniyor** | Gri iskelet çizgileri ya da dönen simge | Veri isteniyor. Sayı ya da "boş" yazısı gösterilmez. | Bekleyin. |
| **Boş** | "Envanterde üçüncü parti kurulum bulunamadı", "Gösterilecek veri yok" gibi bir yazı | Kaynak başarıyla okundu ve gerçekten kayıt yok. | Veri bekleniyorsa kaynağın envanter işinin çalıştığını kontrol edin (**Ayarlar › Zamanlama**). |
| **Okunamadı** | Uyarı simgesi ve "**{bağlantı}** okunamadı: **{neden}**" ile **Yeniden dene** düğmesi | Veri okunamadı. Bu durum "boş" ya da "0" anlamına gelmez. | Aşağıdaki neden tablosuna bakın, sonra **Yeniden dene**'ye basın. |
| **Eski veri** | Veri soluk gösterilir. Üstte "Son güncelleme: {saat}" ve "güncelleniyor…" ya da "Yenilenemedi: {neden}" yazar. | Son başarılı sonuç gösteriliyor. Yenileme sürüyor ya da başarısız oldu. | "güncelleniyor…" yazıyorsa bekleyin. "Yenilenemedi" yazıyorsa nedene bakın. |

## Bağlantı ve neden

"Okunamadı" ve "Yenilenemedi" yazıları, okunamayan bağlantıyı ve nedeni adıyla verir.

| Bağlantı | Ne okunuyordu |
|---|---|
| **Easy2Patch veritabanı** | Panel hesapları, envanter kopyaları, CVE kayıtları, skor anlık görüntüleri |
| **SCCM** / **WSUS** / **Intune** | Kanalın kendi kaynağından canlı okunan bilgiler |
| **Easy2Patch sunucusu** | Tarayıcı sunucuya hiç ulaşamadı: ağ bağlantısı kopmuş ya da uygulama havuzu yeniden başlıyor |

| Neden | Anlamı | Ne yapılır |
|---|---|---|
| yanıt vermiyor (aşırı yük) | Sunucuya ulaşılıyor ama zamanında yanıt gelmiyor. Bağlantı ya da komut zaman aşımına uğradı. | SQL Server'ın CPU, bellek ve disk yüküne bakın. Yükseltmeden hemen sonra ilk hesaplamalar uzun sürebilir. [Yavaşlık](yavaslik.md) |
| ulaşılamıyor | Sunucu bulunamadı ya da ağ bağlantısı yok. | SQL Server hizmetini ve ağ bağlantısını kontrol edin. [Veritabanı yanıt vermiyor](veritabani-yanit-vermiyor.md) |
| oturum açma reddedildi | Sunucu oturum açmayı ya da veritabanını açmayı reddetti. | Uygulama havuzu hesabının SQL oturum iznini kontrol edin. |
| oturum ya da yetki reddedildi | Oturum süresi doldu ya da rolünüzün bu veriye izni yok. | Yeniden giriş yapın. Sorun sürüyorsa rol izinlerini kontrol edin. |
| beklenmeyen hata | Başka bir hata oluştu. Sunucunun kendi iletisi gösterilir. | **Kayıtlar › Hatalar** sekmesinde aynı saatteki kayda bakın (pano olayları 4460, 6460). |

Easy2Patch veritabanına hiç bağlanılamıyorsa, kartlar tek tek uyarı göstermez. Bunun yerine tüm arayüzü kaplayan **veritabanı yanıt vermiyor** durum ekranı açılır (HTTP 503 `db_unavailable`).

## Panel: "3. parti yama uyumu" kartı

Bu kartın hesabı ağırdır (tüm kurulum envanteri okunur). Hesap şu durumlarda yeniden yapılır:

- yeni bir sürüm kurulduğunda,
- envanter işi bittiğinde,
- katalog eşlemeleri değiştiğinde.

Yeniden hesap yük altında envanteri okuyamazsa kart son başarılı hesabı gösterir. Kart soluklaşır ve üstünde son hesabın saati yazar. "Kurulum bulunamadı" yazmaz. En geç bir dakika sonra hesap yeniden denenir. Daha önce hiç başarılı hesap yapılmadıysa kart "okunamadı" durumunu gösterir.

Envanteri okunamayan hesap ne panelin kalıcı önbelleğine ne de açık kapatma geçmişine yazılır. Bu sayede "Açık kapatma" grafiğinde sahte bir "0 açık / hepsi kapandı" noktası oluşmaz. Ortam skorunun "Yama uyumu ve açık riski" bileşeni de böyle bir hesapla 0'a düşmez. Worker işinin özetinde bu durumda `güncellik.sccm: HATA …` ya da `RiskSnapshot: HATA …` satırı görünür.

## Bekleyen işler sayıları

"Başarısız yayın" ve "kapsamda dağıtılmamış" sayıları her lisanslı kanalın ürün listesinden sayılır. Bir kanalın listesi okunamazsa sayılar **—** olarak gösterilir. Altında hangi kanal listesinin okunamadığı yazar. Son yayın kaydı okunamazsa "Henüz yayın yapılmadı" yerine "Veri okunamadı" yazar.

## Ortam skoru

Skor anlık görüntüsü okunamazsa son hesaplanan skor soluk gösterilir ve hesaplandığı saat yazar. Ekran açıldığında hiç skor okunamamışsa kartta "Easy2Patch veritabanı okunamadı: {neden}" yazar. Skorun kendisi bir sonraki zamanlanmış hesapta yenilenir.
