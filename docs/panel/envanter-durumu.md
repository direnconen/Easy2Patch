# Envanter durumu

[English](../../docs-en/panel/envanter-durumu.md)

Bu kart, son 7 günde rapor veren ve vermeyen cihazları işletim sistemine göre gösterir. Raporlamayan cihazların yama uyumu bilgisi eskimiş olabilir; bu cihazlar diğer kartlardaki oranları da etkiler.

| Gösterge | Anlamı |
|---|---|
| **Cihaz** | Envanterdeki cihaz sayısı (istemci ve sunucu); grafikteki çubukların toplamına eşittir. |
| **Raporlayan** | Son 7 günde rapor veren cihazlar ve tüm cihazlara oranı (kaynağa göre anlamı aşağıdaki tabloda). |
| **7+ gündür raporlamayan** | 7 günden uzun süredir rapor vermeyen cihazlar. **Raporlayan** + **7+ gündür raporlamayan** = **Cihaz**. |
| **İstemci** / **Sunucu** | İstemci ve sunucu işletim sistemli cihaz sayıları; her cihaz yalnız birinde sayılır (toplamları **Cihaz**'a eşittir). |
| **İşletim sistemine göre** | Cihazların işletim sistemine göre dağılımı; her işletim sistemi tek çubuktur (birden çok kaynaktan gelse de). Çubuklar raporlayan ve raporlamayan cihazları ayrı gösterir; çubuğun üzerine gelince kaynak dağılımı görünür (ör. "SCCM 16 · Intune 2", her kaynağın raporlayan / raporlamayan sayısıyla). |

## Kaynağa göre tanımlar

| Kaynak | Cihaz | Raporlayan (son 7 gün) | İstemci / sunucu ayrımı |
|---|---|---|---|
| **SCCM** | "All Systems" koleksiyonundaki Windows bilgisayarları | Son güncelleme taraması 7 gün içinde (ve kayıt eskimiş değil) | İşletim sistemi adından (Workstation / Server) |
| **WSUS** | WSUS'a kayıtlı bilgisayarlar (SCCM bağlıysa WSUS satırları gösterilmez, aynı cihazlar iki kez sayılmasın) | Son durum raporu 7 gün içinde | İşletim sistemi açıklamasından |
| **Intune** | Intune'daki Windows cihazları | Intune ile son eşitleme 7 gün içinde (uyumluluk durumu bu sayıyı belirlemez) | Intune işletim sistemi adı sunucu ise sunucu, değilse istemci |

Windows sürümleri tüm kaynaklarda aynı yapı numarası eşikleriyle adlandırılır: **Windows 11** yapı 22000 ve üstü, **Windows 10** 10240–21999; **Windows Server 2016** 17763 altı, **2019** 17763–20347, **2022** 20348–26099, **2025** 26100 ve üstü.

Kaynaklar birbirinden bağımsız sayılır: aynı cihaz hem SCCM hem Intune'da yönetiliyorsa iki kaynağın sayısına da girer. Lisans ekranındaki **Lisans kullanımı** sayısı bu karttan farklı olabilir; lisans yalnız etkin cihazları, kaynaklar arasında aynı cihazı bir kez sayarak hesaplar ([Lisansı etkinleştirme](../lisans/etkinlestirme.md)).

Kart verisi **Envanter anlık görüntüsü** göreviyle (varsayılan 3 saatte bir) yenilenir; Intune satırları ayrıca Intune rapor eşitlemesinden sonra yenilenir. Beklemeden yenilemek için **Kayıtlar › Görevler**'de **Envanter anlık görüntüsü** görevini **Şimdi çalıştır** ile başlatın ([Görevler](../kayitlar/gorevler.md)).

Bu kartın sayıları, **Yazılım Yönetimi** listelerindeki **Kurulu (son sürüm)**, **Gerekli** ve **Eski sürüm yüklü** sütunlarıyla karıştırılmamalıdır: kart cihazları işletim sistemine ve rapor verme durumuna göre sayar; ürün sütunları ise bir ürünün kaç bilgisayarda hangi durumda olduğunu SCCM, WSUS ve Intune birlikte okuyarak ve aynı bilgisayarı bir kez sayarak hesaplar. Bu ürün sayıları **Cihaz kapsamı** göreviyle 3 saatte bir yenilenir ([Liste ve filtreler](../yazilim-yonetimi/liste-ve-filtreler.md#cihaz-kapsamı-sütunları)).

**Envanter raporlarına git** bağlantısı rapor kataloğunu açar (rapor görüntüleme yetkiniz varsa). Raporlamayan cihazları ayrıntılı incelemek için "Software Update Tarama Durumu" (SCCM) veya "İletişim Kurmayan / Rapor Göndermeyen Bilgisayarlar" (WSUS) raporlarını kullanabilirsiniz ([Rapor kataloğu](../raporlar/rapor-katalogu.md)).

> [!NOTE]
> Envanterde cihaz yoksa kartta "Envanterde cihaz bulunamadı" yazar. SCCM veya WSUS veritabanı bağlantısının doğru tanımlandığını ve Easy2Patch servisinin çalıştığını kontrol edin ([Veritabanı bağlantısı](../ayarlar/baglanti-ayarlari/veritabani.md)).
