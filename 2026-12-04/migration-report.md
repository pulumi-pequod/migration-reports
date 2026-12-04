# Pulumi Migration Report — `pequod`

> **Generated:** December 4, 2026 (week of Nov 30 – Dec 4)
> **Source:** Pulumi Insights (4 scanned accounts, 1 enrolled but never scanned) + Pulumi Cloud resource index + stack/update APIs
> **Scope:** Every resource discovered in enrolled Insights accounts (full scan of the index, all 1,341 records classified; no sampling).
> **Action taken:** None. This report only observes and recommends.

---

## 1. Executive Summary

**Org-wide migration (Insights-discovered resources)**

```
░░░░░░░░░░░░░░░░░░░░ 1.9%   (26 of 1,341 discovered resources are in a Pulumi stack)
```

`pequod` is the Pulumi CE (Customer Engineering) shared demo/workshop org, so this is a demo estate, not production. Separately, the org runs **108 stacks across 55 projects** with **774 resources** in the search index (Pulumi stack API reports 921 across 83 stacks with resources). Most of that IaC lives in Kubernetes, ESC and delivery-pipeline stacks that are not in any enrolled cloud account.

| Bucket | Count | % of discovered | % of migratable base |
|---|---:|---:|---:|
| Migrated (in a Pulumi stack) | 26 | 1.9% | 3.2% |
| Will remain unmanaged | 518 | 38.6% | n/a |
| Should be deleted (human review) | 306 | 22.8% | 37.2% |
| Needs migration | 491 | 36.6% | 59.7% |
| **Total discovered** | **1,341** | 100% | |

*Migratable base = 823 (total minus will-remain-unmanaged). Buckets sum to account totals; account totals sum to 1,341.*

**Biggest takeaway:** the estate is much smaller than at the last report (Jun 29: 5,946 discovered). The `aws-pulumi-ce-052848974346` account (4,651 resources, including ~700 orphaned `serverless-comp-*` IAM policies) is **no longer an Insights account**. Of what remains, **more than one in five resources (306) is a deletion candidate**, and GCP holds 2/3 of the needs-migration queue.

**Data-quality caveats:**
- `aws-pulumi-ce-workshops-420942475186` was last scanned **Jul 30 – Aug 25, 2026** (scheduled scans off), so its data is 3 to 4 months stale.
- Both AWS Insights accounts point at the same AWS account (`420942475186`). Of 327 AWS records, only 232 are distinct `(type, id)` pairs, so about 95 AWS records are duplicates. Counts here are by Insights record, not de-duplicated.
- No Pulumi Teams have member data, so ownership comes from tags, then name prefixes, then the account owner (section 6).

**Change since last report (Jun 29, 2026):** discovered 5,946 to 1,341; migrated 53 to 26 (different base; the removed account held 43 of the 53); stacks 21 to 108.

---

## 2. Migration Progress

### Org-wide four-bucket split (% of 1,341 discovered)

| Bucket | Bar | % |
|---|---|--:|
| Migrated | `░░░░░░░░░░░░░░░░░░░░` | 1.9% |
| Will remain unmanaged | `████████░░░░░░░░░░░░` | 38.6% |
| Should delete | `█████░░░░░░░░░░░░░░░` | 22.8% |
| Needs migration | `███████░░░░░░░░░░░░░` | 36.6% |

```mermaid
pie title Discovered Resources by Bucket (1,341 total)
    "Migrated" : 26
    "Will Remain Unmanaged" : 518
    "Should Delete" : 306
    "Needs Migration" : 491
```

### % migrated by account (of the account's discovered resources)

| Account | Bar | Migrated / Total |
|---|---|---:|
| aws-neo-eu-west-2-420942475186 | `░░░░░░░░░░░░░░░░░░░░` | 0 / 181 (0.0%) |
| aws-pulumi-ce-workshops-420942475186 (stale) | `░░░░░░░░░░░░░░░░░░░░` | 0 / 146 (0.0%) |
| azure-team-ce-subscription | `░░░░░░░░░░░░░░░░░░░░` | 3 / 358 (0.8%) |
| google-pulum-ce-team-438338752289 | `█░░░░░░░░░░░░░░░░░░░` | 23 / 656 (3.5%) |

