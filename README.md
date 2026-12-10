# academic-syllabus-vault

Official syllabus source references for school and entrance-exam preparation.
This repository records links and provenance, not copies of official documents.

## 2028 target

See [2028 source status](targets/2028.yaml). A source's edition is not the same
as its applicability to a later exam or academic session. Earlier editions are
references only; do not treat them as the official 2028 syllabus. ISC's 2028
landing page is available, but its subject PDF links and coverage still need
verification. School-board targets include CBSE, ISC, and WBCHSE; select and
verify the applicable Class 11 and 12 sessions separately.

Recheck all issuers for updated documents and amendments before selecting
sources for chapter generation.

### Target status values

In `targets/<year>.yaml`, use the same status values for the overall target
and each individual target:

- `pending`: work has not started.
- `in-progress`: official sources and their applicability are being checked.
- `pending-review`: research is complete and awaiting review.
- `approved`: sources have been reviewed and accepted for the target year.
- `blocked`: progress depends on unavailable or unclear information.

The overall status summarizes the individual target statuses. These values are
conventions and are not currently enforced by a schema.

## Source records

Each `source.yaml` describes one official document, its edition, subject scope,
source page, PDF URL and, where downloaded successfully, SHA-256. A hash
identifies the retrieved bytes; it does not certify the syllabus or approve it
for a later year. `verified-on` records when the link was checked, not the
publication date. ISC 2027 PDF links were found on the official page, but the
PDFs could not be retrieved for hashing or class-coverage verification.
If an edition or class coverage cannot be confirmed, use `null` and explain
what remains unknown in a `note`. Never silently replace an older edition with
a later one.

## Chapter-wise syllabus policy

Generate a separate chapter-wise syllabus for each entrance exam. The exam's
official syllabus is the highest-priority authority; the listed school-board
syllabuses are supporting references:

| Output | Primary source | Supporting sources |
| --- | --- | --- |
| NEET UG | NEET UG syllabus | CBSE and ISC |
| JEE Advanced | JEE Advanced syllabus | CBSE and ISC |
| JEE Main | JEE Main syllabus | CBSE and ISC |
| WBJEE | WBJEE syllabus | WBCHSE |

Use the primary source to determine exam scope and coverage. Supporting
syllabuses may help organize or cross-check topics, but must not remove
primary-source topics or add topics outside the exam syllabus.

Chapter syllabus drafts belong in the separate `competitive-exams-chapters`
repository. For the selected target year, record reviewed applicable sources
in its `approved-sources` list before generation; `reference-sources` are not
automatically selected. Verify each generated syllabus against its exam's
official syllabus.