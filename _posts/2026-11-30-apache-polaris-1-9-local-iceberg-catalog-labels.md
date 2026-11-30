---
layout: post
title: "Apache Polaris 1.9: Run an Iceberg REST Catalog Locally, and Why PyIceberg Gets a 403"
date: 2026-11-30
categories: [big-data, Apache-Iceberg, Data-Engineering]
tags: [Apache Polaris, Apache Iceberg, REST catalog, PyIceberg, catalog labels, lakehouse, data engineering]
description: "Run Apache Polaris 1.9.1 locally, create a catalog, write a table with PyIceberg, fix the credential-vending 403, and see where catalog labels stand."
---

## The Catalog Is Where Your Lakehouse Gets Opinions

**Every Iceberg engine reads the same files. What differs is who the catalog says you are, and what it lets you do. That is why the catalog server is the part of the lakehouse worth running yourself at least once.**

Apache Polaris is the open source catalog that implements the Iceberg REST API. Version 1.9.0 shipped in mid November, and 1.9.1 followed on **November 29**. In the same week, Databricks [announced catalog labels](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents) (November 24), a way for a catalog to hand table and column context, like ownership or sensitivity, to any engine or agent through the REST API.

So this post does three things. It gets Polaris 1.9.1 running on a laptop with no Docker. It writes an Iceberg table through it with PyIceberg, including a 403 you will probably hit. And it checks what the labels feature actually looks like today, by asking the running server.

Everything below was executed against the real Polaris 1.9.1 binary while preparing this article. Output you see is real output. Where something comes only from a document, the text says so.

<!--more-->

