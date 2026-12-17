# Master data management

## Masters
Consultants · Departments · Specialities (via department classification) · Service lines (bill groups and department service-line classes) · Patient categories (New / Repeat / Follow-up) · Admission types (E / O → Emergency / Non-emergency) · Payer categories (hospital Payor Type) · Referral categories (MIPC source, marketing source, referred-by).

## What is applied automatically
1. **Deterministic normalisation at extraction** – upper-case, titles (Dr/Mr/Mrs/Ms/Miss/Prof) and punctuation removed, trailing "MHB" removed from departments, whitespace collapsed (rules R-TXT-01…04).
2. **Case / spacing variants of categorical values** (payer, referral, service group, visit type) are merged to the most frequent spelling.
3. **Your approved mappings** (alias → canonical) for every kind, applied to every dataset column of that kind and to every future report.

## What is never applied automatically
**Fuzzy matches.** There is no reliable cross-report consultant identifier ("Doctor Code" is a user id and differs between reports: 102 of 169 footfall consultants map to several codes), so consultants and departments are **only ever proposed** for review.

## Candidate generation and confidence
For canonical names *a*, *b*: token-set equality (0.97), initials expansion with equal last word (0.90), otherwise max(Jaro-Winkler × 0.97, Levenshtein ratio, token Jaccard × 0.95). Adjustments: + 0.03 if they share a department; − 0.12 if their departments differ; **− 0.20 if both names occur in the same source file** (likely two people); candidates below the threshold (default 0.86, minus 0.10 slack) are not shown. Each suggestion lists the evidence (rows, reports, departments, files) and the reasons. Departments differing only by a number (floor 1 vs 2) are never proposed.

## Review page
Per master: pending suggestions (keep A / keep B / different), manual mapping, approved mappings with removal, department classification (speciality and service line), consultant master list, decision log, export / import (replace or merge) of the mapping configuration. Decisions are stored in the local browser database and re-applied on every refresh.

## Mapping file format (`docs/master-data-mapping.sample.json`)
```json
{
  "kind": "mh-master-data",
  "version": 1,
  "aliases": {
    "consultant": {
      "SANDYA NAYAK": "SANDHYA NAYAK"
    },
    "department": {},
    "payer": {
      "CORPORATE": "Corporates"
    },
    "referral": {},
    "serviceLine": {},
    "patientCategory": {}
  },
  "rejected": {
    "consultant": [
      "NITIN S SHETTY||SHILPA SHETTY"
    ],
    "department": [],
    "payer": [],
    "referral": [],
    "serviceLine": [],
    "patientCategory": []
  },
  "classes": {
    "CARDIOLOGY": {
      "speciality": "Cardiac Sciences",
      "serviceLine": "Medical"
    }
  },
  "threshold": 0.86
}
```
`rejected` holds pairs the user marked "different" (never proposed again); `classes` maps a canonical department to its speciality and service line.
