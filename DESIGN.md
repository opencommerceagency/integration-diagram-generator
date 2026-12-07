---
version: alpha
name: Open Commerce
description: Quiet, editorial monochrome. Ink on white, one grotesk, thin lines, warm autumn colours only where data needs identity.
colors:
  primary: "#151515"
  secondary: "#666666"
  neutral: "#F0F0F0"
  surface: "#FFFFFF"
  border-strong: "#D6D6D6"
  on-primary: "#FFFFFF"
  danger: "#B3261E"
  dark-surface: "#151515"
  dark-surface-raised: "#232323"
  dark-text: "#F0F0F0"
  dark-text-secondary: "#9A9A9A"
  series-1-rust: "#B25634"
  series-2-ochre: "#CA9D42"
  series-3-spruce: "#158E77"
  series-4-wine: "#8C3145"
  series-5-peach: "#D18C5D"
  series-6-plum: "#814D84"
  series-7-olive: "#788D3D"
  series-8-slate: "#4773AB"
  series-1-rust-dark: "#B9553B"
  series-2-ochre-dark: "#C0983A"
  series-3-spruce-dark: "#2A9A82"
  series-4-wine-dark: "#A54358"
  series-5-peach-dark: "#CD895A"
  series-6-plum-dark: "#935E96"
  series-7-olive-dark: "#819746"
  series-8-slate-dark: "#5682BB"
typography:
  display:
    fontFamily: BDO Grotesk
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1
  headline:
    fontFamily: BDO Grotesk
    fontSize: 36px
    fontWeight: 400
    lineHeight: 40px
  title:
    fontFamily: BDO Grotesk
    fontSize: 24px
    fontWeight: 400
    lineHeight: 28px
  body-md:
    fontFamily: BDO Grotesk
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-strong:
    fontFamily: BDO Grotesk
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  label-sm:
    fontFamily: BDO Grotesk
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
rounded:
  none: 0px
  sm: 6px
  pill: 10px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  page-dark:
    backgroundColor: "{colors.dark-surface}"
    textColor: "{colors.dark-text}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
  button-secondary:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
    rounded: "{rounded.sm}"
  text-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-sm}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: "{rounded.none}"
    padding: 6px 0
  table-grid:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: "{rounded.none}"
  table-grid-line:
    backgroundColor: "{colors.border-strong}"
    textColor: "{colors.primary}"
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  panel-raised-dark:
    backgroundColor: "{colors.dark-surface-raised}"
    textColor: "{colors.dark-text-secondary}"
---

## Overview

Taken from opencommerce.agency (December 2026). The brand is quiet, confident and editorial. It is almost entirely monochrome: near-black ink on white with a light grey for surfaces. Hierarchy comes from **size, not weight**: headlines are large and set in the regular weight. Photography carries the colour on the website. In tools, data visualisation takes that role, using a warm, slightly muted autumn palette.

Tone: independent, transparent, no-nonsense. Avoid decoration that doesn't carry meaning.

## Colors

- **Primary / ink (#151515, "cod gray"):** all text, primary buttons, focus rings, active tab underline, count badges and the matrix heat scale. It is never pure black.
- **Secondary (#666666, "dove gray"):** supporting text, labels, captions and column headers.
- **Neutral (#F0F0F0, "cloud white"):** secondary button fill, hairline separators and quiet surfaces such as the form panel and totals.
- **Surface (#FFFFFF):** page and panel background.
- **Border-strong (#D6D6D6):** only where a data grid or input underline needs more weight than the hairline. The website itself uses only #F0F0F0.
- **Dark mode:** inverts to an ink surface (#151515), raised areas at #232323, text #F0F0F0 and secondary text #9A9A9A.
- **Autumn series palette (data only):** rust, ochre, spruce, wine, peach, plum, olive, slate, in that fixed order. It is warm and desaturated (OKLCH chroma 0.10–0.13), with spruce and slate as the two cool anchors that keep it distinguishable. The order was validated as a circle, so slot 8 also sits next to slot 1, for colour-vision deficiency. Light mode: worst adjacent CVD ΔE 12.4, normal-vision ΔE 18.4. Dark mode: 9.4 and 16.9. Ochre and peach fall below 3:1 contrast on white, so charts using them must keep direct labels or a table view. Never cycle past eight; group the rest into "Other" (grey #9A9A9A).

## Typography

BDO Grotesk throughout, with Arial as fallback. The weights are self-hosted (`public/fonts/`): Regular 400 for almost everything, Medium 500 for small emphasis inside dense data, and Bold 700, which is available but avoided.

- Display 72px/1 and headline 36px/40px, both regular weight. Large numbers such as KPIs use the headline style.
- Body 14px/20px is the base size, as on the website.
- Labels and captions are 12px in secondary grey.
- Monospace (system `ui-monospace`) is used only for field names in mappings.

## Layout

- Use a 16px side gutter with generous vertical space (24px between sections, 40px between stat figures).
- Layouts are left-aligned with two columns on desktop, stacking on mobile.
- Separate sections with hairlines rather than boxed cards.

## Elevation & Depth

The design is flat. The only shadows are on floating layers: dialogs (`0 30px 70px rgb(0 0 0 / .3)`) and tooltips (a soft 12% shadow). Everything else uses 1px lines.

## Shapes

- Containers, images, tables, dialogs and inputs have square corners (0px).
- Small controls (buttons, language switch, tags) use 6px.
- Count badges are fully rounded pills.
- Legend and series swatches are small 8px dots.

## Components

- **Brand lockup:** the product name in ink, then "By" in secondary grey and the Open Commerce logo (11px high) in ink, linking to opencommerce.agency. Keep the three together and never alter the logo (see `TRADEMARKS.md`).
- **Buttons:** primary is an ink fill with white text. Secondary is a cloud-white fill with no border, like the site's language switch. Use one primary action per view.
- **Inputs:** underline only, with a transparent background. The underline turns ink on focus. Textareas get a full 1px square border.
- **Tabs:** plain text in secondary grey. The active tab turns ink with a 1px ink underline.
- **Data grid:** square with 1px #D6D6D6 lines. Heat is shown as an ink tint, from 0 up to about 38%.
- **Badges:** ink pill with white numerals.
- **Charts:** series take the autumn palette. Labels are in ink and regular weight, never in the series colour.

## Do's and Don'ts

- Do let size create hierarchy; keep weights at 400 or 500.
- Do keep the interface monochrome and save colour for data identity.
- Don't introduce a brand accent colour or gradients.
- Don't round containers; only small controls get 6px.
- Don't put text in series colours or rely on colour alone. Pair each colour with a label.
