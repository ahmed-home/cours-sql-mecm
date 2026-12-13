# Cours SQL MECM : interroger la base ConfigMgr

Dec 13, 2026 · @Ahmed

## Module 0 : introduction et mise en place

Toutes les requêtes de ce cours s'exécutent en lecture seule, sur les **vues SQL** de la base `CM_<SiteCode>`, jamais sur les tables. C'est le seul usage supporté par Microsoft : les tables changent d'une version à l'autre, les vues restent stables, et ce sont elles qu'utilisent les rapports SSRS et les requêtes de la console.

### Ce que contient la base

Chaque site primaire MECM possède une base SQL nommée `CM_` suivie du code de site (par exemple `CM_PS1`). Dans ce cours, remplace `CM_XXX` par ton code de site, visible dans la console : **Administration > Configuration du site > Sites**.

| Domaine | Ce que la base stocke | Alimenté par |
| --- | --- | --- |
| Découverte | Machines, utilisateurs, groupes, OU | Méthodes de découverte AD, heartbeat (DDR) |
| Inventaire matériel | Modèle, RAM, disques, OS, BIOS… | Agent client, classes WMI (cycle d'inventaire HW) |
| Inventaire logiciel | Programmes installés, fichiers | Agent client (Ajout/Suppression de programmes, cycle SW) |
| Collections | Définitions et membres | Évaluations de collections |
| Mises à jour | Catalogue WSUS, conformité par machine | Synchronisation SUP, scans des clients |
| Déploiements | Applications, packages, séquences de tâches, état par machine | Messages d'état des clients |
| Santé client | Dernier contact, CcmEval, activité | Notifications client, CcmEval |

### Outils

1. **SQL Server Management Studio (SSMS)** : l'outil principal. Installe-le sur ton poste d'admin ou directement sur le serveur SQL du lab (PRIVSRVSQL01).
2. **Azure Data Studio** ou **VS Code + extension mssql** : alternatives plus légères.
3. **PowerShell** avec le module `SqlServer` (`Invoke-Sqlcmd`) pour automatiser et exporter en CSV (module 11).
4. **Report Builder / SSRS** pour transformer une requête en rapport publié dans la console (module 11).

### Accès à la base

Le compte qui interroge la base a besoin d'un accès en lecture aux vues. Deux options :

- **Rôle `smsschm_users`** dans la base `CM_XXX` : le rôle prévu par MECM pour lire les vues. C'est le choix recommandé pour un compte de reporting.
- **`db_datareader`** : plus large (donne aussi les tables), acceptable en lab.

```sql
-- À exécuter par un sysadmin SQL (lab uniquement : adapte le compte)
USE CM_XXX;
CREATE USER [ZMTECH\svc-sqlreport] FOR LOGIN [ZMTECH\svc-sqlreport];
ALTER ROLE smsschm_users ADD MEMBER [ZMTECH\svc-sqlreport];
```

Le login Windows doit d'abord exister au niveau de l'instance (`CREATE LOGIN [ZMTECH\svc-sqlreport] FROM WINDOWS;`). En lab, ton compte administrateur du domaine suffit généralement.

### Première connexion

1. Ouvre SSMS, serveur = `PRIVSRVSQL01` (ou `PRIVSRVSQL01\INSTANCE` si instance nommée), authentification Windows.
2. Déplie **Bases de données > CM\_XXX > Vues** : plusieurs milliers de vues s'affichent.
3. Ouvre une **Nouvelle requête** et vérifie que tout fonctionne :

```sql
USE CM_XXX;
SELECT SiteCode, SiteName, Version, ServerName
FROM v_Site;
```

Tu dois voir une ligne par site, avec la version (par exemple `5.00.9xxx.1000`).

### Les règles d'or

- **Lecture seule, toujours.** Jamais d'`INSERT`, `UPDATE` ou `DELETE` dans `CM_XXX` : Microsoft ne supporte plus un site modifié à la main.
- **Vues, pas tables.** Une requête sur `System_DISC` ou `Computer_System_DATA` fonctionne, mais elle peut casser à la prochaine mise à jour.
- **Toujours limiter pendant les tests** avec `SELECT TOP (100)` : certaines vues contiennent des millions de lignes (fichiers, messages d'état).
- **Commencer le script par `USE CM_XXX;`** pour ne jamais lancer une requête sur `master` par erreur.
- **Ce que tu vois dépend des données collectées** : une vue d'inventaire vide signifie souvent que la classe WMI n'est pas activée dans les paramètres client, pas que ta requête est fausse.

## Module 1 : comprendre les vues MECM

Le préfixe d'une vue dit d'où vient la donnée : en lisant `v_R_`, `v_GS_` ou `v_HS_`, tu sais déjà si tu interroges la découverte, l'inventaire actuel ou l'historique. Presque toutes partagent la colonne **`ResourceID`**, l'identifiant unique d'une machine ou d'un utilisateur, qui sert de clé de jointure.

### Les familles de vues

| Préfixe | Contenu | Exemples | Clé |
| --- | --- | --- | --- |
| `v_R_` | Ressources découvertes (une ligne par ressource) | `v_R_System`, `v_R_User`, `v_R_UserGroup` | ResourceID |
| `v_RA_` | Attributs multivalués d'une ressource (une ligne par valeur) | `v_RA_System_IPAddresses`, `v_RA_System_SystemOUName`, `v_RA_User_UserGroupName` | ResourceID |
| `v_GS_` | Inventaire matériel actuel (*Global Status*) | `v_GS_COMPUTER_SYSTEM`, `v_GS_OPERATING_SYSTEM`, `v_GS_LOGICAL_DISK` | ResourceID |
| `v_HS_` | Historique d'inventaire matériel (*History*) | `v_HS_COMPUTER_SYSTEM`, `v_HS_LOGICAL_DISK` | ResourceID + TimeStamp |
| `v_CH_` | Santé et activité du client (*Client Health*) | `v_CH_ClientSummary` | ResourceID |
| `v_Update*`, `v_CI*` | Mises à jour et éléments de configuration (CI) | `v_UpdateInfo`, `v_Update_ComplianceStatusAll`, `v_CICategoryInfo_All` | CI\_ID |
| `v_Collection*` | Collections et membres | `v_Collection`, `v_FullCollectionMembership` | CollectionID |
| `v_Package`, `v_Advertisement`, `v_Client*Status` | Packages, programmes et leur état | `v_Package`, `v_Advertisement`, `v_ClientAdvertisementStatus` | PackageID, AdvertisementID |
| `v_Deployment*`, `v_App*`, `v_CIAssignment` | Applications et déploiements modernes | `v_DeploymentSummary`, `v_AppDeploymentAssetDetails` | AssignmentID |
| `v_StatusMessage`, `v_StatMsg*` | Messages d'état | `v_StatusMessage`, `v_StatMsgInsStrings` | RecordID |
| `fn_rbac_*` | Fonctions équivalentes aux vues, filtrées par RBAC | `fn_rbac_R_System(@UserSIDs)` | idem vue |
| `v_Site*`, `v_DistributionPoint`, `vSMS_*` | Infrastructure du site | `v_Site`, `v_DistributionPoint`, `vSMS_Boundary` | SiteCode, NALPath |

### Le suffixe 0 des colonnes

Les colonnes issues de la découverte et de l'inventaire finissent par `0` : `Name0`, `Manufacturer0`, `Caption0`. C'est une convention historique (index d'instance). Retiens-la : `SELECT Name FROM v_R_System` échoue, `SELECT Name0` fonctionne. Les vues « système » (collections, déploiements, mises à jour) n'ont pas ce suffixe : `v_Collection.Name`, `v_UpdateInfo.Title`.

### Le lien avec WMI

Chaque vue `v_GS_` correspond à une classe WMI inventoriée sur le client. `v_GS_OPERATING_SYSTEM` vient de `Win32_OperatingSystem`, `v_GS_PC_BIOS` de `Win32_BIOS`. Si une classe n'est pas cochée dans **Paramètres client > Inventaire matériel > Définir les classes**, sa vue reste vide. Un client doit aussi avoir envoyé au moins un inventaire.

### Découvrir le schéma sans documentation

Tu n'as pas besoin de connaître les milliers de vues par cœur : la base sait se décrire.

```sql
-- 1. Toutes les vues d'inventaire avec la classe WMI dont elles viennent
SELECT DisplayName, InvClassName, MIFClass
FROM v_GroupMap
ORDER BY DisplayName;

-- 2. Chercher une vue par mot-clé
SELECT name
FROM sys.views
WHERE name LIKE 'v[_]GS[_]%DISK%'
ORDER BY name;

-- 3. Lister les colonnes d'une vue
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'v_GS_LOGICAL_DISK'
ORDER BY ORDINAL_POSITION;

-- 4. Trouver toutes les vues qui contiennent une colonne donnée
SELECT TABLE_NAME, COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE COLUMN_NAME LIKE '%SerialNumber%'
  AND TABLE_NAME LIKE 'v[_]%'
ORDER BY TABLE_NAME;
```

Dans un `LIKE`, le caractère `_` signifie « n'importe quel caractère ». `[_]` force le tiret bas littéral, indispensable avec les noms de vues MECM.

### Astuce : regarder ce que fait la console

Les requêtes de collection (WQL) et les rapports intégrés sont d'excellents modèles. Dans SSRS, ouvre un rapport existant (par exemple *Computers with specific software registered*) avec Report Builder, puis **Datasets > Query** : tu y lis la requête SQL complète écrite par Microsoft.

## Module 2 : les bases SQL sur v\_R\_System

`v_R_System` est la vue de référence : une ligne par machine découverte, client installé ou non. Tu y apprends les cinq clauses qui composent 80 % des requêtes : `SELECT`, `FROM`, `WHERE`, `ORDER BY`, et `TOP`.

### Colonnes utiles de v\_R\_System

| Colonne | Contenu |
| --- | --- |
| `ResourceID` | Identifiant unique de la ressource |
| `Name0` / `Netbios_Name0` | Nom de la machine |
| `Client0` | 1 si le client MECM est installé, NULL ou 0 sinon |
| `Active0` | 1 si la machine est considérée active |
| `Obsolete0` | 1 si l'enregistrement est remplacé par un plus récent (réinstallation) |
| `Decommissioned0` | 1 si la machine est décommissionnée |
| `Operating_System_Name_and0` | OS découvert, ex. `Microsoft Windows NT Workstation 10.0` |
| `Build01` | Build complet, ex. `10.0.22631` |
| `Resource_Domain_OR_Workgroup0` | Domaine NetBIOS, ex. `ZMTECH` |
| `Full_Domain_Name0` | FQDN du domaine, ex. `zmtech.local` |
| `AD_Site_Name0` | Site Active Directory |
| `User_Name0` | Dernier utilisateur connu (découverte) |
| `Creation_Date0` | Date de création de l'enregistrement |
| `Is_Virtual_Machine0` | 1 si machine virtuelle |
| `SMS_Unique_Identifier0` | GUID du client MECM |

### SELECT et FROM

```sql
USE CM_XXX;

-- Toutes les colonnes (à éviter hors exploration)
SELECT TOP (10) * FROM v_R_System;

-- Seulement les colonnes utiles, renommées avec AS
SELECT
    ResourceID,
    Name0                       AS Machine,
    Operating_System_Name_and0  AS OS,
    Client0                     AS ClientInstalle
FROM v_R_System;
```

### WHERE : filtrer

```sql
-- Machines avec client installé et non obsolètes
SELECT Name0, Build01
FROM v_R_System
WHERE Client0 = 1
  AND ISNULL(Obsolete0, 0) = 0;

-- Une machine précise
SELECT * FROM v_R_System WHERE Name0 = 'CLIENT01';

-- Liste de valeurs
SELECT Name0 FROM v_R_System WHERE Name0 IN ('CLIENT01', 'CLIENT02');

-- Motif : tous les serveurs qui commencent par PRIV
SELECT Name0, Operating_System_Name_and0
FROM v_R_System
WHERE Name0 LIKE 'PRIV%';

-- Tous les postes de travail (pas les serveurs)
SELECT Name0
FROM v_R_System
WHERE Operating_System_Name_and0 LIKE '%Workstation%';
```

Jokers de `LIKE` : `%` = n'importe quelle suite de caractères, `_` = un caractère, `[abc]` = un caractère de la liste.

### NULL : le piège numéro un

Une machine sans client a souvent `Client0 = NULL`, pas `0`. Or `NULL = 0` n'est ni vrai ni faux : la ligne disparaît du résultat.

```sql
-- FAUX : oublie les machines dont Client0 est NULL
SELECT Name0 FROM v_R_System WHERE Client0 = 0;

-- JUSTE
SELECT Name0 FROM v_R_System WHERE Client0 IS NULL OR Client0 = 0;

-- JUSTE et plus court
SELECT Name0 FROM v_R_System WHERE ISNULL(Client0, 0) = 0;
```

### ORDER BY et TOP

```sql
-- Les 20 dernières machines découvertes
SELECT TOP (20) Name0, Creation_Date0
FROM v_R_System
ORDER BY Creation_Date0 DESC;

-- Tri sur plusieurs colonnes
SELECT Name0, AD_Site_Name0, Build01
FROM v_R_System
ORDER BY AD_Site_Name0, Name0;
```

### DISTINCT, CASE et fonctions utiles

```sql
-- Valeurs distinctes d'OS présentes dans le parc
SELECT DISTINCT Operating_System_Name_and0
FROM v_R_System;

-- CASE : traduire un code en libellé lisible
SELECT
    Name0,
    CASE WHEN Client0 = 1 THEN 'Oui' ELSE 'Non' END AS Client,
    CASE
        WHEN Operating_System_Name_and0 LIKE '%Server%' THEN 'Serveur'
        WHEN Operating_System_Name_and0 LIKE '%Workstation%' THEN 'Poste'
        ELSE 'Autre'
    END AS Type
FROM v_R_System;

-- Dates : machines créées ces 30 derniers jours
SELECT Name0, Creation_Date0
FROM v_R_System
WHERE Creation_Date0 >= DATEADD(DAY, -30, GETDATE());
```

Fonctions que tu utiliseras souvent : `GETDATE()`, `DATEADD()`, `DATEDIFF()`, `CONVERT(varchar(10), date, 120)` (date au format `AAAA-MM-JJ`), `ISNULL()`, `COALESCE()`, `UPPER()`, `LEFT()`, `CAST()`.

Attention : MECM stocke la plupart des dates en **UTC**. Pour l'heure de Paris : `DATEADD(HOUR, DATEDIFF(HOUR, GETUTCDATE(), GETDATE()), MaDate)`, ou en SQL 2016+ `MaDate AT TIME ZONE 'UTC' AT TIME ZONE 'Romance Standard Time'`.

## Module 3 : les jointures par ResourceID

Une requête MECM utile combine presque toujours plusieurs vues reliées par `ResourceID` : `v_R_System` au centre, les vues d'inventaire, de collection et de santé autour. Savoir choisir entre `INNER JOIN` et `LEFT JOIN` est la compétence clé de ce module.

### Les alias de table

On donne un alias court à chaque vue pour alléger l'écriture : `v_R_System AS sys`, `v_GS_COMPUTER_SYSTEM AS cs`. Toute colonne se préfixe ensuite par son alias (`sys.Name0`), ce qui lève les ambiguïtés quand deux vues ont une colonne du même nom.

### INNER JOIN : seulement les lignes présentes des deux côtés

```sql
-- Machines avec leur fabricant et modèle
SELECT
    sys.Name0          AS Machine,
    cs.Manufacturer0   AS Fabricant,
    cs.Model0          AS Modele
FROM v_R_System AS sys
INNER JOIN v_GS_COMPUTER_SYSTEM AS cs
    ON cs.ResourceID = sys.ResourceID
ORDER BY sys.Name0;
```

Une machine sans inventaire matériel n'a pas de ligne dans `v_GS_COMPUTER_SYSTEM` : elle disparaît du résultat.

### LEFT JOIN : garder toutes les machines

```sql
-- Toutes les machines, avec le modèle s'il est connu
SELECT
    sys.Name0,
    ISNULL(cs.Model0, '(pas d''inventaire)') AS Modele
FROM v_R_System AS sys
LEFT JOIN v_GS_COMPUTER_SYSTEM AS cs
    ON cs.ResourceID = sys.ResourceID;
```

Dans une chaîne SQL, une apostrophe s'écrit doublée : `'pas d''inventaire'`.

### Trouver ce qui manque : LEFT JOIN + IS NULL

C'est le motif le plus utile pour l'admin : « qui n'a pas X ».

```sql
-- Machines avec client mais sans aucun inventaire matériel
SELECT sys.Name0
FROM v_R_System AS sys
LEFT JOIN v_GS_COMPUTER_SYSTEM AS cs
    ON cs.ResourceID = sys.ResourceID
WHERE sys.Client0 = 1
  AND cs.ResourceID IS NULL;
```

Variante équivalente avec `NOT EXISTS`, souvent plus lisible et aussi rapide :

```sql
SELECT sys.Name0
FROM v_R_System AS sys
WHERE sys.Client0 = 1
  AND NOT EXISTS (
      SELECT 1 FROM v_GS_COMPUTER_SYSTEM AS cs
      WHERE cs.ResourceID = sys.ResourceID
  );
```

### Plusieurs jointures à la suite

```sql
-- Fiche machine : OS, modèle, numéro de série, RAM, dernier démarrage
SELECT
    sys.Name0                                   AS Machine,
    os.Caption0                                 AS OS,
    os.BuildNumber0                             AS Build,
    cs.Manufacturer0                            AS Fabricant,
    cs.Model0                                   AS Modele,
    bios.SerialNumber0                          AS NumSerie,
    cs.TotalPhysicalMemory0 / 1024 / 1024       AS RAM_Go,
    os.LastBootUpTime0                          AS DernierDemarrage
FROM v_R_System AS sys
LEFT JOIN v_GS_OPERATING_SYSTEM AS os   ON os.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_COMPUTER_SYSTEM  AS cs   ON cs.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_PC_BIOS          AS bios ON bios.ResourceID = sys.ResourceID
WHERE sys.Client0 = 1
ORDER BY sys.Name0;
```

`TotalPhysicalMemory0` est en Ko : diviser deux fois par 1024 donne des Go (arrondis à l'entier inférieur, car division entière). Pour une décimale : `CAST(cs.TotalPhysicalMemory0 / 1048576.0 AS DECIMAL(6,1))`.

### Attention aux doublons

Certaines vues ont **plusieurs lignes par machine** : `v_GS_LOGICAL_DISK` (un disque par ligne), `v_GS_PROCESSOR` (un socket par ligne), `v_RA_System_IPAddresses` (une IP par ligne), `v_GS_ADD_REMOVE_PROGRAMS` (un logiciel par ligne). Les joindre à une requête « une ligne par machine » multiplie les lignes.

Trois solutions :

1. **Filtrer** sur une valeur unique : `AND ld.DeviceID0 = 'C:'`.
2. **Agréger** : `GROUP BY` + `COUNT`, `SUM`, `MAX` (module 10).
3. **Concaténer** les valeurs en une seule cellule avec `STRING_AGG` (SQL Server 2017+) :

```sql
SELECT
    sys.Name0,
    STRING_AGG(ip.IP_Addresses0, ', ') AS AdressesIP
FROM v_R_System AS sys
JOIN v_RA_System_IPAddresses AS ip ON ip.ResourceID = sys.ResourceID
WHERE ip.IP_Addresses0 NOT LIKE '%:%'   -- exclut les adresses IPv6
GROUP BY sys.Name0;
```

### Machine et utilisateur

```sql
-- Utilisateur principal (affinité utilisateur-appareil) de chaque machine
SELECT
    sys.Name0            AS Machine,
    usr.Unique_User_Name0 AS Utilisateur,
    usr.Mail0            AS Mail
FROM v_UsersPrimaryMachines AS upm
JOIN v_R_System AS sys ON sys.ResourceID = upm.MachineID
JOIN v_R_User   AS usr ON usr.ResourceID = upm.UserResourceID;

-- Utilisateur le plus présent en console (inventaire)
SELECT sys.Name0, cu.TopConsoleUser0
FROM v_R_System AS sys
JOIN v_GS_SYSTEM_CONSOLE_USAGE_MAXGROUP AS cu ON cu.ResourceID = sys.ResourceID;
```

## Module 4 : l'inventaire matériel

L'inventaire matériel répond aux questions de parc les plus courantes : modèles, disques, RAM, processeurs, BIOS, TPM, BitLocker. Toutes ces vues commencent par `v_GS_` et se joignent à `v_R_System` par `ResourceID`.

### Les vues à connaître

| Vue | Classe WMI | Colonnes clés | Lignes par machine |
| --- | --- | --- | --- |
| `v_GS_COMPUTER_SYSTEM` | Win32\_ComputerSystem | Manufacturer0, Model0, TotalPhysicalMemory0 (Ko), UserName0, Domain0 | 1 |
| `v_GS_OPERATING_SYSTEM` | Win32\_OperatingSystem | Caption0, Version0, BuildNumber0, InstallDate0, LastBootUpTime0, OSArchitecture0 | 1 |
| `v_GS_PC_BIOS` | Win32\_BIOS | SerialNumber0, SMBIOSBIOSVersion0, ReleaseDate0, Manufacturer0 | 1 |
| `v_GS_PROCESSOR` | Win32\_Processor | Name0, NumberOfCores0, NumberOfLogicalProcessors0, MaxClockSpeed0 | 1 par socket |
| `v_GS_LOGICAL_DISK` | Win32\_LogicalDisk | DeviceID0, Size0 (Mo), FreeSpace0 (Mo), DriveType0, FileSystem0 | 1 par volume |
| `v_GS_DISK` | Win32\_DiskDrive | Model0, Size0, InterfaceType0, MediaType0 | 1 par disque physique |
| `v_GS_SYSTEM_ENCLOSURE` | Win32\_SystemEnclosure | ChassisTypes0, SerialNumber0 | 1 (parfois plus) |
| `v_GS_NETWORK_ADAPTER_CONFIGURATION` | Win32\_NetworkAdapterConfiguration | IPAddress0, MACAddress0, DHCPEnabled0, DNSHostName0 | 1 par carte |
| `v_GS_TPM` | Win32\_Tpm | SpecVersion0, IsActivated\_InitialValue0, IsEnabled\_InitialValue0 | 1 |
| `v_GS_ENCRYPTABLE_VOLUME` | Win32\_EncryptableVolume | DriveLetter0, ProtectionStatus0 | 1 par volume |
| `v_GS_WORKSTATION_STATUS` | (agent) | LastHWScan | 1 |
| `v_GS_SERVICE` | Win32\_Service (à activer) | Name0, DisplayName0, StartMode0, State0 | 1 par service |

Les unités varient d'une classe à l'autre : RAM en Ko, disques logiques en Mo. Vérifie toujours avant de calculer.

### Inventaire de base du parc

```sql
SELECT
    sys.Name0                                              AS Machine,
    cs.Manufacturer0                                       AS Fabricant,
    cs.Model0                                              AS Modele,
    bios.SerialNumber0                                     AS NumSerie,
    cpu.Name0                                              AS Processeur,
    CAST(cs.TotalPhysicalMemory0 / 1048576.0 AS DECIMAL(6,1)) AS RAM_Go,
    os.Caption0                                            AS OS,
    os.BuildNumber0                                        AS Build,
    ws.LastHWScan                                          AS DernierInventaire
FROM v_R_System AS sys
JOIN      v_GS_COMPUTER_SYSTEM    AS cs   ON cs.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_PC_BIOS            AS bios ON bios.ResourceID = sys.ResourceID
LEFT JOIN v_GS_OPERATING_SYSTEM   AS os   ON os.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_PROCESSOR          AS cpu  ON cpu.ResourceID  = sys.ResourceID
LEFT JOIN v_GS_WORKSTATION_STATUS AS ws   ON ws.ResourceID   = sys.ResourceID
ORDER BY sys.Name0;
```

### Espace disque

```sql
-- Volume C: de chaque machine, avec le pourcentage libre
SELECT
    sys.Name0                                          AS Machine,
    ld.DeviceID0                                       AS Lecteur,
    CAST(ld.Size0 / 1024.0 AS DECIMAL(8,1))            AS Taille_Go,
    CAST(ld.FreeSpace0 / 1024.0 AS DECIMAL(8,1))       AS Libre_Go,
    CAST(100.0 * ld.FreeSpace0 / NULLIF(ld.Size0, 0) AS DECIMAL(5,1)) AS PctLibre
FROM v_R_System AS sys
JOIN v_GS_LOGICAL_DISK AS ld ON ld.ResourceID = sys.ResourceID
WHERE ld.DeviceID0 = 'C:'
  AND ld.DriveType0 = 3          -- 3 = disque local
ORDER BY PctLibre;

-- Seulement les machines sous 10 % ou 10 Go libres
SELECT sys.Name0, ld.FreeSpace0 / 1024 AS Libre_Go
FROM v_R_System AS sys
JOIN v_GS_LOGICAL_DISK AS ld ON ld.ResourceID = sys.ResourceID
WHERE ld.DeviceID0 = 'C:'
  AND (ld.FreeSpace0 < 10240 OR ld.FreeSpace0 * 100.0 / NULLIF(ld.Size0, 0) < 10);
```

`NULLIF(x, 0)` renvoie NULL si x vaut 0 : la division ne plante plus sur un volume de taille nulle.

### Type de châssis : portable ou fixe

`ChassisTypes0` contient un code numérique normalisé (SMBIOS).

```sql
SELECT
    sys.Name0,
    se.ChassisTypes0,
    CASE
        WHEN se.ChassisTypes0 IN ('8','9','10','11','12','14','18','21','30','31','32') THEN 'Portable'
        WHEN se.ChassisTypes0 IN ('3','4','5','6','7','13','15','16','35','36')        THEN 'Fixe'
        WHEN se.ChassisTypes0 IN ('17','23','28')                                    THEN 'Serveur'
        WHEN se.ChassisTypes0 = '1'                                                  THEN 'Autre / VM'
        ELSE 'Inconnu'
    END AS TypeChassis
FROM v_R_System AS sys
JOIN v_GS_SYSTEM_ENCLOSURE AS se ON se.ResourceID = sys.ResourceID;
```

Dans ton lab Hyper-V, les VM remontent souvent `Microsoft Corporation` / `Virtual Machine` et un châssis `3` ou `1` : c'est normal.

### OS et versions de Windows

```sql
-- Répartition par build : utile pour le suivi des versions Windows 11
SELECT
    os.Caption0      AS OS,
    os.BuildNumber0  AS Build,
    COUNT(*)         AS NbMachines
FROM v_GS_OPERATING_SYSTEM AS os
GROUP BY os.Caption0, os.BuildNumber0
ORDER BY NbMachines DESC;

-- Machines non redémarrées depuis plus de 14 jours
SELECT sys.Name0, os.LastBootUpTime0,
       DATEDIFF(DAY, os.LastBootUpTime0, GETDATE()) AS JoursSansReboot
FROM v_R_System AS sys
JOIN v_GS_OPERATING_SYSTEM AS os ON os.ResourceID = sys.ResourceID
WHERE os.LastBootUpTime0 < DATEADD(DAY, -14, GETDATE())
ORDER BY os.LastBootUpTime0;
```

### TPM et BitLocker

```sql
SELECT
    sys.Name0,
    tpm.SpecVersion0                 AS VersionTPM,
    tpm.IsActivated_InitialValue0    AS TPMActive,
    ev.DriveLetter0                  AS Lecteur,
    CASE ev.ProtectionStatus0
        WHEN 0 THEN 'Non protégé'
        WHEN 1 THEN 'Protégé'
        WHEN 2 THEN 'Inconnu'
    END                              AS BitLocker
FROM v_R_System AS sys
LEFT JOIN v_GS_TPM                AS tpm ON tpm.ResourceID = sys.ResourceID
LEFT JOIN v_GS_ENCRYPTABLE_VOLUME AS ev  ON ev.ResourceID  = sys.ResourceID
                                        AND ev.DriveLetter0 = 'C:'
WHERE sys.Client0 = 1;
```

Remarque la condition `ev.DriveLetter0 = 'C:'` placée dans le `ON` et non dans le `WHERE` : avec un `LEFT JOIN`, un filtre dans le `WHERE` sur la vue de droite supprimerait les machines sans ligne BitLocker et transformerait le `LEFT JOIN` en `INNER JOIN`.

### L'historique : v\_HS\_

Les vues `v_HS_` gardent les valeurs précédentes, avec `TimeStamp`. Exemple : évolution de l'espace libre de C: sur CLIENT01.

```sql
SELECT h.TimeStamp, h.FreeSpace0 / 1024 AS Libre_Go
FROM v_HS_LOGICAL_DISK AS h
JOIN v_R_System AS sys ON sys.ResourceID = h.ResourceID
WHERE sys.Name0 = 'CLIENT01' AND h.DeviceID0 = 'C:'
ORDER BY h.TimeStamp DESC;
```

L'historique est purgé par la tâche de maintenance *Delete Aged Inventory History* (90 jours par défaut).

## Module 5 : l'inventaire logiciel

Pour savoir « qui a quel logiciel, dans quelle version », interroge `v_Add_Remove_Programs` : elle réunit les entrées 32 et 64 bits d'*Ajout/Suppression de programmes*, collectées par l'inventaire matériel. C'est la vue la plus fiable et la plus utilisée.

### Quelle vue choisir

| Vue | Source | Quand l'utiliser |
| --- | --- | --- |
| `v_Add_Remove_Programs` | Registre Uninstall, 32 et 64 bits fusionnés | Par défaut : « qui a 7-Zip ? » |
| `v_GS_ADD_REMOVE_PROGRAMS` / `v_GS_ADD_REMOVE_PROGRAMS_64` | Mêmes données, séparées par architecture | Quand l'architecture compte |
| `v_GS_INSTALLED_SOFTWARE` | Classe SMS\_InstalledSoftware (MSI + registre) | Infos plus riches : ProductCode0, InstallSource0, ARPDisplayName0 |
| `v_GS_SoftwareFile` | Inventaire logiciel (scan de fichiers) | Chercher un `.exe` précis, si l'inventaire de fichiers est configuré |
| `v_GS_LastSoftwareScan` | Agent | Date du dernier inventaire logiciel |

Colonnes de `v_Add_Remove_Programs` : `ResourceID`, `DisplayName0`, `Version0`, `Publisher0`, `InstallDate0`, `ProdID0`.

### Rechercher un logiciel

```sql
-- Toutes les machines qui ont un logiciel dont le nom contient "7-Zip"
SELECT
    sys.Name0         AS Machine,
    arp.DisplayName0  AS Logiciel,
    arp.Version0      AS Version,
    arp.Publisher0    AS Editeur
FROM v_R_System AS sys
JOIN v_Add_Remove_Programs AS arp ON arp.ResourceID = sys.ResourceID
WHERE arp.DisplayName0 LIKE '%7-Zip%'
ORDER BY sys.Name0;
```

### Compter les installations par version

```sql
SELECT
    arp.DisplayName0,
    arp.Version0,
    COUNT(DISTINCT arp.ResourceID) AS NbMachines
FROM v_Add_Remove_Programs AS arp
WHERE arp.DisplayName0 LIKE 'Google Chrome%'
GROUP BY arp.DisplayName0, arp.Version0
ORDER BY NbMachines DESC;
```

`COUNT(DISTINCT ResourceID)` évite de compter deux fois une machine dont le logiciel apparaît en double (32 et 64 bits).

### Machines qui n'ont PAS un logiciel

```sql
-- Postes avec client mais sans l'antivirus de l'entreprise
SELECT sys.Name0
FROM v_R_System AS sys
WHERE sys.Client0 = 1
  AND sys.Operating_System_Name_and0 LIKE '%Workstation%'
  AND NOT EXISTS (
      SELECT 1
      FROM v_Add_Remove_Programs AS arp
      WHERE arp.ResourceID = sys.ResourceID
        AND arp.DisplayName0 LIKE '%Defender%'
  )
ORDER BY sys.Name0;
```

### Comparer des versions

Les versions sont du texte : en tri alphabétique, `'10.0'` vient avant `'9.0'`. Pour comparer des versions à quatre segments au plus, `PARSENAME` découpe sur les points :

```sql
SELECT sys.Name0, arp.DisplayName0, arp.Version0
FROM v_R_System AS sys
JOIN v_Add_Remove_Programs AS arp ON arp.ResourceID = sys.ResourceID
WHERE arp.DisplayName0 LIKE 'Mozilla Firefox%'
  AND TRY_CAST(PARSENAME(arp.Version0, 3) AS INT) < 128;   -- version majeure < 128
```

`PARSENAME` numérote depuis la droite : pour `128.0.3`, `PARSENAME(v, 3)` = `128`. Adapte l'indice au nombre de segments de la version. `TRY_CAST` renvoie NULL au lieu de planter sur une valeur non numérique.

### Inventaire complet d'une machine

```sql
SELECT arp.DisplayName0, arp.Version0, arp.Publisher0, arp.InstallDate0
FROM v_Add_Remove_Programs AS arp
JOIN v_R_System AS sys ON sys.ResourceID = arp.ResourceID
WHERE sys.Name0 = 'CLIENT01'
ORDER BY arp.DisplayName0;
```

### Top 20 des éditeurs du parc

```sql
SELECT TOP (20)
    arp.Publisher0               AS Editeur,
    COUNT(DISTINCT arp.DisplayName0) AS NbProduits,
    COUNT(DISTINCT arp.ResourceID)   AS NbMachines
FROM v_Add_Remove_Programs AS arp
WHERE arp.Publisher0 IS NOT NULL
GROUP BY arp.Publisher0
ORDER BY NbMachines DESC;
```

### Rechercher un fichier

Uniquement si tu as configuré l'inventaire logiciel avec des règles de fichiers (Paramètres client > Inventaire logiciel).

```sql
SELECT sys.Name0, sf.FileName, sf.FileVersion, sf.FilePath
FROM v_GS_SoftwareFile AS sf
JOIN v_R_System AS sys ON sys.ResourceID = sf.ResourceID
WHERE sf.FileName = 'teams.exe';
```

## Module 6 : collections et appartenance

`v_FullCollectionMembership` est la vue à retenir : une ligne par couple (collection, ressource), avec le résultat réel de l'évaluation, règles directes, requêtes, inclusions et exclusions comprises. Elle permet de restreindre n'importe quelle requête à une collection.

### Les vues de collection

| Vue | Contenu | Colonnes clés |
| --- | --- | --- |
| `v_Collection` | Une ligne par collection | CollectionID, Name, Comment, MemberCount, CollectionType (1 = utilisateurs, 2 = appareils), LimitToCollectionID, LastRefreshTime |
| `v_FullCollectionMembership` | Membres effectifs | CollectionID, ResourceID, Name, Domain, IsClient, IsDirect |
| `v_CollectionRuleQuery` | Règles de requête WQL | CollectionID, RuleName, QueryExpression |
| `v_CollectionRuleDirect` | Règles directes | CollectionID, ResourceID, RuleName |
| `v_ServiceWindow` | Fenêtres de maintenance | CollectionID, Name, StartTime, Duration (minutes), IsEnabled |

Les collections intégrées ont des ID fixes : `SMS00001` (All Systems), `SMS00002` (All Users), `SMS00004` (All Users and User Groups), `SMSDM003` (All Desktop and Server Clients).

### Lister les collections

```sql
SELECT
    CollectionID,
    Name,
    MemberCount,
    CASE CollectionType WHEN 1 THEN 'Utilisateurs' WHEN 2 THEN 'Appareils' END AS Type,
    LimitToCollectionID,
    LastRefreshTime
FROM v_Collection
ORDER BY Name;
```

### Membres d'une collection

```sql
-- Par nom de collection (plus lisible, mais le nom peut changer)
SELECT fcm.Name AS Machine, fcm.IsClient
FROM v_FullCollectionMembership AS fcm
JOIN v_Collection AS col ON col.CollectionID = fcm.CollectionID
WHERE col.Name = 'All Desktop and Server Clients'
ORDER BY fcm.Name;

-- Par ID (robuste : c'est ce qu'utilisent les rapports)
SELECT fcm.Name
FROM v_FullCollectionMembership AS fcm
WHERE fcm.CollectionID = 'SMSDM003';
```

### Restreindre n'importe quelle requête à une collection

Ajoute une jointure sur `v_FullCollectionMembership` : c'est la technique centrale de tous les rapports MECM.

```sql
DECLARE @CollID VARCHAR(8) = 'SMSDM003';

SELECT sys.Name0, os.Caption0, os.BuildNumber0
FROM v_R_System AS sys
JOIN v_FullCollectionMembership AS fcm ON fcm.ResourceID = sys.ResourceID
JOIN v_GS_OPERATING_SYSTEM      AS os  ON os.ResourceID  = sys.ResourceID
WHERE fcm.CollectionID = @CollID
ORDER BY sys.Name0;
```

`DECLARE` crée une variable : tu changes la collection à un seul endroit. Dans un rapport SSRS, `@CollID` deviendra un paramètre choisi par l'utilisateur.

### Toutes les collections d'une machine

```sql
SELECT col.CollectionID, col.Name
FROM v_FullCollectionMembership AS fcm
JOIN v_Collection AS col ON col.CollectionID = fcm.CollectionID
WHERE fcm.Name = 'CLIENT01'
ORDER BY col.Name;
```

Très utile pour comprendre pourquoi un poste reçoit (ou ne reçoit pas) un déploiement ou une fenêtre de maintenance.

### Collections vides ou sans règle

```sql
-- Collections vides (candidates au ménage)
SELECT CollectionID, Name, LastRefreshTime
FROM v_Collection
WHERE MemberCount = 0
  AND CollectionID NOT LIKE 'SMS%';

-- Règles WQL de chaque collection
SELECT col.Name, rq.RuleName, rq.QueryExpression
FROM v_CollectionRuleQuery AS rq
JOIN v_Collection AS col ON col.CollectionID = rq.CollectionID
ORDER BY col.Name;
```

### Fenêtres de maintenance

```sql
SELECT
    col.Name        AS Collection,
    sw.Name         AS Fenetre,
    sw.StartTime    AS Debut,
    sw.Duration     AS DureeMinutes,
    sw.IsEnabled    AS Active
FROM v_ServiceWindow AS sw
JOIN v_Collection AS col ON col.CollectionID = sw.CollectionID
ORDER BY col.Name;

-- Machines sans aucune fenêtre de maintenance
SELECT sys.Name0
FROM v_R_System AS sys
WHERE sys.Client0 = 1
  AND NOT EXISTS (
      SELECT 1
      FROM v_FullCollectionMembership AS fcm
      JOIN v_ServiceWindow AS sw ON sw.CollectionID = fcm.CollectionID
      WHERE fcm.ResourceID = sys.ResourceID AND sw.IsEnabled = 1
  );
```

## Module 7 : santé et activité des clients

`v_CH_ClientSummary` dit en une ligne par machine si le client est actif, sain, et quand il a contacté le site pour la dernière fois. C'est le point de départ de tout tableau de bord de santé du parc.

### Colonnes de v\_CH\_ClientSummary

| Colonne | Signification |
| --- | --- |
| `ClientActiveStatus` | 1 = actif, 0 = inactif (selon les seuils de *Client Status Settings*) |
| `ClientStateDescription` | Libellé, ex. `Active/Pass`, `Inactive/Fail` |
| `LastOnline` | Dernière présence via la notification client (canal rapide) |
| `LastPolicyRequest` | Dernière demande de stratégie |
| `LastDDR` | Dernier heartbeat (découverte) |
| `LastHW` / `LastSW` | Dernier inventaire matériel / logiciel |
| `LastStatusMessage` | Dernier message d'état |
| `LastEvaluationHealthy` | Dernier résultat CcmEval : 1 = sain, 2 = en échec |
| `LastHealthEvaluation` | Date de la dernière évaluation CcmEval |
| `IsActiveDDR`, `IsActiveHW`, `IsActiveSW`, `IsActivePolicyRequest`, `IsActiveStatusMessages` | Indicateurs 0/1 par critère d'activité |

### Vue d'ensemble de la santé

```sql
SELECT
    sys.Name0                    AS Machine,
    ch.ClientStateDescription    AS Etat,
    ch.LastOnline,
    ch.LastPolicyRequest,
    ch.LastHW,
    CASE ch.LastEvaluationHealthy
        WHEN 1 THEN 'Sain' WHEN 2 THEN 'Échec' ELSE 'Inconnu'
    END                          AS CcmEval
FROM v_R_System AS sys
JOIN v_CH_ClientSummary AS ch ON ch.ResourceID = sys.ResourceID
ORDER BY ch.LastOnline;
```

### Clients inactifs ou silencieux

```sql
-- Clients sans demande de stratégie depuis plus de 7 jours
SELECT
    sys.Name0,
    ch.LastPolicyRequest,
    DATEDIFF(DAY, ch.LastPolicyRequest, GETUTCDATE()) AS JoursSilence
FROM v_R_System AS sys
JOIN v_CH_ClientSummary AS ch ON ch.ResourceID = sys.ResourceID
WHERE ch.LastPolicyRequest < DATEADD(DAY, -7, GETUTCDATE())
   OR ch.LastPolicyRequest IS NULL
ORDER BY ch.LastPolicyRequest;
```

Les dates de `v_CH_ClientSummary` sont en UTC : compare-les à `GETUTCDATE()`.

### Machines sans client

```sql
-- Machines découvertes dans AD mais sans client MECM
SELECT
    sys.Name0,
    sys.Operating_System_Name_and0,
    sys.Last_Logon_Timestamp0     AS DerniereConnexionAD,
    ou.System_OU_Name0            AS OU
FROM v_R_System AS sys
LEFT JOIN v_RA_System_SystemOUName AS ou ON ou.ResourceID = sys.ResourceID
WHERE ISNULL(sys.Client0, 0) = 0
  AND ISNULL(sys.Obsolete0, 0) = 0
ORDER BY sys.Name0;
```

`v_RA_System_SystemOUName` contient une ligne par niveau d'OU parent : une machine dans `ZMTECH.LOCAL/SITES/PARIS/POSTES` en a quatre. Pour ne garder que l'OU la plus profonde, prends la plus longue :

```sql
SELECT ResourceID, MAX(System_OU_Name0) AS OU
FROM v_RA_System_SystemOUName
GROUP BY ResourceID;
```

(`MAX` sur du texte renvoie la valeur la plus grande dans l'ordre alphabétique ; comme chaque OU enfant commence par le chemin de son parent, c'est bien la plus profonde.)

### Doublons et enregistrements obsolètes

```sql
-- Noms présents plusieurs fois (réinstallation, clonage de VM)
SELECT Name0, COUNT(*) AS Nb
FROM v_R_System
GROUP BY Name0
HAVING COUNT(*) > 1;

-- Détail des doublons
SELECT ResourceID, Name0, Client0, Obsolete0, Active0, Creation_Date0, SMS_Unique_Identifier0
FROM v_R_System
WHERE Name0 IN (SELECT Name0 FROM v_R_System GROUP BY Name0 HAVING COUNT(*) > 1)
ORDER BY Name0, Creation_Date0;
```

Dans ton lab, si tu clones des VM clientes sans Sysprep, elles partagent le même GUID SMS et créent ce genre de doublons.

### Version du client

```sql
SELECT Client_Version0 AS VersionClient, COUNT(*) AS Nb
FROM v_R_System
WHERE Client0 = 1
GROUP BY Client_Version0
ORDER BY VersionClient DESC;
```

## Module 8 : mises à jour logicielles et conformité

La conformité des mises à jour se lit dans `v_Update_ComplianceStatusAll` : une ligne par couple (machine, mise à jour) avec un `Status` de 0 à 3. On la joint à `v_UpdateInfo` pour le titre et le KB, et à `v_CICategoryInfo_All` pour filtrer par classification ou produit.

### Les vues à connaître

| Vue | Contenu | Colonnes clés |
| --- | --- | --- |
| `v_UpdateInfo` | Catalogue des mises à jour synchronisées | CI\_ID, ArticleID (KB), BulletinID, Title, Severity, DatePosted, IsDeployed, IsSuperseded, IsExpired |
| `v_Update_ComplianceStatusAll` | État par machine et par mise à jour | ResourceID, CI\_ID, Status, LastStatusCheckTime |
| `v_CICategoryInfo_All` | Catégories d'une mise à jour | CI\_ID, CategoryTypeName, CategoryInstanceName |
| `v_AuthListInfo` | Groupes de mises à jour (SUG) | CI\_ID, Title |
| `v_CIRelation` | Liens entre CI (SUG vers mises à jour) | FromCI\_ID, ToCI\_ID, RelationType |
| `v_UpdateScanStatus` | Dernier scan WSUS du client | ResourceID, LastScanTime, LastErrorCode |
| `v_GS_QUICK_FIX_ENGINEERING` | Correctifs vus par WMI (Win32\_QuickFixEngineering, à activer) | HotFixID0, InstalledOn0 |

Codes `Status` : **0** = inconnu (pas encore scanné), **1** = non requise, **2** = requise (manquante), **3** = installée.

Codes `Severity` : 2 = faible, 6 = modérée, 8 = importante, 10 = critique.

Valeurs de `CategoryTypeName` : `UpdateClassification` (Security Updates, Critical Updates, Feature Packs…), `Product` (Windows 11, Microsoft 365 Apps…), `Company`.

### Mises à jour manquantes sur une machine

```sql
SELECT
    ui.ArticleID   AS KB,
    ui.Title       AS Titre,
    ui.Severity    AS Severite,
    ui.DatePosted  AS Publiee,
    ui.IsDeployed  AS Deployee
FROM v_Update_ComplianceStatusAll AS ucs
JOIN v_UpdateInfo AS ui  ON ui.CI_ID = ucs.CI_ID
JOIN v_R_System   AS sys ON sys.ResourceID = ucs.ResourceID
WHERE sys.Name0 = 'CLIENT01'
  AND ucs.Status = 2
  AND ui.IsSuperseded = 0
  AND ui.IsExpired = 0
ORDER BY ui.Severity DESC, ui.DatePosted DESC;
```

Filtre toujours `IsSuperseded = 0` et `IsExpired = 0` : sinon tu comptes des mises à jour remplacées que personne ne déploiera.

### Mises à jour de sécurité manquantes, par machine

```sql
SELECT
    sys.Name0                AS Machine,
    COUNT(*)                 AS NbManquantes,
    MIN(ui.DatePosted)       AS PlusAncienne
FROM v_Update_ComplianceStatusAll AS ucs
JOIN v_UpdateInfo         AS ui  ON ui.CI_ID = ucs.CI_ID
JOIN v_CICategoryInfo_All AS cat ON cat.CI_ID = ucs.CI_ID
JOIN v_R_System           AS sys ON sys.ResourceID = ucs.ResourceID
WHERE ucs.Status = 2
  AND ui.IsSuperseded = 0
  AND ui.IsExpired = 0
  AND cat.CategoryTypeName = 'UpdateClassification'
  AND cat.CategoryInstanceName IN ('Security Updates', 'Critical Updates')
GROUP BY sys.Name0
ORDER BY NbManquantes DESC;
```

### Qui n'a pas un KB précis

```sql
DECLARE @KB VARCHAR(20) = '5048685';   -- sans le préfixe "KB"

SELECT
    sys.Name0,
    CASE ucs.Status
        WHEN 0 THEN 'Inconnu' WHEN 1 THEN 'Non requise'
        WHEN 2 THEN 'Manquante' WHEN 3 THEN 'Installée'
    END AS Etat,
    ucs.LastStatusCheckTime
FROM v_UpdateInfo AS ui
JOIN v_Update_ComplianceStatusAll AS ucs ON ucs.CI_ID = ui.CI_ID
JOIN v_R_System AS sys ON sys.ResourceID = ucs.ResourceID
WHERE ui.ArticleID = @KB
ORDER BY ucs.Status DESC, sys.Name0;
```

Un KB peut correspondre à plusieurs CI (une par version ou architecture de Windows) : la requête les couvre toutes.

### Pourcentage de conformité d'un groupe de mises à jour (SUG)

```sql
DECLARE @SUG NVARCHAR(256) = 'Windows 11 - 2026-12';

WITH MajDuGroupe AS (
    SELECT rel.ToCI_ID AS CI_ID
    FROM v_AuthListInfo AS sug
    JOIN v_CIRelation   AS rel ON rel.FromCI_ID = sug.CI_ID
    WHERE sug.Title = @SUG
),
EtatParMachine AS (
    SELECT
        ucs.ResourceID,
        MAX(CASE WHEN ucs.Status = 2 THEN 1 ELSE 0 END) AS AUneManquante,
        MAX(CASE WHEN ucs.Status = 0 THEN 1 ELSE 0 END) AS AUnInconnu
    FROM v_Update_ComplianceStatusAll AS ucs
    JOIN MajDuGroupe AS g ON g.CI_ID = ucs.CI_ID
    GROUP BY ucs.ResourceID
)
SELECT
    COUNT(*)                                           AS NbMachines,
    SUM(CASE WHEN AUneManquante = 0 AND AUnInconnu = 0 THEN 1 ELSE 0 END) AS Conformes,
    SUM(AUneManquante)                                 AS NonConformes,
    CAST(100.0 * SUM(CASE WHEN AUneManquante = 0 AND AUnInconnu = 0 THEN 1 ELSE 0 END)
         / NULLIF(COUNT(*), 0) AS DECIMAL(5,1))        AS PctConformite
FROM EtatParMachine;
```

La syntaxe `WITH ... AS (...)` (CTE) est expliquée au module 10. Si tu veux te limiter à une collection, ajoute une jointure sur `v_FullCollectionMembership` dans `EtatParMachine`.

### Santé du scan WSUS

```sql
SELECT
    sys.Name0,
    uss.LastScanTime,
    uss.LastErrorCode
FROM v_R_System AS sys
LEFT JOIN v_UpdateScanStatus AS uss ON uss.ResourceID = sys.ResourceID
WHERE sys.Client0 = 1
  AND (uss.LastScanTime IS NULL
       OR uss.LastScanTime < DATEADD(DAY, -7, GETUTCDATE())
       OR uss.LastErrorCode <> 0)
ORDER BY uss.LastScanTime;
```

`LastErrorCode` est un entier signé : pour le lire comme dans les logs (`0x80244022`), convertis-le avec `CONVERT(VARCHAR(10), CAST(uss.LastErrorCode AS VARBINARY(4)), 1)`.

## Module 9 : déploiements (applications, packages, séquences de tâches)

`v_DeploymentSummary` donne le bilan de chaque déploiement, quel que soit son type ; les vues de détail par machine dépendent ensuite du type : `v_AppDeploymentAssetDetails` pour les applications, `v_ClientAdvertisementStatus` pour les packages, `v_TaskExecutionStatus` pour les séquences de tâches.

Les noms de colonnes de ces vues bougent parfois entre versions : en cas d'erreur, vérifie-les avec la requête `INFORMATION_SCHEMA.COLUMNS` du module 1.

### Bilan de tous les déploiements

```sql
SELECT
    ds.SoftwareName      AS Logiciel,
    ds.CollectionName    AS Collection,
    CASE ds.FeatureType
        WHEN 1 THEN 'Application'   WHEN 2 THEN 'Package/Programme'
        WHEN 5 THEN 'Mises à jour'  WHEN 6 THEN 'Ligne de base'
        WHEN 7 THEN 'Séquence de tâches'
    END                  AS Type,
    CASE ds.DeploymentIntent WHEN 1 THEN 'Requis' WHEN 2 THEN 'Disponible' END AS Intention,
    ds.NumberTargeted    AS Cibles,
    ds.NumberSuccess     AS Succes,
    ds.NumberInProgress  AS EnCours,
    ds.NumberErrors      AS Erreurs,
    ds.NumberUnknown     AS Inconnus,
    ds.DeploymentTime    AS Debut,
    ds.SummarizationTime AS DerniereSynthese
FROM v_DeploymentSummary AS ds
ORDER BY ds.DeploymentTime DESC;
```

Ces compteurs sont des **synthèses** recalculées périodiquement (`SummarizationTime`), pas du temps réel. Pour un chiffre à jour, interroge les vues de détail.

### Applications du catalogue

```sql
-- Dernière révision de chaque application, avec ses déploiements
SELECT
    app.DisplayName       AS Application,
    app.Manufacturer      AS Editeur,
    app.SoftwareVersion   AS Version,
    app.NumberOfDeploymentTypes AS NbTypesDeploiement,
    app.NumberOfDeployments     AS NbDeploiements,
    app.IsDeployed
FROM fn_ListLatestApplicationCIs(1033) AS app
ORDER BY app.DisplayName;
```

`1033` est le code langue (anglais) des métadonnées ; `1036` pour le français si ta console a des libellés en français.

### État d'une application par machine

```sql
SELECT
    ad.AppName       AS Application,
    ad.CollectionName,
    ad.MachineName   AS Machine,
    CASE ad.StatusType
        WHEN 1 THEN 'Succès'          WHEN 2 THEN 'En cours'
        WHEN 3 THEN 'Prérequis non remplis' WHEN 4 THEN 'Inconnu'
        WHEN 5 THEN 'Erreur'
    END              AS Etat
FROM v_AppDeploymentAssetDetails AS ad
WHERE ad.AppName LIKE '%7-Zip%'
ORDER BY ad.StatusType DESC, ad.MachineName;
```

### Packages et programmes

```sql
SELECT
    pkg.Name                 AS Package,
    adv.ProgramName          AS Programme,
    sys.Name0                AS Machine,
    cas.LastStateName        AS Etat,
    cas.LastStatusTime       AS DateEtat,
    cas.LastExecutionResult  AS CodeSortie
FROM v_ClientAdvertisementStatus AS cas
JOIN v_Advertisement AS adv ON adv.AdvertisementID = cas.AdvertisementID
JOIN v_Package       AS pkg ON pkg.PackageID       = adv.PackageID
JOIN v_R_System      AS sys ON sys.ResourceID      = cas.ResourceID
ORDER BY pkg.Name, sys.Name0;
```

`LastStateName` vaut par exemple `Succeeded`, `Failed`, `Waiting`, `No Status`. Un code de sortie `0` ou `3010` (redémarrage requis) est un succès pour un installeur MSI.

### Séquences de tâches : suivre un déploiement d'OS

```sql
-- Déroulement étape par étape de la dernière exécution sur une machine
SELECT
    tes.ExecutionTime,
    tes.Step,
    tes.GroupName,
    tes.ActionName,
    tes.LastStatusMessageIDName  AS Message,
    tes.ExitCode,
    tes.ActionOutput
FROM v_TaskExecutionStatus AS tes
JOIN v_R_System AS sys ON sys.ResourceID = tes.ResourceID
WHERE sys.Name0 = 'CLIENT02'
ORDER BY tes.ExecutionTime DESC, tes.Step DESC;

-- Première étape en erreur de chaque machine
SELECT sys.Name0, tes.ExecutionTime, tes.ActionName, tes.ExitCode
FROM v_TaskExecutionStatus AS tes
JOIN v_R_System AS sys ON sys.ResourceID = tes.ResourceID
WHERE tes.ExitCode <> 0
  AND tes.ActionName <> ''
ORDER BY tes.ExecutionTime DESC;
```

`ActionOutput` contient la sortie de l'étape (tronquée) : souvent suffisant pour diagnostiquer sans ouvrir `smsts.log`.

### Contenu sur les points de distribution

```sql
-- Packages dont le contenu n'est pas installé sur un DP
SELECT
    pkg.PackageID,
    pkg.Name,
    dp.ServerNALPath,
    dp.State,
    dp.InstallStatus
FROM v_PackageStatusDistPointsSumm AS dp
JOIN v_Package AS pkg ON pkg.PackageID = dp.PackageID
WHERE dp.State <> 0;     -- 0 = installé
```

`v_Package` couvre tout le contenu (packages, applications, images, pilotes, mises à jour) grâce à `PackageType`, pas seulement les packages classiques.

### Messages d'état

Quand une synthèse ne suffit pas, les messages d'état bruts racontent tout. Ils sont nombreux : filtre toujours sur la date.

```sql
SELECT TOP (200)
    sm.Time, sm.MachineName, sm.Component, sm.MessageID,
    CASE sm.Severity
        WHEN 1073741824 THEN 'Information'
        WHEN -2147483648 THEN 'Avertissement'
        WHEN -1073741824 THEN 'Erreur'
    END AS Severite
FROM v_StatusMessage AS sm
WHERE sm.Time >= DATEADD(HOUR, -24, GETDATE())
  AND sm.Severity = -1073741824
ORDER BY sm.Time DESC;
```

Les textes d'insertion des messages sont dans `v_StatMsgInsStrings` (jointure sur `RecordID`).

## Module 10 : SQL avancé

Quatre outils transforment une liste brute en rapport : les agrégats (`GROUP BY`), les CTE (`WITH`), les fonctions de fenêtre (`ROW_NUMBER() OVER`) et le pivot. Ils règlent aussi le problème des doublons vu au module 3.

### GROUP BY et HAVING

```sql
-- Nombre de machines par fabricant et modèle
SELECT
    cs.Manufacturer0 AS Fabricant,
    cs.Model0        AS Modele,
    COUNT(*)         AS Nb
FROM v_GS_COMPUTER_SYSTEM AS cs
GROUP BY cs.Manufacturer0, cs.Model0
ORDER BY Nb DESC;

-- Seulement les modèles présents à plus de 10 exemplaires
SELECT cs.Model0, COUNT(*) AS Nb
FROM v_GS_COMPUTER_SYSTEM AS cs
GROUP BY cs.Model0
HAVING COUNT(*) > 10;
```

Règle : toute colonne du `SELECT` qui n'est pas dans une fonction d'agrégat (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) doit figurer dans le `GROUP BY`. `WHERE` filtre les lignes avant le regroupement, `HAVING` filtre les groupes après.

### Agrégats conditionnels

Un `SUM(CASE ...)` compte plusieurs catégories en une seule passe :

```sql
SELECT
    COUNT(*)                                                       AS Total,
    SUM(CASE WHEN Client0 = 1 THEN 1 ELSE 0 END)                   AS AvecClient,
    SUM(CASE WHEN ISNULL(Client0, 0) = 0 THEN 1 ELSE 0 END)        AS SansClient,
    SUM(CASE WHEN Operating_System_Name_and0 LIKE '%Server%' THEN 1 ELSE 0 END) AS Serveurs
FROM v_R_System
WHERE ISNULL(Obsolete0, 0) = 0;
```

### CTE : découper une requête en étapes

Une CTE (`WITH nom AS (...)`) est une sous-requête nommée, utilisable comme une vue temporaire dans la requête qui suit. Elle rend lisibles les requêtes complexes.

```sql
WITH Disques AS (
    SELECT ResourceID,
           FreeSpace0 / 1024 AS Libre_Go,
           Size0 / 1024      AS Taille_Go
    FROM v_GS_LOGICAL_DISK
    WHERE DeviceID0 = 'C:'
),
Postes AS (
    SELECT ResourceID, Name0
    FROM v_R_System
    WHERE Client0 = 1 AND Operating_System_Name_and0 LIKE '%Workstation%'
)
SELECT p.Name0, d.Libre_Go, d.Taille_Go
FROM Postes AS p
JOIN Disques AS d ON d.ResourceID = p.ResourceID
WHERE d.Libre_Go < 20
ORDER BY d.Libre_Go;
```

### ROW\_NUMBER : garder une seule ligne par machine

C'est la solution aux doublons : numéroter les lignes de chaque machine et ne garder que la première.

```sql
-- Un seul processeur par machine (le premier socket)
WITH Cpu AS (
    SELECT
        ResourceID,
        Name0,
        NumberOfCores0,
        ROW_NUMBER() OVER (PARTITION BY ResourceID ORDER BY DeviceID0) AS rn
    FROM v_GS_PROCESSOR
)
SELECT sys.Name0, cpu.Name0 AS Processeur, cpu.NumberOfCores0 AS Coeurs
FROM v_R_System AS sys
JOIN Cpu AS cpu ON cpu.ResourceID = sys.ResourceID AND cpu.rn = 1;

-- Garder l'enregistrement le plus récent quand un nom apparaît en double
WITH Dedup AS (
    SELECT ResourceID, Name0, Creation_Date0,
           ROW_NUMBER() OVER (PARTITION BY Name0 ORDER BY Creation_Date0 DESC) AS rn
    FROM v_R_System
)
SELECT ResourceID, Name0, Creation_Date0
FROM Dedup
WHERE rn = 1;
```

`PARTITION BY` définit les groupes (ici chaque machine), `ORDER BY` l'ordre de numérotation à l'intérieur du groupe.

### Autres fonctions de fenêtre

```sql
-- Part de chaque modèle dans le parc, sans perdre le détail
SELECT
    Model0,
    COUNT(*) AS Nb,
    CAST(100.0 * COUNT(*) / SUM(COUNT(*)) OVER () AS DECIMAL(5,1)) AS PctParc,
    RANK() OVER (ORDER BY COUNT(*) DESC) AS Rang
FROM v_GS_COMPUTER_SYSTEM
GROUP BY Model0;

-- Évolution de l'espace libre entre deux inventaires (historique)
SELECT
    h.ResourceID, h.TimeStamp,
    h.FreeSpace0 / 1024 AS Libre_Go,
    (h.FreeSpace0 - LAG(h.FreeSpace0) OVER (PARTITION BY h.ResourceID ORDER BY h.TimeStamp)) / 1024 AS Variation_Go
FROM v_HS_LOGICAL_DISK AS h
WHERE h.DeviceID0 = 'C:';
```

`SUM(...) OVER ()` calcule le total sur toutes les lignes ; `LAG` lit la valeur de la ligne précédente.

### PIVOT : des lignes vers des colonnes

```sql
-- Nombre de machines par OS (lignes) et par site AD (colonnes)
SELECT *
FROM (
    SELECT Operating_System_Name_and0 AS OS, AD_Site_Name0 AS SiteAD, ResourceID
    FROM v_R_System
    WHERE Client0 = 1
) AS src
PIVOT (
    COUNT(ResourceID) FOR SiteAD IN ([Default-First-Site-Name], [Paris], [Lyon])
) AS pvt;
```

Les valeurs des colonnes doivent être listées à l'avance. Une alternative souvent plus simple : plusieurs `SUM(CASE WHEN SiteAD = 'Paris' THEN 1 ELSE 0 END)`.

### Tables temporaires

Pour une analyse en plusieurs étapes ou un résultat réutilisé plusieurs fois, une table temporaire (`#nom`) évite de recalculer :

```sql
SELECT ResourceID, Name0
INTO #Postes
FROM v_R_System
WHERE Client0 = 1 AND Operating_System_Name_and0 LIKE '%Workstation%';

SELECT COUNT(*) FROM #Postes;
SELECT p.Name0, cs.Model0 FROM #Postes AS p JOIN v_GS_COMPUTER_SYSTEM AS cs ON cs.ResourceID = p.ResourceID;

DROP TABLE #Postes;
```

La table `#Postes` vit dans `tempdb`, pas dans `CM_XXX`, et disparaît à la fermeture de la session : c'est compatible avec la règle de lecture seule.

## Module 11 : RBAC, rapports SSRS et exports PowerShell

Une requête testée dans SSMS devient un rapport publié dans la console en trois changements : remplacer les vues par leurs fonctions `fn_rbac_`, ajouter le paramètre `@UserSIDs`, et transformer les valeurs en dur en paramètres.

### Pourquoi les fonctions fn\_rbac\_

Les vues `v_` renvoient tout, sans tenir compte des droits MECM de la personne qui lit le rapport. Les fonctions `fn_rbac_` font le même travail, filtré par les étendues de sécurité et collections de l'utilisateur. Chaque vue courante a sa fonction :

| Vue | Fonction RBAC |
| --- | --- |
| `v_R_System` | `fn_rbac_R_System(@UserSIDs)` |
| `v_GS_COMPUTER_SYSTEM` | `fn_rbac_GS_COMPUTER_SYSTEM(@UserSIDs)` |
| `v_FullCollectionMembership` | `fn_rbac_FullCollectionMembership(@UserSIDs)` |
| `v_Collection` | `fn_rbac_Collection(@UserSIDs)` |
| `v_Add_Remove_Programs` | `fn_rbac_Add_Remove_Programs(@UserSIDs)` |
| `v_UpdateInfo` | `fn_rbac_UpdateInfo(@LocaleID, @UserSIDs)` |

Certaines prennent un paramètre de langue en plus : vérifie la signature dans SSMS (**Programmabilité > Fonctions > Fonctions table**).

### Tester une requête RBAC dans SSMS

Dans SSRS, `@UserSIDs` est rempli automatiquement. Dans SSMS, la valeur spéciale `'disabled'` désactive le filtre (réservé à un compte qui a déjà tous les droits) :

```sql
DECLARE @UserSIDs VARCHAR(16) = 'disabled';
DECLARE @CollID   VARCHAR(8)  = 'SMSDM003';

SELECT sys.Name0, cs.Manufacturer0, cs.Model0
FROM fn_rbac_R_System(@UserSIDs) AS sys
JOIN fn_rbac_FullCollectionMembership(@UserSIDs) AS fcm ON fcm.ResourceID = sys.ResourceID
LEFT JOIN fn_rbac_GS_COMPUTER_SYSTEM(@UserSIDs) AS cs   ON cs.ResourceID  = sys.ResourceID
WHERE fcm.CollectionID = @CollID
ORDER BY sys.Name0;
```

### Créer le rapport dans SSRS

1. Dans la console : **Surveillance > Rapports > Rapports**, clic droit sur un dossier > **Créer un rapport** > *Rapport SQL*. Report Builder s'ouvre.
2. **Source de données** : choisis la source partagée du site (`{5C6358F2-...}` dans le dossier racine `ConfigMgr_XXX`). Ne crée pas ta propre chaîne de connexion : tu perdrais le RBAC.
3. **Jeu de données** principal : colle la requête sans les lignes `DECLARE` de test. `@UserSIDs` et `@CollID` deviennent des paramètres.
4. Paramètre `@UserSIDs` : masqué (*Hidden*), valeur par défaut `=SrsResources.UserIdentity.GetUserSIDs(User!UserID)`. Les rapports Microsoft utilisent exactement cette expression.
5. Paramètre `@CollID` : crée un second jeu de données qui alimente la liste déroulante :

```sql
SELECT CollectionID, Name
FROM fn_rbac_Collection(@UserSIDs)
WHERE CollectionType = 2
ORDER BY Name;
```

6. Ajoute un tableau, glisse les champs, enregistre : le rapport apparaît dans la console et dans le portail web SSRS.

### Exporter en CSV avec PowerShell

Pour un export planifié ou un traitement de script, `Invoke-Sqlcmd` (module `SqlServer`) exécute la requête et renvoie des objets PowerShell.

```powershell
# Installation unique : Install-Module SqlServer -Scope CurrentUser
Import-Module SqlServer

$params = @{
    ServerInstance         = 'PRIVSRVSQL01'
    Database               = 'CM_XXX'
    TrustServerCertificate = $true    # certificat auto-signé du lab
    Query                  = @'
SELECT sys.Name0 AS Machine, os.Caption0 AS OS, os.BuildNumber0 AS Build
FROM v_R_System AS sys
JOIN v_GS_OPERATING_SYSTEM AS os ON os.ResourceID = sys.ResourceID
WHERE sys.Client0 = 1
ORDER BY sys.Name0;
'@
}

Invoke-Sqlcmd @params |
    Export-Csv -Path "C:\Temp\parc-$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation -Encoding UTF8 -Delimiter ';'
```

Le délimiteur `;` ouvre le CSV proprement dans un Excel français.

### Paramètres sûrs en PowerShell

Ne concatène jamais une valeur saisie dans le texte SQL : passe-la en variable.

```powershell
$machine = 'CLIENT01'
Invoke-Sqlcmd -ServerInstance 'PRIVSRVSQL01' -Database 'CM_XXX' -TrustServerCertificate `
    -Query 'SELECT * FROM v_R_System WHERE Name0 = $(Machine)' `
    -Variable "Machine='$machine'"
```

`-Variable` limite les risques, mais pour des scripts exposés à des saisies externes, préfère `System.Data.SqlClient.SqlCommand` avec `Parameters.AddWithValue()`, qui est un vrai paramètre SQL.

### Alternative sans SQL : WQL via le fournisseur SMS

Les mêmes données existent côté WMI sur le serveur de site (`root\SMS\site_XXX`), interrogeables en WQL. C'est ce qu'utilisent les collections et les requêtes de la console. SQL reste plus rapide et plus riche pour le reporting ; WQL sert pour les collections.

## Module 12 : performances et bonnes pratiques

La base `CM_XXX` est celle qui fait tourner ton site : une requête lourde ralentit la console, les évaluations de collections et le traitement des messages. Dans un lab ça ne gêne que toi ; en production, une requête mal écrite peut dégrader le site pendant les heures ouvrées.

### Écrire des requêtes qui restent rapides

- **Ne sélectionne que les colonnes utiles.** `SELECT *` sur des vues larges lit beaucoup plus de données, et les vues MECM cachent souvent plusieurs jointures.
- **Filtre tôt et sur des colonnes simples.** `WHERE Name0 = 'CLIENT01'` utilise un index ; `WHERE UPPER(Name0) = 'CLIENT01'` ou `WHERE Name0 LIKE '%01'` obligent à lire toute la vue. La collation par défaut de MECM (`SQL_Latin1_General_CP1_CI_AS`) est insensible à la casse : `UPPER` est inutile.
- **Un `LIKE` qui commence par `%` ne peut pas utiliser d'index.** Il reste acceptable sur `v_R_System` (petite), à éviter sur `v_GS_SoftwareFile` ou `v_StatusMessage` (très grandes).
- **Préfère `EXISTS` / `NOT EXISTS` à `IN` / `NOT IN` avec sous-requête.** `NOT IN` donne en plus un résultat vide si la sous-requête renvoie un seul NULL.
- **Limite les vues volumineuses par date** : messages d'état, historique d'inventaire, exécutions de séquences de tâches.
- **Teste avec `TOP (100)`**, retire-le seulement quand la requête est correcte.
- **Évite les fonctions sur une colonne dans une jointure** (`ON CAST(a.x AS INT) = b.y`) : l'index n'est plus utilisé.

### NOLOCK : à connaître, à utiliser en connaissance de cause

Beaucoup de requêtes communautaires ajoutent `WITH (NOLOCK)` ou `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;` en tête de script. Cela évite que la requête bloque (ou soit bloquée par) les écritures du site.

```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SELECT Name0 FROM v_R_System;
```

La contrepartie : tu peux lire des données en cours d'écriture, donc légèrement incohérentes. C'est acceptable pour un inventaire ou un comptage, pas pour un audit qui doit être exact.

### Mesurer

```sql
SET STATISTICS TIME ON;
SET STATISTICS IO ON;
-- ta requête ici
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

L'onglet **Messages** de SSMS affiche le temps CPU et les lectures logiques par table. Pour aller plus loin : **Ctrl+M** (plan d'exécution réel) montre où part le temps ; un *Table Scan* ou un *Clustered Index Scan* sur une grosse table signale un filtre qui ne profite pas d'un index.

### Organisation et hygiène

- **Un fichier `.sql` par requête**, avec un en-tête : objectif, vues utilisées, auteur, date, version de MECM testée.
- **Range-les dans Git** à côté de tes scripts : tu retrouves l'historique et tu peux les réutiliser d'un lab à l'autre.
- **Paramètres en tête de script** (`DECLARE @CollID`, `@KB`, `@Machine`) plutôt que des valeurs dispersées dans le code.
- **Indentation et alias cohérents** : `sys` pour `v_R_System`, `cs` pour `COMPUTER_SYSTEM`, `os` pour `OPERATING_SYSTEM`, `fcm` pour `FullCollectionMembership`.
- **Un compte dédié au reporting**, membre de `smsschm_users` uniquement, jamais `sysadmin`.
- **Après une mise à jour de MECM**, relance tes requêtes principales : une colonne renommée se voit tout de suite.

## Exercices pratiques

Dix exercices, du plus simple au plus complet, à faire sur ton lab avant de lire les corrigés. Coche-les au fur et à mesure.

- [ ] **1. (Module 2)** Liste le nom, l'OS et la date de création de toutes les machines non obsolètes, de la plus récente à la plus ancienne.
- [ ] **2. (Module 2)** Compte les machines avec client et sans client, en gérant correctement les NULL.
- [ ] **3. (Module 3)** Pour chaque machine avec client : nom, fabricant, modèle, numéro de série. Les machines sans inventaire doivent apparaître avec des cases vides.
- [ ] **4. (Module 4)** Liste les machines dont le C: a moins de 15 % d'espace libre, avec la taille et l'espace libre en Go (une décimale).
- [ ] **5. (Module 4)** Liste les machines non redémarrées depuis plus de 7 jours, avec le nombre de jours.
- [ ] **6. (Module 5)** Donne le nombre de machines par version de Microsoft Edge.
- [ ] **7. (Module 6)** Liste toutes les collections dont CLIENT01 est membre, avec leur nombre de membres.
- [ ] **8. (Modules 7 et 10)** Produit un tableau de bord d'une ligne : total de clients, actifs, inactifs, CcmEval en échec, et pourcentage d'actifs.
- [ ] **9. (Module 8)** Pour chaque machine de la collection `SMSDM003`, compte les mises à jour de sécurité manquantes (non remplacées, non expirées). Les machines à jour doivent apparaître avec 0.
- [ ] **10. (Synthèse)** Fiche complète d'une machine (paramètre `@Machine`) : OS, build, modèle, série, RAM en Go, espace libre C:, dernier inventaire matériel, dernière demande de stratégie, nombre de logiciels installés, nombre de mises à jour manquantes.

### Corrigés

**Exercice 1**

```sql
SELECT Name0, Operating_System_Name_and0, Creation_Date0
FROM v_R_System
WHERE ISNULL(Obsolete0, 0) = 0
ORDER BY Creation_Date0 DESC;
```

**Exercice 2**

```sql
SELECT
    SUM(CASE WHEN Client0 = 1 THEN 1 ELSE 0 END)            AS AvecClient,
    SUM(CASE WHEN ISNULL(Client0, 0) = 0 THEN 1 ELSE 0 END) AS SansClient
FROM v_R_System
WHERE ISNULL(Obsolete0, 0) = 0;
```

**Exercice 3**

```sql
SELECT sys.Name0, cs.Manufacturer0, cs.Model0, bios.SerialNumber0
FROM v_R_System AS sys
LEFT JOIN v_GS_COMPUTER_SYSTEM AS cs   ON cs.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_PC_BIOS         AS bios ON bios.ResourceID = sys.ResourceID
WHERE sys.Client0 = 1
ORDER BY sys.Name0;
```

**Exercice 4**

```sql
SELECT
    sys.Name0,
    CAST(ld.Size0 / 1024.0      AS DECIMAL(8,1)) AS Taille_Go,
    CAST(ld.FreeSpace0 / 1024.0 AS DECIMAL(8,1)) AS Libre_Go,
    CAST(100.0 * ld.FreeSpace0 / NULLIF(ld.Size0, 0) AS DECIMAL(5,1)) AS PctLibre
FROM v_R_System AS sys
JOIN v_GS_LOGICAL_DISK AS ld ON ld.ResourceID = sys.ResourceID
WHERE ld.DeviceID0 = 'C:'
  AND 100.0 * ld.FreeSpace0 / NULLIF(ld.Size0, 0) < 15
ORDER BY PctLibre;
```

**Exercice 5**

```sql
SELECT sys.Name0, os.LastBootUpTime0,
       DATEDIFF(DAY, os.LastBootUpTime0, GETDATE()) AS Jours
FROM v_R_System AS sys
JOIN v_GS_OPERATING_SYSTEM AS os ON os.ResourceID = sys.ResourceID
WHERE os.LastBootUpTime0 < DATEADD(DAY, -7, GETDATE())
ORDER BY Jours DESC;
```

**Exercice 6**

```sql
SELECT Version0, COUNT(DISTINCT ResourceID) AS NbMachines
FROM v_Add_Remove_Programs
WHERE DisplayName0 = 'Microsoft Edge'
GROUP BY Version0
ORDER BY NbMachines DESC;
```

**Exercice 7**

```sql
SELECT col.CollectionID, col.Name, col.MemberCount
FROM v_FullCollectionMembership AS fcm
JOIN v_Collection AS col ON col.CollectionID = fcm.CollectionID
WHERE fcm.Name = 'CLIENT01'
ORDER BY col.Name;
```

**Exercice 8**

```sql
SELECT
    COUNT(*)                                                    AS Total,
    SUM(CASE WHEN ch.ClientActiveStatus = 1 THEN 1 ELSE 0 END)  AS Actifs,
    SUM(CASE WHEN ch.ClientActiveStatus = 0 THEN 1 ELSE 0 END)  AS Inactifs,
    SUM(CASE WHEN ch.LastEvaluationHealthy = 2 THEN 1 ELSE 0 END) AS CcmEvalEchec,
    CAST(100.0 * SUM(CASE WHEN ch.ClientActiveStatus = 1 THEN 1 ELSE 0 END)
         / NULLIF(COUNT(*), 0) AS DECIMAL(5,1))                 AS PctActifs
FROM v_CH_ClientSummary AS ch;
```

**Exercice 9**

```sql
WITH Manquantes AS (
    SELECT ucs.ResourceID, COUNT(DISTINCT ucs.CI_ID) AS Nb
    FROM v_Update_ComplianceStatusAll AS ucs
    JOIN v_UpdateInfo         AS ui  ON ui.CI_ID  = ucs.CI_ID
    JOIN v_CICategoryInfo_All AS cat ON cat.CI_ID = ucs.CI_ID
    WHERE ucs.Status = 2
      AND ui.IsSuperseded = 0 AND ui.IsExpired = 0
      AND cat.CategoryTypeName = 'UpdateClassification'
      AND cat.CategoryInstanceName = 'Security Updates'
    GROUP BY ucs.ResourceID
)
SELECT fcm.Name, ISNULL(m.Nb, 0) AS MajSecuriteManquantes
FROM v_FullCollectionMembership AS fcm
LEFT JOIN Manquantes AS m ON m.ResourceID = fcm.ResourceID
WHERE fcm.CollectionID = 'SMSDM003'
ORDER BY MajSecuriteManquantes DESC, fcm.Name;
```

Le `LEFT JOIN` sur la CTE et le `ISNULL(m.Nb, 0)` font apparaître les machines à jour avec 0.

**Exercice 10**

```sql
DECLARE @Machine NVARCHAR(64) = 'CLIENT01';

SELECT
    sys.Name0                                                AS Machine,
    os.Caption0                                              AS OS,
    os.BuildNumber0                                          AS Build,
    cs.Model0                                                AS Modele,
    bios.SerialNumber0                                       AS NumSerie,
    CAST(cs.TotalPhysicalMemory0 / 1048576.0 AS DECIMAL(6,1)) AS RAM_Go,
    CAST(ld.FreeSpace0 / 1024.0 AS DECIMAL(8,1))             AS LibreC_Go,
    ws.LastHWScan                                            AS DernierInventaire,
    ch.LastPolicyRequest                                     AS DerniereStrategie,
    (SELECT COUNT(DISTINCT arp.DisplayName0)
       FROM v_Add_Remove_Programs AS arp
      WHERE arp.ResourceID = sys.ResourceID)                 AS NbLogiciels,
    (SELECT COUNT(*)
       FROM v_Update_ComplianceStatusAll AS ucs
       JOIN v_UpdateInfo AS ui ON ui.CI_ID = ucs.CI_ID
      WHERE ucs.ResourceID = sys.ResourceID AND ucs.Status = 2
        AND ui.IsSuperseded = 0 AND ui.IsExpired = 0)        AS NbMajManquantes
FROM v_R_System AS sys
LEFT JOIN v_GS_OPERATING_SYSTEM   AS os   ON os.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_COMPUTER_SYSTEM    AS cs   ON cs.ResourceID   = sys.ResourceID
LEFT JOIN v_GS_PC_BIOS            AS bios ON bios.ResourceID = sys.ResourceID
LEFT JOIN v_GS_LOGICAL_DISK       AS ld   ON ld.ResourceID   = sys.ResourceID AND ld.DeviceID0 = 'C:'
LEFT JOIN v_GS_WORKSTATION_STATUS AS ws   ON ws.ResourceID   = sys.ResourceID
LEFT JOIN v_CH_ClientSummary      AS ch   ON ch.ResourceID   = sys.ResourceID
WHERE sys.Name0 = @Machine;
```

Les deux compteurs sont des **sous-requêtes corrélées** dans le `SELECT` : elles évitent de multiplier les lignes, ce que des jointures sur `v_Add_Remove_Programs` et `v_Update_ComplianceStatusAll` auraient fait.

## Annexe : aide-mémoire

### Vues par besoin

| Besoin | Vue | Jointure |
| --- | --- | --- |
| Liste des machines | `v_R_System` | ResourceID |
| Utilisateurs | `v_R_User` | ResourceID |
| OU d'une machine | `v_RA_System_SystemOUName` | ResourceID |
| Adresses IP / MAC | `v_RA_System_IPAddresses`, `v_RA_System_MACAddresses` | ResourceID |
| Fabricant, modèle, RAM | `v_GS_COMPUTER_SYSTEM` | ResourceID |
| OS, build, dernier démarrage | `v_GS_OPERATING_SYSTEM` | ResourceID |
| Numéro de série, BIOS | `v_GS_PC_BIOS` | ResourceID |
| Disques et espace libre | `v_GS_LOGICAL_DISK` | ResourceID |
| Type de châssis | `v_GS_SYSTEM_ENCLOSURE` | ResourceID |
| TPM / BitLocker | `v_GS_TPM`, `v_GS_ENCRYPTABLE_VOLUME` | ResourceID |
| Date du dernier inventaire | `v_GS_WORKSTATION_STATUS` (LastHWScan) | ResourceID |
| Logiciels installés | `v_Add_Remove_Programs` | ResourceID |
| Utilisateur principal | `v_UsersPrimaryMachines` | MachineID, UserResourceID |
| Collections | `v_Collection` | CollectionID |
| Membres de collection | `v_FullCollectionMembership` | CollectionID, ResourceID |
| Fenêtres de maintenance | `v_ServiceWindow` | CollectionID |
| Santé du client | `v_CH_ClientSummary` | ResourceID |
| Catalogue de mises à jour | `v_UpdateInfo` | CI\_ID |
| Conformité des mises à jour | `v_Update_ComplianceStatusAll` | ResourceID, CI\_ID |
| Classification d'une mise à jour | `v_CICategoryInfo_All` | CI\_ID |
| Groupes de mises à jour | `v_AuthListInfo` + `v_CIRelation` | CI\_ID |
| Bilan des déploiements | `v_DeploymentSummary` | AssignmentID |
| État des applications | `v_AppDeploymentAssetDetails` | AssignmentID, MachineID |
| État des packages | `v_ClientAdvertisementStatus` + `v_Advertisement` + `v_Package` | AdvertisementID, PackageID |
| Séquences de tâches | `v_TaskExecutionStatus` | AdvertisementID, ResourceID |
| Messages d'état | `v_StatusMessage`, `v_StatMsgInsStrings` | RecordID |
| Sites | `v_Site` | SiteCode |
| Découvrir le schéma | `v_GroupMap`, `INFORMATION_SCHEMA.COLUMNS` | — |

### Codes d'état

| Vue.colonne | Valeurs |
| --- | --- |
| `v_Update_ComplianceStatusAll.Status` | 0 inconnu · 1 non requise · 2 requise (manquante) · 3 installée |
| `v_UpdateInfo.Severity` | 2 faible · 6 modérée · 8 importante · 10 critique |
| `v_Collection.CollectionType` | 1 utilisateurs · 2 appareils |
| `v_DeploymentSummary.FeatureType` | 1 application · 2 package/programme · 5 mises à jour · 6 ligne de base · 7 séquence de tâches |
| `v_DeploymentSummary.DeploymentIntent` | 1 requis · 2 disponible |
| `v_AppDeploymentAssetDetails.StatusType` | 1 succès · 2 en cours · 3 prérequis non remplis · 4 inconnu · 5 erreur |
| `v_CH_ClientSummary.ClientActiveStatus` | 0 inactif · 1 actif |
| `v_CH_ClientSummary.LastEvaluationHealthy` | 1 sain · 2 échec |
| `v_GS_ENCRYPTABLE_VOLUME.ProtectionStatus0` | 0 non protégé · 1 protégé · 2 inconnu |
| `v_GS_LOGICAL_DISK.DriveType0` | 2 amovible · 3 local · 4 réseau · 5 CD/DVD |
| `v_StatusMessage.Severity` | 1073741824 information · -2147483648 avertissement · -1073741824 erreur |

### Collections intégrées

| ID | Nom |
| --- | --- |
| `SMS00001` | All Systems |
| `SMS00002` | All Users |
| `SMS00003` | All User Groups |
| `SMS00004` | All Users and User Groups |
| `SMSDM001` | All Mobile Devices |
| `SMSDM003` | All Desktop and Server Clients |

### Squelette de requête

```sql
USE CM_XXX;
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;   -- optionnel, voir module 12

DECLARE @CollID VARCHAR(8) = 'SMSDM003';

SELECT
    sys.Name0 AS Machine
    -- , autres colonnes
FROM v_R_System AS sys
JOIN v_FullCollectionMembership AS fcm ON fcm.ResourceID = sys.ResourceID
-- LEFT JOIN v_GS_xxx AS x ON x.ResourceID = sys.ResourceID
WHERE fcm.CollectionID = @CollID
  AND sys.Client0 = 1
ORDER BY sys.Name0;
```

### Pour aller plus loin

- [Microsoft Learn : SQL Server views in Configuration Manager](https://learn.microsoft.com/mem/configmgr/develop/core/understand/sqlviews/sql-server-views-configuration-manager) : liste des familles de vues et de leurs relations.
- [Microsoft Learn : Creating custom reports by using SQL Server views](https://learn.microsoft.com/mem/configmgr/develop/core/understand/sqlviews/create-custom-reports-using-sql-server-views) : requêtes d'exemple par catégorie et exercices sur les rapports.
- [Microsoft Learn : How to create Configuration Manager reports](https://learn.microsoft.com/mem/configmgr/develop/core/understand/sqlviews/how-to-create-configuration-manager-reports) : création d'un rapport SQL depuis la console.
