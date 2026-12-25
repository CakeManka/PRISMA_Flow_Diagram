# Identification

[Review overview](../README.md) · [Record map](record_map.csv)

On 8 December 2026, the searches combined terms for adrenalectomy and adrenal surgery with terms for robotic surgery and robotic platform names. Five databases contributed nine export files. PubMed supplied one NBIB export, converted here to RIS. Four Embase article batches contained 500, 500, 500 and 45 records. Embase clinical trials contributed a separate export.

| Source | Imported records |
| --- | ---: |
| PubMed | 709 |
| Embase articles | 1,545 |
| Embase clinical trials | 19 |
| Web of Science | 766 |
| Scopus | 1,183 |
| CENTRAL | 34 |
| **Total (n1)** | **4,256** |

Counts follow the imported files. The Web of Science export contained 766 distinct accession numbers. An earlier worksheet recorded 764 search results. The two-record difference remains unexplained. The flow diagram and RIS files use the 766 exported records.

## Deduplication

Candidate duplicates were checked using DOI, PMID, registry identifiers, titles, authors, year and publication details. Similar titles or shared DOIs prompted further checks. Registrations were kept distinct from published reports, and reports from the same study could be retained separately.

Of 4,256 source records, 2,212 were duplicates (n2), leaving 2,044 records. The publication type check removed 1,495 (n3), including conference reports, reviews, case reports, books, commentaries and protocols. The remaining 549 (n4) proceeded to [title and abstract screening](../Step2_Screening/Step2_Screening_log.md).

In `record_map.csv`, `source_id` identifies a single database occurrence. Each `record_id` identifies one deduplicated record. Rows labelled `retained` identify the representative source occurrence. The bibliographic fields may combine information from more than one source.
