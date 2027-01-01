# Bakım penceresi ve kurulum zamanı

[English](../../docs-en/yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md)

Bu sayfa, bir uygulamanın ya da güncellemenin cihaza **ne zaman** kurulduğunu belirleyen pencereleri anlatır: SCCM'in **bakım penceresi** ile Easy2Patch'in **halka açma** ve **kurulum** pencereleri. Bu pencereler farklı işler yapar ve birlikte çalışır.

> [!NOTE]
> Kanal sayfasındaki **Bakım** düğmesi bir zaman penceresi değildir; hedef sistemdeki Easy2Patch nesnelerini temizlemek içindir: [Hedefteki nesneler (Bakım)](hedefteki-nesneler.md).

## Kısaca

| Pencere | Kimin | Neyi belirler | Nerede ayarlanır |
|---|---|---|---|
| **SCCM bakım penceresi** | SCCM | Cihazın zorunlu kurulumu ve yeniden başlatmayı **hangi saatlerde yapabileceğini**. **Tüm dağıtımlar** türündeki pencere, koleksiyona giden bütün uygulamalar için geçerlidir. | SCCM konsolu › koleksiyonun özellikleri › **Maintenance Windows** |
| **Halka açma penceresi** | Easy2Patch | Easy2Patch'in bir sonraki halkayı **hangi saatlerde başlatabileceğini** (dağıtımı oluşturabileceğini). | Halka seti |
| **Kurulum penceresi** | Easy2Patch | Halkadaki zorunlu kurulumun **son tarihinin hangi saate konacağını**. Yalnız o halka ya da ürün için. | Halka; ürüne özel ayar |

Easy2Patch pencerelerinin varsayılanı **Her zaman**'dır. İhtiyacınız yoksa bunlara dokunmanız gerekmez; o durumda kurulum zamanını yalnız SCCM bakım penceresi belirler.

## Neden Easy2Patch'in kendi pencereleri var?

SCCM bakım penceresi bir **cihaz koleksiyonu** için tanımlanır. **Tüm dağıtımlar** türündeki pencere, o koleksiyona giden bütün uygulamalara, güncellemelere ve görev dizilerine aynı saatleri uygular. Bu yüzden SCCM'de şu iki şeyi söyleyemezsiniz:

