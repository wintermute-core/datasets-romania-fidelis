# Romanian FIDELIS government bonds dataset

Every FIDELIS issue of the Ministry of Finance of Romania, as JSON: code, rate, term, dates, amount sold and the full payment schedule.
FIDELIS bonds are government bonds in RON and EUR for individuals. They are sold in periodic offers and listed on the Bucharest Stock Exchange.
The data starts in August 2020.

The dataset contains no market prices and no trading data.

## Files

| File | Content |
|---|---|
| [`data/issues.json`](data/issues.json) | All issues, with their payment schedules |
| [`last_update.json`](last_update.json) | Time of the last change, record counts and file checksum |
| [`schema/issues.schema.json`](schema/issues.schema.json) | JSON Schema of `data/issues.json` |
| [`schema/last_update.schema.json`](schema/last_update.schema.json) | JSON Schema of `last_update.json` |

The source is checked each week. The files change only when the data changes. The git history contains the earlier releases.

## Use the data

```bash
BASE=https://raw.githubusercontent.com/wintermute-core/datasets-romania-fidelis/master
curl -s $BASE/last_update.json | jq -r .last_update

# The payment schedule of one issue
curl -s $BASE/data/issues.json | jq -r '
  .records[] | select(.code == "R3012A") | .payments[] | [.payment_date, .type, .number] | @tsv'

# All payments of all issues as CSV
curl -s $BASE/data/issues.json | jq -r '
  .records[] | . as $i | .payments[] | [$i.code, $i.currency, $i.rate_percent, .type, .number, .payment_date] | @csv'
```

```python
import json
from datetime import date
from urllib.request import urlopen

data = json.load(urlopen("https://raw.githubusercontent.com/wintermute-core/datasets-romania-fidelis/master/data/issues.json"))
today = date.today().isoformat()
for issue in data["records"]:
    if (issue["maturity_date"] or "") > today:
        print(issue["code"], issue["currency"], issue["rate_percent"], issue["term_years"], issue["maturity_date"])
```

## Schema

All dates have the format `YYYY-MM-DD`.

### data/issues.json

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | integer | Version of this schema. It changes when a field is removed, renamed or gets a different meaning. |
| `last_update` | string | UTC time of the collection that last changed the data, ISO 8601. |
| `country` | string | `RO` |
| `issuer` | string | `Ministry of Finance of Romania` |
| `program` | string | `fidelis` |
| `workbook_url` | string | Ministry workbook with the amounts. |
| `count` | integer | Number of records. |
| `records` | object[] | One record for each issue. |

### Issue

| Field | Type | Meaning |
|---|---|---|
| `code` | string | BVB symbol, unique. |
| `currency` | string | Currency of the issue. |
| `rate_percent` | number | Fixed annual interest rate in percent. 6.5 means 6.5% a year. |
| `term_years` | integer | Term in years. |
| `offer_month` | string | Month of the offer, YYYY-MM. |
| `subscription_start` | string or null | First day of the subscription period. |
| `subscription_end` | string or null | Last day of the subscription period. |
| `issue_date` | string or null | Issue date. |
| `maturity_date` | string or null | Maturity date. |
| `amount_subscribed` | integer or null | Amount sold, in the currency of the issue. Null until the Ministry publishes it. |
| `subscriptions` | integer or null | Number of subscriptions. Null until the Ministry publishes it. |
| `terms_available` | boolean | False when the Ministry published only the workbook row, and no dates. |
| `isin` | string or null | ISIN. |
| `cfi` | string or null | CFI code (ISO 10962). |
| `coupon_frequency` | string or null | How frequently the issue pays interest. |
| `nominal_value` | number or null | Nominal value of one bond, in the currency of the issue. |
| `issue_price_percent` | number or null | Issue price in percent of the nominal value. |
| `donor_only` | boolean or null | True when only blood donors could subscribe. Null when the document does not state it. |
| `donor_document_valid_from` | string or null | Earliest date of an accepted blood donation document. |
| `donor_document_valid_to` | string or null | Latest date of an accepted blood donation document. |
| `allocation_date` | string or null | Allocation date. |
| `transaction_date` | string or null | Date of the primary transaction. |
| `settlement_date` | string or null | Settlement date of the primary offer. |
| `accrual_start_date` | string or null | First day of interest. |
| `listing_date` | string or null | Planned first day on the exchange. |
| `listing` | string or null | Exchange that lists the issue. |
| `paying_agent` | string or null | Institution that makes the payments. |
| `settlement_system` | string or null | Settlement system. |
| `payments` | object[] | Payment schedule: each coupon and the principal, in date order. |
| `workbook_rows` | object[] | The rows of the Ministry workbook for this issue. |
| `documents` | object[] | Ministry documents with the terms. |
| `source_disagreements` | object[] | Values that differ between two Ministry documents. |
| `source_errors` | object[] | Known errors in the Ministry documents. |

