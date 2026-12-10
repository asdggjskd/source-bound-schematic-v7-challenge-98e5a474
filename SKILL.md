---
name: source-bound-schematic
description: Use when asked to create or edit an editable scientific schematic, mechanism, process, or source-data figure from supplied materials. Reads /input/case.json and writes editable SVG, rendered PDF/PNG, evidence, and /app/output/result.json.
---

## Workflow
1. Read `/input/case.json`, `/input/task.md`, and the original `output_contract`. Use actual file names, scientific content, dimensions, formats, and limits; never assume a hidden case or use external facts.
2. Run `python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --prepare` once for one case. Inspect `/app/output/probe.json`, `materials.json`, and the actual source files/pages/images; do not rely on labels or filenames alone.
   - For any PDF that supplies visual relationships, first open the actual images listed in `materials.json files[].rendered_pages`; the preparation step prioritizes task-referenced figures and adjacent pages. If the target page is absent, render and view it (for example `pdftoppm -f N -l N -singlefile -r 200 -png SOURCE.pdf /app/work/source-page-N`). A caption locates and cross-checks a figure; it cannot by itself establish arrow directions, compartments, branches, feedback, or panel content.
   - Open supplied images directly. After actual viewing, record `visual_review[]` with source, page when applicable, inspected region and findings. Every `visual_review_required` PDF/image needs at least one valid record for `complete`. If visual inspection is unavailable, record the limitation instead of inferring the unseen drawing.
3. Create `/app/work/graph.json` using `schema/graph.schema.json`. Select `schematic`, `mechanism`, `process`, `chart`, or `edit`; use stable unique IDs and preserve source spelling, capitalization, Greek symbols, units, and precision.
4. Give every entity, compartment, relation, legend series, data row, stated axis/unit, annotation, and edit operation an exact evidence quote plus source and page/paragraph or table row/field. Use `contract_values` only for organizer-specific fields supported by the actual result.
5. For relations, encode direction explicitly with `src`/`dst`; never default to activation. Distinguish activate, inhibit, bind, modify, transport, contain, and sequence. Preserve compartments, branches, feedback, and conditions without inferring unsupported links.
   - For subfigures, use `panels[]` with stable panel IDs, source-backed titles and panel-local nodes/edges/zones/annotations. Node, edge and annotation IDs must be globally unique. Put only cross-panel relationships at the top level; preserve each panel's internal ranks and conditions.
6. For charts, copy actual values into `series[].rows[]`; supply x/y/error/n evidence, axis labels and units, and series names. Do not turn missing values into zero, interpolate, calculate statistics, or invent significance. Use supplied source tables rather than pixel estimates; if the task explicitly requests digitization, label values approximate and record uncertainty. The same graph drives marks, axes, legend, and `data_map.json`.
7. For an existing-SVG edit, set `kind: edit`, `edit.source_svg`, and ID-targeted operations (`set_text`, `set_attribute`, `set_style`, `move`, `remove`). Preserve the original input and all untouched layers, IDs, defs, styles, and text; do not rasterize or redraw it as a substitute.
8. Run `python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --graph /app/work/graph.json`. Do not use the automatic phrase extractor as a substitute for scientific review.
9. Inspect `figure.png`, `result.json`, and every failed verification item. Correct the graph or source locators and rerun; never bypass checks or manually overwrite a failed result with success.

## Required outputs
- `/app/output/figure.svg` (or contract-specified SVG), real `figure.pdf` and `figure.png`; text and stable IDs must remain editable.
- `graph.json`, `entities.json`, `relations.json`, `data_map.json`, `materials.json`, `probe.json` (environment, dependency versions and executed-code hash), `visual_review.json`, source hashes, change records, and `result.json`.
- `result.json` mirrors every original `output_contract` key at the root plus `case_id`; `parse.status` and `case_status` describe different states.

## Failure handling
- Missing required input or unresolved graph structure: write `missing_information`, use `blocked`, and stop the dependent step.
- Missing/contradictory scientific evidence: record `uncertainty` or `missing_information`; do not create a plausible entity, value, unit, or relation.
- Font missing: use the discovered substitute and record it. Renderer missing: follow the coded fallback chain and retain an honest partial result.
- Budget pressure: preserve the current valid result and editable artifacts, then improve only verified items. No runtime external APIs.

## Final validation
Confirm all required contract fields are filled, every evidence quote matches its stated source locator, relation endpoints are closed, data marks map to raw rows, SVG IDs are unique, labels remain text, PDF/PNG open, the preview is non-blank, and font/layout/export checks are recorded. Finish only with artifacts in `/app/output`.
