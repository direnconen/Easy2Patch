# Güncelleme dağıtımı (WSUS)

[English](../../../docs-en/ayarlar/dagitim-ayarlari/guncelleme.md)

**Ayarlar › Dağıtım Ayarları › Güncelleme** sayfası, WSUS'a yapılan bir yayından sonra çalıştırılacak eşitleme ve temizlik adımlarını belirler. Her adım **Servis** (zamanlanmış, servis tarafından çalıştırılan yayınlar) ve **Elle** (ekrandan başlatılan yayınlar) için ayrı seçilir. **Tümünü seç** satırı bir sütundaki tüm adımları birlikte açar veya kapatır.

![Güncelleme dağıtımı (WSUS) ayarları](../../.gitbook/assets/ayarlar-guncelleme.png)

| Seçenek | Varsayılan | Açıklama |
|---|---|---|
| **Eşitlemeyi tetikle** | Servis ve elle: kapalı | Yayın bittikten sonra SCCM yazılım güncelleştirme noktasının WSUS ile eşitlenmesini başlatır; yayınlanan güncellemeler SCCM'de bir sonraki zamanlanmış eşitlemeyi beklemeden görünür. Eşitleme yalnız o yayında WSUS'a en az bir güncelleme gönderildiyse (ya da önceki yayının eşitleme tetiklemesi başarısız olduysa) başlatılır; plandaki bütün güncellemeler zaten WSUS'taysa eşitleme ve öncesindeki bekleme yapılmaz. Bağımsız WSUS kullanıyorsanız gerekmez. |
| **Eskimiş güncellemeleri sil** | Servis ve elle: açık | Yayın sonrasında, yerini daha yeni sürüme bırakmış eski güncellemeleri WSUS'ta temizler; istemcilere eski sürümlerin sunulması önlenir. |
| **WSUS temizliği** | Servis ve elle: açık | Yayın sonrasında WSUS sunucu temizliğini çalıştırır (kullanılmayan güncelleme ve dosyaların kaldırılması). Büyük sunucularda uzun sürebilir. |

## Masaüstü kısayolu

| Alan | Varsayılan | Açıklama |
|---|---|---|
| **Masaüstü kısayolu** | Değiştirme | **Değiştirme**: kurucu ne yapıyorsa o olur. **Kaldır**: kurucunun masaüstüne koyduğu kısayollar güncelleme kurulduktan sonra silinir. **Oluştur**: kurucu koymadıysa ortak masaüstüne kısayol konur. Ürün bazında **Özel ayarlar** ile değiştirilir. Değişiklik yeni yayınlarda ve yeni sürümlerde geçerlidir; yayınlanmış ürünler için **Tekrar gönder** gerekir. Kurallar: [Masaüstü kısayolu](../../yazilim-yonetimi/ozel-ayarlar.md#masaüstü-kısayolu). |

WSUS ile kaldırma yapılmadığı için seçenek yalnız kurulumda uygulanır. DT Tool'un yeni sürümüyle birlikte, kurulum öncesinde process kapatan ya da kullanıcıya soran WSUS güncellemeleri bir sonraki yayın çalışmasında bir kez yeniden yayınlanır.

## Temizlik aralığı

| Alan | Varsayılan | Sınırlar | Açıklama |
|---|---|---|---|
| **Temizlik aralığı (saat)** | 24 saat | 1–168 | WSUS yayın çalışması sırasında **Eskimiş güncellemeleri sil** ve **WSUS temizliği** adımları yalnızca o çalışma WSUS'a bir şey yayınladıysa ya da son temizlikten bu yana en az bu kadar süre geçtiyse yapılır. Varsayılanla temizlik günde en çok bir kez çalışır. Yukarıda işaretli adımlar için geçerlidir; iki adım da kapalıysa alan pasiftir. |

WSUS'a hiçbir şey yayınlamayan bir çalışma (ör. plandaki bütün güncellemeler zaten yayınlıdır) bu adımları aralık dolana kadar tekrarlamaz; böylece sık aralıklı planlar her çalışmada uzun süren sunucu temizliği yapmaz. Yeni bir güncelleme yayınlandığında temizlik aralığı beklenmez.

Temizlik yalnız **tam** yayın çalışmasında değerlendirilir. Hiçbir şey değişmediği için atlanan zamanlanmış çalışmalarda ([Değişiklik yoksa çalışma atlanır](../../yazilim-yonetimi/zamanlanmis-plan.md)) temizlik de yapılmaz; bu yüzden temizlik en geç **Ayarlar › Genel Ayarlar › Genel › Tam yayın denetimi aralığı** kadar sürede bir yapılır. Örneğin bu aralık 168 saatse ve hiçbir şey değişmiyorsa temizlik aralığı 24 saat olsa da temizlik haftada bir çalışır.

WSUS'taki güncelleme listesi yayın başında okunamazsa (bağlantı ya da yetki hatası) yayın durur ve hiçbir güncelleme gönderilmez; hangi güncellemenin zaten yayınlı olduğu bilinmeden aynı güncellemeler yeniden gönderilmez. Olay günlüğüne 5108 yazılır; WSUS bağlantısını denetleyip yayını yeniden başlatın.

## Öneriler

* Büyük WSUS sunucularında **WSUS temizliği** yayın süresini belirgin biçimde uzatabilir. Bu durumda temizliği yalnız **Servis** sütununda (gece çalışan planlarda) açık bırakıp **Elle** sütununda kapatabilirsiniz.
* SCCM ile çalışıyorsanız ve yayınlanan güncellemelerin SCCM'de hemen görünmesini istiyorsanız **Eşitlemeyi tetikle**'yi açın.
* WSUS'ta hâlâ canlı duran eski sürümleri ürün bazında kapatmak için ürün ayrıntısındaki eski sürüm kapatma işlemini kullanın ([WSUS'ta eski sürümleri kapatma](../../yazilim-yonetimi/wsus-eski-surumler.md)).