GCP leads only because of the `todo-*` demo stacks (23 resources). No AWS resource is Pulumi-managed.

### % migrated by responsible team (migrated / (migrated + needs migration))

| Team / owner | Bar | Migrated | Needs migration | % |
|---|---|---:|---:|---:|
| Todo demo (`todo-*`) | `████████████░░░░░░░░` | 20 | 14 | 58.8% |
| Mitch Gerdisch (account owner for Azure, GCP, workshops AWS) | `░░░░░░░░░░░░░░░░░░░░` | 6 | 343 | 1.7% |
| Robert Smith (account owner, aws-neo) | `░░░░░░░░░░░░░░░░░░░░` | 0 | 27 | 0.0% |
| All other teams (13 owners) | `░░░░░░░░░░░░░░░░░░░░` | 0 | 107 | 0.0% |

The only team with real momentum is the Todo demo. Everyone else is near zero.

---

## 3. Momentum

**Active Pulumi footprint:** 108 stacks, 55 projects, 774 indexed resources (921 per stack API), 83 stacks with resources, 87 stacks updated in the last 90 days.

*Bars = stacks by month of first recorded update, scaled to the busiest month (Nov 2026 = 76). 17 stacks have never been deployed, so they cannot be dated.*

```
Dec 2026 █░░░░░░░░░░░░░░░░░░░   3   (Dec 1-4 only)
Nov 2026 ████████████████████  76   <- busiest month on record
Oct 2026 █░░░░░░░░░░░░░░░░░░░   1
Sep 2026 █░░░░░░░░░░░░░░░░░░░   2
Aug 2026 ░░░░░░░░░░░░░░░░░░░░   0
Jul 2026 ░░░░░░░░░░░░░░░░░░░░   0
Jun 2026 ░░░░░░░░░░░░░░░░░░░░   0
May 2026 ░░░░░░░░░░░░░░░░░░░░   0
Apr 2026 ░░░░░░░░░░░░░░░░░░░░   0
Mar 2026 ░░░░░░░░░░░░░░░░░░░░   0
Feb 2026 ░░░░░░░░░░░░░░░░░░░░   0
Jan 2026 ░░░░░░░░░░░░░░░░░░░░   0
Dec 2025 ░░░░░░░░░░░░░░░░░░░░   0
```

- **82 of the 91 dated stacks (90%)** were first deployed in the last 12 months, all since September. Nov 2026 alone is 76 stacks, driven by delivery-pipeline and demo projects.
- Newest stacks by project prefix (Sep to Dec): `cs-*` 25, `pequod-*` 17, `pie-*` 7, `todo-*` 7, `reinvent-*` 5, `dogfood-*` 4, `rs-*` 3, `ag-*` 3.
- **Accelerating:** `cs-*` (customer success fleet/gated/layered demos) and `pequod-delivery-*`.
- **Stalled (no update in 90+ days):** `azure-oidc-env-config/prod` (May 2025), `gcp-oidc-env-config/prod` (May 2025), `insights-azure-creds/prod` (Feb 2025), `rhum-monitor/prod` (Jul 2026).
- **Churn:** 25 stacks have zero resources (17 never deployed, 8 destroyed). Many Nov stacks are short-lived demos.

**Largest stacks by resource count (stack API):** `pequod-user-mgmt/prod` 81, `shared-dev-eks/dev` 62, `pequod-delivery-access/prod` 44, `zeroeyes-demo-multistack/dev` 38, `reinvent-tasks/dev` and `/staging` 31 each.

---

## 4. Coverage by Enrolled Account

> **Caveat:** Insights coverage reflects only enrolled accounts. Most of the 774 stack-managed resources (EKS/AKS clusters, ESC and delivery configuration, user management) are not in any enrolled account. Only 26 are visible as managed in Insights scans.

