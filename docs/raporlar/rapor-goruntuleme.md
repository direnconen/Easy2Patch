# Rapor görüntüleme

[English](../../docs-en/raporlar/rapor-goruntuleme.md)

Bir raporu açtığınızda üstte raporun adı, kaynağı ve araç düğmeleri, altında filtre çubuğu ve raporun bölümleri (göstergeler, grafikler, tablolar) yer alır.

![Bir raporun açıklaması ve filtreleri](../.gitbook/assets/rapor-goruntuleme.png)

## Rapor başlığı

| Öğe | Açıklama |
|---|---|
| **Veri: … itibarıyla** | Gösterilen sonucun hesaplandığı zaman. Kaynak veride (SCCM / WSUS veritabanı) o andan sonra değişiklik yoksa sonuç günceldir; ipucunda kaynağın en son ne zaman denetlendiği yazar. |
| **Kaynakta son değişiklik …** | Raporun okuduğu kaynak verinin en son değiştiği (ya da değişikliğin fark edildiği) zaman. Değişiklik zamanı bilinemiyorsa gösterilmez. |
| **Intune verisi: …** | Yalnız Intune raporlarında: raporun okuduğu anlık görüntünün zamanı (Intune verisi eşitleme işiyle yenilenir, rapor çalıştırmakla değil). İzniniz varsa yanındaki **Şimdi eşitle** eşitlemeyi hemen başlatır; sürerken **Eşitleniyor** yazar. Eşitleme kapalıysa "Rapor verisi eşitlemesi kapalı" yazar ve ayar bölümüne bağlantı verir. |
| **Güncelleniyor** | Kaynak veri değişti: önceki sonuç hemen gösterilir, yeni sonuç arka planda hesaplanır ve hazır olunca kendiliğinden yerine geçer. Bu sırada gösterilen sonuç güncel sayılmaz. |
| **Veri zamanı: …** | Raporun bazı kaynaklarında değişiklik denetlenemiyor (ör. veritabanı boyut bilgileri); sonuç önbellek süresi içinde gösterilir ([Sonuçlar ne kadar güncel?](#sonuçlar-ne-kadar-güncel)). |
| **Rapor açıklaması** | Raporun neyi gösterdiği, veri kaynağı ve hesaplama notları; açılıp kapanabilir. |
| Yenile simgesi | "Sonucu önbelleği kullanmadan veritabanından yeniden al". Rapor kaynak veride değişiklik olup olmadığına bakmadan yeniden hesaplanır. |
| **Yazdır / PDF** | Raporu yazdırılabilir görünümde açar ([Dışa aktarma ve yazdırma](disa-aktarma.md)). |
| **Dışa aktar** | PDF, Excel, CSV ve sunucunun desteklediği diğer biçimler. |
| **Zamanla** | Raporu geçerli filtrelerle zamanlanmış rapor olarak kaydeder ([Zamanlanmış raporlar](zamanlanmis-raporlar.md)). Zamanlama yetkisi gerekir. |

Raporu görüntüleme yetkiniz olup çalıştırma yetkiniz yoksa "Bu raporu çalıştırma yetkiniz yok; rapor tanımı görüntülenebilir, veri getirilemez." yazar.

## Filtreler

Filtre çubuğu raporun parametrelerini bölümler hâlinde gösterir (ör. **Tarih**, **Filtreler**, **Risk**, **Cihaz kapsamı**).

* **Tarih aralığı:** Takvimden aralık veya **Tam gün** seçilir. **Hazır aralıklar**: **Bugün**, **Son 7 gün**, **Son 30 gün**, **Son 90 gün**, **Bu ay**, **Geçen ay**, **Geçen çeyrek** (önceki tam takvim çeyreği), **Bu yıl**, **Son 12 ay**.
* **Liste filtreleri:** Birden çok değer seçilebilir; boşken **Tümü (çoklu seçim)** anlamına gelir. Uzun listelerde yazmaya başlayarak arayın.
* **Metin filtreleri:** Yanındaki **eşleşme seçici** her zaman görünür; **İçerir**, **İle başlar**, **İle biter** veya **Eşittir** seçilir. Aynı seçici bilgisayar, kullanıcı gibi metinle aranan tüm filtrelerde ortaktır. **İçermez** seçeneği rapor filtre çubuğunda yoktur; tablo sütun süzgeçlerinde vardır (aşağıda).
* **Daha fazla filtre:** Her raporda yalnız temel filtreler (tarih, collection veya grup, bilgisayar, kullanıcı, durum) görünür; kalanlar **Daha fazla filtre** altındadır.

Değişiklikler hemen uygulanmaz; çubukta "N değişiklik uygulanmadı" yazar. **Uygula** raporu yeni filtrelerle yeniden çalıştırır, **Sıfırla** raporun varsayılan değerlerine döner. **Filtreleri daralt** / **Filtreleri genişlet** çubuğu küçültür veya büyütür.

### Kayıtlı filtreler ve bağlantı paylaşma

* **Kayıtlı filtreler › Mevcut filtreleri kaydet…** uygulanmış filtreleri bir adla saklar (ör. "Sunucular – son 30 gün"); sonra aynı menüden tek tıkla açarsınız. Kayıtlı filtreler bu tarayıcıda saklanır.
* **Bu filtrelerle bağlantıyı kopyala** raporun adresini filtreleriyle birlikte panoya kopyalar; bağlantıyı açan kişi (yetkisi varsa) raporu aynı filtrelerle görür.

## Göstergeler, grafikler ve tablolar

### Göstergeler

Raporun üstündeki gösterge kutuları (ör. uyumluluk yüzdesi, eksiği olan makine sayısı) çoğunlukla tıklanabilir: tıklamak ilgili satırların listesini ya da ayrıntı raporunu açar. Kutunun ipucu nereye gidileceğini söyler (ör. "Makine listesine git").

Başlıklarda ve kutu adlarında "(tıkla: …)" gibi ekler yoktur; tıklayınca ne olacağı ve sayının nasıl hesaplandığı **?** ipucunda yazar. Gösterge kutuları, grafikler ve tablonun görünen sütunlarının hepsinin **?** ipucu vardır; tablo sütunlarında ipucu sütun başlığının yanındadır ve dil değişince çevrilir.

### Grafikler

* Bir grafik dilimine veya çubuğuna tıklamak, ipucunda yazdığı gibi ya **sayfadaki tüm görselleri o değere göre filtreler** ya da ilgili ayrıntı raporunu açar. Grafikten uygulanan filtre, filtre çubuğunda **Grafikten uygulanan filtre** etiketiyle görünür; etiketin çarpısı filtreyi kaldırır.
* Bazı sayılara tıkladığınızda iki seçenek sunulur: **Sayfayı filtrele** veya **Detaya git**.
* **İlk N seçici:** Çok kategorili grafiklerde **10**, **20**, **50** veya **Tümü** seçilir. 15'ten fazla kategorisi olan çubuk grafik kendi değerine göre sıralanır: yüzde grafiklerinde en kötü uç (örneğin en düşük uyum), sayı grafiklerinde en büyük değer üstte; değeri 0 olan kategoriler gösterilmez ve sayısı grafiğin altında yazar. Az kategorili grafiklerde, yaş dilimi, önem veya ay gibi doğal sıralar korunur. **PDF** ve **zamanlanmış rapor** çıktılarında grafikler varsayılan olarak **ilk 10** kategoriyi gösterir.
* **Collection veya bilgisayar grubuna göre dağılım:** Raporu belirli collection'lar ya da gruplarla süzdüğünüzde bu kırılım yalnız seçtiğiniz öğeleri (ve seçimi sınırlayan collection zincirini) gösterir; yalnız seçtiğiniz öğe kalıyorsa bölüm hiç gösterilmez. Süzgeç yoksa kırılım her zamanki gibi listelenir. Ekran, belge ve e-posta aynı kuralı uygular; sürüm güncellemesinden önce oluşturulmuş zamanlamalar eski listeyle çalışmayı sürdürür.
* Grafiğin köşesindeki düğmelerle **Grafik görünümü** ile **Tablo görünümü** arasında geçebilir ve grafiği **PNG indir** ile kaydedebilirsiniz.

### Tablolar

| Araç | Açıklama |
|---|---|
| **Tabloda ara…** | Tablonun tüm sütunlarında arar. |
| **Kolon filtreleri** | Sütun başına süzgeç. Metin sütunlarında sütun süzgecinin yanındaki seçiciden **İçerir**, **İçermez**, **İle başlar**, **İle biter** veya **Eşittir** seçilir. Sayısal sütunlarda `5`, `>5`, `>=5`, `<5`, `!=0`, `1..10` biçimleri kullanılabilir. |
| **Kolonlar** | Görünür sütunları seçer. |
| **CSV indir (N satır)** | Tablonun o anki (süzülmüş) satırlarını CSV olarak indirir. |
| Satır detayı | Bazı tablolarda satırın altında ayrıntı açılır ("Detayı bu satırın altında göster"), örneğin bir bilgisayarın eksik güncellemeleri. |
| Satır bağlantısı | Satırdaki bağlantılı hücreler ilgili ayrıntı raporunu açar. |

Çok büyük sonuçlarda "İlk N satır gösteriliyor — sonucu daraltmak için filtreleri kullanın." uyarısı çıkar.

Satırı çok olan tablolar önce ilk 100 satırla gelir; göstergeler ve grafikler beklemeden çizilir. Tablonun satır sayısı yine tüm sonucu gösterir (ipucu: "İlk N satır yüklendi; …"). Sıralama, arama, kolon filtresi, CSV indirme ya da yüklenmemiş bir sayfaya geçiş kalan satırları sunucudaki aynı sonuçtan yükler ("Kalan satırlar yükleniyor…"); rapor yeniden çalışmaz, satırlar ekrandakilerle aynıdır. Yazdırma, dışa aktarma ve zamanlanmış raporlar her zaman tüm satırları kullanır.

### Sade rapor düzeni

Raporlar önce özeti gösterecek biçimde düzenlenmiştir: üstte birkaç gösterge kutusu (genellikle 3–6), bir veya iki grafik ve görünen sütunları sınırlı bir tablo (genellikle en çok 12 sütun). Diğer sütunlar **Kolonlar** menüsünden açılır; ayrıntı için satır ayrıntısı ve bağlantılı raporlar kullanılır. Çok sekmeli büyük envanter ve altyapı sayfaları da özet bir rapora ve bağlantılı ayrıntı raporlarına ayrılmıştır ([Rapor kataloğu](rapor-katalogu.md#özet-raporlar-ve-bağlantılı-ayrıntı-raporları)). Raporların kimliği ve zamanlamalar değişmediği için mevcut zamanlamalar çalışmayı sürdürür.

## Sonuçlar ne kadar güncel?

Raporlar müşterinin SCCM ve WSUS veritabanlarını okur ve büyük ortamlarda bir rapor onlarca saniye sürebilir. Easy2Patch bu yüzden sonuçları saklar, ama **kaynak veri değişmediyse anında, değiştiyse taze** gösterir:

1. Rapor açılırken her veri kümesinin okuduğu kaynak nesneler için kısa bir **değişiklik denetimi** yapılır (yalnız okuma: sayım, en son değişiklik zamanı ve sütun sağlama toplamları; kaynak veritabanında hiçbir nesne oluşturulmaz, ek izin gerekmez — rapor hesabının mevcut okuma izni yeterlidir). Rapor denetim için en çok 2 saniye bekler; her denetim sorgusunun kendi süre sınırı vardır (varsayılan 5 saniye) ve sonucu 60 saniye yeniden kullanılır, böylece aynı dakikada açılan raporlar kaynağı tekrar sorgulamaz. Yazılım güncelleştirmesi kataloğu (güncelleştirmelerin listesi, süresi dolmuş / yerine geçilmiş durumları) büyük sitelerde pahalı bir tarama gerektirdiğinden yalnız güncelleştirme eşitlemesi (SUP senkronizasyonu) değiştiğinde ve en geç 15 dakikada bir yeniden okunur; konsoldan elle yapılan bir değişiklik en geç 15 dakika içinde görünür.
2. Kaynak değişmediyse saklanan sonuç **güncel** olarak hemen gösterilir. Böyle bir sonuç en çok 24 saat kullanılır; sonra kaynak değişmemiş olsa da yeniden hesaplanır.
3. Kaynak değiştiyse önceki sonuç **Güncelleniyor** etiketiyle gösterilir ve yeni sonuç hazır olunca yerine geçer. Dışa aktarma, zamanlanmış raporlar ve panel sayıları önceki sonucu hiç kullanmaz; değişen veri kümeleri yeniden hesaplanır.
4. Denetim 2 saniyede yanıt vermezse ya da süre sınırını aşarsa o veri kümeleri önbellekteki sonuçla (önbellek süresi içinde, varsayılan 60 dakika) gösterilir ve **Veri zamanı** ile etiketlenir; yetişemeyen denetim arka planda tamamlanır ve sonraki açılışta kullanılır. Denetim başka bir hata verirse (ör. bağlantı) rapor canlı çalışır. Aynı denetim üst üste üç kez yetişemezse ya da kaynak veritabanı onu reddederse 30 dakika atlanır. Olay kaydına **4475** uyarısı yazılır: rapor adı, kaynak nesne, veritabanı, süre sınırı ve son başarılı denetim zamanıyla; aynı denetim için saatte en çok bir kez, sonraki kayıt aradaki tekrar sayısını taşır. Her denetim turu **Performans günlüğüne** (Easy2Patch.Performance.log) `probe <rapor> status=ok|timeout|partial|skipped ms=… rawsql=<sorgu>/<ms>ms … timeout=5s trigger=user|background` satırı olarak yazılır.
5. Değişikliği denetlenemeyen kaynaklar (ör. veritabanı dosya boyutları gibi sistem görünümleri) her zaman önbellek süresiyle çalışır ve **Veri zamanı** ile etiketlenir.

Kaynak verinin yalnızca raporun gerçekten kullandığı kısmı denetlenir. Örneğin bir istemcinin son etkinlik ya da son tarama zamanı birkaç dakikada bir değişir; bu zamanı gösteren, ona göre süzen veya ondan değer hesaplayan veri kümeleri sık yenilenir, yalnızca sayım yapan veri kümeleri bu değişikliklerden etkilenmez. Saate bağlı hesaplar (ör. "son 7 gün içinde etkin") en geç saatte bir yeniden hesaplanır.

**Arka planda hazırlama:** **Rapor önbelleği ısıtma** görevi (varsayılan saatte bir; **Kayıtlar › Görevler** sekmesinden sıklığı değiştirilebilir) varsayılan ağır raporları ve kullanıcıların son 7 günde en çok açtığı 20 filtre setini aynı anda en çok 2 rapor olacak şekilde hazırlar. Kaynağı değişmeyen veri kümeleri yeniden hesaplanmaz; bu yüzden görev kısa sürer. Bir kanalda yayın sürerken görev bekletilir; görev çalışırken yayın başlarsa kalan raporlar bir sonraki çalıştırmaya bırakılır (görev sonucunda "Yayın sürüyor" notuyla atlandı görünür).

Ayarlar `t_Settings` tablosundaki **ReportCacheSettings** satırındadır (satır yoksa varsayılanlar geçerlidir):

| Ayar | Varsayılan | Açıklama |
|---|---|---|
| `DefaultTtlMinutes` | 60 | Değişikliği denetlenemeyen sonuçların önbellek süresi (dk). 0 sonuç önbelleğini tümüyle kapatır. |
| `VersionedTtlMinutes` | 1440 | Kaynağı değişmeyen sonucun en uzun kullanım süresi (dk). 0 değişiklik denetimini kapatır (yalnız önbellek süresi). |
| `ProbeTimeoutMs` | 2000 | Rapor açılışının değişiklik denetimini beklediği süre (ms, 100–30000); yetişmeyen denetim arka planda tamamlanır. |
| `ProbeStatementTimeoutSeconds` | 5 | Tek bir denetim sorgusunun kaynak veritabanındaki süre sınırı (sn, 1–30). |
| `ProbeMaxAgeSeconds` | 60 | Bir denetim sonucunun yeniden kullanıldığı süre (sn, 1–600). |
| `PrewarmTopParameterSets` | 20 | Arka planda hazırlanan en çok kullanılan filtre seti sayısı (0–100). |
| `PrewarmUsageDays` | 7 | Kaç gün içindeki kullanımların sayıldığı (1–90). |
| `PrewarmConcurrency` | 2 | Arka planda aynı anda hazırlanan rapor sayısı (1–2). |
| `MaxEntrySizeMb` | 20 | Saklanan sonucun parça başına (her veri kümesinin 1000 satırı) sıkıştırılmış üst sınırı (MB). Büyük sonuçlar da parçalar hâlinde saklanır. |
| `MaxTotalMb` | 1024 | Sonuç önbelleğinin toplam boyutu (MB); aşılırsa en eski kullanılanlar silinir. |

## Rapordan rapora geçiş

Bir rapordan ayrıntı raporuna geçtiğinizde sayfanın üstünde **Gezinme yolu** görünür. Yoldaki önceki bir rapora tıklamak sizi o rapora, **o andaki filtrelerle** geri götürür. Senaryodan açılan raporlarda ayrıca senaryo şeridi gösterilir ([Rapor kataloğu ve senaryolar](rapor-katalogu.md)).

## Rapor çalışmazsa

| İleti | Anlamı |
|---|---|
| **Rapor çalıştırılamadı** | Sorgu hata verdi; ayrıntı iletinin altında yazar. Veritabanı bağlantısını ve izinlerini kontrol edin. |
| **Rapor verisi oluşturulamadı** | Raporun ihtiyaç duyduğu veri kaynağı (ör. SCCM veya WSUS veritabanı) tanımlı değil ya da erişilemiyor ([Veritabanı](../ayarlar/baglanti-ayarlari/veritabani.md)). |
| **Seçili filtrelerle veri yok** | Filtreleriniz hiçbir satırla eşleşmiyor; filtreleri gevşetin. |
| **Rapor bulunamadı** | Bağlantıdaki rapor bu kurulumda yok ya da lisansınız kapsamıyor. |
