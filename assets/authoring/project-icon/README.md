# Brightvale project icon

A gold four-point star forms the head of an eighth note on deep indigo. This
represents the Brightvale rhythm game, not a collection. The palette follows
the project's [twilight art direction](../../../docs/asset-direction.md).

| File | Role |
| --- | --- |
| [`source.png`](source.png) | Unmodified 1254 × 1254 RGB PNG from the image generator |
| [`.waystation/icon.svg`](../../../.waystation/icon.svg) | Editable vector master and browser/favicon artwork, with a `0 0 1254 1254` viewBox and a transparent 22% corner radius |
| [`public/apple-touch-icon.png`](../../../public/apple-touch-icon.png) | 180 × 180 opaque RGB PNG, full-bleed indigo so iOS can apply its own icon mask |

## Provenance

Generated on 2026-12-15 (local time) with one native OpenAI `image_gen` call via
Codex CLI 0.174.0 on ChatGPT login. The image tool did not report its model.
The prompt asked for a trace-friendly, two-color square: one connected gold
four-point star fused into an eighth note, padded within solid deep indigo,
with no text, effects, or decorative extras. The generator returned 1254 px
rather than the requested 1024 px and showed slight fill variation. The trace
preserves the glyph silhouette and normalizes the fills to sRGB `#ffd15c` and
`#17143d`. Corner rounding is an SVG clip, not baked into the source.

Native file: `~/.codex/generated_images/01a27d38-1bde-7352-9d4d-56cee678a5ab/exec-20a17908-40e4-465c-af76-128e7ae52178.png`.
The native file and packaged `source.png` were byte-identical. SHA-256:
`e2beb0590718a6b7c62836b840e89df702969a4a5c02cac18db84ec62c408a23`.

## Reproduce and inspect

From the repository root, run these commands in a shell to reproduce the raw
trace and compare the Apple derivative without overwriting either asset:

```sh
run=$(mktemp -d /tmp/opencode/brightvale-icon.XXXXXX)
trap 'rm -rf -- "$run"' EXIT
magick assets/authoring/project-icon/source.png -colorspace gray \
  -threshold 50% -negate "$run/mark.pbm"
potrace --svg --alphamax 0.75 --opttolerance 0.8 --turdsize 24 \
  -o "$run/trace.svg" "$run/mark.pbm"
rsvg-convert -w 180 -h 180 -b '#17143d' \
  -o "$run/apple-touch-icon.png" .waystation/icon.svg
cmp "$run/apple-touch-icon.png" public/apple-touch-icon.png
```

The master carries the sole Potrace path unchanged, with an equivalent
`translate(0 1254) scale(.1 -.1)` transform. It drops the tracer's DTD and
metadata, adds the palette fills, and clips the square at a radius of 276 viewBox
units. Rendering onto matching indigo restores the full bleed for Apple without
changing the glyph.

Tools: ImageMagick 7.1.2-36, Potrace 1.16, librsvg `rsvg-convert` 2.63.4,
Cairo 1.18.6. The SVG was parsed and inspected to confirm that it contains
editable paths and no embedded bitmap, active content, or external resources.
Renders at 16, 32, and 48 px were visually checked on light and dark backgrounds.
The SVG corners were transparent in all checked renders and the 180 px Apple
PNG was visually checked, reproduced byte for byte, and decoded as fully opaque.
This is agent verification, not separate user acceptance.