| Account | Cloud | Pulumi-managed | Total discovered | Coverage | Bar | Last scan |
|---|---|---:|---:|---:|---|---|
| aws-neo-eu-west-2-420942475186 | AWS | 0 | 181 | 0.0% | `░░░░░░░░░░░░░░░░░░░░` | Dec 3, 2026 (child scans on; parent off) |
| aws-pulumi-ce-workshops-420942475186 | AWS | 0 | 146 | 0.0% | `░░░░░░░░░░░░░░░░░░░░` | **Jul 30 – Aug 25, 2026 (stale; scans off)** |
| azure-team-ce-subscription | Azure | 3 | 358 | 0.8% | `░░░░░░░░░░░░░░░░░░░░` | Dec 3, 2026 |
| google-pulum-ce-team-438338752289 | GCP | 23 | 656 | 3.5% | `█░░░░░░░░░░░░░░░░░░░` | Dec 3, 2026 |
| team-ce | Azure | n/a | 0 | n/a | n/a | **Never scanned** (owner: Piers Karsenbarg) |
| **Org total** | | **26** | **1,341** | **1.9%** | `░░░░░░░░░░░░░░░░░░░░` | |

Enrollment dates are not exposed by the API.

- `aws-pulumi-ce-workshops` scan-reported counts (334) differ from indexed records (146), most likely because the AWS accounts overlap. Re-scan before acting on its data.
- `aws-pulumi-ce-052848974346` (4,651 resources in the last report) is gone. Confirm whether this was deliberate.
- Enrolling the accounts behind `shared-dev-eks` / `shared-dev-aks` and `team-ce` would show where the 774 stack-managed resources actually live. `team-ce` (Piers Karsenbarg) is the quickest win, since it is already enrolled.

---

## 5. Data Analysis

| Account | Cloud | Total | Migrated | Will remain unmanaged | Should delete | Needs migration | % mig (all) | % mig (migratable) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| aws-neo-eu-west-2-420942475186 | AWS | 181 | 0 | 135 | 3 | 43 | 0.0% | 0.0% |
| aws-pulumi-ce-workshops-420942475186 | AWS | 146 | 0 | 120 | 3 | 23 | 0.0% | 0.0% |
| azure-team-ce-subscription | Azure | 358 | 3 | 88 | 173 | 94 | 0.8% | 1.1% |
| google-pulum-ce-team-438338752289 | GCP | 656 | 23 | 175 | 127 | 331 | 3.5% | 4.8% |
| **Org total** | | **1,341** | **26** | **518** | **306** | **491** | **1.9%** | **3.2%** |

**Classification methodology** (rule-based and deterministic, so counts are exact):
- *Will remain unmanaged:*
  - **AWS:** service-linked roles, `AWSServiceRoleFor*` / `AWSReservedSSO_*` / `OrganizationAccountAccessRole` and their attachments, CDK bootstrap roles (`cdk-hnb659fds-*`), CloudFront `Managed-*` policies, IoT system domain configs, default VPC scaffolding, default event bus, Athena `primary`, MemoryDB/ElastiCache defaults, AWS-managed default KMS keys.
  - **Azure:** NetworkWatchers, `DefaultResourceGroup-*`, `MC_*` AKS node RGs, Databricks managed RGs, Cloud Shell storage, `DefaultWorkspace-*` Log Analytics and their solutions and DCRs.
  - **GCP:** project service APIs, `default` network and subnets and firewall rules, GCF/App Engine/Artifact Registry/Cloud Build buckets, `_Default`/`_Required` log sinks, App Engine default service account, GKE auto-created firewalls and LB rules.
  - Per-resource platform ownership is a judgment call. CDK bootstrap roles and all `ec2/*` resources in the AWS accounts (assumed to be default VPCs) are the least certain.
- *Should delete:* name and pattern heuristics. **Confidence is medium, so review each group before acting.**
- *Needs migration:* everything else, including 33 resources that are ARM/Bicep-managed (which need an ARM-to-Pulumi path rather than an import from nothing). Of the 69 ARM-managed resources: 33 need migration, 29 will remain unmanaged, 7 are deletion candidates.

