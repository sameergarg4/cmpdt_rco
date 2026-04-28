# 01 — Secrets in plaintext in appsettings.json

**Priority:** 🔴 **P0 — critical (credentials already exposed)**

---

## What's wrong

[RequestManagement/API/RequestApi/appsettings.json](../../../RequestManagement/API/RequestApi/appsettings.json) contains **live production credentials** committed to the repository:

| Line | Secret |
|---|---|
| 33 | Azure Storage account key (`weucmpazstorage`) |
| 37 | Azure Storage account key (`weucmpstorageprodsat`) |
| 40 | Azure SQL password (`cmp_admin@weucmpdev`) |
| 42 | Cosmos DB primary key (prod — `cosmos-weu-cmp`) |
| 48 | Cosmos DB primary key (dev — `cosmos-weu-cmp-dev`) |
| 27 | SendGrid API key (`SG.zCO5Hq2iRSeUmM8C0rye5g...`) |
| 60 | Azure SQL password (`CMP_Dimensions` db) |

These same files exist — with live secrets — in other projects in the repo:
- [SiteAssessmentAPI/.../appsettings.json](../../../SiteAssessmentAPI/API/SiteAssessmentToolApi/SiteAssessmentToolApi/appsettings.json)
- [UserManagement/API/API/appsettings.json](../../../UserManagement/API/API/appsettings.json)
- [WebJobs/ArchiveEmailNotification/appsettings.json](../../../WebJobs/ArchiveEmailNotification/appsettings.json)
- [MainUIApp/MainUIApp/appsettings.json](../../../MainUIApp/MainUIApp/appsettings.json)

## Why it matters

- Anyone with read access to the repository (including every past contributor, every CI log, every laptop that ever cloned it) has **full administrative access** to production Cosmos DB, SQL, Blob/Table Storage, and can send emails as `no-reply@ikea.com`.
- Git history preserves deleted secrets forever — removing the keys in a new commit does **not** undo the exposure.
- `TrustServerCertificate=False;Encrypt=True` in the SQL connection string is good, but irrelevant once the password is public.

## What to do (immediate — within 24h)

1. **Rotate every secret listed above.** In the Azure portal:
   - Cosmos DB → Keys → Regenerate *both* primary and secondary.
   - Storage accounts → Access keys → Rotate.
   - Azure SQL → reset `cmp_admin` password.
   - SendGrid → revoke key, issue new one.
2. **Revoke any apps/integrations that held the old keys**, then give them the new ones via Key Vault.

## What to do (permanent — within one sprint)

1. Move every secret to **Azure Key Vault** (or App Service Configuration with Key Vault references).
2. Replace the values in `appsettings.json` with placeholders and add `appsettings.Development.json` (gitignored) for local overrides.
   ```jsonc
   "CosmosDb": {
     "Endpoint":      "",  // set via env var CosmosDb__Endpoint or Key Vault
     "Key":           "",
     "DatabaseName":  "CMPDBPROD",
     "ContainerName": "Requests"
   }
   ```
3. Use **Managed Identity** for Azure services → Cosmos / Storage so the key never has to exist on disk at all.
4. Add a pre-commit hook + CI check (e.g. [gitleaks](https://github.com/gitleaks/gitleaks)) that fails the build if a secret pattern is detected.
5. Rewrite Git history (`git filter-repo`) to purge the old secrets from the repo, then force-push. All developers must re-clone.

## Verification

- Search the repo: `grep -rE "AccountKey=|SG\.|Password=" --include="*.json"` must return zero results (excluding the placeholders).
- Run `gitleaks detect` on the full repo history → no findings.
