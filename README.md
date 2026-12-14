# ntn-pricebooks-jde-sf-sync-app

A MuleSoft (Mule 4) application that keeps Salesforce `PricebookEntry` records in step with prices held in JD Edwards (JDE, on Oracle). It also exposes an HTTP API to create price book entries and to re-run price updates on demand.

## What it does

| Capability | Trigger | Summary |
|---|---|---|
| Scheduled price update | Scheduler, every 30 days | Reads price changes from JDE and updates Salesforce price book entries |
| Create price book entries | `POST /api/pricebooks` | Creates entries in the standard price book, then in the other requested price books |
| Re-drive price update | `POST /api/pricebooks/updates` | Re-runs the update for chosen items or a date range |

Email notifications are sent through Microsoft Outlook 365 (Graph API): a report after a create request, and an alert when a price update fails.

## How the price update works

1. Work out the current run date and time as a JDE Julian date (`CYYDDD`) and `HHmmss`, in `America/New_York`.
2. Read the previous run's date and time from the Object Store (kept for 3 days). If there is none, the current values are used.
3. Query JDE tables `F4106` (base price), `F4102` (item branch) and `F4101` (item master) for branch plants `1801` and `1802`. The exact filter differs per environment and request type.
4. Build Salesforce external IDs for each row and divide `BPUPRC` by 10000 to get the unit price.

   | Part type | External ID | Branch `1801`/`1802` | Other branches |
   |---|---|---|---|
   | Industry (SRTX) | `IMSRTX` suffix | `<IMSRTX>-NTN-NBCC` | `<IMSRTX>-NTN-NTN` |
   | Base (DRAW) | `IMDRAW` | `<IMDRAW>-<IBPRP1>-NBCC` | `<IMDRAW>-<IBPRP1>-<IBSRP4>` |

5. Run two batch jobs in parallel (base and industry parts). For each row, a Salesforce Composite request finds the product by `External_ID__c` and its entries in the price books with `JDE_Price_Book__c` of `3` and `4`.
6. Update the **CAD** entries with the new unit price, in groups of 100.
7. Save the current run date and time.

## API

The API contract is the RAML asset `ntn-pricebooks-jde-sf-sync-app` (version 1.1.2) from Anypoint Exchange, routed by APIkit. The listener runs on port `8081` (`8082` in UAT).

### Create price book entries

`POST /api/pricebooks`

The first ID in `PriceBookId.id` must be the standard price book; the entry is created there first.

```json
[
  {
    "IsActive": true,
    "CurrencyIsoCode": "USD",
    "Product2Id": "<Salesforce Product2 Id>",
    "PriceBookId": {
      "id": ["<standard price book Id>", "<other price book Id>"]
    },
    "UnitPrice": 0
  }
]
```

Items with an empty `Product2Id` or an empty price book list are skipped and listed in the email report.

### Re-drive a price update

`POST /api/pricebooks/updates`

The headers select the mode. `pricecode` is a list of JDE item numbers (`LITM`) in the form `('ITEM1,ITEM2')`.

| Mode | Header | Body | Query parameters |
|---|---|---|---|
| By item (default) | none | `pricecode` | none |
| Since a given run time | `datetimebasedupdate: true` | `pricecode`, `date` (`CYYDDD`), `time` (`HHmmss`) | none |
| Within a date range | `dateDifferenceBasedUpdate: true` | `pricecode` | `startDate`, `endDate` (`CYYDDD`) |

The date-range mode has a query script for `prod` only.

```bash
curl -X POST http://localhost:8081/api/pricebooks/updates \
  -H "Content-Type: application/json" \
  -d "{\"pricecode\": \"('ITEM1,ITEM2')\"}"
```

## Project layout

```
src/main/mule/
  global.xml                              Connector, property and Object Store configuration
  ntn-pricebooks-jde-sf-sync-app.xml      HTTP listener, APIkit router and API operations
  api.xml                                 Additional APIkit listener flow
  create-pricebooks.xml                   Create price book entries and email report
  update-pricebooks.xml                   Scheduler, JDE query, batch update, error email
  redrive-pricebook-update.xml            The three re-drive modes
src/main/resources/
  api/                                    Local RAML files and examples
  dwl/                                    DataWeave transformations
  queryScript/                            Oracle SQL per environment
  properties/                             Common, environment and encrypted properties
  log4j2.xml                              Logging
```

The `sqlScript-landed-*` scripts are not used by any current flow.

## Prerequisites

- Java 17
- Mule runtime 4.9.0 or later (Enterprise; the app uses batch and DataWeave `ee` components)
- Maven, or Anypoint Studio
- Anypoint Exchange credentials in Maven `settings.xml` (server ID `anypoint-exchange-v3`)
- Network access to the JDE Oracle database, Salesforce, Microsoft Graph and the SMTP host
- A Salesforce connected app with the OAuth client credentials flow enabled

## Configuration

Properties are loaded from `src/main/resources/properties/`:

- `common.yaml`: shared settings (ports, timeouts, scheduler frequency, Outlook and SMTP settings)
- `<env>-properties.yaml`: Salesforce token endpoint, database host, email recipients
- `<env>-secure-properties.yaml`: credentials, encrypted with Blowfish

`<env>` is `local`, `dev`, `uat` or `prod`.

Set these system properties when starting the app:

| Property | Purpose |
|---|---|
| `env` | Chooses the property files |
| `mule.env` | Chooses the SQL scripts (`dev`, `uat` or `prod`; there are no `local` scripts, so use `dev` locally) |
| `encrypt.key` | Key that decrypts the secure properties. Never commit it |

The secure properties file needs these keys:

```yaml
db:
  user:
  password:
sf:
  oauth.consumerKey:
  oauth.consumerSecret:
smtp:
  user:
  password:
outlook:
  client_id:
  client_secret:
```

Currently only the `prod` file has the `sf.oauth.*` and `outlook.*` keys. Add them to the other environment files before running those environments.

Each JDE environment uses its own schema: `TESTDTA` (dev), `CRPDTA` (UAT), `PRODDTA` (prod).

## Build and run

Build the deployable JAR (written to `target/`):

```bash
mvn clean package
```

To run locally, import the project into Anypoint Studio and add these VM arguments to the run configuration:

```
-M-Denv=local -M-Dmule.env=dev -M-Dencrypt.key=<key>
```

To deploy, upload the JAR to your Mule runtime or through Anypoint Runtime Manager, and set `env`, `mule.env` and `encrypt.key` there. Mark `encrypt.key` as protected.

## Logging

Logs are written to `$MULE_HOME/logs/ntn-pricebooks-jde-sf-sync-app-v1.log`, rotating at 10 MB with up to 10 files.