**Noteworthy specifics:**
- **Azure is 48% deletion candidates (173 of 358).** About 33 auto-named demo resource groups with random hex suffixes (`resourceGroup<hex>`, `resource_group<hex>`, `resource-group<hex>`) hold 113 resources, and about 30 test-named RGs hold another 60.
- **GCP:** 59 records are buckets and ACLs left behind by deleted Cloud Composer environments (the `goog-composer-environment-deleted` label is set), plus 31 test/placeholder-bucket records.
- **45 Azure resources are tagged `managed-by: pulumi` (or `managedBy`)** but are not linked to any stack in this org. They were deployed by stacks that no longer exist in this org, or the stacks were destroyed or moved, so treat them as import candidates or orphans.

---

## 6. Actions Needed

### Migration queue by team

**Ownership signal used (in order):** (1) resource tags (`team`, `Owner`, `owner`; 28 resources); (2) name-prefix mapping (162 resources); (3) Insights account owner fallback (301 resources). Because 61% of the queue relies on the fallback, the team split is indicative only.

**Name-prefix mapping applied (please validate):**
- `mitch*`, `m-*-diy-*`, `mitchselfhosted*` -> Mitch Gerdisch
- `pk*`, `piers*` -> Piers Karsenbarg
- `yte*`, `stoo*` -> Stoo J
- `wladi*`, tag `team=my-team-wladi` -> Wladi
- tag `team=my-team|my-team-1|my-team-beta|team-alpha` -> Data-platform CE teams (Databricks)
- `workshop*`, `Owner=workshops` -> Workshops team
- `zbuchheit*` -> Z. Buchheit
- `geoff*` -> Geoff
- `todo*`, label `demo=todo-gcp` -> Todo demo
- `initech*` -> Initech demo
- `megan*`, `meggy*`, `elisabeth*`, `beacon*` -> the named individual or team
- `Owner=...account-cleanup` / `build-engineering` -> Pulumi build-engineering

**Account owner fallback:**
- `azure-team-ce-subscription`, `google-pulum-ce-team-438338752289` and `aws-pulumi-ce-workshops-420942475186` -> Mitch Gerdisch
- `aws-neo-eu-west-2-420942475186` -> Robert Smith

| Team / owner | Needs migration | Top items |
|---|---:|---|
| **Mitch Gerdisch** | 343 | (1) GCP self-hosted Pulumi stack `mitchselfhosted-*` (network, 3 buckets for policypacks/ESC/checkpoints, KMS key ring, service account; 63 resources). (2) GCP DIY state buckets `pulumi-team-ce-tf-state`, `m-{pro,ess,ent,demo}-diy-state-storage-bucket` and `aureq-pulumi-diy-state-storage`; losing these breaks stacks. (3) GCP `my-demo-network` VPC + 43 subnets + router/NAT (46). (4) GCP backend services/NEGs/URL maps (httpbin, nginx, echo, backend-*; 22). (5) Azure shared platform `rg-shared-services-dev`, `rg-hub-network-dev`, `podinfo-webapp-rg` and `rg-sentinel-pulumi-test`. |
| **Robert Smith** | 27 | `insights-account-scan` role + attachments, `ESCWksp`, `ContinuousDeliveryAdminRole`, `pulumi-esc-ediri` and `pulumi-esc-oidc-*` OIDC roles, account OIDC provider, AgentCore service role + policy. |
| **Data-platform CE teams (Databricks)** | 19 | Three Databricks workspaces (`dbw-team-alpha-dev`, `dbw-my-team-1-dev`, `dbw-my-team-beta-dev`), their RGs, VNets and NSGs. |
| **Todo demo** | 14 | Remaining `todo-*` GCP service accounts, IAM policies and Datadog SA (20 of 34 already migrated). |
| **Piers Karsenbarg** | 14 | `pk-vm-win-box` RG/VNet/NSGs (ARM-managed), `pk-demo-kv` and `pierskarsenbarg` Key Vaults. |
| **Geoff** | 13 | `geoff.int` Cloud DNS zone + 11 Aptos fullnode record sets, Azure RG `geofff0ed60eb`. |
| **Workshops team** | 11 | Route 53 zone `workshops.pulumi-ce.team` + records, `workshop-instructor-role`, `AdminWorkshop`, `PermsForWorkshop`. |
| Stoo J / Wladi / Z. Buchheit / Initech / build-engineering | 10 / 9 / 7 / 6 / 6 | `yte-demo-secrets` vault + `yteappmgmt` APIM; Wladi's Databricks workspace; `zbuchheit-oidc` role + `zbuchheit-bucket-*`; `initech-kv` / `initech-identity-pool`; `lambda-for-account-cleanup` + role/policy. |
| Megan / Meggy / Elisabeth / Beacon team | 4 / 4 / 2 / 2 | Individual demo resources. |

