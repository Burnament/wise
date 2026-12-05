<div class="eyebrow">BURNAMENT / W.I.S.E.</div>

# W.I.S.E.

**Canadian fire-growth simulation.** The Wildfire Intelligence and Simulation Engine builds on the Prometheus fire-growth lineage and Canadian fire-behaviour and fire-weather systems. Its software ecosystem supports configuring and running spatial fire-growth scenarios.

[Model guide](model.md){ .md-button .md-button--primary }
[Research & citations](literature.md){ .md-button }

## How this model works

Canadian FBP/FWI relationships supply fire behaviour within a spatial growth engine descended from Prometheus. Pin the W.I.S.E. components and their fire-behaviour options rather than equating every Prometheus result with W.I.S.E.

**Comparison context.** The 2026 Bennett et al. evaluation tests daily perimeter predictions against satellite-derived boundaries and explores sensitivity to burn duration and wind. Optimized diagnostic scenarios are not prospective forecasting performance.

[Upstream documentation and software](model.md#authoritative-starting-points)

!!! info "Integration status · shared tools ready"
    This is the Burnament model integration repository, separate from upstream
    W.I.S.E.. Native execution is not verified for this model; see [native setup and access status](native.md). The example below
    uses synthetic polygons and does not measure W.I.S.E. skill.

[Run the contract example](getting-started.md) · [Read the shared contract](contract.md)

## From inputs to comparison

<div class="grid cards" markdown>

- **Discover & record**

    Stream or subset input assets. Preserve sources, licenses, citations and exact checksums.

- **Run & reproduce**

    Capture parameters, seed, code commit, container digest and execution environment.

- **Measure & inspect**

    Validate polygon snapshots, calculate area and perimeter, and retain QA with each run.

- **Connect & compare**

    Publish immutable bundles to a shared lake. Join standardized rows across model repositories.

</div>

## Synthetic interchange demonstration

The demonstration grows a square from 100 to 300 metres on a side. Its area increases
from 10,000 to 90,000 m² while its perimeter increases from 400 to 1,200 m.

![Synthetic perimeter versus area: three square snapshots with increasing area and perimeter.](assets/perimeter-area.svg)

[Inspect the example and QA](examples.md)

## What every model contributes

A model adapter supplies elapsed-time polygon snapshots in a declared projected CRS.
The shared layer produces comparable metrics and a provenance-preserving bundle.
The tournament analysis must also match scenario, observation time, resolution and
measurement conventions before drawing conclusions.

[Set up this model integration](getting-started.md) · [Data lake and operations](operations.md)
