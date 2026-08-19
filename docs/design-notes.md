# Design notes: biodivsubmit

Working notes from an early design discussion (2026-08-19), carried over from a session doing
manual SBDI/ENA submission work on the LMO 16S dataset (bunse_et_al_2026).
That session surfaced several real-world ENA data-quality issues that should shape this
pipeline's design from the start rather than be discovered later.
Not a spec — capture the decisions made so far and the open questions, to be refined as the
pipeline takes shape.

## Goal

Take nf-core/ampliseq output (ASV counts + taxonomy) plus a user-supplied samplename -> ENA
sample-accession mapping, and produce submission-ready files for biodiversity data
infrastructures.
SBDI's ASV-table format first; GBIF's Metabarcoding Data Toolkit (MDT) format later — SBDI's
own template is already described as aligned with GBIF MDT, so the two should share most of
their data model.

## Sample identity: never trust ENA for this

The user-supplied samplename -> ENA-accession mapping is the sole source of sample identity.
ENA is used only to *enrich* that mapping with metadata (collection date, lat/long, depth,
environmental context, primers, sequencing platform, etc.) — never to establish or override
which physical sample a given set of ASV counts belongs to.

Reason: a real ENA submission mixup (wrong date/filter-fraction attached to the wrong sample
accession, discovered and partially corrected in the session that prompted this design) showed
that ENA's own sample metadata can silently be wrong.
Anchoring identity in a user-provided mapping instead of ENA's own aliases/titles avoids
inheriting that class of error.

## ENA metadata is inconsistently structured — treat every field as optional

Observed directly in the same session:

- The same logical attribute appears under different `<TAG>` names on different records (e.g.
  `sample collection method` vs `sample collection device or method`).
- Entire projects can be missing attributes that ENA's *current* checklist validation requires
  (`broad-scale environmental context`, `local environmental context`, `environmental medium`,
  `depth` were entirely absent on some multi-hundred-sample projects).
- The free-text `TITLE` field is unreliable — inconsistent formatting across
  projects/years, and was found to contain a corrupted/duplicated filter-fraction string on ~6%
  of a previously-"corrected" batch (a downstream artifact of a regex bug in a separate ad hoc
  correction script, not an ENA problem per se, but illustrative: don't trust TITLE text as a
  structured data source at all, only the `<TAG>/<VALUE>` pairs).

Implication: ENA-derived fields must be fuzzy-matched by TAG name (not exact string match) and
must all be optional inputs to the merge step below, never hard requirements at fetch time.

## Batch the ENA fetches

`https://www.ebi.ac.uk/ena/browser/api/xml/<acc1>,<acc2>,...` accepts a comma-separated
accession list in one request.
~950 sample records were fetched in ~25 batched calls (40 accessions/batch) in the reference
session.
Build batching in from the start rather than one HTTP call per sample.

## Metadata resolution: samplesheet overrides ENA, fail loud but precise

Decided 2026-08-19:

- The same samplesheet that maps samplename -> ENA accession can carry additional columns,
  named identically to the target field names (e.g. `depth`, `local_environmental_context`).
- For each field: if the samplesheet supplies a non-blank value for a sample, use it — full
  stop, no merge with ENA for that field. Otherwise fall back to whatever ENA supplies.
- If a field required by the target output format (see below) is still missing after both
  sources, the pipeline fails, and the error names exactly which field is missing for which
  sample — using the same column name the user would add to the samplesheet to fix it.

This makes "fail-loud" mean "fails with a precise, actionable diagnostic" rather than "crashes
on any gap" — appropriate given how incomplete real ENA records turn out to be.

Deferred, not now:

- A param to make the override precedence configurable (e.g. ENA-wins-over-samplesheet as an
  alternative mode).
- Writing corrections *back* to ENA from the pipeline, using the same Webin MODIFY-submission
  mechanism used manually in the reference session (fetch -> diff -> targeted `.sed`-equivalent
  patch -> submit -> re-verify against the live record, since Webin's success receipt does not
  mean the public browser API reflects the change immediately).

## Architecture sketch

Canonical intermediate representation (DwC-flavored: event/sample table + measurements +
taxonomy + occurrence/DNA-derived-data), populated by:

1. ampliseq output parser (ASV table + taxonomy).
2. ENA batch fetcher + TAG-fuzzy-matcher, keyed on the user's accession mapping.
3. Samplesheet override columns (highest precedence, see above).
4. CLI params for fields no per-sample source can supply (study-level: `datasetID`,
   `datasetName`, `institutionCode`, `institutionID`, sequencing SOP, etc. — the equivalent of
   the SBDI template's "Study" sheet). Params flow naturally into a `params.yml`/`.json` file
   for the user if preferred.

Format-specific writers consume the canonical table and each declare their own
required-field list (SBDI now, GBIF MDT later) — required-ness is a property of the target
format, not global.

## Reference material

The reference session (sbdi-export/bunse_et_al_2026 in the pinhassi_sequencing repo) worked
out the exact current SBDI `SBDI-ASV-template.xlsx` sheet layout (`ASV-table`, `Taxonomy`,
`Samples`, `Study`) by diffing the locally-held template against the one served from
`https://asv-portal.biodiversitydata.se/files/SBDI-ASV-template.xlsx` (found byte-identical at
the time) — worth re-confirming that template hasn't moved before hardcoding its column set
here.