### Deletion candidates (recommend human review before deleting)

| Pattern | Count | Where | Reason |
|---|---:|---|---|
| Auto-named Azure RGs (`resourceGroup<hex>`, `resource_group<hex>`, `rgXXXXXXXX`, `hub-*-rg<hex>` etc.) and contents | 113 | azure-team-ce-subscription (~33 RGs) | Random-suffix demo run leftovers; no ARM-managed content in these RGs |
| Test/scratch Azure RGs (`*-test*`, `rs-test`, `piers-resourcegroup-*`, `my-resource-group*`, `stoo*`, `rg-oriented-chamois`...) and contents | 56 | azure-team-ce-subscription (~30 RGs) | Explicit test/scratch names |
| Test-named Azure resources outside scratch RGs | 4 | azure-team-ce-subscription | Test in the resource name |
| Composer-leftover buckets (`us-west2-airflow-*`, `europe-west1-my-composer-*`) + ACLs/IAM | 59 | google-pulum-ce-team | Cloud Composer environments deleted (label `goog-composer-environment-deleted=true`) |
| Test/placeholder buckets (`my-bucket-*`, `piers-test-bucket`, `phil-cosmic-test-oauth`, `pulumi-tutorial-storage-bucket-megan`, `nelsons-bucket-for-issue-repro-*`) + ACLs/IAM | 31 | google-pulum-ce-team | Placeholder/test names |
| Placeholder secrets (`dev-secret-1/2`, `prod-secret-1/2`, `my-app-secret`) + versions/IAM | 18 | google-pulum-ce-team | Generic placeholder names |
| Dataproc Metastore demo buckets (`gcs-bucket-metastore-*`) + IAM | 10 | google-pulum-ce-team | Demo leftovers |
| `mitch-assumerole-test*` bucket, role, policy (3 records x 2 accounts) | 6 | both AWS accounts | Explicit experiment |
| Placeholder service accounts (`service-account-id-2`, `my-account`...) | 5 | google-pulum-ce-team | Generic names |
| KMS test key rings (`mitch-kms-test`, `boog-kms-test`) + key; `repro-urlmap` | 4 | google-pulum-ce-team | Test/repro. Note GCP KMS key rings cannot be deleted, only key versions destroyed. |

Totals: 306 candidates.

### Unattributed or ambiguous (a human should assign or decide)

| Resource | Account | Why |
|---|---|---|
| `snqawpscpmsharedacr` (Container Registry) | azure | Sits in an auto-named RG (so counted as a deletion candidate), but the name suggests a shared ACR |
| `HyperVImages` RG | azure | No owner tag or prefix; purpose unclear (counted as needs migration, fallback owner) |
| `VNOrient`, `MCOrient` IAM roles | aws-neo / `420942475186` | No tags or recognizable owner |
| `dwcore-dev-bucket-1-*`, `dwcore_dev_dataset_1` (BigQuery), `aptos-default-backup-*` | google | No owner label; likely data-warehouse and Aptos demos |
| `initech-identity-pool`, `initech-kv` | google / azure | "Initech" demo org; confirm still needed |
| 45 Azure resources tagged `managed-by: pulumi` with no stack link | azure | Import candidates or orphans (see section 5) |

---

*All counts are exact: every one of the 1,341 Insights records was classified by rule, with no sampling. The deletion and ownership buckets are heuristics, so treat them as recommendations. No resources were modified, deleted or migrated.*