* "**Yalnız bu yazılım** öğle arasında kurulsun" (pencere koleksiyondaki her şeyi etkiler).
* "**Yeni halkayı** hafta sonu ya da tatilde başlatma" (SCCM'in halka kavramı yoktur).

Intune'da ise uygulamalar için bakım penceresi hiç yoktur.

Bu iki ihtiyaç için Easy2Patch'in iki ayrı penceresi vardır:

* **Halka açma penceresi:** Easy2Patch yeni halkayı ne zaman başlatabilir (dağıtımı ne zaman oluşturur).
* **Kurulum penceresi:** zorunlu kurulumun son tarihi hangi saate konur.

Bu pencereler SCCM'deki bakım pencerelerinize **dokunmaz**; üçü birlikte çalışır. Easy2Patch'in pencereleri:

* **Yalnız o ürünü etkiler.** Windows güncellemeleriniz ve görev dizileriniz değişmez.
* **SCCM'de de Intune'da da aynı şekilde çalışır.**
* **Tatil ve kapanış günlerini** (hariç tarihler) bilir.
* SCCM yöneticisinden koleksiyonun bakım penceresini değiştirmesini istemenizi gerektirmez.

**Benzetme:** SCCM bakım penceresi binanın açılış saatleridir. Easy2Patch kurulum penceresi, bu iş için bina içinde aldığınız randevudur. Randevunun bina açıkken olması gerekir; Easy2Patch halka seti önizlemesinde bunu denetler.

> [!NOTE]
> Bir cihaz birden çok koleksiyondaysa SCCM o koleksiyonların pencerelerini birleştirir: çakışan pencereler tek pencere, çakışmayanlar ayrı pencereler olur. Cihazın penceresi, üyesi olduğu bütün koleksiyonlardan gelir.

## Hangi durumda neyi kullanmalıyım?

| İsteğiniz | Kullanın |
|---|---|
| Sunuculara hiçbir şey mesai içinde kurulmasın, sunucular mesai içinde yeniden başlamasın | SCCM bakım penceresi (SCCM'de, koleksiyona) |
| Yalnız bu uygulamanın zorunlu kurulumu öğle arasında ya da gece olsun | Easy2Patch **kurulum penceresi** |
| Yeni halka cuma akşamı, hafta sonu ya da tatilde başlamasın | Easy2Patch **halka açma penceresi** ve hariç tarihler |
| Intune'da kurulum saatini belirlemek | Easy2Patch **kurulum penceresi** (Intune'da başka yolu yok) |
| Bakım penceresi olan koleksiyonda acil bir yama hemen kurulsun | Halkanın **Dağıtım ayarları**nda **Bakım penceresi dışında kur** (gerekirse **Bakım penceresi dışında yeniden başlat**) |
| Özel bir isteğim yok | Hiçbir şeye dokunmayın; Easy2Patch pencereleri **Her zaman** kalır |

## Kim, ne zaman etkilenir?

Bir ürün SCCM'e yayınlanıp dağıtıldığında adımlar şunlardır:

| Adım | Kim yapar | Bakım penceresini bekler mi? |
|---|---|---|
| Uygulamanın oluşturulması, içeriğin dağıtım noktalarına gönderilmesi | Easy2Patch ve SCCM sunucusu | Hayır |
| Dağıtımın oluşturulması | Easy2Patch | Hayır. Halkalı üründe yalnız **halka açma penceresi** açıkken. |
| Cihazın dağıtımı öğrenmesi | SCCM istemcisi (ilke yoklaması; varsayılan saatte bir) | Hayır |
| Kurulum dosyalarının cihaza indirilmesi | SCCM istemcisi | Hayır; pencere dışında da iner |
| **Zorunlu kurulum** (son tarih geldiğinde) | SCCM istemcisi | **Evet**; pencere açılana kadar bekler |
| **Kullanılabilir kurulum** (kullanıcı Software Center'dan başlatır) | Kullanıcı | Hayır; hemen başlar |
| Yeniden başlatma | SCCM istemcisi | **Evet**; **Bakım penceresi dışında yeniden başlat** açık değilse pencereyi bekler |
| Sonucun Easy2Patch'e gelmesi | SCCM → Easy2Patch | Hayır. Pencere bekleyen cihaz **Sürüyor › Bakım penceresi bekleniyor** görünür. |

Kısacası Easy2Patch'in sunucudaki işleri bakım penceresinden bağımsızdır; bakım penceresi yalnız **cihazda** kurulumun ve yeniden başlatmanın zamanını belirler.

Kullanıcı Software Center'da kendi çalışma saatlerini tanımlamış olsa da zorunlu kurulumun son tarihi geldiğinde kurulum yapılır (bakım penceresi kuralları yine geçerlidir).

## Easy2Patch SCCM bakım penceresiyle ne yapar?

* **Okur, yazmaz.** Bakım penceresi oluşturmaz, değiştirmez, silmez.
* Halka setinin **Kontroller** panelinde her SCCM koleksiyonu için not gösterir (aşağıda).
* SCCM dağıtımına iki ayarı yazar: **Bakım penceresi dışında kur** ve **Bakım penceresi dışında yeniden başlat**.
  * Halkalı üründe değerler halkanın **Dağıtım ayarları**ndan gelir; varsayılan ikisi de kapalıdır.
  * Halkasız gönderimde (zamanlanmış plan, **Şimdi yayınla**, CVE tabanlı otomatik yayın) ikisi de **kapalıdır**; dağıtım koleksiyonun bakım penceresine uyar.
* [Dağıtım durumu](dagitim-durumu.md) sayfasında pencere bekleyen cihazları **Sürüyor › Bakım penceresi bekleniyor** olarak gösterir.
* **Bakım Pencereleri** raporu ([Rapor kataloğu](../raporlar/rapor-katalogu.md), Operasyon grubu) koleksiyonların pencerelerini ve hangi cihazların bir pencere kapsamında olduğunu gösterir. [Ortam skoru](../panel/ortam-skoru.md) sunucularda pencere kapsamasını ölçer.

### Kontroller panelindeki notlar

| Not | Anlamı ve yapılacak |
|---|---|
| Bakım penceresi yok | Bu koleksiyonda tanımlı pencere yok. |
| Yalnız yazılım güncellemesi ve görev dizisi pencereleri var | Bu türdeki pencereler uygulama kurulumunu kısıtlamaz. |
| N bakım penceresi, haftada X saat | Pencerelerin özeti: şu an açık mı, sonraki açılış ne zaman. |
| En az bekleme pencereyi kapsamıyor | Halkanın **en az bekleme** süresi, iki pencere arasındaki en uzun kapalı süreden kısa. Halka, cihazlar kurulum fırsatı bulmadan değerlendirilebilir; beklemeyi uzatın. |
| Kurulum penceresinin bazı açılışları bakım penceresi dışında | Son tarih o saatlere düştüğünde kurulum, bakım penceresi açılınca yapılır. |
| Kurulum penceresi bakım penceresiyle hiç örtüşmüyor | Kurulum son tarihte yapılmaz; cihazın sonraki bakım penceresinde yapılır. İki pencereyi örtüştürün ya da **Bakım penceresi dışında kur**'u açın. |
| "Bakım penceresi dışında kur" açık | Bakım penceresi bu halkada kurulumu kısıtlamaz. |

**Notların sınırları:**

* Yalnız halkanın hedef koleksiyonunda **tanımlı** pencereler okunur. SCCM, cihazın üye olduğu **bütün** koleksiyonların pencerelerini birleştirir. Cihazlar pencereyi başka bir koleksiyondan alıyorsa (ör. "Sunucular – bakım penceresi" koleksiyonu) not bunu göstermez. Cihaz bazında kapsama için **Bakım Pencereleri** raporunu kullanın.
* Cihazın yerel saatine göre tanımlanmış pencereler Easy2Patch sunucusunun saat dilimiyle değerlendirilir.
* Pencere süresi, uygulamanın **en uzun çalışma süresiyle** karşılaştırılmaz ([Kurulum neden başlamıyor?](#kurulum-neden-başlamıyor)).

## Easy2Patch pencereleri nasıl çalışır?

* Pencereler **Halka setleri** sekmesindeki **Pencereler** düğmesinden yönetilir: her gün için birden çok saat aralığı, hariç tarihler, saat esası ve haftalık önizleme. Ayrıntı: [Halkalı yayın › Pencereler](../ayarlar/dagitim-ayarlari/halkali-yayin.md#pencereler).
* **Halka açma penceresi** dışındaysa Easy2Patch yeni halkayı açmaz; pencere açılınca sonraki turda açar.
* **Kurulum penceresi** yalnız **Zorunlu** amaçta kullanılır. Son tarih "halka açılışı + ofset" olarak hesaplanır; bu an pencere dışındaysa pencerenin ilk açılışına ertelenir, hiçbir zaman öne alınmaz. Pencere hiç açılmıyorsa son tarih ertelenmeden "halka açılışı + ofset" olarak kalır.
* Kurulum penceresi **son tarihi yerleştirir, kurulumu saate kilitlemez.** Son tarihte kapalı olan cihaz, açılıp dağıtım ilkesini aldığında kurulumu başlatır. Kurulumu kesin olarak saatlere bağlayan tek şey SCCM bakım penceresidir.

## Kurulum neden başlamıyor?

Dağıtım durumunda cihaz uzun süre **Sürüyor › Bakım penceresi bekleniyor** görünüyorsa:

1. **Cihazın bütün pencerelerine bakın.** Pencere, halkanın hedefi dışındaki bir koleksiyondan gelebilir. **Bakım Pencereleri** raporunu ya da SCCM'de cihazın koleksiyonlarını kontrol edin.
2. **Pencere, uygulamanın en uzun çalışma süresinden uzun mu?** SCCM bir kurulumu ancak dağıtım türünün **en uzun çalışma süresi** (Maximum allowed run time) pencerede kalan süreye sığıyorsa başlatır. Örneğin 60 dakikalık bir pencere, en uzun çalışma süresi 120 dakika olan bir kurulumu hiç başlatmaz. Pencereyi uzatın ya da ürünün en uzun çalışma süresini kısaltın: ürünün özel ayarlarında **Kurulum › SCCM › En fazla çalışma süresi (dk)** ([Özel ayarlar](ozel-ayarlar.md#kurulum-sekmesi)). Süre, kurulumun gerçekte bitmesi için yeterli kalmalıdır; aşan kurulum başarısız sayılır. Dağıtım türüne yazılan süreyi SCCM konsolunda dağıtım türünün **User Experience** sekmesinde görebilirsiniz.
3. **Yeniden başlatma bekliyor olabilir.** **Bakım penceresi dışında yeniden başlat** kapalıyken gerekli yeniden başlatma pencereyi bekler.
4. **Acil durumda** halkanın dağıtım ayarında **Bakım penceresi dışında kur**'u açın.

SCCM pencere sorununu bazen hata koduyla bildirir (ör. **0x87D00667**: kurulum için şu an ya da ileride uygun bakım penceresi yok). Hata durumuna düşen cihazlar dağıtım durumunda **Hatalı** görünür ve halkanın hata oranına girer; hâlâ pencere bekleyenler **Sürüyor** altında kalır. Çözüm yukarıdaki adımlardır.

## Intune ve WSUS

* **Intune:** uygulamalar için bakım penceresi yoktur. Kurulum zamanını Easy2Patch'in kurulum penceresi (son tarih) ve halkanın yeniden başlatma ayarları belirler.
* **WSUS:** güncellemenin cihaza ne zaman kurulacağını istemcinin Windows Update ilkesi (Grup İlkesi: otomatik güncelleştirme zamanlaması, etkin saatler) belirler; Easy2Patch bunu değiştirmez. Easy2Patch'in WSUS'a yayınladığı güncellemeleri SCCM'in yazılım güncelleme noktası eşitleyip siz SCCM'den dağıtıyorsanız, bu dağıtım Easy2Patch'in dışındadır ve SCCM'in bakım penceresi kuralları geçerlidir (cihazda **Yazılım güncellemeleri** türünde pencere varsa güncellemeler o pencerede kurulur).

## İlgili sayfalar

* [Halkalı dağıtım](halkalar.md)
* [Halkalı yayın ayarları](../ayarlar/dagitim-ayarlari/halkali-yayin.md)
* [Uygulama dağıtımı (SCCM)](../ayarlar/dagitim-ayarlari/uygulama.md)
* [Dağıtım durumu](dagitim-durumu.md)

Destek için support@easy2patch.com adresine yazabilir, belgelere docs.easy2patch.com adresinden ulaşabilirsiniz.
