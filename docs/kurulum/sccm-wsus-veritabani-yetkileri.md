# SCCM ve WSUS veritabanı yetkileri

[English](../../docs-en/kurulum/sccm-wsus-veritabani-yetkileri.md)

Bu sayfa, Easy2Patch'in SCCM site veritabanında (`CM_<site kodu>`) ve WSUS veritabanında (`SUSDB`) ihtiyaç duyduğu yetkileri ve bunları kurulum düzeninize göre veren SQL betiğini içerir. Easy2Patch'in kendi veritabanı için [Gereksinimler ve izinler](gereksinimler-ve-izinler.md#6-sql-server) sayfasına bakın.

## Gereken yetkiler

| Veritabanı | Yetki | Tür | Gerekli mi | Ne için |
|---|---|---|---|---|
| `CM_<site kodu>` | `db_datareader` | Okuma | Evet | Raporlar, envanter, dağıtım durumu |
| `CM_<site kodu>` | `dbo.fn_ListLatestApplicationCIs` üzerinde `SELECT` | Okuma | Evet | Uygulama listesi ve uygulama raporları |
| `CM_<site kodu>` | `VIEW DATABASE STATE` | Durum okuma | Önerilir | Tablo boyutları |
| `SUSDB` | `db_datareader` | Okuma | Evet | WSUS raporları, ön koşul denetimi, yayın doğrulaması |
| `SUSDB` | `dbo.tbUpdate` tablosunun yalnız `IsLocallyPublished` sütununda `UPDATE` | **Yazma** | WSUS, Easy2Patch ile aynı sunucudaysa evet | Yayından sonra güncellemenin WSUS'taki yerel yayın durumu |
| `SUSDB` | `dbo.fnGetNextDailyRunTime` üzerinde `EXECUTE` | Çalıştırma | Önerilir | WSUS envanterinde sonraki eşitleme zamanı |
| `SUSDB` | `VIEW DATABASE STATE` | Durum okuma | Önerilir | Tablo boyutları |
| `msdb` | `dbo.backupset` üzerinde `SELECT` | Okuma | İsteğe bağlı | SUSDB yedek bilgisi |
| SQL Server | `VIEW SERVER STATE` | Durum okuma | Önerilir | SCCM envanter raporundaki sunucu bilgisi (yoksa olay **3348**) |

`db_owner`, `db_datawriter` ve `sysadmin` gerekmez. Easy2Patch SCCM veritabanına yazmaz; SCCM değişiklikleri SMS Provider üzerinden yapılır. SUSDB'de SQL ile yalnız yukarıdaki sütun güncellenir; yayınlama, onay, temizlik ve sertifika işlemleri WSUS yönetim arabirimiyle yapılır.

SUSDB'deki güncelleme her zaman `Easy2Patch` uygulama havuzunun **Windows hesabıyla** yapılır. Bağlantı ayarlarında SQL kimlik doğrulaması seçili olsa bile SQL hesabı bu iş için kullanılmaz. Yetki yoksa olay **5141** yazılır.

## WSUS ile aynı sunucuda LocalSystem kullanmayın

> [!WARNING]
> WSUS ve Easy2Patch aynı sunucudaysa `Easy2Patch` havuzu için **gMSA ya da ayrı bir etki alanı hesabı** kullanın. LocalSystem gibi ortak bir kimliğin SUSDB'deki kullanıcısını, rollerini ya da veritabanı sahipliğini değiştirmek WSUS'un kendi erişimini bozabilir.

Aynı kimlik iki yerde kullanıldığında yetkiler ayrılamaz:

| Hesap | SUSDB'de kim olabilir |
|---|---|
| `NT AUTHORITY\SYSTEM` | LocalSystem. Sunucudaki başka hizmetler de bu kimlikle çalışır; SUSDB'nin sahibi (`dbo`) olabilir. |
| `NT AUTHORITY\NETWORK SERVICE` | WSUS'un aynı sunucudaki SUSDB'ye bağlandığı hesap. |
| `ETKIALANI\SUNUCU$` | WSUS sunucusunun bilgisayar hesabı. SUSDB başka sunucudaysa WSUS bu hesapla bağlanır; aynı sunucudaki LocalSystem havuzu da SQL Server'da bu hesap olarak görünür. |

Aşağıdaki betik bu hesapları tanır. SUSDB'nin bulunduğu SQL Server'da böyle bir hesap için varsayılan olarak **hiçbir şeyi değiştirmez**, yalnız eksik yetkiyi gösterir. Bu hesaplar için şunları yapmayın:

* SUSDB'nin sahibini değiştirmeyin.
* SUSDB'deki kullanıcıyı silip yeniden oluşturmayın, `webService` rolünden çıkarmayın.
* `DENY` kullanmayın; aynı kimlikle çalışan WSUS'u da engeller.

## Senaryonuzu seçin

Hesap adı, SQL Server'ın Easy2Patch'i nasıl gördüğüne bağlıdır. LocalSystem aynı sunucudaki SQL'e `NT AUTHORITY\SYSTEM`, başka sunucudaki SQL'e bilgisayar hesabı olarak bağlanır. Etki alanı hesabı ve gMSA her yerde kendi adıyla görünür.

| Düzen | Havuz kimliği | `@Hesap` | `@SusdbYazma` | Not |
|---|---|---|---|---|
| **Tek sunucu:** Easy2Patch, WSUS ve SQL aynı sunucuda | gMSA | `ETKIALANI\gmsa-e2p$` | 1 | Önerilen |
| | Etki alanı hesabı | `ETKIALANI\svc-e2p` | 1 | Önerilen |
| | LocalSystem | `NT AUTHORITY\SYSTEM` | 1 | WSUS ile ortak olabilir; önce yukarıdaki uyarıyı okuyun |
| **SQL ayrı:** Easy2Patch ve WSUS aynı, SQL başka sunucuda | gMSA | `ETKIALANI\gmsa-e2p$` | 1 | Önerilen |
| | Etki alanı hesabı | `ETKIALANI\svc-e2p` | 1 | Önerilen |
| | LocalSystem | `ETKIALANI\SUNUCU$` | 1 | WSUS'un kendi SQL hesabıdır |
| **Dağıtık:** WSUS, SCCM ve SQL başka sunucularda | gMSA | `ETKIALANI\gmsa-e2p$` | 0 | Önerilen |
| | Etki alanı hesabı | `ETKIALANI\svc-e2p` | 0 | Önerilen |
| | LocalSystem | `ETKIALANI\E2PSUNUCU$` | 0 | WSUS'un hesabı değildir; kullanılabilir |

* Bilgisayar hesabı ve gMSA adının sonundaki `$` işaretini unutmayın.
* `CM_<site kodu>` ve `SUSDB` farklı SQL Server'lardaysa betiği **ikisinde de** çalıştırın; bulunmayan veritabanı atlanır. LocalSystem kullanıyorsanız her sunucuda `@Hesap` değerini o sunucuya göre yazın.

`@SusdbYazma` değerinden emin değilseniz Easy2Patch sunucusunda şunu çalıştırın. `SqlServerName` ve `SqlDatabaseName` doluysa `1`, anahtar yoksa `0` yazın:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Update Services\Server\Setup' -ErrorAction SilentlyContinue |
  Select-Object SqlServerName, SqlDatabaseName
```

### Hazır ayar blokları

Betiğin başındaki **AYARLAR** bölümünü senaryonuzdaki blokla değiştirin; hesap ve veritabanı adlarını kendi ortamınıza göre yazın.

**Tek sunucu ya da SQL ayrı, gMSA:**

```sql
DECLARE @Hesap            sysname = N'ETKIALANI\gmsa-e2p$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Tek sunucu ya da SQL ayrı, etki alanı hesabı:**

```sql
DECLARE @Hesap            sysname = N'ETKIALANI\svc-e2p';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Tek sunucu, LocalSystem:**

```sql
DECLARE @Hesap            sysname = N'NT AUTHORITY\SYSTEM';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**SQL ayrı, LocalSystem:**

```sql
DECLARE @Hesap            sysname = N'ETKIALANI\SUNUCU$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Dağıtık, gMSA:**

```sql
DECLARE @Hesap            sysname = N'ETKIALANI\gmsa-e2p$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 0;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Dağıtık, etki alanı hesabı:**

```sql
DECLARE @Hesap            sysname = N'ETKIALANI\svc-e2p';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 0;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Dağıtık, LocalSystem:**

```sql
DECLARE @Hesap            sysname = N'ETKIALANI\E2PSUNUCU$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 0;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

### Özel durumlar

* **SQL kimlik doğrulaması:** Bağlantı ayarlarındaki SQL hesabı için betiği `@SusdbYazma = 0` ile çalıştırın; oturum SQL Server'da önceden bulunmalıdır. `@SusdbYazma` sizin düzeninizde `1` ise betiği havuzun Windows hesabı için bir kez daha `1` ile çalıştırın.
* **Windows Internal Database (WID):** WSUS sunucusunda SQL Server Management Studio'yu yönetici olarak açın ve `\\.\pipe\MICROSOFT##WID\tsql\query` adresine bağlanın. WID'ye başka sunucudan bağlanılamaz.
* **Havuzun kendi kimliği (ApplicationPoolIdentity):** Aynı sunucudaki SQL'de `IIS APPPOOL\Easy2Patch`, başka sunucudaki SQL'de bilgisayar hesabını yazın.

## Yetki betiği

1. SUSDB'nin yedeğini alın.
2. Betiği `@Uygula = 0` ile çalıştırın; yalnız durumu gösterir.
3. Sonuç uygunsa `@Uygula = 1` yapıp yeniden çalıştırın.
4. Betik bir şey verdiyse **Geri alma betiği** çıktısını saklayın.

```sql
/* Easy2Patch - SCCM ve WSUS veritabani yetkileri
   sysadmin yetkili bir hesapla, veritabaninin bulundugu HER SQL Server'da bir kez calistirin.
   Bu sunucuda olmayan veritabani atlanir. Yalniz EKSIK yetki verilir; mevcut yetki, rol ve sahiplik degistirilmez. */
SET NOCOUNT ON;

/* ===== AYARLAR: senaryo tablosundaki degerleri yazin ===== */
DECLARE @Hesap            sysname = N'ETKIALANI\hesap';  -- Easy2Patch'in SQL Server'da gorunen hesabi
DECLARE @CmVeritabani     sysname = N'CM_XXX';           -- SCCM yoksa N''
DECLARE @SusdbVeritabani  sysname = N'SUSDB';            -- WSUS yoksa N''
DECLARE @SusdbYazma       bit = 1;  -- 1: WSUS, Easy2Patch ile ayni sunucuda   0: degil / yalniz okuma hesabi
DECLARE @WsusKimligiOnayi bit = 0;  -- 1: hesap WSUS ile ortak olsa da SUSDB'de eksik yetkiyi ver
DECLARE @Uygula           bit = 0;  -- 0: yalniz goster   1: uygula
/* ========================================================= */

DECLARE @sql nvarchar(max), @exec nvarchar(300), @msg nvarchar(2000), @geriAl nvarchar(max) = N'';
DECLARE @sid varbinary(85) = SUSER_SID(@Hesap), @q nvarchar(260) = QUOTENAME(@Hesap);
DECLARE @lit nvarchar(300) = N'N''' + REPLACE(@Hesap, N'''', N'''''') + N'''';

IF IS_SRVROLEMEMBER(N'sysadmin') <> 1
BEGIN RAISERROR(N'Bu betik sysadmin yetkisi ister. Hicbir sey degistirilmedi.', 16, 1); RETURN; END;
IF @sid IS NULL
BEGIN RAISERROR(N'Hesap bulunamadi: %s. Adi denetleyin. Hicbir sey degistirilmedi.', 16, 1, @Hesap); RETURN; END;

/* Hesap WSUS ile ortak mi? SYSTEM, NETWORK SERVICE ya da SUSDB'de webService rolu olan hesap (or. ETKIALANI\SUNUCU$) */
DECLARE @ortak bit = CASE WHEN @sid IN (0x010100000000000512000000, 0x010100000000000514000000) THEN 1 ELSE 0 END;
IF @ortak = 0 AND DB_ID(@SusdbVeritabani) IS NOT NULL
BEGIN
    SET @exec = QUOTENAME(@SusdbVeritabani) + N'.sys.sp_executesql';
    EXEC @exec N'IF EXISTS (SELECT 1 FROM sys.database_role_members m
                   JOIN sys.database_principals r ON r.principal_id = m.role_principal_id
                   JOIN sys.database_principals u ON u.principal_id = m.member_principal_id
                   WHERE r.name = N''webService'' AND u.sid = @sid) SET @o = 1;',
         N'@sid varbinary(85), @o bit OUTPUT', @sid = @sid, @o = @ortak OUTPUT;
END;

DECLARE @is TABLE (Sira int IDENTITY PRIMARY KEY, Db sysname, Yetki nvarchar(100), Denetim nvarchar(400),
                   Ver nvarchar(400), Al nvarchar(400), Nesne nvarchar(200) NULL, Sonuc nvarchar(100) NULL);
INSERT @is (Db, Yetki, Denetim, Ver, Al, Nesne) VALUES
 (N'master', N'VIEW SERVER STATE', N'HAS_PERMS_BY_NAME(NULL, NULL, N''VIEW SERVER STATE'')',
    N'GRANT VIEW SERVER STATE TO {U}', N'REVOKE VIEW SERVER STATE FROM {U}', NULL),
 (@CmVeritabani, N'Okuma (db_datareader)', N'HAS_PERMS_BY_NAME(DB_NAME(), N''DATABASE'', N''SELECT'')',
    N'ALTER ROLE [db_datareader] ADD MEMBER {U}', N'ALTER ROLE [db_datareader] DROP MEMBER {U}', NULL),
 (@CmVeritabani, N'fn_ListLatestApplicationCIs okuma', N'HAS_PERMS_BY_NAME(N''dbo.fn_ListLatestApplicationCIs'', N''OBJECT'', N''SELECT'')',
    N'GRANT SELECT ON OBJECT::dbo.fn_ListLatestApplicationCIs TO {U}', N'REVOKE SELECT ON OBJECT::dbo.fn_ListLatestApplicationCIs FROM {U}', N'dbo.fn_ListLatestApplicationCIs'),
 (@CmVeritabani, N'VIEW DATABASE STATE', N'HAS_PERMS_BY_NAME(DB_NAME(), N''DATABASE'', N''VIEW DATABASE STATE'')',
    N'GRANT VIEW DATABASE STATE TO {U}', N'REVOKE VIEW DATABASE STATE FROM {U}', NULL),
 (@SusdbVeritabani, N'Okuma (db_datareader)', N'HAS_PERMS_BY_NAME(DB_NAME(), N''DATABASE'', N''SELECT'')',
    N'ALTER ROLE [db_datareader] ADD MEMBER {U}', N'ALTER ROLE [db_datareader] DROP MEMBER {U}', NULL),
 (@SusdbVeritabani, N'tbUpdate.IsLocallyPublished yazma', N'HAS_PERMS_BY_NAME(N''dbo.tbUpdate'', N''OBJECT'', N''UPDATE'', N''IsLocallyPublished'', N''COLUMN'')',
    N'GRANT UPDATE ON OBJECT::dbo.tbUpdate (IsLocallyPublished) TO {U}', N'REVOKE UPDATE ON OBJECT::dbo.tbUpdate (IsLocallyPublished) FROM {U}', N'dbo.tbUpdate'),
 (@SusdbVeritabani, N'fnGetNextDailyRunTime calistirma', N'HAS_PERMS_BY_NAME(N''dbo.fnGetNextDailyRunTime'', N''OBJECT'', N''EXECUTE'')',
    N'GRANT EXECUTE ON OBJECT::dbo.fnGetNextDailyRunTime TO {U}', N'REVOKE EXECUTE ON OBJECT::dbo.fnGetNextDailyRunTime FROM {U}', N'dbo.fnGetNextDailyRunTime'),
 (@SusdbVeritabani, N'VIEW DATABASE STATE', N'HAS_PERMS_BY_NAME(DB_NAME(), N''DATABASE'', N''VIEW DATABASE STATE'')',
    N'GRANT VIEW DATABASE STATE TO {U}', N'REVOKE VIEW DATABASE STATE FROM {U}', NULL),
 (N'msdb', N'Yedek bilgisi okuma (istege bagli)', N'HAS_PERMS_BY_NAME(N''dbo.backupset'', N''OBJECT'', N''SELECT'')',
    N'GRANT SELECT ON OBJECT::dbo.backupset TO {U}', N'REVOKE SELECT ON OBJECT::dbo.backupset FROM {U}', N'dbo.backupset');
DELETE @is WHERE Db = N'' OR DB_ID(Db) IS NULL OR (@SusdbYazma = 0 AND Yetki LIKE N'tbUpdate%')
    OR (Db = N'msdb' AND DB_ID(@SusdbVeritabani) IS NULL);
IF NOT EXISTS (SELECT 1 FROM @is WHERE Db NOT IN (N'master', N'msdb'))
BEGIN RAISERROR(N'Bu SQL Server''da belirtilen veritabani yok. Hicbir sey degistirilmedi.', 16, 1); RETURN; END;

DECLARE @i int = 1, @n int = (SELECT MAX(Sira) FROM @is), @db sysname, @den nvarchar(400), @ver nvarchar(400), @al nvarchar(400),
        @nesne nvarchar(200), @var int, @user sysname, @sonuc nvarchar(100);
WHILE @i <= @n
BEGIN
    SET @db = NULL;
    SELECT @db = Db, @den = Denetim, @ver = Ver, @al = Al, @nesne = Nesne FROM @is WHERE Sira = @i;
    IF @db IS NOT NULL
    BEGIN
        SELECT @exec = QUOTENAME(@db) + N'.sys.sp_executesql', @var = NULL, @user = NULL, @sonuc = NULL;
        IF @nesne IS NOT NULL AND OBJECT_ID(QUOTENAME(@db) + N'.' + @nesne) IS NULL SET @sonuc = N'ATLANDI: nesne yok';
        ELSE
        BEGIN
            /* Etkin yetki: hesabin gruplari, sysadmin ve dbo dahil. Olculemezse NULL kalir. */
            BEGIN TRY
                SET @sql = N'EXECUTE AS LOGIN = ' + @lit + N'; SET @v = ' + @den + N'; REVERT;';
                EXEC @exec @sql, N'@v int OUTPUT', @v = @var OUTPUT;
            END TRY
            BEGIN CATCH SET @var = NULL; END CATCH;

            IF @var = 1 SET @sonuc = N'VAR: degisiklik yok';
            ELSE IF @ortak = 1 AND @WsusKimligiOnayi = 0 AND DB_ID(@SusdbVeritabani) IS NOT NULL
                SET @sonuc = N'EKSIK ya da olculemedi: hesap WSUS ile ortak, DOKUNULMADI';
            ELSE IF @Uygula = 0 SET @sonuc = N'EKSIK: verilecek';
            ELSE
            BEGIN TRY
                IF SUSER_ID(@Hesap) IS NULL
                BEGIN
                    SET @sql = N'CREATE LOGIN ' + @q + N' FROM WINDOWS'; EXEC (@sql);
                    SET @geriAl = N'USE [master]; DROP LOGIN ' + @q + N';' + NCHAR(13) + NCHAR(10) + @geriAl;
                END;
                IF @db = N'master' SET @user = @Hesap;
                ELSE
                BEGIN
                    EXEC @exec N'SELECT @u = name FROM sys.database_principals WHERE sid = @sid', N'@sid varbinary(85), @u sysname OUTPUT', @sid = @sid, @u = @user OUTPUT;
                    IF @user IS NULL
                    BEGIN
                        SET @sql = N'CREATE USER ' + @q + N' FOR LOGIN ' + @q; EXEC @exec @sql; SET @user = @Hesap;
                        SET @geriAl = N'USE ' + QUOTENAME(@db) + N'; DROP USER ' + @q + N';' + NCHAR(13) + NCHAR(10) + @geriAl;
                    END;
                END;
                SET @sql = REPLACE(@ver, N'{U}', QUOTENAME(@user)); EXEC @exec @sql;
                SET @geriAl = N'USE ' + QUOTENAME(@db) + N'; ' + REPLACE(@al, N'{U}', QUOTENAME(@user)) + N';' + NCHAR(13) + NCHAR(10) + @geriAl;
                SET @sonuc = N'VERILDI';
            END TRY
            BEGIN CATCH
                SET @msg = ERROR_MESSAGE(); SET @sonuc = N'HATA';
                RAISERROR(N'%s: %s', 10, 1, @db, @msg) WITH NOWAIT;
            END CATCH;
        END;
        UPDATE @is SET Sonuc = @sonuc WHERE Sira = @i;
    END;
    SET @i += 1;
END;

SELECT @Hesap AS Hesap, CASE @ortak WHEN 1 THEN N'Evet' ELSE N'Hayir' END AS [WSUS ile ortak], Db AS Veritabani, Yetki, Sonuc FROM @is ORDER BY Sira;
IF @geriAl <> N'' SELECT @geriAl AS [Geri alma betigi (saklayin)];
IF @Uygula = 0 PRINT N'Yalniz gosterildi. Uygulamak icin @Uygula = 1 yapin.';
```

### Sonucu okuma

| Sonuç | Anlamı |
|---|---|
| `VAR: degisiklik yok` | Hesap bu yetkiye zaten sahip (doğrudan, grup üyeliğiyle ya da `sysadmin` / `dbo` olarak). |
| `EKSIK: verilecek` | `@Uygula = 1` ile verilecek. |
| `VERILDI` | Yetki verildi. |
| `EKSIK ya da olculemedi: hesap WSUS ile ortak, DOKUNULMADI` | Hesap WSUS ile ortak olabilir; hiçbir şey değiştirilmedi. |
| `ATLANDI: nesne yok` | Bu nesne veritabanında yok. |
| `HATA` | Yetki verilemedi; nedeni **Messages** sekmesindedir. |

**"DOKUNULMADI" çıkarsa:** `Easy2Patch` havuzunu gMSA'ya ya da ayrı bir etki alanı hesabına geçirip betiği o hesapla çalıştırın. Yeni hesabın diğer izinleri için [Gereksinimler ve izinler](gereksinimler-ve-izinler.md) sayfasına bakın. Hesabı değiştiremiyorsanız `@WsusKimligiOnayi = 1` ile yalnız eksik yetkiler eklenir; mevcut kullanıcı, rol ve sahiplik yine değişmez. Bunu SUSDB yedeği aldıktan sonra ve bakım zamanında yapın.

## WSUS'u denetleyin

Betikten önce ve sonra WSUS sunucusunda yönetici PowerShell ile çalıştırın:

```powershell
Get-Service WsusService
& "$env:ProgramFiles\Update Services\Tools\wsusutil.exe" checkhealth
Start-Sleep -Seconds 30
Get-WinEvent -FilterHashtable @{ LogName='Application'; ProviderName='Windows Server Update Services'; StartTime=(Get-Date).AddMinutes(-5) } |
  Select-Object TimeCreated, Id, LevelDisplayName, Message | Format-List
```

WSUS konsolunun açıldığını da doğrulayın. Betikten sonra yeni bir hata çıkarsa geri alma betiğini çalıştırın. Ardından Easy2Patch'te **Ayarlar › Bağlantı Ayarları › Veritabanı** sayfasında **Sına** ile bağlantıları deneyin ve bir WSUS yayınından sonra [Kayıtlar](../kayitlar/README.md) sayfasında **5141** olayının oluşmadığını denetleyin.
