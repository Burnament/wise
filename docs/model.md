# W.I.S.E.: model and integration guide

The Wildfire Intelligence and Simulation Engine builds on the Prometheus fire-growth lineage and Canadian fire-behaviour and fire-weather systems. Its software ecosystem supports configuring and running spatial fire-growth scenarios.

## Formulation and scientific context

Canadian FBP/FWI relationships supply fire behaviour within a spatial growth engine descended from Prometheus. Pin the W.I.S.E. components and their fire-behaviour options rather than equating every Prometheus result with W.I.S.E.

Use the 2010 Prometheus report for historical foundations and Bennett, Jain, Moore and Boisvert (2026) for a direct W.I.S.E. evaluation. The latter is the citation-network seed here; the non-DOI Prometheus report remains an explicitly linked coverage gap.

## Inputs and outputs

**Inputs.** FBP fuel types, terrain, weather and fuel-moisture conditions; ignitions; burn duration and engine options. Preserve any prior burn masks and fuel recoding.

**Outputs.** Scenario growth perimeters and associated fire-behaviour exports. Retain the weather stream, burn interval and simulation clock used to produce each snapshot.

## Scope and limitations

The 2026 Bennett et al. evaluation tests daily perimeter predictions against satellite-derived boundaries and explores sensitivity to burn duration and wind. Optimized diagnostic scenarios are not prospective forecasting performance.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a W.I.S.E. simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Start with the official W.I.S.E. project and documentation links. Pin compatible engine, manager and API versions, run a documented sample, and verify exports before introducing an automated worker.

**Access and rights.** The official distribution identifies the Government of the Northwest Territories as custodian. Check the licenses of each selected WISE-Developers component and release; do not assume a single license covers the whole stack.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `wise` as the `model_id` in a genuine W.I.S.E. run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native W.I.S.E. execution and an end-to-end W.I.S.E. adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [Canadian software home](https://firegrowthmodel.ca/)
- [W.I.S.E. project and documentation links](https://github.com/WISE-Developers/Project_issues)
- [Prometheus technical report](https://publications.gc.ca/collections/collection_2010/nrcan/Fo133-1-417-eng.pdf)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
