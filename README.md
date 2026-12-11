# Terraform Azure Backup with Alerts and Tiers

An Azure backup system deployed with Terraform. It stores business files in geo-redundant storage, keeps version history, moves aging data to cheaper tiers automatically, emails a daily confirmation, and alerts the owner if backups stop arriving.

**Video walkthrough:** [Terraform Azure Backup with Alerts and Tiers (Loom)](https://www.loom.com/share/a2d66aea173c41c593a9f5e4b8e7437f)

## The Business Problem This Lab Solves

Many small businesses still back up by hand: someone copies files to an external drive when they remember to. That process fails quietly. The drive sits in the same office as the original data, nobody notices when a week goes by without a backup, an overwritten file is gone for good, and old data piles up with no plan for what to keep.

This lab replaces that manual process with cloud storage that protects itself. Files are copied to a second Azure region, earlier versions are kept, deleted data can be recovered, storage costs are managed by policy, and the owner gets a daily email plus an alert if writes stop for 24 hours.

## How This Lab Solves It

| Business challenge | Solution in this lab | Proof |
|---|---|---|
| A single drive or site can be lost | Storage account `stbackuptimothy` with GRS (geo-redundant) replication and TLS 1.2 minimum | [Storage account code](screenshots/01-storage-account-code.png) shows `account_replication_type = "GRS"` and `min_tls_version = "TLS1_2"` |
| Overwritten or deleted files are lost permanently | Blob versioning plus 30-day soft delete for blobs and containers | Versioning was verified by overwriting `test/backup_test.txt` and seeing a current and a previous version. Container soft delete was used to restore the `documents` container after an accidental deletion (see Troubleshooting) |
| Different data types are mixed together | Three private containers: `documents`, `database-exports`, `application-files` | [Containers in the portal](screenshots/06-containers.png), all set to Private |
| Backup storage costs grow without limit | `backup-lifecycle` policy: Cool after 30 days, Archive after 90, delete after 365; old versions deleted after 30 days | [Lifecycle policy code](screenshots/02-lifecycle-policy-code.png) |
| Nobody notices when backups stop | `alert-no-backup-writes` metric alert on zero PutBlob/PutBlock writes in 24 hours, emailing through action group `ag-backup-timothy` | [Alert rule in the portal](screenshots/07-alert-rule.png) shows the `Transactions < 1` condition and the email action. The rule is in place; it has not fired during the lab |
| No routine confirmation the storage is reachable | Logic App `la-backup-confirm-timothy` runs daily at 8:00 AM Eastern, lists blobs in `documents`, and emails the file count | [Recurrence trigger](screenshots/08-recurrence-trigger.png) and the [confirmation email](screenshots/14-email-fixed-date.png) reporting 1 file |
| No record of who touched backup data | Diagnostic setting `diag-storage-to-law` sends StorageRead, StorageWrite, StorageDelete logs and Transaction metrics to Log Analytics `law-backup-timothy` | [Resource group](screenshots/05-resource-group.png) shows the Log Analytics workspace deployed alongside the storage account |

## Architecture

```mermaid
flowchart LR
    subgraph RG[rg-backup-timothy]
        SA[(stbackuptimothy<br/>GRS, versioning,<br/>30-day soft delete)]
        C1[documents]
        C2[database-exports]
        C3[application-files]
        LP[backup-lifecycle<br/>Hot > Cool > Archive > Delete]
        LAW[law-backup-timothy<br/>Log Analytics]
        AL[alert-no-backup-writes<br/>0 writes in 24h]
        AG[ag-backup-timothy<br/>action group]
        LA[la-backup-confirm-timothy<br/>daily 8 AM]
    end
    SA --- C1 & C2 & C3
    LP --> SA
    SA -- read/write/delete logs --> LAW
    SA -- Transactions metric --> AL --> AG --> Email[Owner email]
    LA -- list blobs --> C1
    LA -- daily confirmation --> Email
    SA -. geo-replication .-> Secondary[(Secondary region)]
```

## Build Walkthrough

### 1. Define variables and outputs

`variables.tf` takes a name, region, alert email and tags, so resource names stay unique and the same code can be reused. `terraform.tfvars` holds the values (use `terraform.tfvars.example` as a template; the real file is git-ignored). `outputs.tf` exposes the storage account name, Log Analytics ID and Logic App endpoint, and marks the connection string as sensitive so it isn't printed in the terminal.

![Outputs file in VS Code](screenshots/04-outputs.png)

### 2. Write the storage account

The storage account is the core of the system. GRS keeps a copy in a second region, TLS 1.2 rejects older protocols, versioning keeps earlier copies of overwritten files, and soft delete holds deleted blobs and containers for 30 days.

![Storage account and containers in main.tf](screenshots/01-storage-account-code.png)

The screenshot shows the replication type, TLS setting, versioning, both retention policies, and the start of the three private containers.

### 3. Add the lifecycle policy

The `backup-lifecycle` rule moves current files to Cool after 30 days without changes, to Archive after 90, and deletes them after 365. Superseded versions are deleted after 30 days, so version history doesn't grow forever.

![Lifecycle management policy in main.tf](screenshots/02-lifecycle-policy-code.png)

### 4. Add monitoring, the action group, the Logic App and the alert

Log Analytics and a diagnostic setting capture blob reads, writes and deletes. The action group sends email to the owner. The Logic App is created empty here and configured in the designer later. The metric alert watches `Transactions`, filtered to `PutBlob` and `PutBlock` so that quiet read periods don't trigger it.

![Action group, Logic App and metric alert in main.tf](screenshots/03-alert-and-logic-app-code.png)

### 5. Deploy

```powershell
terraform init
terraform plan
terraform apply
```

The resource group shows the deployed resources: the action group, metric alert, Logic App, Log Analytics workspace and storage account. The `azureblob` and `office365` API connections were added later, when the Logic App was configured.

![Resource group with deployed resources](screenshots/05-resource-group.png)

The storage account shows the three containers, all private (`$logs` is created by Azure for logging).

![Containers in stbackuptimothy](screenshots/06-containers.png)

The alert rule is scoped to `stbackuptimothy`, uses the condition `Transactions < 1`, and emails through `ag-backup-timothy`.

![alert-no-backup-writes rule](screenshots/07-alert-rule.png)

### 6. Configure the daily confirmation Logic App

**Recurrence trigger.** Interval 1, frequency Day, Eastern time, start time `2026-12-11T08:00:00`, hour 8, minute 0. The preview confirms "Runs at 8:00 every day".

![Recurrence trigger settings](screenshots/08-recurrence-trigger.png)

**Lists blobs (V2).** Connected to the storage account with an access-key connection, pointed at the `/documents` folder.

![Lists blobs V2 action](screenshots/09-list-blobs.png)

**Send an email (V2).** The subject adds the date with `formatDateTime(utcNow(), 'yyyy-MM-dd')`. The body reports the file count with `length(body('Lists_blobsV2')?['value'])`. The wording says what the check actually confirms: the container was reachable and files were listed. It does not claim backup health, which this workflow doesn't test.

![Send an email V2 action](screenshots/10-email-action.png)

### 7. Upload a test file and verify versioning

```powershell
"Backup test file created $(Get-Date)" | Out-File -FilePath "$env:TEMP\backup_test.txt" -Encoding utf8

az storage blob upload `
  --account-name stbackuptimothy `
  --container-name documents `
  --name test/backup_test.txt `
  --file "$env:TEMP\backup_test.txt" `
  --auth-mode login

"Updated content - second version $(Get-Date)" | Out-File -FilePath "$env:TEMP\backup_test.txt" -Encoding utf8

az storage blob upload `
  --account-name stbackuptimothy `
  --container-name documents `
  --name test/backup_test.txt `
  --file "$env:TEMP\backup_test.txt" `
  --auth-mode login `
  --overwrite

az storage blob list `
  --account-name stbackuptimothy `
  --container-name documents `
  --include v `
  --auth-mode login `
  --output table
```

The list showed two rows for `test/backup_test.txt`: the current version and one previous version. An earlier portal upload also showed a blob with status `PreviousVersion` in its properties.

### 8. Run the workflow and check the email

A manual run of the Logic App sent the confirmation email. It reported that the `documents` container was accessed and returned 1 file.

![Confirmation email with the correct date](screenshots/14-email-fixed-date.png)

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| Saving the workflow failed with an invalid date/time error on the Recurrence trigger | The Start time field didn't have a complete timestamp | Entered `2026-12-11T08:00:00` with the Eastern time zone selected, plus hour 8 and minute 0 |
| Saving failed because the email referenced an action that didn't exist | The expression used `List_blobs`, but the action's internal name was `Lists_blobsV2` | Updated the expression to `length(body('Lists_blobsV2')?['value'])` |
| The subject showed `2026-17-11` | The format string used lowercase `mm` (minutes) instead of `MM` (month) | Changed it to `yyyy-MM-dd` |
| The `documents` container was accidentally deleted during testing | Human error | Turned on "Show deleted containers" and used **Undelete**. Container soft delete, set to 30 days in Terraform, made the recovery possible |
| Confirmation emails landed in spam | Gmail flagged the sender | Marked as not spam and created a filter to never send these messages to spam |

Fixed action name:

![Corrected blob-count expression](screenshots/11-fixed-action-name.png)

Date format before and after:

![Corrected date format expression](screenshots/12-fixed-date-format.png)

![Email showing the wrong date](screenshots/13-email-wrong-date.png)

`utcNow()` returns UTC, so a run after 7 PM Eastern shows the next day's date. The scheduled 8 AM run shows the correct local date.

## Skills Demonstrated

- **Infrastructure as code:** Terraform with variables, tfvars, sensitive outputs and the AzureRM provider
- **Data protection:** GRS replication, blob versioning, blob and container soft delete
- **Cost management:** lifecycle tiering across Hot, Cool and Archive, with version cleanup
- **Monitoring:** Log Analytics, diagnostic settings, dimension-filtered metric alerts, action groups
- **Automation:** Logic Apps recurrence trigger, Azure Blob Storage and Office 365 connectors, workflow expressions
- **Azure CLI:** blob upload, overwrite and version listing with Entra ID (`--auth-mode login`)
- **Troubleshooting and recovery:** workflow validation errors, expression debugging, container restore

## Cleanup

To avoid ongoing charges, remove the lab when finished:

```powershell
terraform destroy
```

Then delete the `azureblob` and `office365` API connections in the resource group if they remain, since Terraform didn't create them.

## Follow-up Labs

- Define the Logic App trigger and actions in Terraform instead of the portal, so the whole system is code
- Add a restore drill that downloads a previous version and compares it to the original
- Replace the access-key storage connection with a managed identity
- Add a Log Analytics query and workbook showing daily write volume by container
- Add Azure Backup vaulted backup for blobs for protection beyond versioning