### Payment (`payments`)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | coupon = interest, principal = repayment of the nominal value. |
| `number` | integer or null | Number of the coupon, from 1. Null for the principal. |
| `payment_date` | string | Payment date from the Ministry documents. |
| `period_from` | string or null | First day of the interest period. |
| `period_to` | string or null | Last day of the interest period. |
| `record_date` | string or null | The holder on this date gets the payment. |

### Workbook row (`workbook_rows`)

| Field | Type | Meaning |
|---|---|---|
| `code` | string | Code as the workbook prints it. It can be wrong. |
| `offer_month` | string | Month in the workbook. |
| `rate_percent` | number | Rate in the workbook. |
| `term_years` | integer | Term in the workbook. |
| `amount_subscribed` | integer | Amount sold. |
| `subscriptions` | integer | Number of subscriptions. |

### Document (`documents`)

| Field | Type | Meaning |
|---|---|---|
| `kind` | string | Kind of document, for example final_terms, prospectus or payment_dates. |
| `title` | string | Title from the Ministry, in Romanian. |
| `order_number` | string or null | Number of the ministerial order. |
| `order_year` | integer or null | Year of the ministerial order. |
| `url` | string | Document on the site of the Ministry. |

### Disagreement (`source_disagreements`)

| Field | Type | Meaning |
|---|---|---|
| `field` | string | Field with different values. |
| `used` | string or array | Value in this dataset. |
| `other` | string or array | Value in the other document. |
| `other_url` | string | The other document. |

### Source error (`source_errors`)

| Field | Type | Meaning |
|---|---|---|
| `problem` | string | Short name of the error. |
| `reason` | string | Explanation. MF is the Ministry of Finance. |

### last_update.json

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | integer | Version of this schema. It changes when a field is removed, renamed or gets a different meaning. |
| `last_update` | string | UTC time of the collection that last changed the data, ISO 8601. |
| `program` | string | `fidelis` |
| `records` | object | Counts: `issues` and `payments` |
| `latest_offer_month` | string | Newest offer in the data. |
| `files` | object | `records`, `bytes` and `sha256` of the data file |

## Read this before you use the data

- The interest of one coupon is the nominal value multiplied by `rate_percent` / 100. The dataset has no payment amounts, because the Ministry does not publish them.
- The schedule shows planned payments. It does not confirm that a payment was made.
- `null` means that the source does not state the value, or that software could not read it. It does not mean zero.
- Three issues of December 2021 (`R2212A`, `R2412A`, `R2612AE`) have `terms_available: false`. The Ministry published their amounts, but no document with their dates.
- The workbook has some wrong symbols. `code` is the symbol from the final terms. `workbook_rows` has the symbol as printed.
- `listing`, `paying_agent` and `settlement_system` contain only the name of the institution.

## Data quality

The data comes from the public documents of the [Ministry of Finance](https://mfinante.gov.ro). Software reads them, and some scanned documents were transcribed.
Errors are possible. This is not an official source, an offer or financial advice. Confirm each value in `documents` before you use it.

## Disclaimer

This dataset is for information only. We do not guarantee anything: the data can be wrong, incomplete or out of date.
You use it at your own risk.

## Contact

For questions, write to [datasets@wintermutecore.com](mailto:datasets@wintermutecore.com).
