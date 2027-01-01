# Easy2Patch

Üçüncü parti yazılımların güncellemelerini SCCM, WSUS ve Microsoft Intune üzerinden yöneten sunucu uygulaması.
*Third-party software update management for SCCM, WSUS and Microsoft Intune.*

| | Türkçe | English |
|---|---|---|
| **İndir / Download** | [Son kararlı sürüm](../../releases/latest) · [Tüm sürümler](../../releases) | [Latest stable](../../releases/latest) · [All releases](../../releases) |
| **Belgeler / Docs** | [Yardım](docs/README.md) · [Kurulum](docs/kurulum/README.md) · [Yükseltme](docs/kurulum/yukseltme.md) | [Help](docs-en/README.md) · [Installation](docs-en/kurulum/README.md) · [Upgrade](docs-en/kurulum/yukseltme.md) |
| **Yenilikler / What's new** | [Değişiklik günlüğü](CHANGELOG.md) | [Changelog](CHANGELOG.md) |
| **Destek / Support** | [Sorun bildir ya da özellik iste](../../issues/new/choose) · [Destek](SUPPORT.md) | [Report a problem or request a feature](../../issues/new/choose) · [Support](SUPPORT.md) |

## Sürümler / Releases

- **Kararlı / Stable:** üretim ortamı içindir. / For production.
- **Beta (Pre-release):** yeni değişiklikleri erken denemek içindir; üretimde kullanmayın. / For trying changes early; do not use in production.

Her sürümün yanında SHA-256 değeri bulunur. İndirdiğiniz dosyayı PowerShell ile doğrulayabilirsiniz:
*Each release lists its SHA-256 value. Check your download with PowerShell:*

```powershell
Get-FileHash .\Easy2Patch-WebEdition-<sürüm>.msi -Algorithm SHA256
```

> Bu sayfa herkese açıktır. Kayıtlara günlük dosyası, sunucu adı, IP adresi, lisans bilgisi ya da kişi / şirket bilgisi yazmayın; bunları `support@easy2patch.com` adresine gönderin.
> *This page is public. Do not post log files, server names, IP addresses, license details or personal / company data; send them to `support@easy2patch.com`.*

Kullanım koşulları / Terms: [LICENSE.md](LICENSE.md) · Web: [www.easy2patch.com](https://www.easy2patch.com)
