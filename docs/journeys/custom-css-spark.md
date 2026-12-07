---
sidebar_position: 9.5
title: Custom CSS in Spark
# Not published yet: remove once Spark is announced.
draft: true
---

# Custom CSS in Spark

Spark is the new design for journeys. Custom CSS works as it does in Concorde: one stylesheet on the
design, edited in the Design Builder, applied to every journey that uses the design. Spark renders
journeys with different markup, though, so a stylesheet written for Concorde mostly doesn't apply to
Spark. This page covers what carries over, the names to use in Spark, and how to move a stylesheet
from Concorde to Spark.

For custom CSS in general (where to write it, unsupported rules, examples), see
[Custom CSS](/docs/journeys/custom-css).

## What stays the same

- **Where it lives:** Design Builder, Custom CSS, on the design.
- **Unsupported rules:** `display: none` and `position: relative` / `position: absolute` are removed
  when you save, as in Concorde.
- **Step and block ids:** `#Concorde-Step---<id>` and `#Concorde-Block---<id>` are the same in both
  designs, so rules scoped to a step or block keep their target.
- **Dark mode:** the `Concorde-Dark` class is set on the `html` element when dark mode is on, in both
  designs.

## Classes

Spark's maintained classes are named like the Concorde classes they replace, with `Spark-` instead of
`Concorde-`. Not every Concorde class has a Spark name: form controls such as inputs, checkboxes,
switches and toggles are targeted by their `data-slot` (see below). These have one:

| Spark class | Replaces |
|---|---|
| `Spark-<Name>-Block`, e.g. `Spark-Products-Block`, `Spark-SingleChoice-Block` | the block wrappers, `Concorde-<Name>-Block` |
| `Spark-Step`, `Spark-StepHeader`, `Spark-StepHeader__RequiredLabel` | `Concorde-Step` and its header |
| `Spark-Layout-Container`, `-Header`, `-Content`, `-Footer` | `Concorde-Layout-Container`, `-Header`, `-Content`, `-Footer` |
| `Spark-Group-Layout` | `Concorde-Group-Layout` |
| `Spark-Topbar` | `Concorde-Topbar` |
| `Spark-JourneyStepper`, `Spark-JourneyStepper__ProgressBar` | the journey's progress |
| `Spark-Card`, `Spark-BlockContent` | `Concorde-Card`, the card around each block |
| `Spark-BlockHeading`, `__Title`, `__Subtitle` | `Concorde-BlockHeading` |
| `Spark-Button`, `__Primary`, `__Ghost`, `__Outlined` | `Concorde-Button` and its variants |
| `Spark-ActionBar__BackButton`, `Spark-ActionBar__CTAButton` | the step's back and next buttons |
| `Spark-ProductTile`, `Spark-ProductTile__Featured` | `Concorde-ProductTile`, `Concorde-ProductTile__Featured` |
| `Spark-DatePicker__TextField`, `__Calendar`, `__Day` | `Concorde-DatePicker` |
| `Spark-Typography`, `Spark-Typography__Heading`, `Spark-Eyebrow`, `Spark-Link`, `Spark-Icon` | the paragraph's text, headings, links and icons |

Inner parts of a component that have no class are named with a `data-slot` attribute, for example
`[data-slot="field"]`, `[data-slot="toggle"]` or `[data-slot="radio-card"]`. Use a class or an
id where one exists, and a `data-slot` only below it.

As in Concorde, don't use generated class names such as `._button_x7f3a`: they change with every
release.

### Selected and checked states

Spark marks states with attributes, not with classes such as `__Selected`:

- `[data-checked]`, `[data-state="checked"]` or `[aria-checked="true"]` for checked choices, switches
  and toggles;
- `[data-selected]` for a selected option;
- `[data-featured]` for a highlighted product.

A selected choice card can be styled with `:has()`:

```css
.Spark-SingleChoice-Block [data-slot="radio-card"]:has([data-state="checked"]) {
  border-color: #005eb4;
}
```

## Colours and design tokens

- **Brand colours come from the design.** Spark builds its colour scale from the design's settings,
  so `--concorde-primary-color` and its companions don't recolour Spark. Set your brand colours in the
  Design Builder instead.
- **Fonts and the input corner radius** from the design reach Spark as they are.
- **Primary buttons read the button tokens.** Spark's solid primary button takes its colours from
  `--concorde-primary-button-background-color`, `--concorde-primary-button-text-color`,
  `--concorde-primary-button-hover-bg-color` and `--concorde-primary-button-hover-text-color`. Set the
  token rather than overriding the button's rules:

  ```css
  .Spark-Button__Primary {
    --concorde-primary-button-background-color: #2a8a1a;
    --concorde-primary-button-hover-bg-color: #1f6f12;
  }
  ```

- **Button text colour:** when the design sets none, Spark picks white or a dark tint, whichever is
  easier to read on the button colour. Concorde always used white. Set the text colour in the design
  if you want white whatever the button colour.
- **Other `--concorde-*` tokens** reach Spark only in part. Check each one in the preview before you
  rely on it.

Most of Spark's own styles sit in CSS cascade layers, so your rules win without `!important`. The
solid primary button is the exception, which is why its tokens are the way to change it.

## Common cases

### Input backgrounds

A Spark input draws its outline with a `fieldset` (`[data-slot="field-notch"]`) in the same place as the
input. A background on the input itself covers the outline, so paint the first notch instead, and give
the label a background so it sits on the outline:

```css
[data-slot="field"] > [data-slot="field-notch"]:first-of-type {
  background-color: #ffffff;
}

[data-slot="field"] > [data-slot="field-label"] {
  background-color: #ffffff;
  padding-inline: 4px;
}
```

### Popovers, dropdowns and the date picker

Popovers, dialogs, dropdown lists and the date picker calendar render at the end of the page, outside
the block they belong to. A selector scoped to a block id doesn't reach them: target them by their
`data-slot`.

### Parts that still use Concorde markup

A few parts of a Spark journey still render Concorde markup, for example price details, rich text and
icons picked in the Journey Builder. Use the `Concorde-` classes for those, and only for those.

### Hidden in Spark

The journey title is only read by screen readers in Spark, and empty descriptions and labels take no
space. Rules for them have nothing to show and can go.

## Moving a stylesheet from Concorde to Spark

Renaming `Concorde-` to `Spark-` isn't enough: the markup and the colour model differ. Carry over what
the stylesheet does instead.

1. **Note what your CSS does on each step** in Concorde: pill-shaped buttons, dark green headings in
   the brand font, white inputs on a tinted page.
2. **Move what you can into the design**: brand colours, fonts and button colours belong in the
   Design Builder settings and button tokens, not in CSS.
3. **Write the rest against the Spark names** above: a class first, then a step or block id, then a
   `data-slot`.
4. **Check every step** in the Spark preview on desktop and mobile, and in dark mode if the journey
   uses it. Text needs a contrast of at least 4.5:1 against its background (3:1 for large text) to
   meet WCAG AA.
5. **Keep the Concorde rules** until every journey on the design has moved: the design's custom CSS
   applies to all its journeys, whichever design they render in. `Concorde-` and `Spark-` rules don't
   affect each other, but rules on step or block ids and on `Concorde-Dark` reach both.

Where it's available, the epilot AI assistant can do this conversion: it renders the journey in both designs, writes the
Spark stylesheet and compares the two step by step, and offers the result in the Design Builder's
Custom CSS section for you to review and save.
