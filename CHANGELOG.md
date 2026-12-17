# CHANGELOG

## Unreleased

## [0.2.1] - 2026-12-17

Documentation only; no behavior change.

- Add sample output images to the README and a new `docs/examples.md` page that
  shows each image with the command that made it. The color lists they were
  rendered from are in the new `examples/` folder.
- Remove leftover wording that described the package as mirroring the
  TypeScript package, from the `models` module docstring, the
  `create_sub_category` docstring and a test name.

## [0.2.0] - 2026-12-08

- Change: the default output height now fits the content instead of always
  being at least 1280 pixels, so a small grid is no longer padded with empty
  space (one category with one to four colors is now 1440x344; an empty
  document is 1440x80). The `--json` `height` reports the fitted size. Width
  is unchanged. To restore the fixed height, set `style.fit_height` to
  `false` in the document or pass `--no-fit-height`.
- Add `style.fit_height` (boolean, default `true`) to the document model,
  JSON format and JSON Schema, and the `--fit-height` / `--no-fit-height`
  flags to `render` (they override the document; omitted, the document's
  value is used). A non-boolean `style.fit_height` is rejected as invalid
  input (exit code 2). Documents without the key behave as `true`.

## [0.1.0] - 2026-11-11

First release.

- Add the CLI: `render` (document via `--input` or simple color list via
  `--colors`; PNG/JPG/GIF; `--quality`, `--watermark`, `--header-text`,
  `--footer-text`, `--cards-per-row`), `validate`, `schema` (JSON Schema
  draft 2020-12) and `--version`. `--json` prints one JSON object on stdout.
  Exit codes: 0 success, 1 runtime/render/I-O failure, 2 invalid input or
  arguments.
- Add the Pillow renderer: `render_to_image`, `image_to_bytes`, `save_image`
  (PNG, JPG, GIF) with header/footer bands, auto font color, placeholder for
  invalid swatch colors, and caller-supplied watermark image.
- Security/hardening: reject hostile or oversized input with descriptive
  errors instead of exhausting memory or time. New limits (module
  `material_colors_grid.limits`, not exported from the package root): canvas
  width/height 8192, canvas area 50,000,000 pixels, 50 cards per row, 500
  colors, 500 categories plus sub-categories, names 100 characters, header and
  footer text 200 characters, JSON nesting 32 levels, JSON input 5,000,000
  bytes. `render_to_image` re-checks the computed canvas before allocating.
  Deeply nested JSON and integers over 4300 digits return an error rather
  than raising. Text fitting is now logarithmic and cuts text to 200
  characters first; an oversized or extreme-aspect watermark is scaled to fit
  inside the canvas. Whole-number floats (`1440.0`, `1e3`) are accepted for
  integer style fields. Color-list categories now group case-insensitively and
  ignoring surrounding whitespace.
- Add the document model (`ProjectDocument`, `Category`, `Color`, `Style`),
  defaults, normalization, validation of untrusted JSON, and JSON import and
  export helpers. Fallible functions return `Ok` or `Err`.
- Add ordering (categories, sub-categories, then colors dark to light), the
  pure layout engine, and color utilities (hex parsing, luminance, WCAG
  contrast).
- Add the simple color-list parser (`parse_color_list`,
  `color_list_to_document`) and `document_json_schema` to the public API.
- Add the release pipeline: PyPI Trusted Publishing workflow and tag, version
  and changelog verification script.
- Change (watermark): a document's `style.watermark.image_path` is now ignored
  and never opened, by the CLI and by `render_to_image`. Use
  `render --watermark IMAGE_PATH`; the CLI prints one warning on stderr when
  a document sets a non-empty `image_path`. The `--watermark` file must be a
  regular file of at most 20 MB, and Pillow's decompression-bomb warning is
  an error (exit 1).
- Harden output files: `save_image`, `save_json_file` and `render --output`
  refuse symlinks and existing non-regular destinations (directories, FIFOs,
  devices such as `/dev/stdout`) and write atomically through a temporary
  file in the destination directory, leaving no partial or temp file on
  failure. `image_to_bytes` returns `Err` instead of raising when an encoder
  fails (for example a GIF wider than 65535 pixels).
- CLI polish: a closed stdout pipe exits 1 without a traceback; UTF-8 BOM
  files and stdin are accepted; a color list given to `--input` (or a
  document given to `--colors`) gets a hint naming the other flag; argparse
  errors carry a single `material-colors-grid[ command]: error:` prefix
  (JSON `error` text has no prefix); `schema` accepts `--json`.
