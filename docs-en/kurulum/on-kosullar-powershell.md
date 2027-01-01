# Installation prerequisites — PowerShell scripts

[Türkçe](../../docs/kurulum/on-kosullar-powershell.md)

This page is for those who want to prepare the IIS and report export prerequisites on the Easy2Patch server manually or without the setup program. Run the scripts in a **PowerShell window opened as administrator** (Windows PowerShell 5.1 or PowerShell 7). All of them:

* are **re-runnable** (idempotent): they do not touch a setting that is already correct and give the same result on a second run;
* use only components of Windows and IIS themselves; they download nothing from the internet;
* do not touch SQL Server or WSUS.

Change the variables at the start of each block, such as `$SiteName` and `$AppPoolName`, to suit your environment. You can run the blocks in order or pick only the ones you need. At the end there is a [check script](#7-check-script-read-only) that checks everything without changing anything.

> [!NOTE]
> The setup program already makes most of these settings. These scripts are for those who install manually, suspect that someone changed the settings later, or want to verify that the installation was done correctly. Because scheduled jobs (catalog synchronization, publish plans, scheduled reports and so on) run inside the web application, these IIS settings are needed for the jobs to run without interruption.

## 1. IIS features

Installs the Web Server role and the sub-features Easy2Patch needs. **Application Initialization (`Web-AppInit`)** is required for the application to warm up by itself after a pool recycle, and **WebSockets** for the live stream (Logs › Live stream) to work. If a feature is already installed, `Install-WindowsFeature` does nothing.

```powershell
# Windows Server 2016 and later - run as administrator
$Features = @(
  'Web-Server','Web-WebServer','Web-Default-Doc','Web-Static-Content','Web-Http-Errors',
  'Web-Http-Logging','Web-Stat-Compression','Web-Filtering',
  'Web-Net-Ext45','Web-Asp-Net45','NET-Framework-45-ASPNET','Web-ISAPI-Ext','Web-ISAPI-Filter',
  'Web-WebSockets','Web-AppInit','Web-Mgmt-Console'
)
# If you will redirect HTTP to HTTPS, remove the # at the start of the line below:
# $Features += 'Web-Http-Redirect'

$r = Install-WindowsFeature -Name $Features
$r | Format-Table Success, RestartNeeded, ExitCode -AutoSize
if ($r.RestartNeeded -eq 'Yes') { Write-Warning 'Sunucuyu yeniden baslatin.' }
```

> [!WARNING]
> The **.NET 10 Hosting Bundle** (ASP.NET Core Runtime – Windows Hosting Bundle) must be installed **after** IIS; if it was installed earlier, run it again with the Repair option. Details: [System requirements](../baslarken/sistem-gereksinimleri.md).

If you use a Windows client operating system (testing only), the equivalent is:

```powershell
$Client = 'IIS-WebServerRole','IIS-WebServer','IIS-DefaultDocument','IIS-StaticContent','IIS-HttpErrors',
  'IIS-HttpLogging','IIS-HttpCompressionStatic','IIS-RequestFiltering','IIS-NetFxExtensibility45',
  'IIS-ASPNET45','NetFx4Extended-ASPNET45','IIS-ISAPIExtensions','IIS-ISAPIFilter',
  'IIS-WebSockets','IIS-ApplicationInit','IIS-ManagementConsole'
Enable-WindowsOptionalFeature -Online -FeatureName $Client -All -NoRestart | Out-Null
```

## 2. Application pools and preload

For scheduled jobs to run without interruption, the `Easy2Patch` pool must be as follows:

| Setting | Value | Why |
|---|---|---|
| Start Mode | `AlwaysRunning` | The pool starts with IIS; the first request is not awaited. |
| Idle Time-out | `0` | An unused pool is not shut down; the scheduler does not stop. |
| Regular time interval | Interval `0`; **once a day at a specific time at night** (Specific Times: `01:30`) | Interval-based recycling can drift to any hour of the day and interrupt a job; the night time is fixed and must be outside the catalog synchronization window (default 03:00, at most 3 h) — a recycle within the window cuts a running synchronization. After the recycle, the pool starts and warms up by itself (section 3). |
| `preloadEnabled` on the application | `true` | When the pool starts, the application is loaded too. |

For the helper pool `ConfigMgr` (the `/ConfigMgr` and `/WSUS` applications), start mode, idle time-out and preload are set the same way. The script also ensures that **Enable 32-Bit Applications** is `False` in the helper pool (otherwise SCCM and WSUS operations return HTTP 500; see [Site folder, IIS and Easy2Patch service](site-klasoru-ve-iis.md)). If a pool or application does not exist, the script does not create it; it warns and moves on.

```powershell
# --- Change ---
$SiteName       = 'Easy2Patch'
$AppPoolName    = 'Easy2Patch'
$HelperPoolName = 'ConfigMgr'
$HelperApps     = @('/ConfigMgr','/WSUS')     # applications in the helper pool
$RecycleAt      = '01:30:00'                  # daily night recycle time of the Easy2Patch pool (leave empty for no recycling)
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
> If you use a domain service account as the application pool identity, these scripts do not change it; only the settings above are written.

## 3. `applicationInitialization` block (cold start warm-up)

To warm up the application without waiting for the first user request after the pool is recycled or the server restarts, add the block below to the `<system.webServer>` element of the site's `web.config` file. In the `web.config.sample` file that comes with the package, this block is ready **as a comment**; **the `Web-AppInit` feature must be installed, otherwise IIS does not recognize the element and the whole site returns HTTP 500.19.** So first apply [section 1](#1-iis-features), verify that the feature is installed and then uncomment the block. The setup program writes the block itself if the feature is installed.

```xml
<system.webServer>
  <!-- ... existing settings ... -->
  <applicationInitialization doAppInitAfterRestart="true">
    <add initializationPage="/api/v2/health" />
  </applicationInitialization>
</system.webServer>
```

`initializationPage` is the address of the lightweight health check (`/api/v2/health`; it does not use the database). The application does warm-up such as sign-in page options, JSON, SignalR and the data model itself in the background ([Site folder, IIS and Easy2Patch service › Cold start and warm-up](site-klasoru-ve-iis.md#cold-start-and-warm-up)). When `web.config` changes, IIS reloads the application by itself; you do not need to do anything else.

## 4. Report PDF / PNG export prerequisites

Exporting reports as PDF and PNG (and the charts in documents) is done with **Microsoft Edge** running headless on the server. For this:

* Microsoft Edge must be installed (`msedge.exe`).
* `.playwright\node\win32_x64\node.exe` must exist in the application folder (it comes with the package; if missing, copy the package again).
* **Load User Profile** must be `True` in the application pool.
* The pool identity must have **Modify** permission on the `App_Data\edge-profile` folder (Edge creates its profile here).
* The `HeadlessModeEnabled` and `RemoteDebuggingAllowed` policies under `HKLM\SOFTWARE\Policies\Microsoft\Edge` **must not be 0**; if 0, Edge refuses to run headless. These policies come from your organization's Group Policy; the script does not change them, it only reports them.

```powershell
# --- Change ---
$SiteName    = 'Easy2Patch'
$AppPoolName = 'Easy2Patch'
# ------------------
Import-Module WebAdministration

# Converts the pool identity to an ACL name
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

# 2) App_Data\edge-profile folder + Modify for the pool identity
$sitePath = [Environment]::ExpandEnvironmentVariables((Get-Website -Name $SiteName).physicalPath)
$profileDir = Join-Path $sitePath 'App_Data\edge-profile'
New-Item -ItemType Directory -Force -Path $profileDir | Out-Null
$id = Get-E2PPoolIdentity $AppPoolName
icacls.exe $profileDir /grant "${id}:(OI)(CI)M" /C /Q | Out-Null
Write-Host "Modify verildi: $id -> $profileDir"

# 3) Edge and the Playwright driver (check only)
$edge = @("${env:ProgramFiles(x86)}","$env:ProgramFiles","$env:LOCALAPPDATA") |
  ForEach-Object { Join-Path $_ 'Microsoft\Edge\Application\msedge.exe' } | Where-Object { Test-Path $_ } | Select-Object -First 1
if ($edge) { Write-Host "Edge bulundu: $edge" } else { Write-Warning 'Microsoft Edge kurulu degil; PDF/PNG uretilemez.' }
$node = Join-Path $sitePath '.playwright\node\win32_x64\node.exe'
if (Test-Path $node) { Write-Host "Surucu bulundu: $node" } else { Write-Warning "Surucu yok: $node" }

# 4) Edge policies (check only)
foreach ($n in 'HeadlessModeEnabled','RemoteDebuggingAllowed') {
  $v = (Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -Name $n -ErrorAction SilentlyContinue).$n
  if ($null -ne $v -and $v -eq 0) { Write-Warning "Edge ilkesi engelliyor: $n = 0 (grup ilkesinden kaldirin)" }
  else { Write-Host "Edge ilkesi uygun: $n = $(if ($null -eq $v) { 'tanimli degil' } else { $v })" }
}
```

> [!NOTE]
> Export also works if you granted the permission through a group instead of the pool identity; only the [check script](#7-check-script-read-only) may not see this as a direct permission and warn.

## 5. Private key permission for the code signing certificate

Needed only if you use a **code signing certificate** to sign SCCM scripts. Because the pool identity is not an administrator, it **must be able to read** the private key file of the certificate. The certificate is looked for in the `LocalMachine\My` store (otherwise `TrustedPublisher`); CNG and legacy CSP keys are supported. Granting the same permission again changes nothing.

```powershell
# --- Change ---
$AppPoolName = 'Easy2Patch'
$Thumbprint  = 'PUT_THUMBPRINT_HERE'      # code signing certificate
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

## 6. Turning off the old "Easy2PatchWorker" service

In Easy2Patch 4.1.12 and later, the scheduler runs inside the web application; no separate Windows service is installed. If there is an `Easy2PatchWorker` service left over from an old installation, it must be stopped and disabled; otherwise the same jobs may be attempted in two places. If the service does not exist, the script does nothing.

```powershell
$WorkerServiceName = 'Easy2PatchWorker'
$svc = Get-Service -Name $WorkerServiceName -ErrorAction SilentlyContinue
if ($svc) {
  if ($svc.Status -ne 'Stopped') { Stop-Service -Name $WorkerServiceName -Force }
  Set-Service -Name $WorkerServiceName -StartupType Disabled
  Write-Host "Durduruldu ve devre disi birakildi: $WorkerServiceName"
} else { Write-Host 'Eski Worker servisi yok (yapilacak bir sey yok).' }
```

If you want to delete the service registration completely, after disabling it and seeing that everything works, you can use the `sc.exe delete Easy2PatchWorker` command.

## 7. Check script (read-only)

Checks all the prerequisites above and the runtime requirements on the [Requirements and permissions](gereksinimler-ve-izinler.md) page that can be checked locally (registry write permission for the license copy, `Logs` / `App_Data` / `Download` folder permissions, Event Log source, optional signing certificate, connection test to the license / Entra ID / Graph / time stamp addresses) and writes a **GECTI / KALDI / UYARI** (pass / fail / warning) table. **It changes no setting** and creates no folder; connection tests only connect to the port and close, sending no data. At the end it writes a summary line; it does not close the window.

```powershell
# --- Change ---
$SiteName          = 'Easy2Patch'
$AppPoolName       = 'Easy2Patch'
$HelperPoolName    = 'ConfigMgr'
$HelperApps        = @('/ConfigMgr','/WSUS')
$WorkerServiceName = 'Easy2PatchWorker'
$SigningThumbprint  = ''                 # optional: thumbprint of the SCCM script signing certificate
$ExtraTargets       = @()                 # optional, example: @(@('SQL01',1433,'SQL'), @('SMSSERVER',135,'SMS Provider'))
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
  # --- Windows features ---
  foreach ($f in 'Web-Server','Web-AppInit','Web-WebSockets','Web-Asp-Net45') {
    $s = if (Get-Command Get-WindowsFeature -ErrorAction SilentlyContinue) { (Get-WindowsFeature $f).Installed } else { $null }
    Add-Row "Ozellik $f" $(if ($s) {'GECTI'} elseif ($null -eq $s) {'UYARI'} else {'KALDI'}) $(if ($null -eq $s) {'Sunucu degil; elle kontrol edin'} else {"Installed=$s"})
  }

  # --- Pools ---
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

  # --- Site and preload ---
  $site = Get-Website -Name $SiteName -ErrorAction SilentlyContinue
  if (-not $site) { Add-Row "Site $SiteName" 'KALDI' 'Site yok' }
  else {
    foreach ($path in @('/') + $HelperApps) {
      $f = "/system.applicationHost/sites/site[@name='$SiteName']/application[@path='$path']"
      if (-not (Get-WebConfiguration -PSPath $apphost -Filter $f)) { Add-Row "preloadEnabled $path" 'KALDI' 'Uygulama yok'; continue }
      $pl = [bool](Get-WebConfigurationProperty -PSPath $apphost -Filter $f -Name preloadEnabled).Value
      Add-Row "preloadEnabled $path" $(if ($pl) {'GECTI'} else {'KALDI'}) "$pl"
    }

    # --- Edge profile folder permission ---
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

# --- Old Worker service ---
$svc = Get-Service -Name $WorkerServiceName -ErrorAction SilentlyContinue
if (-not $svc) { Add-Row "Eski servis $WorkerServiceName" 'GECTI' 'yok' }
else {
  $start = (Get-CimInstance Win32_Service -Filter "Name='$WorkerServiceName'").StartMode
  Add-Row "Eski servis $WorkerServiceName" $(if ($svc.Status -eq 'Stopped' -and $start -eq 'Disabled') {'GECTI'} else {'KALDI'}) "Durum=$($svc.Status), Baslatma=$start"
}

# --- Additional runtime permissions (see the Requirements and permissions page) ---
function Test-E2PModify([string]$Path, [string]$Identity) {
  if (-not (Test-Path $Path)) { return $null }
  $m = [Security.AccessControl.FileSystemRights]::Modify
  [bool](Get-Acl $Path | ForEach-Object Access | Where-Object {
    $_.AccessControlType -eq 'Allow' -and "$($_.IdentityReference)" -ieq $Identity -and ($_.FileSystemRights -band $m) -eq $m })
}
if ($site -and $id) {
  # Registry: in 4.1.13 and earlier the offline license copy is written to HKLM\SOFTWARE\Easy2Patch (event 3720)
  if ($id -ieq 'NT AUTHORITY\SYSTEM') { Add-Row 'Lisans kopyasi kayit defteri yazma' 'GECTI' 'LocalSystem yazabilir' }
  elseif (-not (Test-Path 'HKLM:\SOFTWARE\Easy2Patch')) { Add-Row 'Lisans kopyasi kayit defteri yazma' 'UYARI' 'HKLM\SOFTWARE\Easy2Patch yok; 4.1.13 ve oncesinde havuz kimligi olusturamaz (olay 3720). 4.1.14 ve sonrasinda gerekmez' }
  else {
    $rk = Get-Acl 'HKLM:\SOFTWARE\Easy2Patch' | ForEach-Object Access | Where-Object {
      $_.AccessControlType -eq 'Allow' -and "$($_.IdentityReference)" -ieq $id -and ($_.RegistryRights -band [Security.AccessControl.RegistryRights]::SetValue) }
    Add-Row 'Lisans kopyasi kayit defteri yazma' $(if ($rk) {'GECTI'} else {'UYARI'}) "$id (grup uzerinden verildiyse uyari normaldir; 4.1.14 ve sonrasinda gerekmez)"
  }
  # Folders
  foreach ($d in 'Logs','App_Data','Download') {
    $r = Test-E2PModify (Join-Path $sitePath $d) $id
    if ($null -eq $r) { Add-Row "Klasor $d" 'UYARI' 'Klasor yok' }
    else { Add-Row "Klasor $d Modify" $(if ($r) {'GECTI'} else {'UYARI'}) "$id (grup uzerinden verildiyse uyari normaldir)" }
  }
}
# Event Log source
try { $src = [Diagnostics.EventLog]::SourceExists('Easy2Patch'); $log = if ($src) { [Diagnostics.EventLog]::LogNameFromSourceName('Easy2Patch','.') } }
catch { $src = $null }
Add-Row 'Event Log kaynagi Easy2Patch' $(if ($log -eq 'Easy2Patch') {'GECTI'} elseif ($null -eq $src) {'UYARI'} else {'KALDI'}) $(if ($null -eq $src) {'okunamadi (yonetici olarak calistirin)'} elseif ($log) {"gunluk=$log"} else {'kayitli degil'})
# Code signing certificate (if a thumbprint is given)
if ($SigningThumbprint) {
  $tp = ($SigningThumbprint -replace '[^0-9A-Fa-f]','').ToUpperInvariant()
  $c = Get-ChildItem Cert:\LocalMachine\My, Cert:\LocalMachine\TrustedPublisher -ErrorAction SilentlyContinue | Where-Object { $_.Thumbprint -eq $tp -and $_.HasPrivateKey } | Select-Object -First 1
  Add-Row 'Kod imzalama sertifikasi (ozel anahtarli)' $(if ($c) {'GECTI'} else {'KALDI'}) $(if ($c) {"bitis $($c.NotAfter.ToString('yyyy-MM-dd'))"} else {'bulunamadi; ozel anahtar izni icin 5. bolum'})
}
# Outbound access (connection test only; nothing is sent)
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

Fix the `KALDI` rows in the output with the script in the related section and run the check again. For an explanation of each permission and symptom, see the [Requirements and permissions](gereksinimler-ve-izinler.md) page. For details on report export problems, see the [Exporting and printing](../raporlar/disa-aktarma.md) page.

## 8. WSUS SSL prerequisite check (read-only)

Before using the [WSUS SSL](../ayarlar/yonetim/wsus-ssl.md) page, you can do a quick check on the Easy2Patch server (and the WSUS server). The page's **Pre-check** step does the same checks itself; the commands change nothing. Write your own WSUS server name in place of `WSUS01.contoso.local`. Explanation of requirements: [Requirements and permissions › WSUS SSL](gereksinimler-ve-izinler.md#12-wsus-ssl).

```powershell
# --- Change ---
$WsusFqdn = 'WSUS01.contoso.local'
$SslPort  = 8531
# ------------------
# On the Easy2Patch server: remote connection, ports, ConfigMgr console, name resolution
Test-WSMan $WsusFqdn                                            # WinRM listener (if WSUS is remote)
Test-NetConnection $WsusFqdn -Port 5985 -InformationLevel Quiet # WinRM HTTP (5986 for HTTPS)
Test-NetConnection $WsusFqdn -Port $SslPort -InformationLevel Quiet   # WSUS SSL port (8531)
Resolve-DnsName $WsusFqdn | Select-Object Name, IPAddress
if ($env:SMS_ADMIN_UI_PATH) { "ConfigMgr konsolu: $env:SMS_ADMIN_UI_PATH" } else { Write-Warning 'ConfigMgr konsolu bulunamadi (SMS_ADMIN_UI_PATH bos); yalniz SCCM adimlari icin gerekli.' }

# On the WSUS server: server authentication certificates with a private key, and downstream WSUS servers
Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.HasPrivateKey -and ($_.EnhancedKeyUsageList.ObjectId -contains '1.3.6.1.5.5.7.3.1') } |
  Select-Object Subject, Thumbprint, NotAfter, @{n='SAN';e={($_.DnsNameList.Unicode) -join ', '}}
(Get-WsusServer).GetDownstreamServers() | Select-Object FullDomainName
```

To test HTTPS from the Easy2Patch server after switching to SSL (fails if the certificate chain is not trusted on this server):

```powershell
Invoke-WebRequest "https://$($WsusFqdn):$SslPort/ClientWebService/client.asmx" -UseBasicParsing | Select-Object StatusCode
```
