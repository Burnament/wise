# W.I.S.E.: research and citation context

Use the 2010 Prometheus report for historical foundations and Bennett, Jain, Moore and Boisvert (2026) for a direct W.I.S.E. evaluation. The latter is the citation-network seed here; the non-DOI Prometheus report remains an explicitly linked coverage gap.

## Reviewed starting points

- [Canadian software home](https://firegrowthmodel.ca/)
- [W.I.S.E. project and documentation links](https://github.com/WISE-Developers/Project_issues)
- [Prometheus technical report](https://publications.gc.ca/collections/collection_2010/nrcan/Fo133-1-417-eng.pdf)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [Assessment of fire spread predictions from the Wildfire Intelligence and Simulation Engine (W.I.S.E.) using a large set of satellite-derived wildfire perimeters](https://doi.org/10.1071/wf26072) — L. Lee Bennett; Piyush Jain; Brett Moore; Jeff B. Boisvert (2026).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:24:07.840514+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2026 · W7196923007](https://openalex.org/W7196923007) | 32 | 54 | 0 / 0 |

Across these seeds: **32 distinct indexed references**,
**0 distinct indexed citing works**, and **32 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

No citing works were returned by this snapshot query. This does not establish that no citations exist elsewhere.

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
