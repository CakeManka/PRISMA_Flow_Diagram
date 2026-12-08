# PRISMA Literature Screening Workflow

A practical PRISMA-based literature screening workflow developed during a systematic review in medical education.

## Overview

```mermaid
flowchart TD
    A["Search databases and collect records"] --> B["Remove duplicate records"]
    B --> C["Screen titles and abstracts"]
    C --> D["Assess full-text eligibility"]
    D --> E["Determine the final included studies"]
    C --> F["Exclude clearly ineligible records"]
    D --> G["Exclude ineligible full-text reports and document reasons"]
```

1. **Identification:** Search the selected databases and combine the retrieved records.
2. **Deduplication:** Remove duplicate records.
3. **Initial screening:** Screen titles and abstracts and exclude irrelevant records.
4. **Full-text assessment:** Assess full-text reports against the inclusion and exclusion criteria, documenting the reasons for exclusion.
5. **Final inclusion:** Determine which studies will be included in the review and analysis.

> Record the number of records or reports at each stage and the reasons for full-text exclusion to facilitate preparation of the final PRISMA flow diagram.

Create three folders for the following stages:

```text
Step1_Identification/
Step2_Screening/
Step3_Included/
```

## Step 1. Identification

Search each database and record the following counts:

| Item | Variable |
| --- | --- |
| Total records identified across databases | n1 |
| Duplicate records removed | n2 |
| Records to be screened | n3 |

$$
n3 = n1 - n2
$$

### Outputs

- RIS file containing the deduplicated records (n3), with the source database information retained.
- `Step1_Identification_log.md`.

The log should be concise. Include a table showing the number of records retrieved from each database, the total number identified (n1), the number of duplicates removed (n2), and the number remaining for screening (n3). Append the search strategy for each database below the table.

## Step 2. Screening

Screen the titles and abstracts of the records obtained in Step 1 (n3). Exclude ineligible records (n4) and identify reports to be assessed for eligibility (n5).

$$
n5 = n3 - n4
$$

Next, exclude reports of ineligible publication types (e.g., commentaries, case reports, editorials, and conference abstracts) (n6), as defined by the review protocol. Assess the remaining full-text reports against the PICOS (Population, Intervention, Comparator, Outcomes, and Study design) eligibility criteria and exclude ineligible reports (n7).

The reports remaining after these exclusions constitute the preliminary eligible set (n8).

$$
n8 = n5 - n6 - n7
$$

| Item | Variable |
| --- | --- |
| Records screened | n3 |
| Records excluded during title and abstract screening | n4 |
| Reports proceeding to eligibility assessment | n5 |
| Reports excluded due to ineligible publication types | n6 |
| Full-text reports excluded according to PICOS criteria | n7 |
| Reports remaining after eligibility assessment | n8 |

### Outputs

- RIS file containing reports proceeding to eligibility assessment (n5).
- RIS file containing full-text reports excluded according to PICOS criteria (n7).
- RIS file containing the preliminary eligible reports (n8).
- Full-text PDF files corresponding to the preliminary eligible reports (n8), linked to the associated RIS records.
- `Step2_Screening_log.md`.

### Reports not obtained

If some full-text reports cannot be retrieved, the final values of n7 and n8 cannot yet be established under this workflow.

- Create a separate RIS file for reports whose full texts could not be obtained (**Not obtained**).
- Provide provisional RIS files for n7 and n8 containing only reports whose eligibility has been determined.
- Attempt manual retrieval of the outstanding full-text reports before finalizing the screening stage.

## Step 3. Included

Begin this stage once Step 2 is complete and n8 has been established.

Reassess the preliminary eligible reports (n8) through an additional full-text review and manual verification. Confirm the final set of included studies (**Included**).

### Outputs

- RIS file containing the final included studies, with the corresponding full-text PDF files.

## Reporting notes

This document describes a personal working procedure rather than an official PRISMA flow diagram template. When preparing the final diagram, distinguish records, reports, and studies; separately document reports not retrieved and any additional exclusions during final verification. The equations above describe the original workflow and assume that the relevant counts are complete and use consistent units.

For the official reporting guidance, see [PRISMA](https://www.prisma-statement.org/).
