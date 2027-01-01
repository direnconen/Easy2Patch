# SCCM and WSUS database permissions

[Türkçe](../../docs/kurulum/sccm-wsus-veritabani-yetkileri.md)

This page contains the permissions that Easy2Patch needs on the SCCM site database (`CM_<site code>`) and the WSUS database (`SUSDB`), and the SQL script that grants them according to your installation layout. For the Easy2Patch database itself, see the [Requirements and permissions](gereksinimler-ve-izinler.md#6-sql-server) page.

## Required permissions

| Database | Permission | Type | Required | What for |
|---|---|---|---|---|
| `CM_<site code>` | `db_datareader` | Read | Yes | Reports, inventory, deployment status |
| `CM_<site code>` | `SELECT` on `dbo.fn_ListLatestApplicationCIs` | Read | Yes | Application list and application reports |
| `CM_<site code>` | `VIEW DATABASE STATE` | State read | Recommended | Table sizes |
| `SUSDB` | `db_datareader` | Read | Yes | WSUS reports, prerequisite check, publish verification |
| `SUSDB` | `UPDATE` on only the `IsLocallyPublished` column of the `dbo.tbUpdate` table | **Write** | Yes if WSUS is on the same server as Easy2Patch | Local publishing state of the update in WSUS after publishing |
| `SUSDB` | `EXECUTE` on `dbo.fnGetNextDailyRunTime` | Execute | Recommended | Next synchronization time in the WSUS inventory |
| `SUSDB` | `VIEW DATABASE STATE` | State read | Recommended | Table sizes |
| `msdb` | `SELECT` on `dbo.backupset` | Read | Optional | SUSDB backup information |
| SQL Server | `VIEW SERVER STATE` | State read | Recommended | Server information in the SCCM inventory report (event **3348** if missing) |

`db_owner`, `db_datawriter` and `sysadmin` are not needed. Easy2Patch does not write to the SCCM database; SCCM changes are made through the SMS Provider. In SUSDB, only the column above is updated with SQL; publishing, approval, cleanup and certificate operations are done with the WSUS management interface.

The update in SUSDB is always made with the **Windows account** of the `Easy2Patch` application pool. Even if SQL authentication is selected in the connection settings, the SQL account is not used for this. Without the permission, event **5141** is written.

## Do not use LocalSystem on the same server as WSUS

> [!WARNING]
> If WSUS and Easy2Patch are on the same server, use a **gMSA or a separate domain account** for the `Easy2Patch` pool. Changing the SUSDB user, roles or database ownership of a shared identity such as LocalSystem can break WSUS's own access.

When the same identity is used in two places, the permissions cannot be separated:

| Account | Who it can be in SUSDB |
|---|---|
| `NT AUTHORITY\SYSTEM` | LocalSystem. Other services on the server also run with this identity; it can be the owner (`dbo`) of SUSDB. |
| `NT AUTHORITY\NETWORK SERVICE` | The account WSUS uses to connect to SUSDB on the same server. |
| `DOMAIN\SERVER$` | Computer account of the WSUS server. If SUSDB is on another server, WSUS connects with this account; a LocalSystem pool on the same server also appears to SQL Server as this account. |

The script below recognizes these accounts. By default, on the SQL Server that holds SUSDB, it **changes nothing** for such an account and only shows the missing permission. Do not do the following for these accounts:

* Do not change the owner of SUSDB.
* Do not delete and recreate the user in SUSDB, and do not remove it from the `webService` role.
* Do not use `DENY`; it also blocks WSUS, which runs with the same identity.

## Select your scenario

The account name depends on how SQL Server sees Easy2Patch. LocalSystem connects to SQL on the same server as `NT AUTHORITY\SYSTEM`, and to SQL on another server as the computer account. A domain account and a gMSA appear with their own names everywhere.

| Layout | Pool identity | `@Hesap` | `@SusdbYazma` | Note |
|---|---|---|---|---|
| **Single server:** Easy2Patch, WSUS and SQL on the same server | gMSA | `DOMAIN\gmsa-e2p$` | 1 | Recommended |
| | Domain account | `DOMAIN\svc-e2p` | 1 | Recommended |
| | LocalSystem | `NT AUTHORITY\SYSTEM` | 1 | May be shared with WSUS; read the warning above first |
| **SQL separate:** Easy2Patch and WSUS together, SQL on another server | gMSA | `DOMAIN\gmsa-e2p$` | 1 | Recommended |
| | Domain account | `DOMAIN\svc-e2p` | 1 | Recommended |
| | LocalSystem | `DOMAIN\SERVER$` | 1 | This is WSUS's own SQL account |
| **Distributed:** WSUS, SCCM and SQL on other servers | gMSA | `DOMAIN\gmsa-e2p$` | 0 | Recommended |
| | Domain account | `DOMAIN\svc-e2p` | 0 | Recommended |
| | LocalSystem | `DOMAIN\E2PSERVER$` | 0 | Not the WSUS account; can be used |

* Do not forget the `$` sign at the end of the computer account and gMSA name.
* If `CM_<site code>` and `SUSDB` are on different SQL Servers, run the script on **both**; a database that is not found is skipped. If you use LocalSystem, write the `@Hesap` value on each server for that server.

If you are not sure of the `@SusdbYazma` value, run this on the Easy2Patch server. Write `1` if `SqlServerName` and `SqlDatabaseName` are filled, `0` if the key does not exist:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Update Services\Server\Setup' -ErrorAction SilentlyContinue |
  Select-Object SqlServerName, SqlDatabaseName
```

### Ready-made setting blocks

Replace the settings section at the top of the script (marked `AYARLAR`) with the block for your scenario; write the account and database names for your environment.

**Single server or SQL separate, gMSA:**

```sql
DECLARE @Hesap            sysname = N'DOMAIN\gmsa-e2p$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Single server or SQL separate, domain account:**

```sql
DECLARE @Hesap            sysname = N'DOMAIN\svc-e2p';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Single server, LocalSystem:**

```sql
DECLARE @Hesap            sysname = N'NT AUTHORITY\SYSTEM';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**SQL separate, LocalSystem:**

```sql
DECLARE @Hesap            sysname = N'DOMAIN\SERVER$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 1;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Distributed, gMSA:**

```sql
DECLARE @Hesap            sysname = N'DOMAIN\gmsa-e2p$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 0;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Distributed, domain account:**

```sql
DECLARE @Hesap            sysname = N'DOMAIN\svc-e2p';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 0;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

**Distributed, LocalSystem:**

```sql
DECLARE @Hesap            sysname = N'DOMAIN\E2PSERVER$';
DECLARE @CmVeritabani     sysname = N'CM_XXX';
DECLARE @SusdbVeritabani  sysname = N'SUSDB';
DECLARE @SusdbYazma       bit = 0;
DECLARE @WsusKimligiOnayi bit = 0;
DECLARE @Uygula           bit = 0;
```

### Special cases

* **SQL authentication:** For the SQL account in the connection settings, run the script with `@SusdbYazma = 0`; the login must already exist on SQL Server. If `@SusdbYazma` is `1` in your layout, run the script once more with `1` for the pool's Windows account.
* **Windows Internal Database (WID):** On the WSUS server, open SQL Server Management Studio as administrator and connect to `\\.\pipe\MICROSOFT##WID\tsql\query`. WID cannot be reached from another server.
* **The pool's own identity (ApplicationPoolIdentity):** For SQL on the same server write `IIS APPPOOL\Easy2Patch`; for SQL on another server write the computer account.

## Permission script

1. Back up SUSDB.
2. Run the script with `@Uygula = 0`; it only shows the state.
3. If the result is right, set `@Uygula = 1` and run it again.
4. If the script granted anything, keep the output of the rollback script (the `Geri alma betigi (saklayin)` result set).

```sql
/* Easy2Patch - SCCM and WSUS database permissions
   Run once with a sysadmin account on EVERY SQL Server that holds one of the databases.
   A database that is not on this server is skipped. Only MISSING permissions are granted; existing permissions, roles and ownership are not changed. */
SET NOCOUNT ON;

/* ===== SETTINGS (AYARLAR): write the values from the scenario table ===== */
DECLARE @Hesap            sysname = N'DOMAIN\account';  -- account of Easy2Patch as seen by SQL Server
DECLARE @CmVeritabani     sysname = N'CM_XXX';           -- N'' if there is no SCCM
DECLARE @SusdbVeritabani  sysname = N'SUSDB';            -- N'' if there is no WSUS
DECLARE @SusdbYazma       bit = 1;  -- 1: WSUS on the same server as Easy2Patch   0: not / read-only account
DECLARE @WsusKimligiOnayi bit = 0;  -- 1: grant missing permissions in SUSDB even if the account is shared with WSUS
DECLARE @Uygula           bit = 0;  -- 0: show only   1: apply
/* ========================================================= */

DECLARE @sql nvarchar(max), @exec nvarchar(300), @msg nvarchar(2000), @geriAl nvarchar(max) = N'';
DECLARE @sid varbinary(85) = SUSER_SID(@Hesap), @q nvarchar(260) = QUOTENAME(@Hesap);
DECLARE @lit nvarchar(300) = N'N''' + REPLACE(@Hesap, N'''', N'''''') + N'''';

IF IS_SRVROLEMEMBER(N'sysadmin') <> 1
BEGIN RAISERROR(N'Bu betik sysadmin yetkisi ister. Hicbir sey degistirilmedi.', 16, 1); RETURN; END;
IF @sid IS NULL
BEGIN RAISERROR(N'Hesap bulunamadi: %s. Adi denetleyin. Hicbir sey degistirilmedi.', 16, 1, @Hesap); RETURN; END;

/* Is the account shared with WSUS? SYSTEM, NETWORK SERVICE or an account with the webService role in SUSDB (e.g. DOMAIN\SERVER$) */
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
            /* Effective permission: including the account's groups, sysadmin and dbo. Stays NULL if it cannot be measured. */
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

### Reading the result

The script prints its results in Turkish (without Turkish characters):

| Result | Meaning |
|---|---|
| `VAR: degisiklik yok` | The account already has this permission (directly, through group membership, or as `sysadmin` / `dbo`). No change. |
| `EKSIK: verilecek` | Missing; will be granted with `@Uygula = 1`. |
| `VERILDI` | The permission was granted. |
| `EKSIK ya da olculemedi: hesap WSUS ile ortak, DOKUNULMADI` | Missing or could not be measured: the account may be shared with WSUS; nothing was changed. |
| `ATLANDI: nesne yok` | Skipped: this object does not exist in the database. |
| `HATA` | The permission could not be granted; the reason is on the **Messages** tab. |

**If "DOKUNULMADI" (not touched) appears:** move the `Easy2Patch` pool to a gMSA or a separate domain account and run the script with that account. For the other permissions of the new account, see the [Requirements and permissions](gereksinimler-ve-izinler.md) page. If you cannot change the account, `@WsusKimligiOnayi = 1` adds only the missing permissions; the existing user, roles and ownership still do not change. Do this after backing up SUSDB and in a maintenance window.

## Check WSUS

Before and after the script, run this in an administrator PowerShell on the WSUS server:

```powershell
Get-Service WsusService
& "$env:ProgramFiles\Update Services\Tools\wsusutil.exe" checkhealth
Start-Sleep -Seconds 30
Get-WinEvent -FilterHashtable @{ LogName='Application'; ProviderName='Windows Server Update Services'; StartTime=(Get-Date).AddMinutes(-5) } |
  Select-Object TimeCreated, Id, LevelDisplayName, Message | Format-List
```

Also verify that the WSUS console opens. If a new error appears after the script, run the rollback script. Then in Easy2Patch, try the connections with **Test** on the **Settings › Connection Settings › Database** page, and after a WSUS publish check on the [Logs](../kayitlar/README.md) page that event **5141** does not occur.
