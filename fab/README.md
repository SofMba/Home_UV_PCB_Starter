# Fabrication outputs

Keep outputs grouped by design revision. Export new Gerber and Excellon files for every revision and clear or archive the previous job before printing or etching.

The included jobset writes its outputs under `jobset/uv_simple/`, `jobset/uv/`, or `jobset/fab/`. See `../docs/Fabrication_Plan_and_Jobset.md` for the destinations and print checks.

- `gerbers/` — KiCad copper and `Edge.Cuts` Gerber output.
- `drill/` — Excellon drill output and a drill map for inspection.
- `uv_artwork/` — final 1:1 PDFs or printer-ready images, with layer, side, polarity, and mirror noted in the file name.
- `process_log/` — stock details, exposure/development/etch settings, measurements, and results.

Example file names: `revA_FCu_positive_unmirrored.pdf`, `revA_BCu_negative_mirrored.pdf`, `revA-drill-map.pdf`. Confirm what the names mean before using the files; names do not configure the printer or resist.
