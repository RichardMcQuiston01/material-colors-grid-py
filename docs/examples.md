# Examples

Sample output from `material-colors-grid`, and the commands that produced it.
Every image below is rendered from a color list in the
[`examples/`](../examples) folder, so you can run the same commands yourself.

## Filament colors

Two categories (PLA and PETG), a header and a footer. Categories are sorted
alphabetically, and colors run from dark to light inside each one. Text on each
swatch picks black or white automatically for contrast.

![Filament colors grid with PETG and PLA sections, a header and a footer](images/filament.png)

```bash
material-colors-grid render \
  --colors examples/filament.json \
  --output filament.png \
  --header-text "Filament Colors" \
  --footer-text "In stock now"
```

## Paints with sub-categories

Colors can sit in a sub-category (`"sub_category": "Matte"`) inside a category
(`"category": "Acrylic Paint"`).

![Acrylic paint grid with Matte and Metallic sub-categories](images/acrylic.png)

```bash
material-colors-grid render \
  --colors examples/acrylic.json \
  --output acrylic.png \
  --header-text "Studio Collection"
```

## A plain list

Leave out `category` and the colors go in a single default group, which prints
no heading. The image is only as tall as its content needs, so a short list
makes a short image (see `fit_height` in the
[getting started guide](../GETTING_STARTED.md)).

![Six colors in a plain grid with no headings](images/simple.png)

```bash
material-colors-grid render --colors examples/simple.json --output simple.png
```

## Other formats

The output format follows the file extension: use `grid.jpg` or `grid.gif`
instead of `grid.png`, or pass `--format`.

[Back to README](../README.md)
