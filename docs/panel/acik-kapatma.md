# Açık kapatma

[English](../../docs-en/panel/acik-kapatma.md)

Bu kart, bilinen açığı olan eski sürüm kurulumlarının sayısını ve seçilen dönemde ne kadarının kapatıldığını gösterir. Kartın sağ üstündeki **Dönem** seçicisiyle **30 gün**, **90 gün** (varsayılan), **180 gün** veya **1 yıl** seçebilirsiniz.

## Göstergeler

| Gösterge | Anlamı |
|---|---|
| **Açık kurulum** | Bilinen CVE'si olan ürünlerin eski sürümlü kurulumları (cihaz × ürün). Güncelleme yapıldıkça azalır. |
| **kritik (CVSS ≥ 9)** | Açık kurulumlardan, ürününün en yüksek CVSS skoru 9 ve üzeri olanlar. |
| **cihaz** | En az bir açık kurulumu olan cihaz sayısı. |
| **Kapatıldı** | Seçilen dönemde kapanan kurulumlar: bir önceki ölçümde açık olup artık açık olmayan (güncellenen ya da kaldırılan) kurulumlar. |

Altındaki grafik açık kurulum sayısının zaman içindeki değişimini gösterir. Ölçümler envanter her yenilendiğinde alınır; geçmiş ilk kurulumdan itibaren birikir. Grafiğin altında "Trend bugünden itibaren oluşuyor" ya da "Trend <tarih> tarihinden itibaren" yazar.

## Bekleyen işler

Kartın alt bölümü dikkat isteyen işleri listeler:

| Satır | Anlamı | Ok düğmesi |
|---|---|---|
| **başarısız yayın** | Son yayın denemesi başarısız olan ürünler. | **Uygulamalar (SCCM)** listesini **Başarısız** durumuna süzülmüş açar. |
| **kapsamda ama dağıtılmamış** | Yayın planında olup henüz dağıtılmayan ürünler. | **Uygulamalar (SCCM)** listesini **Zamanlanmış** ürünlere süzülmüş açar. |
| **Son yayın** | En son yapılan yayının zamanı, ürünü ve o sırada kullanılan katalog sürümü; hiç yayın yoksa "Henüz yayın yapılmadı". | **Kayıtlar › Yayın** sekmesini açar. |

Bilinen CVE'si olan eski sürüm kurulumu yoksa kartta "Bilinen CVE'si olan eski sürüm kurulumu yok" yazar.
