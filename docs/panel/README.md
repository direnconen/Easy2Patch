# Panel

[English](../../docs-en/panel/README.md)

**Panel**, Easy2Patch'e giriş yaptığınızda açılan özet sayfasıdır. Dört kart ortamınızdaki üçüncü parti yazılımların yama uyumunu, güvenlik durumunu, envanteri ve açıkların ne kadar hızlı kapatıldığını gösterir.

![Panel](../.gitbook/assets/panel.png)

| Kart | Sorusu | Sayfa |
|---|---|---|
| **3. parti yama uyumu** | Envanterdeki üçüncü parti kurulumların ne kadarı kataloğun son sürümünde? | [3. parti yama uyumu](ucuncu-parti-guncellik.md) |
| **Güvenlik durumu** | Katalog ürünlerine bağlı kaç kritik ve aktif sömürülen açık var? | [Güvenlik durumu](guvenlik-durumu.md) |
| **Envanter durumu** | Kaç cihaz güncelleme taraması raporluyor, kaçı raporlamıyor? | [Envanter durumu](envanter-durumu.md) |
| **Açık kapatma** | Bilinen açığı olan eski kurulumlar azalıyor mu; bekleyen iş var mı? | [Açık kapatma](acik-kapatma.md) |

Bu kartların üstündeki **Ortam skoru** kartları ortamınızı 0–100 arası bir puan ve A–E harf notuyla özetler (Free lisansta görünmez); ayrıntı için [Ortam skoru](ortam-skoru.md).

## Genel kurallar

* Kartlardaki her sayının yanındaki **?** simgesi o sayının nasıl hesaplandığını açıklar.
* Sayılar envanter ve katalog verisinden hesaplanır. Envanter ve ürün istatistikleri Easy2Patch servisi tarafından varsayılan olarak **üç saatte bir** yenilenir; bu yüzden yeni bir yayının etkisi panelde birkaç saat içinde görünür.
* Kartlarda gördüğünüz veriler lisansınıza göre sınırlıdır: lisansınızın kapsamadığı kaynakların (ör. Advanced lisansta Intune) verisi gösterilmez.
* Bir kartın verisi yüklenemezse kartta "Veriler yüklenemedi" ve **Yeniden dene** düğmesi görünür; gösterilecek veri yoksa "Gösterilecek veri yok" yazar. Yeni kurulumda envanter ilk kez toplanana kadar kartların boş görünmesi normaldir.
* Kartlardaki bağlantılar (ör. **CVE listesine git**, **Yazılım yönetimine git**, **Envanter raporlarına git**) yalnız rolünüzün erişebildiği sayfalar için görünür.