If you want the background first, my posts on the [Iceberg REST catalog across Spark, Trino, Flink and PyIceberg](https://saurzcode.in/big-data/apache-iceberg/data-engineering/iceberg-rest-catalog-one-catalog-many-engines/) and the [Iceberg 1.12 release](https://saurzcode.in/big-data/apache-iceberg/data-engineering/apache-iceberg-1-12-deletion-vectors/) cover the protocol and the table format. This one is about the server.

## What Polaris 1.9 Changed

From the [1.9.0 announcement on the dev list](https://lists.apache.org/thread/1gvhpzqzlzvlcp4kss2kqzjmyk3xx3ym) and the [1.9.0 changelog](https://raw.githubusercontent.com/apache/polaris/apache-polaris-1.9.0/CHANGELOG.md):

- **Safer commits.** Table and view commits no longer delete newly written metadata when the metastore write outcome is unknown, for example a dropped connection during `commit()`. Known failures still clean up. This avoids a nasty case where the catalog points at metadata that was deleted.
- **External principals.** With `polaris.authentication.credential-mode=external`, Polaris skips the principal lookup in its own metastore, so you do not have to sync users from your identity provider. It requires an external IDP and an external policy decision point such as OPA or Ranger.
- **Credential vending mechanism.** S3 storage configs get an optional `credentialVendingMechanism` field. `STS` is the default and the only supported value in this release.
- **Iceberg 1.12.0** is the bundled version, and list API pagination is on by default.
- **`X-Iceberg-Access-Delegation: none`** header support. We will use this one below.
- **Upgrade notes that bite.** The Relational JDBC metastore now requires schema v6 before startup, and the per-version runtime fallback is gone. Table and view renames validate locations against the destination namespace, and with the default `ALLOW_UNSTRUCTURED_TABLE_LOCATION=false` a location outside the namespace returns HTTP 403.

## Step 1: Start Polaris 1.9.1 Without Docker

The [binary distribution guide](https://polaris.apache.org/releases/1.9.0/getting-started/binary-distribution/) needs only Java 21 or newer. The page names 1.9.0 in its example, but by now the download directory lists 1.9.1, so use that:

```bash
curl -Lf https://downloads.apache.org/polaris/1.9.1/polaris-bin-1.9.1.tgz | tar xzf -
cd polaris-bin-1.9.1
bin/server
```

On my test box the server was healthy in about four seconds. It listens on port 8181 for the APIs and 8182 for health:

```bash
curl -s http://localhost:8182/q/health
```

```
{
    "status": "UP",
    "checks": [
        ...
```

On first start, Polaris bootstraps a realm and prints root credentials to stdout, in the form `realm: POLARIS root principal credentials: <client_id>:<client_secret>`. Copy them from the log. They were different on every restart in my runs.

## Step 2: Allow a Local File Catalog (Test Only)

I wanted the warehouse on local disk, so I tried to create a `FILE` catalog. The server said no:

```
{"error":{"message":"Unsupported storage type: FILE","type":"IllegalArgumentException","code":400}}
```

By default, supported catalog storage types are S3, Azure and GCS. A [Polaris discussion thread](https://github.com/apache/polaris/discussions/1808) shows the settings that enable `FILE`, and the [configuration reference](https://polaris.apache.org/releases/1.9.1/configuration/configuration-reference/) says `ALLOW_INSECURE_STORAGE_TYPES` "should only be set to 'true' for tests". Two things tripped me up:

1. `SUPPORTED_CATALOG_STORAGE_TYPES` must be a **JSON array**. Passing `FILE,S3,AZURE,GCS` made startup fail with "Invalid JSON value for feature configuration".
2. The `polaris.readiness.ignore-severe-issues` flag from that thread was added too, because enabling insecure storage can fail the production readiness checks. I did not isolate whether it was strictly needed in 1.9.1, so treat it as part of the known-working combination rather than a proven requirement.

The working start, run from the `server` directory of the distribution with Java 21:

```bash
java \
  '-Dpolaris.features."SUPPORTED_CATALOG_STORAGE_TYPES"=["FILE","S3","AZURE","GCS"]' \
  '-Dpolaris.features."ALLOW_INSECURE_STORAGE_TYPES"=true' \
  -Dpolaris.readiness.ignore-severe-issues=true \
  -jar quarkus-run.jar
```

Never run that in production. It exists so you can try Polaris with nothing but a folder.

## Step 3: Create a Catalog and a Namespace

Get a token with the root credentials, then create the catalog through the management API:

```bash
TOKEN=$(curl -s -X POST http://localhost:8181/api/catalog/v1/oauth/tokens \
  -d "grant_type=client_credentials&client_id=$CLIENT_ID&client_secret=$CLIENT_SECRET&scope=PRINCIPAL_ROLE:ALL" \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['access_token'])")

curl -s -X POST http://localhost:8181/api/management/v1/catalogs \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"catalog":{"type":"INTERNAL","name":"analytics",
       "properties":{"default-base-location":"file:///tmp/polaris-warehouse/analytics"},
       "storageConfigInfo":{"storageType":"FILE","allowedLocations":["file:///tmp/polaris-warehouse"]}}}'
```

The server answered with HTTP 201 and echoed the catalog. Then a namespace through the Iceberg REST API:

```bash
curl -s -X POST http://localhost:8181/api/catalog/v1/analytics/namespaces \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"namespace":["sales"],"properties":{}}'
```

```
{"namespace":["sales"],"properties":{"location":"file:///tmp/polaris-warehouse/analytics/sales/"}}
```

Notice that Polaris picked the namespace location itself, nested under the catalog base location. That is the structured layout the 1.9 upgrade notes refer to.

## Step 4: PyIceberg Gets a 403

Now the part that is worth the whole post. I installed PyIceberg (0.12.0 was the latest on PyPI in my run) and pointed it at the catalog with the same root credentials:

```python
from pyiceberg.catalog import load_catalog

cat = load_catalog("polaris", **{
    "type": "rest",
    "uri": "http://localhost:8181/api/catalog",
    "warehouse": "analytics",
    "credential": "<client_id>:<client_secret>",
    "scope": "PRINCIPAL_ROLE:ALL",
})
print(cat.list_namespaces())
tbl = cat.load_table("sales.support_cases")
```

I had created `sales.support_cases` with three columns (`case_id`, `opened_at`, `issue_summary`) through the REST API first. Listing namespaces worked. Loading the table did not:

```
pyiceberg.exceptions.ForbiddenError: ForbiddenException: Principal 'root' with activated
PrincipalRoles '[service_admin]' and activated grants via '[service_admin, catalog_admin]'
is not authorized for op LOAD_TABLE_WITH_READ_DELEGATION
```

The error names the operation. PyIceberg asks the catalog to vend read credentials, so Polaris authorizes `LOAD_TABLE_WITH_READ_DELEGATION`, a stricter privilege than a plain table load. The bootstrap `root` principal does not hold it on this catalog. On a real cloud catalog you would grant the right privilege to a catalog role. On a local file catalog there are no credentials to vend, so the cleaner fix is to tell Polaris not to delegate. That is what the `X-Iceberg-Access-Delegation: none` support in 1.9 is for. PyIceberg forwards any `header.`-prefixed property as an HTTP header:

```python
cat = load_catalog("polaris", **{
    "type": "rest",
    "uri": "http://localhost:8181/api/catalog",
    "warehouse": "analytics",
    "credential": "<client_id>:<client_secret>",
    "scope": "PRINCIPAL_ROLE:ALL",
    "header.X-Iceberg-Access-Delegation": "none",
})
```

With that header, the same script went through. Now write and read some rows:

```python
import pyarrow as pa
from datetime import datetime

tbl = cat.load_table("sales.support_cases")
tbl.append(pa.table({
    "case_id": ["C-1", "C-2"],
    "opened_at": pa.array([datetime(2026, 11, 29, 9, 0),
                           datetime(2026, 11, 29, 9, 5)], pa.timestamp("us")),
    "issue_summary": ["login loop", "export timeout"],
}))

tbl = cat.load_table("sales.support_cases")
print("rows:", tbl.scan().to_arrow().num_rows)
print("snapshots:", len(tbl.snapshots()))
```

```
namespaces: [('sales',)]
schema: ['case_id', 'opened_at', 'issue_summary']
rows: 2
snapshots: 1
```

Two rows written through the catalog, one snapshot, read back. The lesson: **when a REST client gets a 403 on a load that should be harmless, read the operation name in the error.** It tells you exactly which privilege or header is missing.

## Step 5: Catalog Labels, Checked Against the Real Server

Now the news item. The Databricks post describes catalog labels as an optional `labels` field on the Iceberg REST `LoadTable` response: string key-value pairs at table level and column level, such as `domain=customer_support`, for discovery, governance and agents. Here is what the primary sources say:

- The REST spec change, [apache/iceberg#15750](https://github.com/apache/iceberg/pull/15750), is **merged** (September 9, 2026). It adds `labels` to `LoadTableResult` and `LoadViewResult`. Table labels are flat key-values, and column labels are keyed by `field-id` so they survive schema evolution.
- The PR is explicit that labels are **catalog-owned and ephemeral**: generated per request, never written to `metadata.json`, and not part of table state. That is why they are not table properties.
- Namespace labels and a write path are listed as follow-ups, so for now this is read-only.
- The core read-path implementation, [apache/iceberg#17337](https://github.com/apache/iceberg/pull/17337), shows as **closed** in the page I fetched, so I will not claim that it landed.
- Databricks says PyIceberg support arrives "in the next 0.13 release", and its Unity Catalog exposure, called Tag Exchange, is in **Beta**.

Those are claims about the ecosystem. I wanted one fact about Polaris, so I loaded the table straight from the REST API and listed the top-level keys of the response:

```bash
curl -s http://localhost:8181/api/catalog/v1/analytics/namespaces/sales/tables/support_cases \
  -H "Authorization: Bearer $TOKEN" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(sorted(d.keys())); print('labels' in d)"
```

```
['metadata', 'metadata-location']
False
```

So **Polaris 1.9.1 returns no `labels` field**, and PyIceberg 0.12.0 has no `labels` attribute on its table object (it printed `False` for `hasattr(tbl, "labels")`). I am not saying Polaris will not support labels. The 1.9.0 announcement and changelog I read do not mention them, and the server I ran does not emit them. If you read the labels announcement as "my catalog now shares tags with every engine", the first step is checking whether your specific catalog has implemented the field. That check takes one curl.

## What to Do With This

- **Try Polaris once, locally.** Four seconds to a healthy server is a good deal for seeing how principals, catalogs and namespaces fit together. Do the `FILE` setup only on a laptop.
- **If you run PyIceberg against any REST catalog, know the delegation header.** `header.X-Iceberg-Access-Delegation` set to `none` is the switch for catalogs that do not need credential vending.
- **If you plan to upgrade a JDBC-backed Polaris,** schema v6 must be in place before the 1.9 binary starts. Read the upgrade notes first.
- **Treat labels as a spec you can design against, not a feature you can assume.** Agents that want ownership and sensitivity context will eventually read it from `LoadTable`. Today you should verify support per catalog.

If you already run Polaris or another Iceberg REST catalog, what do you use to carry ownership and classification context to your engines, and would a standard `labels` field replace it? Tell me in the comments.

## References

- [Apache Polaris 1.9.1 downloads](https://polaris.apache.org/downloads/1.9.1/) (released November 29, 2026)
- [Apache Polaris 1.9.1 release on GitHub](https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.1)
- [Apache Polaris 1.9.0 announcement](https://lists.apache.org/thread/1gvhpzqzlzvlcp4kss2kqzjmyk3xx3ym)
- [Apache Polaris 1.9.0 changelog](https://raw.githubusercontent.com/apache/polaris/apache-polaris-1.9.0/CHANGELOG.md)
- [Polaris binary distribution guide](https://polaris.apache.org/releases/1.9.0/getting-started/binary-distribution/)
- [Polaris configuration reference](https://polaris.apache.org/releases/1.9.1/configuration/configuration-reference/)
- [Polaris discussion: Unable to create FILE catalog](https://github.com/apache/polaris/discussions/1808)
- [Databricks: Sharing catalog metadata across data platforms, engines, and agents](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents) (November 24, 2026)
- [Iceberg REST spec: add labels field (apache/iceberg#15750)](https://github.com/apache/iceberg/pull/15750)
- [Iceberg: add labels to the load table/view read path (apache/iceberg#17337)](https://github.com/apache/iceberg/pull/17337)
