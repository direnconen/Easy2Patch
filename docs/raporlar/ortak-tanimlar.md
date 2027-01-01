# Raporlarda ortak tanımlar

[English](../../docs-en/raporlar/ortak-tanimlar.md)

SCCM, WSUS ve Intune raporları aşağıdaki tanımları ortak kullanır; aynı sayı farklı raporlarda aynı anlama gelir. KPI kutularının altında hangi kapsamın hesaplandığı kısa bir satırla yazılır.

## Eksik güncelleme ve uyum

| Tanım | Davranış |
|---|---|
| **Superseded ve süresi dolmuş güncellemeler** | SCCM raporlarında varsayılan olarak **eksik sayılmaz**; yalnız güncel (Active) güncellemeler eksik kabul edilir. Superseded eksikler **Superseded (temizlik)** kutusunda ayrı gösterilir. WSUS raporlarında **Supersede durumu** varsayılan olarak "Not superseded"dır; WSUS temizlik sayısı da aynı adlı kutuda görünür. Eski görünümü istiyorsanız ilgili süzgeçte **Tümü** seçin. |
| **Durum bilinmiyor** | Tüm güncellemelerinin durumu Unknown olan ya da taranmamış bir makine **uyumlu sayılmaz**. Makine **Durum bilinmiyor** olarak ayrı sayılır; makine tablolarında **Makine durumu** sütunu Compliant, Non-compliant ve Unknown değerlerini gösterir. |
| **Yeniden başlatma bekleyen makine** | Pending Restart durumunda güncellemesi olan **ya da** istemcisi yeniden başlatma bayrağı bildiren makine. Aynı tanım Yönetici Özeti, Patch compliance ve Risk karnesinde kullanılır. |
| **WSUS: Aktif bilgisayarlarda uyum** | Yama uyumu yüzdesinin yanında, yalnız son **14 gün** içinde WSUS ile iletişim kurmuş bilgisayarlar için de hesaplanır. Bu eşikten uzun süredir bağlanmayan bilgisayarlar **İletişim kurmayan bilgisayar** kutusunda sayılır; böylece pasif cihazlar oranı yanıltıcı biçimde düşürmez. |
| **Varsayılan tarih aralığı** | Uyum ve yönetici raporlarında **90 gündür** (Ayarlar'daki rapor varsayılanı). Aynı soru farklı raporlarda farklı aralıkla hesaplanmaz. |
| **WSUS temizlik adayları** | Bir güncelleme "Hiçbir bilgisayarda gerekmiyor" sayılması için hem yayınlanmasının hem WSUS'a gelişinin en az **90 gün** önce olması gerekir. Daha yeni olanlar **Gerekmiyor (yeni)** olarak ayrılır; bunları reddetmeyin. |
| **Risk karnesi** | Son 7 gün içinde tamamlanmış taraması olmayan aktif istemci, eksiği görünmese de **Tarama güncel değil** seviyesinde gösterilir (ek risk puanı alır). Yeniden başlatma puanı makine başına bir kez sayılır. |

## Intune ve envanter

| Tanım | Davranış |
|---|---|
| **Windows raporlarında macOS** | Windows etiketli Intune raporlarında işletim sistemi varsayılanı Windows ailesidir; **macOS cihazlar** ayrı bir kutuda sayılır. Mac cihaza TPM veya UEFI önerisi verilmez; disk şifrelemede FileVault ölçüt alınır. |
| **BIOS ve agent: Güncel / Eski** | Bu durumlar **filo içi** karşılaştırmadır (filodaki en yeni sürüme göre); üreticinin en son sürümüyle karşılaştırılmaz. Etiketlerde "filo içi" yazar. |

## Etkileşim

* Bir raporda süzgeç, **sayfanın tamamına** uygulanır. Süzgeçten etkilenmeyen bölümler "süzgeçten bağımsız" olarak etiketlenir.
* Metin filtreleri ve tablo sütun süzgeçleri ortak eşleşme seçicisini kullanır ([Rapor görüntüleme](rapor-goruntuleme.md#filtreler)).

Güncellemeden önce oluşturulmuş zamanlamalar eski kapsamla çalışmayı sürdürür; ayrıntı için [Zamanlanmış raporlar](zamanlanmis-raporlar.md#güncellemeden-sonra-mevcut-zamanlamalar) bölümüne bakın.
