# NorthStar Health Plan — HEDIS Supplemental Data Model

A monthly SQL pipeline that aggregates clinical evidence from a value-based care platform (Vitalis Care) and submits it to a regional health plan (NorthStar Health Plan) via a state health information exchange (MERIDIAN-HIE) for HEDIS quality measure reporting.

> Names anonymized for portfolio purposes. The model patterns, clinical logic, and design decisions are drawn from real production work in value-based kidney care.

## What this model does

NorthStar Health Plan reports quality performance to NCQA each year using HEDIS measures. Some of the clinical evidence they need — blood pressure readings, A1c values, follow-up after ED visits, medication reconciliation — happens outside the claims stream, inside care management workflows. **HEDIS supplemental data** is the mechanism for getting that evidence to the payer in a structured, auditable way so it counts toward measure performance.

This model assembles a monthly submission file containing four measures' worth of evidence, in the row shape NorthStar's spec requires.

## Measures included

| Code | Name | Numerator logic |
|------|------|----------------|
| **CBP** | Controlling High Blood Pressure | Most recent BP reading in lookback window. Submitted as separate systolic and diastolic rows. |
| **HBD** | Hemoglobin A1c Control for Patients With Diabetes | Most recent A1c value in lookback window. |
| **FUM** | Follow-Up After ED Visit | An ED discharge followed by a qualifying outpatient touch within 7 days. |
| **MRP** | Medication Reconciliation Post-Discharge | An inpatient discharge followed by a med-rec assessment within 30 days. |

## Architecture

```
operational.master_member          ──┐
clinical.lab_results               ──┤
clinical.vitalis_assessments       ──┼──► [12 CTEs] ──► UNION ALL ──► submission file
clinical.encounters                ──┤
clinical.followup_touches          ──┘
```

Twelve CTEs total, organized in four measure-specific blocks plus a final unifying CTE that stacks everything via `UNION ALL`. Each measure produces rows with a common shape: member identity, measure name, measure type, measure date, measure value, provider attribution, and source metadata.

## Glossary

| Term | Meaning |
|------|---------|
| `sh_uid` | Internal universal patient identifier used across all clinical and operational tables. The join key for everything. |
| `payer_member_id` | The member ID assigned by NorthStar — what gets sent on the submission file. |
| `client_id` | Identifies which payer client a member belongs to in `master_member`. Filtered to `'NORTHSTAR_HP'` for this model. |
| `admissible_flag` | Indicates a member is currently eligible for inclusion in the population. Excludes members in special status (deceased, opted out, etc.). |
| `engaged_end_of_month` | Flag indicating whether a member was actively engaged in care management at month end. Carried through but not used as a filter — supplemental data is reported regardless of engagement status. |
| `year_month` | A `YYYY-MM-DD` string in `master_member` representing the monthly snapshot a member appears in. The first day of the snapshot month. |
| `OID` | Object Identifier — a globally unique identifier registered with HL7 that tells the receiving system who the data source is. Required by MERIDIAN-HIE for provenance. |

## Date window design (the most important design decision)

The model uses two **different** date windows on purpose:

| CTE | Window | Why |
|-----|--------|-----|
| `member_details` | Prior calendar month only | Submission file is a monthly delta of *who is currently in scope*. |
| All clinical CTEs (labs, ED, inpatient, assessments) | Prior calendar year start through end of last completed month (~15 months) | HEDIS allows lookback into the prior measurement year for evidence. We need the longer window to capture the most recent qualifying value, which may not have happened in the current month. |

**Why this matters:** If the clinical windows were narrowed to match the member window (1 month each), members whose most recent BP reading was in February would be excluded from a March submission — even though their February reading is still the most current evidence and still HEDIS-eligible. Conversely, if the member window were widened to match the clinical windows, every monthly file would include all 15 months of members and explode in size.

The asymmetry is intentional and matches the partner spec. It's also the single most likely place for someone modifying this code to introduce a bug.

## Common patterns used

**"Latest record per member"** — used in `strive_latest_bp_results` and `strive_latest_a1c_results`:

```sql
select * from (
    select *, row_number() over (partition by sh_uid order by lab_date desc) as rn
    from bp_unioned
)
where rn = 1
```

**"Earliest qualifying event per encounter"** — used in `tcm_cases` and `med_rec_joined`, expressed inline with `qualify` (Redshift / Snowflake syntax):

```sql
qualify row_number() over (partition by encounter_id order by event_date asc) = 1
```

**"Two sources of truth, unioned"** — used for both BP and A1c. Lab feeds carry values from EHRs and external labs; care manager assessments carry values captured during outreach. Either source qualifies under HEDIS supplemental rules, so we union them and let the dedup pick the most recent regardless of source.

## Output shape

Each row in the final result represents a single piece of measure evidence:

```
sh_uid | payer_member_id | demographics… | measure_name | measure_type | measure_date | measure_value | measure_unit | provider_npi | provider_name | source_system | encounter_id | source_oid
```

Sample (illustrative):

```
ABC123 | NS00045678 | … | CBP | bp_sys       | 2026-04-12 | 128   | mmHg | 1234567890 | Dr. Smith | vitalis_lab        | enc_991  | 2.16.840.1.113883.3.NORTHSTAR.VITALIS
ABC123 | NS00045678 | … | CBP | bp_dias      | 2026-04-12 | 82    | mmHg | 1234567890 | Dr. Smith | vitalis_lab        | enc_991  | 2.16.840.1.113883.3.NORTHSTAR.VITALIS
ABC123 | NS00045678 | … | HBD | a1c          | 2026-04-12 | 6.8   | %    | 1234567890 | Dr. Smith | vitalis_lab        | enc_991  | 2.16.840.1.113883.3.NORTHSTAR.VITALIS
DEF456 | NS00098765 | … | FUM | tcm_7day     | 2026-04-08 | phone |      | 9876543210 | Care Mgr  | vitalis_tcm        | ed_551   | 2.16.840.1.113883.3.NORTHSTAR.VITALIS
DEF456 | NS00098765 | … | MRP | med_rec_30day| 2026-04-15 | completed |  | 9876543210 | Care Mgr  | vitalis_assessment | asmt_412 | 2.16.840.1.113883.3.NORTHSTAR.VITALIS
```

## Run cadence

Monthly. The model runs after the `master_member` snapshot for the prior month is finalized (typically the second week of the following month). Output is exported as a delimited file and transmitted to MERIDIAN-HIE via SFTP.

## Things to verify before modifying

1. **Date windows.** The 1-month vs 15-month asymmetry is deliberate. If you change one, change the other only if you've confirmed with the partner contact that the spec has changed.
2. **Measure-type strings.** `bp_sys`, `bp_dias`, `a1c`, `tcm_7day`, `med_rec_30day` are partner-spec literals. Don't normalize them without checking.
3. **Source OID.** Currently a placeholder. The real production OID is registered with HL7 and should not be invented or modified.
4. **Discharge dispositions.** The MRP CTE filters to `('HOME', 'HOME_WITH_HOMECARE', 'SNF')`. HEDIS technical specs occasionally update which dispositions are includable; verify against the current measurement-year MY tech spec before each annual reporting cycle.

## Tech notes

- **Warehouse:** Amazon Redshift
- **Orchestration:** dbt (model file lives in `models/marts/quality/` in the dbt project)
- **Downstream:** Output unloaded to S3 via Redshift `UNLOAD`, then picked up by an SFTP transfer job
