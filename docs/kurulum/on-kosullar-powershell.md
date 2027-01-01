# Kurulum ön koşulları — PowerShell betikleri

[English](../../docs-en/kurulum/on-kosullar-powershell.md)

Bu sayfa, Easy2Patch sunucusunda IIS ve rapor dışa aktarma ön koşullarını elle ya da kurulum programı olmadan hazırlamak isteyenler içindir. Betikleri **yönetici olarak açılmış PowerShell** penceresinde (Windows PowerShell 5.1 ya da PowerShell 7) çalıştırın. Hepsi:

* **tekrar çalıştırılabilir** (idempotent): zaten doğru olan ayara dokunmaz, ikinci çalıştırmada aynı sonucu verir;
* yalnız Windows ve IIS'in kendi bileşenlerini kullanır; internetten bir şey indirmez;
* SQL Server'a ve WSUS'a dokunmaz.

Her bloğun başındaki `$SiteName`, `$AppPoolName` gibi değişkenleri kendi ortamınıza göre değiştirin. Blokları sırayla çalıştırabilir, yalnız ihtiyacınız olanları seçebilirsiniz. En sonda, hiçbir şeyi değiştirmeden her şeyi denetleyen bir [denetim betiği](#7-denetim-betiği-salt-okunur) vardır.

> [!NOTE]
> Kurulum programı bu ayarların çoğunu zaten yapar. Bu betikler; kurulumu elle yapanlar, ayarları sonradan birinin değiştirdiğinden şüphelenenler ve kurulumun doğru yapıldığını doğrulamak isteyenler içindir. Zamanlanmış işler (katalog eşitleme, yayın planları, zamanlanmış raporlar vb.) web uygulamasının içinde çalıştığı için bu IIS ayarları, işlerin kesintisiz çalışması için gereklidir.

## 1. IIS özellikleri

Web Sunucusu rolünü ve Easy2Patch'in ihtiyaç duyduğu alt özellikleri kurar. **Uygulama başlatma (Application Initialization, `Web-AppInit`)** uygulamanın havuz geri dönüşümünden sonra kendiliğinden ısınması için, **WebSockets** ise canlı akışın (Kayıtlar › Canlı akış) çalışması için gereklidir. Özellik zaten kuruluysa `Install-WindowsFeature` bir şey yapmaz.

```powershell
# Windows Server 2016 ve ustu - yonetici olarak calistirin
$Features = @(
  'Web-Server','Web-WebServer','Web-Default-Doc','Web-Static-Content','Web-Http-Errors',
  'Web-Http-Logging','Web-Stat-Compression','Web-Filtering',
  'Web-Net-Ext45','Web-Asp-Net45','NET-Framework-45-ASPNET','Web-ISAPI-Ext','Web-ISAPI-Filter',
  'Web-WebSockets','Web-AppInit','Web-Mgmt-Console'
)
# HTTP'den HTTPS'e yonlendirme kullanacaksaniz asagidaki satirin basindaki # isaretini kaldirin:
# $Features += 'Web-Http-Redirect'

$r = Install-WindowsFeature -Name $Features
$r | Format-Table Success, RestartNeeded, ExitCode -AutoSize
if ($r.RestartNeeded -eq 'Yes') { Write-Warning 'Sunucuyu yeniden baslatin.' }
```

> [!WARNING]
> **.NET 10 Hosting Bundle** (ASP.NET Core Runtime – Windows Hosting Bundle) IIS kurulduktan **sonra** kurulmalıdır; önce kurulduysa Onar seçeneğiyle yeniden çalıştırın. Ayrıntı: [Sistem gereksinimleri](../baslarken/sistem-gereksinimleri.md).

Windows istemci işletim sistemi (yalnız test) kullanıyorsanız karşılığı:

```powershell
$Client = 'IIS-WebServerRole','IIS-WebServer','IIS-DefaultDocument','IIS-StaticContent','IIS-HttpErrors',
  'IIS-HttpLogging','IIS-HttpCompressionStatic','IIS-RequestFiltering','IIS-NetFxExtensibility45',
  'IIS-ASPNET45','NetFx4Extended-ASPNET45','IIS-ISAPIExtensions','IIS-ISAPIFilter',
  'IIS-WebSockets','IIS-ApplicationInit','IIS-ManagementConsole'
Enable-WindowsOptionalFeature -Online -FeatureName $Client -All -NoRestart | Out-Null
```

## 2. Uygulama havuzları ve ön yükleme

Zamanlanmış işlerin kesintisiz çalışması için `Easy2Patch` havuzu şu şekilde olmalıdır:

| Ayar | Değer | Neden |
|---|---|---|
| Başlatma modu (Start Mode) | `AlwaysRunning` | Havuz IIS ile birlikte başlar, ilk istek beklenmez. |
| Boşta kalma zaman aşımı (Idle Time-out) | `0` | Kullanılmayan havuz kapatılmaz; zamanlayıcı durmaz. |
| Düzenli geri dönüşüm (Regular time interval) | Aralık `0`; **günde bir kez gece belirli saatte** (Specific Times: `01:30`) | Aralık tabanlı geri dönüşüm günün her saatine kayıp işi kesebilir; gece saati sabittir ve katalog eşitleme penceresinin (varsayılan 03:00, en çok 3 sa) dışında olmalıdır — pencere içindeki geri dönüşüm süren eşitlemeyi keser. Geri dönüşümden sonra havuz kendiliğinden başlar ve ısınır (3. bölüm). |
| Uygulamada `preloadEnabled` | `true` | Havuz başladığında uygulama da yüklenir. |

Yardımcı havuz `ConfigMgr` (`/ConfigMgr` ve `/WSUS` uygulamaları) için de başlatma modu, boşta kalma ve ön yükleme aynı şekilde ayarlanır. Betik ayrıca yardımcı havuzda **32 bit uygulamaları etkinleştir** ayarının `False` olmasını sağlar (aksi halde SCCM ve WSUS işlemleri HTTP 500 verir; bkz. [Site klasörü, IIS ve Easy2Patch servisi](site-klasoru-ve-iis.md)). Havuz ya da uygulama yoksa betik onu oluşturmaz, uyarı verip geçer.

```powershell
# --- Degistirin ---
$SiteName       = 'Easy2Patch'
$AppPoolName    = 'Easy2Patch'
$HelperPoolName = 'ConfigMgr'
$HelperApps     = @('/ConfigMgr','/WSUS')     # yardimci havuzdaki uygulamalar
$RecycleAt      = '01:30:00'                  # Easy2Patch havuzunun gunluk gece geri donusum saati (bos birakirsaniz geri donusum olmaz)
# ------------------
Import-Module WebAdministration
$apphost = 'MACHINE/WEBROOT/APPHOST'

function Set-E2PPool([string]$Pool, [bool]$Helper, [string]$At = '') {
  $p = "IIS:\AppPools\$Pool"
  if (-not (Test-Path $p)) { Write-Warning "Havuz yok, atlandi: $Pool"; return }
  Set-ItemProperty $p -Name startMode -Value 'AlwaysRunning'
  Set-ItemProperty $p -Name processModel.idleTimeout -Value ([TimeSpan]::Zero)
  Set-ItemProperty $p -Name recycling.periodicRestart.time -Value ([TimeSpan]::Zero)
  Clear-WebConfiguration -PSPath $apphost -Filter "/system.applicationHost/applicationPools/add[@name='$Pool']/recycling/periodicRestart/schedule"
  if ($At) { Add-WebConfigurationProperty -PSPath $apphost -Filter "/system.applicationHost/applicationPools/add[@name='$Pool']/recycling/periodicRestart/schedule" -Name "." -Value @{ value = $At } }
  if ($Helper) { Set-ItemProperty $p -Name enable32BitAppOnWin64 -Value $false }
  Write-Host "Havuz ayarlandi: $Pool"
}
function Set-E2PPreload([string]$Path) {
  $f = "/system.applicationHost/sites/site[@name='$SiteName']/application[@path='$Path']"
  if (Get-WebConfiguration -PSPath $apphost -Filter $f) {
    Set-WebConfigurationProperty -PSPath $apphost -Filter $f -Name preloadEnabled -Value $true
    Write-Host "preloadEnabled=true: $SiteName$Path"
  } else { Write-Warning "Uygulama yok, atlandi: $SiteName$Path" }
}

Set-E2PPool $AppPoolName $false $RecycleAt
Set-E2PPool $HelperPoolName $true
Set-E2PPreload '/'
foreach ($a in $HelperApps) { Set-E2PPreload $a }
```

> [!NOTE]
> Uygulama havuzu kimliği olarak etki alanı hizmet hesabı kullanıyorsanız onu bu betikler değiştirmez; yalnız yukarıdaki ayarlar yazılır.

## 3. `applicationInitialization` bloğu (soğuk başlangıç ısınması)

Havuz geri dönüştürüldükten ya da sunucu yeniden başladıktan sonra uygulamayı ilk kullanıcı isteğini beklemeden ısıtmak için sitenin `web.config` dosyasındaki `<system.webServer>` öğesine aşağıdaki bloğu ekleyin. Paketle gelen `web.config.sample` dosyasında bu blok **yorum satırı olarak** hazırdır; **`Web-AppInit` özelliği kurulu olmalıdır, aksi halde IIS bu öğeyi tanımaz ve tüm site HTTP 500.19 verir.** Bu yüzden önce [1. bölümü](#1-iis-özellikleri) uygulayın ve özelliğin kurulduğunu doğrulayıp bloğu yorumdan çıkarın. Kurulum programı özellik kuruluysa bloğu kendisi yazar.

```xml
<system.webServer>
  <!-- ... mevcut ayarlar ... -->
  <applicationInitialization doAppInitAfterRestart="true">
    <add initializationPage="/api/v2/health" />
  </applicationInitialization>
</system.webServer>
```

`initializationPage` ucuz sağlık denetimi adresidir (`/api/v2/health`; veritabanı kullanmaz). Giriş sayfası seçenekleri, JSON, SignalR ve veri modeli gibi ısınmayı uygulama kendisi arka planda yapar ([Site klasörü, IIS ve Easy2Patch servisi › Soğuk başlangıç ve ısınma](site-klasoru-ve-iis.md#soğuk-başlangıç-ve-ısınma)). `web.config` değiştiğinde IIS uygulamayı kendiliğinden yeniden yükler; ayrıca bir şey yapmanız gerekmez.

## 4. Rapor PDF / PNG dışa aktarma ön koşulları

Raporların PDF ve PNG olarak dışa aktarılması (ve belgelerdeki grafikler) sunucuda başsız (headless) çalışan **Microsoft Edge** ile yapılır. Bunun için:

* Microsoft Edge kurulu olmalıdır (`msedge.exe`).
* Uygulama klasöründe `.playwright\node\win32_x64\node.exe` bulunmalıdır (paketle gelir; eksikse paketi yeniden kopyalayın).
* Uygulama havuzunda **Kullanıcı profilini yükle (Load User Profile)** `True` olmalıdır.
* Havuz kimliğinin `App_Data\edge-profile` klasöründe **Değiştirme (Modify)** izni olmalıdır (Edge profilini burada oluşturur).
* `HKLM\SOFTWARE\Policies\Microsoft\Edge` altında `HeadlessModeEnabled` ve `RemoteDebuggingAllowed` politikaları **0 olmamalıdır**; 0 ise Edge başsız çalışmayı reddeder. Bu politikalar kurumunuzun grup ilkesinden gelir; betik bunları değiştirmez, yalnız bildirir.

```powershell
# --- Degistirin ---
$SiteName    = 'Easy2Patch'
$AppPoolName = 'Easy2Patch'
# ------------------
Import-Module WebAdministration

# Havuz kimligini ACL adina cevirir
function Get-E2PPoolIdentity([string]$Pool) {
  $pm = (Get-ItemProperty "IIS:\AppPools\$Pool").processModel
  switch ("$($pm.identityType)") {
    { $_ -in 'ApplicationPoolIdentity','4' } { return "IIS AppPool\$Pool" }
    { $_ -in 'NetworkService','2' }          { return 'NT AUTHORITY\NETWORK SERVICE' }
    { $_ -in 'LocalService','1' }            { return 'NT AUTHORITY\LOCAL SERVICE' }
    { $_ -in 'LocalSystem','0' }             { return 'NT AUTHORITY\SYSTEM' }
    default                                  { return $pm.userName }
  }
}

# 1) Load User Profile = True
Set-ItemProperty "IIS:\AppPools\$AppPoolName" -Name processModel.loadUserProfile -Value $true

# 2) App_Data\edge-profile klasoru + havuz kimligine Modify
$sitePath = [Environment]::ExpandEnvironmentVariables((Get-Website -Name $SiteName).physicalPath)
$profileDir = Join-Path $sitePath 'App_Data\edge-profile'
New-Item -ItemType Directory -Force -Path $profileDir | Out-Null
$id = Get-E2PPoolIdentity $AppPoolName
icacls.exe $profileDir /grant "${id}:(OI)(CI)M" /C /Q | Out-Null
Write-Host "Modify verildi: $id -> $profileDir"

# 3) Edge ve Playwright surucusu (yalnizca denetim)
$edge = @("${env:ProgramFiles(x86)}","$env:ProgramFiles","$env:LOCALAPPDATA") |
  ForEach-Object { Join-Path $_ 'Microsoft\Edge\Application\msedge.exe' } | Where-Object { Test-Path $_ } | Select-Object -First 1
if ($edge) { Write-Host "Edge bulundu: $edge" } else { Write-Warning 'Microsoft Edge kurulu degil; PDF/PNG uretilemez.' }
$node = Join-Path $sitePath '.playwright\node\win32_x64\node.exe'
if (Test-Path $node) { Write-Host "Surucu bulundu: $node" } else { Write-Warning "Surucu yok: $node" }

# 4) Edge ilkeleri (yalnizca denetim)
foreach ($n in 'HeadlessModeEnabled','RemoteDebuggingAllowed') {
  $v = (Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -Name $n -ErrorAction SilentlyContinue).$n
  if ($null -ne $v -and $v -eq 0) { Write-Warning "Edge ilkesi engelliyor: $n = 0 (grup ilkesinden kaldirin)" }
  else { Write-Host "Edge ilkesi uygun: $n = $(if ($null -eq $v) { 'tanimli degil' } else { $v })" }
}
```

> [!NOTE]
> İzni havuz kimliği yerine bir grup üzerinden verdiyseniz de dışa aktarma çalışır; yalnız [denetim betiği](#7-denetim-betiği-salt-okunur) bunu doğrudan izin olarak göremeyip uyarı verebilir.

## 5. Kod imzalama sertifikasının özel anahtar izni

Yalnızca SCCM betiklerini imzalamak için bir **kod imzalama sertifikası** kullanıyorsanız gerekir. Havuz kimliği yönetici olmadığı için sertifikanın özel anahtar dosyasını **okuyabilmelidir**. Sertifika `LocalMachine\My` (yoksa `TrustedPublisher`) deposunda aranır; CNG ve eski CSP anahtarları desteklenir. Aynı izin tekrar verilirse bir şey değişmez.

```powershell
# --- Degistirin ---
$AppPoolName = 'Easy2Patch'
$Thumbprint  = 'BURAYA_PARMAK_IZI'      # kod imzalama sertifikasi
# ------------------
Import-Module WebAdministration
$pm = (Get-ItemProperty "IIS:\AppPools\$AppPoolName").processModel
$id = if ("$($pm.identityType)" -in 'ApplicationPoolIdentity','4') { "IIS AppPool\$AppPoolName" } else { $pm.userName }
if (-not $id) { $id = 'NT AUTHORITY\NETWORK SERVICE' }

$tp = ($Thumbprint -replace '[^0-9A-Fa-f]','').ToUpperInvariant()
$cert = $null
foreach ($s in 'My','TrustedPublisher') {
  $cert = Get-ChildItem "Cert:\LocalMachine\$s" | Where-Object { $_.Thumbprint -eq $tp -and $_.HasPrivateKey } | Select-Object -First 1
  if ($cert) { break }
}
if (-not $cert) { throw "Ozel anahtarli sertifika bulunamadi: $tp" }

$keyName = $null
try { $rsa = [Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($cert)
      if ($rsa -is [Security.Cryptography.RSACng]) { $keyName = $rsa.Key.UniqueName } } catch {}
if (-not $keyName) { try { $keyName = $cert.PrivateKey.CspKeyContainerInfo.UniqueKeyContainerName } catch {} }
if (-not $keyName) { throw 'Ozel anahtar dosyasi belirlenemedi.' }

$root = Join-Path $env:ProgramData 'Microsoft\Crypto'
$key  = @("$root\Keys\$keyName","$root\RSA\MachineKeys\$keyName") | Where-Object { Test-Path -LiteralPath $_ } | Select-Object -First 1
if (-not $key) { throw "Ozel anahtar dosyasi bulunamadi: $keyName" }
icacls.exe $key /grant "${id}:(R)" /C /Q | Out-Null
Write-Host "Okuma izni verildi: $id -> $key"
```

## 6. Eski "Easy2PatchWorker" servisini kapatma

Easy2Patch 4.1.12 ve sonrasında zamanlayıcı web uygulamasının içinde çalışır; ayrı bir Windows servisi kurulmaz. Eski bir kurulumdan kalan `Easy2PatchWorker` servisi varsa durdurulmalı ve devre dışı bırakılmalıdır; aksi halde aynı işler iki yerde çalıştırılmaya çalışılabilir. Servis yoksa betik hiçbir şey yapmaz.

```powershell
$WorkerServiceName = 'Easy2PatchWorker'
$svc = Get-Service -Name $WorkerServiceName -ErrorAction SilentlyContinue
if ($svc) {
  if ($svc.Status -ne 'Stopped') { Stop-Service -Name $WorkerServiceName -Force }
  Set-Service -Name $WorkerServiceName -StartupType Disabled
  Write-Host "Durduruldu ve devre disi birakildi: $WorkerServiceName"
} else { Write-Host 'Eski Worker servisi yok (yapilacak bir sey yok).' }
```

Servis kaydını tamamen silmek isterseniz, devre dışı bıraktıktan ve her şeyin çalıştığını gördükten sonra `sc.exe delete Easy2PatchWorker` komutunu kullanabilirsiniz.

## 7. Denetim betiği (salt okunur)

Yukarıdaki ön koşulların hepsini ve [Gereksinimler ve izinler](gereksinimler-ve-izinler.md) sayfasındaki yerelde denetlenebilen çalışma zamanı gereksinimlerini (lisans kopyası için kayıt defteri yazma izni, `Logs` / `App_Data` / `Download` klasör izinleri, Event Log kaynağı, isteğe bağlı imzalama sertifikası, lisans / Entra ID / Graph / zaman damgası adreslerine giden bağlantı denemesi) denetler ve bir **GEÇTİ / KALDI / UYARI** tablosu yazar. **Hiçbir ayarı değiştirmez**, hiçbir klasör oluşturmaz; bağlantı denemeleri yalnızca porta bağlanıp kapanır, veri göndermez. Sonda özet satırı yazar; pencereyi kapatmaz.

```powershell
# --- Degistirin ---
$SiteName          = 'Easy2Patch'
$AppPoolName       = 'Easy2Patch'
$HelperPoolName    = 'ConfigMgr'
$HelperApps        = @('/ConfigMgr','/WSUS')
$WorkerServiceName = 'Easy2PatchWorker'
$SigningThumbprint  = ''                 # istege bagli: SCCM betik imzalama sertifikasi parmak izi
$ExtraTargets       = @()                 # istege bagli, ornek: @(@('SQL01',1433,'SQL'), @('SMSSERVER',135,'SMS Provider'))
# ------------------
$rows = New-Object System.Collections.Generic.List[object]
function Add-Row([string]$Check, [string]$Status, [string]$Detail) {
  $rows.Add([pscustomobject]@{ Denetim = $Check; Durum = $Status; Ayrinti = $Detail })
}

Import-Module WebAdministration -ErrorAction SilentlyContinue
$apphost = 'MACHINE/WEBROOT/APPHOST'
if (-not (Get-Module WebAdministration)) {
  Add-Row 'IIS yonetim modulu' 'KALDI' 'WebAdministration yuklenemedi (IIS kurulu degil?)'
} else {
  # --- Windows ozellikleri ---
  foreach ($f in 'Web-Server','Web-AppInit','Web-WebSockets','Web-Asp-Net45') {
    $s = if (Get-Command Get-WindowsFeature -ErrorAction SilentlyContinue) { (Get-WindowsFeature $f).Installed } else { $null }
    Add-Row "Ozellik $f" $(if ($s) {'GECTI'} elseif ($null -eq $s) {'UYARI'} else {'KALDI'}) $(if ($null -eq $s) {'Sunucu degil; elle kontrol edin'} else {"Installed=$s"})
  }

  # --- Havuzlar ---
  foreach ($pool in @($AppPoolName, $HelperPoolName)) {
    $p = "IIS:\AppPools\$pool"
    if (-not (Test-Path $p)) { Add-Row "Havuz $pool" 'KALDI' 'Havuz yok'; continue }
    $ap = Get-ItemProperty $p
    $sm = "$($ap.startMode)"
    Add-Row "[$pool] Start Mode" $(if ($sm -eq 'AlwaysRunning') {'GECTI'} else {'KALDI'}) $sm
    $it = $ap.processModel.idleTimeout
    Add-Row "[$pool] Idle Time-out" $(if ($it -eq [TimeSpan]::Zero) {'GECTI'} else {'KALDI'}) "$it"
    $rt = $ap.recycling.periodicRestart.time
    Add-Row "[$pool] Duzenli geri donusum" $(if ($rt -eq [TimeSpan]::Zero) {'GECTI'} else {'KALDI'}) "$rt"
    $sch = @(Get-WebConfiguration -PSPath $apphost -Filter "/system.applicationHost/applicationPools/add[@name='$pool']/recycling/periodicRestart/schedule/add")
    $okSch = if ($pool -eq $HelperPoolName) { $sch.Count -eq 0 } else { $sch.Count -le 1 }
    Add-Row "[$pool] Belirli geri donusum saatleri" $(if ($okSch) {'GECTI'} else {'KALDI'}) "$($sch.Count) saat tanimli (Easy2Patch havuzu icin en fazla 1: gunluk gece saati)"
    if ($pool -eq $HelperPoolName) {
      $e32 = [bool]$ap.enable32BitAppOnWin64
      Add-Row "[$pool] 32 bit uygulamalar" $(if (-not $e32) {'GECTI'} else {'KALDI'}) "Enable32Bit=$e32 (False olmali)"
    } else {
      $lup = [bool]$ap.processModel.loadUserProfile
      Add-Row "[$pool] Load User Profile" $(if ($lup) {'GECTI'} else {'KALDI'}) "$lup (rapor PDF/PNG icin True)"
    }
  }

  # --- Site ve preload ---
  $site = Get-Website -Name $SiteName -ErrorAction SilentlyContinue
  if (-not $site) { Add-Row "Site $SiteName" 'KALDI' 'Site yok' }
  else {
    foreach ($path in @('/') + $HelperApps) {
      $f = "/system.applicationHost/sites/site[@name='$SiteName']/application[@path='$path']"
      if (-not (Get-WebConfiguration -PSPath $apphost -Filter $f)) { Add-Row "preloadEnabled $path" 'KALDI' 'Uygulama yok'; continue }
      $pl = [bool](Get-WebConfigurationProperty -PSPath $apphost -Filter $f -Name preloadEnabled).Value
      Add-Row "preloadEnabled $path" $(if ($pl) {'GECTI'} else {'KALDI'}) "$pl"
    }

    # --- Edge profil klasoru izni ---
    $sitePath = [Environment]::ExpandEnvironmentVariables($site.physicalPath)
    $profileDir = Join-Path $sitePath 'App_Data\edge-profile'
    $pm = (Get-ItemProperty "IIS:\AppPools\$AppPoolName" -ErrorAction SilentlyContinue).processModel
    $id = if (-not $pm) { $null } elseif ("$($pm.identityType)" -in 'ApplicationPoolIdentity','4') { "IIS AppPool\$AppPoolName" }
          elseif ("$($pm.identityType)" -in 'NetworkService','2') { 'NT AUTHORITY\NETWORK SERVICE' } else { $pm.userName }
    if (-not (Test-Path $profileDir)) {
      Add-Row 'App_Data\edge-profile' 'UYARI' 'Klasor yok (ilk disa aktarmada olusturulur ya da 4. bolumdeki betigi calistirin)'
    } elseif ($id) {
      $ok = Get-Acl $profileDir | ForEach-Object Access | Where-Object {
        $_.AccessControlType -eq 'Allow' -and "$($_.IdentityReference)" -ieq $id -and
        ($_.FileSystemRights -band [Security.AccessControl.FileSystemRights]::Modify) -eq [Security.AccessControl.FileSystemRights]::Modify }
      Add-Row 'edge-profile Modify izni' $(if ($ok) {'GECTI'} else {'UYARI'}) "$id (grup uzerinden verildiyse uyari normaldir)"
    }
    $node = Join-Path $sitePath '.playwright\node\win32_x64\node.exe'
    Add-Row 'Playwright surucusu (node.exe)' $(if (Test-Path $node) {'GECTI'} else {'KALDI'}) $node
  }
}

# --- Edge ---
$edge = @("${env:ProgramFiles(x86)}","$env:ProgramFiles","$env:LOCALAPPDATA") |
  ForEach-Object { Join-Path $_ 'Microsoft\Edge\Application\msedge.exe' } | Where-Object { Test-Path $_ } | Select-Object -First 1
Add-Row 'Microsoft Edge' $(if ($edge) {'GECTI'} else {'KALDI'}) $(if ($edge) {$edge} else {'msedge.exe bulunamadi'})
foreach ($n in 'HeadlessModeEnabled','RemoteDebuggingAllowed') {
  $v = (Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -Name $n -ErrorAction SilentlyContinue).$n
  Add-Row "Edge ilkesi $n" $(if ($null -ne $v -and $v -eq 0) {'KALDI'} else {'GECTI'}) $(if ($null -eq $v) {'tanimli degil'} else {"= $v"})
}

# --- Eski Worker servisi ---
$svc = Get-Service -Name $WorkerServiceName -ErrorAction SilentlyContinue
if (-not $svc) { Add-Row "Eski servis $WorkerServiceName" 'GECTI' 'yok' }
else {
  $start = (Get-CimInstance Win32_Service -Filter "Name='$WorkerServiceName'").StartMode
  Add-Row "Eski servis $WorkerServiceName" $(if ($svc.Status -eq 'Stopped' -and $start -eq 'Disabled') {'GECTI'} else {'KALDI'}) "Durum=$($svc.Status), Baslatma=$start"
}

# --- Ek calisma zamani izinleri (bkz. Gereksinimler ve izinler sayfasi) ---
function Test-E2PModify([string]$Path, [string]$Identity) {
  if (-not (Test-Path $Path)) { return $null }
  $m = [Security.AccessControl.FileSystemRights]::Modify
  [bool](Get-Acl $Path | ForEach-Object Access | Where-Object {
    $_.AccessControlType -eq 'Allow' -and "$($_.IdentityReference)" -ieq $Identity -and ($_.FileSystemRights -band $m) -eq $m })
}
if ($site -and $id) {
  # Kayit defteri: 4.1.13 ve oncesinde cevrim disi lisans kopyasi HKLM\SOFTWARE\Easy2Patch'e yazilir (olay 3720)
  if ($id -ieq 'NT AUTHORITY\SYSTEM') { Add-Row 'Lisans kopyasi kayit defteri yazma' 'GECTI' 'LocalSystem yazabilir' }
  elseif (-not (Test-Path 'HKLM:\SOFTWARE\Easy2Patch')) { Add-Row 'Lisans kopyasi kayit defteri yazma' 'UYARI' 'HKLM\SOFTWARE\Easy2Patch yok; 4.1.13 ve oncesinde havuz kimligi olusturamaz (olay 3720). 4.1.14 ve sonrasinda gerekmez' }
  else {
    $rk = Get-Acl 'HKLM:\SOFTWARE\Easy2Patch' | ForEach-Object Access | Where-Object {
      $_.AccessControlType -eq 'Allow' -and "$($_.IdentityReference)" -ieq $id -and ($_.RegistryRights -band [Security.AccessControl.RegistryRights]::SetValue) }
    Add-Row 'Lisans kopyasi kayit defteri yazma' $(if ($rk) {'GECTI'} else {'UYARI'}) "$id (grup uzerinden verildiyse uyari normaldir; 4.1.14 ve sonrasinda gerekmez)"
  }
  # Klasorler
  foreach ($d in 'Logs','App_Data','Download') {
    $r = Test-E2PModify (Join-Path $sitePath $d) $id
    if ($null -eq $r) { Add-Row "Klasor $d" 'UYARI' 'Klasor yok' }
    else { Add-Row "Klasor $d Modify" $(if ($r) {'GECTI'} else {'UYARI'}) "$id (grup uzerinden verildiyse uyari normaldir)" }
  }
}
# Event Log kaynagi
try { $src = [Diagnostics.EventLog]::SourceExists('Easy2Patch'); $log = if ($src) { [Diagnostics.EventLog]::LogNameFromSourceName('Easy2Patch','.') } }
catch { $src = $null }
Add-Row 'Event Log kaynagi Easy2Patch' $(if ($log -eq 'Easy2Patch') {'GECTI'} elseif ($null -eq $src) {'UYARI'} else {'KALDI'}) $(if ($null -eq $src) {'okunamadi (yonetici olarak calistirin)'} elseif ($log) {"gunluk=$log"} else {'kayitli degil'})
# Kod imzalama sertifikasi (parmak izi verildiyse)
if ($SigningThumbprint) {
  $tp = ($SigningThumbprint -replace '[^0-9A-Fa-f]','').ToUpperInvariant()
  $c = Get-ChildItem Cert:\LocalMachine\My, Cert:\LocalMachine\TrustedPublisher -ErrorAction SilentlyContinue | Where-Object { $_.Thumbprint -eq $tp -and $_.HasPrivateKey } | Select-Object -First 1
  Add-Row 'Kod imzalama sertifikasi (ozel anahtarli)' $(if ($c) {'GECTI'} else {'KALDI'}) $(if ($c) {"bitis $($c.NotAfter.ToString('yyyy-MM-dd'))"} else {'bulunamadi; ozel anahtar izni icin 5. bolum'})
}
# Giden erisim (yalniz baglanti denemesi; hicbir sey gonderilmez)
$targets = @(@('license.arksoft.com.tr',443,'Lisans'), @('login.microsoftonline.com',443,'Entra ID (Intune kullaniliyorsa)'),
             @('graph.microsoft.com',443,'Microsoft Graph (Intune kullaniliyorsa)'), @('timestamp.digicert.com',80,'Zaman damgasi (varsayilan)'))
foreach ($t in $targets) {
  $ok = $false; try { $ok = (Test-NetConnection -ComputerName $t[0] -Port $t[1] -WarningAction SilentlyContinue -InformationLevel Quiet) } catch {}
  Add-Row "Giden $($t[0]):$($t[1])" $(if ($ok) {'GECTI'} else {'UYARI'}) "$($t[2])$(if (-not $ok) {' - erisilemedi; proxy/guvenlik duvari (proxy kullaniyorsaniz uyari normal olabilir)'})"
}
foreach ($t in $ExtraTargets) {
  $ok = $false; try { $ok = (Test-NetConnection -ComputerName $t[0] -Port $t[1] -WarningAction SilentlyContinue -InformationLevel Quiet) } catch {}
  Add-Row "Giden $($t[0]):$($t[1])" $(if ($ok) {'GECTI'} else {'UYARI'}) $t[2]
}

$rows | Format-Table Denetim, Durum, Ayrinti -AutoSize -Wrap
$fail = @($rows | Where-Object Durum -eq 'KALDI').Count
Write-Host "Sonuc: $(@($rows | Where-Object Durum -eq 'GECTI').Count) gecti, $fail kaldi, $(@($rows | Where-Object Durum -eq 'UYARI').Count) uyari"
if ($fail -gt 0) { Write-Warning "KALDI satirlari var; ilgili bolumdeki betikle duzeltin." }
```

Çıktıdaki `KALDI` satırlarını ilgili bölümdeki betikle düzeltip denetimi yeniden çalıştırın. Her izin ve belirtinin açıklaması için [Gereksinimler ve izinler](gereksinimler-ve-izinler.md) sayfasına bakın. Rapor dışa aktarma sorunlarında ayrıntı için [Dışa aktarma ve yazdırma](../raporlar/disa-aktarma.md) sayfasına bakın.

## 8. WSUS SSL ön koşul denetimi (salt okunur)

[WSUS SSL](../ayarlar/yonetim/wsus-ssl.md) sayfasını kullanmadan önce Easy2Patch sunucusunda (ve WSUS sunucusunda) hızlı bir denetim yapabilirsiniz. Sayfanın **Ön kontrol** adımı aynı denetimleri kendisi de yapar; komutlar hiçbir şeyi değiştirmez. `WSUS01.contoso.local` yerine kendi WSUS sunucu adınızı yazın. Gereksinimlerin açıklaması: [Gereksinimler ve izinler › WSUS SSL](gereksinimler-ve-izinler.md#12-wsus-ssl).

```powershell
# --- Degistirin ---
$WsusFqdn = 'WSUS01.contoso.local'
$SslPort  = 8531
# ------------------
# Easy2Patch sunucusunda: uzak baglanti, portlar, ConfigMgr konsolu, ad cozumleme
Test-WSMan $WsusFqdn                                            # WinRM dinleyicisi (WSUS uzaktaysa)
Test-NetConnection $WsusFqdn -Port 5985 -InformationLevel Quiet # WinRM HTTP (HTTPS icin 5986)
Test-NetConnection $WsusFqdn -Port $SslPort -InformationLevel Quiet   # WSUS SSL portu (8531)
Resolve-DnsName $WsusFqdn | Select-Object Name, IPAddress
if ($env:SMS_ADMIN_UI_PATH) { "ConfigMgr konsolu: $env:SMS_ADMIN_UI_PATH" } else { Write-Warning 'ConfigMgr konsolu bulunamadi (SMS_ADMIN_UI_PATH bos); yalniz SCCM adimlari icin gerekli.' }

# WSUS sunucusunda: sunucu kimlik dogrulama amacli, ozel anahtarli sertifikalar ve alt WSUS sunuculari
Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.HasPrivateKey -and ($_.EnhancedKeyUsageList.ObjectId -contains '1.3.6.1.5.5.7.3.1') } |
  Select-Object Subject, Thumbprint, NotAfter, @{n='SAN';e={($_.DnsNameList.Unicode) -join ', '}}
(Get-WsusServer).GetDownstreamServers() | Select-Object FullDomainName
```

SSL'e geçtikten sonra Easy2Patch sunucusundan HTTPS'i sınamak için (sertifika zinciri bu sunucuda güvenilir değilse hata verir):

```powershell
Invoke-WebRequest "https://$($WsusFqdn):$SslPort/ClientWebService/client.asmx" -UseBasicParsing | Select-Object StatusCode
```
