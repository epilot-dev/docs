---
sidebar_position: 10
---

# Custom CSS for the New Journey Design

Journeys in the new design (Spark) read the same custom CSS as journeys in the old design (Concorde), but they have their own class names, ids and design tokens. This page lists them and shows how to move rules written for the old design.

For how custom CSS works in general, what is not supported and more examples, see [Custom CSS](/docs/journeys/custom-css).

:::info
Custom CSS is available on the **Professional** pricing plan and above.
:::

## One Stylesheet for Both Designs

A design has one custom CSS stylesheet. Each rule reaches the journeys whose names it uses:

- Rules with `Concorde-` class names, `#Concorde-` ids or `--concorde-` tokens style journeys in the old design.
- Rules with `Spark-` class names, `#Spark-` ids or `--spark-journey-` tokens style journeys in the new design.
- Rules without either prefix, e.g. on `h1`, style both.

To style a part in both designs, list both selectors in one rule:

```css
.Concorde-ActionBar__CTAButton,
.Spark-ActionBar__CTAButton {
  border-radius: 999px;
}
```

## How to Configure Custom CSS

1. **Open the Design Builder** and open a design.
2. **Switch to the Journeys tab** and pick a journey from the preview dropdown.
3. **Preview the new design.** If the journey still uses the old design, choose **New design** in the switch at the top.
4. **Open Advanced** and write or paste your CSS.
5. **Check the warnings.** The editor marks class names the new design doesn't have and suggests the closest one. **Check rules** shows which rules reach journeys in the new design and can add the `Spark-` selectors for rules written for the old design.
6. **Preview in light and dark mode,** then save.

## Class Names

Use these class names only. Class names that are generated (e.g. `._edit-button_ge242f24`) change with every release.

### Layout and Navigation

| Class name | Part |
| --- | --- |
| `Spark-Step` | A step |
| `Spark-StepHeader`, `Spark-StepHeader__RequiredLabel` | The step's heading, and the required fields note under it |
| `Spark-Layout-Container` | The step's layout, whatever its kind |
| `Spark-StackLayout-Container`, `Spark-GridLayout-Container`, `Spark-TwoColumnsLayout-Container` | The step's layout, by kind |
| `Spark-Layout-Header`, `Spark-Layout-Content`, `Spark-Layout-Footer` | The step layout's heading, blocks and sticky footer |
| `Spark-Group-Layout` | A group or repeatable group of blocks |
| `Spark-ActionBar__BackButton`, `Spark-ActionBar__CTAButton` | The step's Back and Next or Submit buttons, also in a session review |
| `Spark-Topbar` | The top bar with the logo |
| `Spark-JourneyStepper`, `Spark-JourneyStepper__ProgressBar` | The step indicator and its progress bar |
| `Spark-DarkModeToggle` | The dark mode switch in the top bar |
| `Spark-UserAvatarMenu`, `Spark-UserAvatarMenu__Menu` | The signed-in user's menu |
| `Spark-UserSessionIcon` | The signed-in user's icon |
| `Spark-Launcher`, `Spark-Launcher__OuterWrapper`, `Spark-Launcher__Container` | A journey launcher with tabs |
| `Spark-ModernLauncher`, `Spark-ModernLauncher--focused` | The modern journey launcher, and the launcher while a journey in it is open |
| `Spark-ModernLauncher__Frame`, `Spark-ModernLauncher__Picker` | The modern launcher's frame, and its journey picker |
| `Spark-ModernLauncher__Card`, `Spark-ModernLauncher__Hero`, `Spark-ModernLauncher__HeroContent` | The modern launcher's card and hero shells |
| `Spark-ModernLauncher__JourneySlot` | The journey inside the modern launcher |

### Components

| Class name | Part |
| --- | --- |
| `Spark-BlockHeading`, `Spark-BlockHeading__Title`, `Spark-BlockHeading__Subtitle` | A block's heading |
| `Spark-BlockContent`, `Spark-BlockContent--card` | A block's content, and content shown in a card |
| `Spark-Button`, `Spark-Button__Primary`, `Spark-Button__Outlined`, `Spark-Button__Ghost` | Buttons |
| `Spark-Card` | Cards |
| `Spark-Typography`, `Spark-Typography__Heading`, `Spark-Eyebrow`, `Spark-Link` | A paragraph's text, its headings, its eyebrow line and links |
| `Spark-Icon` | Icons |
| `Spark-DatePicker`, `Spark-DatePicker__Calendar`, `Spark-DatePicker__Day`, `Spark-DatePicker__TextField` | The date picker |
| `Spark-ProductTile`, `Spark-ProductTile__Featured` | A product tile, and a highlighted one |
| `Spark-ModernProduct__TileHero`, `Spark-ModernProduct__TileSheet`, `Spark-ModernProduct__Hero`, `Spark-ModernProduct__ImagePlaceholder` | The modern product's tile, details and placeholder image |
| `Spark-TabButtonGroup`, `Spark-TabButton` | The price chart's period tabs |

Form controls (inputs, checkboxes, radios, switches) have no `Spark-` class name of their own. Style them through their block's wrapper class, e.g. `.Spark-TextInput-Block input`.

### Blocks

Every block has a wrapper class named after the block:

`Spark-Account-Block`, `Spark-ActionBar-Block`, `Spark-Address-Block`, `Spark-App-Block`, `Spark-AttributeEditor-Block`, `Spark-AvailabilityCheck-Block`, `Spark-BinaryInput-Block`, `Spark-Cards-Block`, `Spark-Consents-Block`, `Spark-Contact-Block`, `Spark-ContractStartDate-Block`, `Spark-Date-Block`, `Spark-DigitalSignature-Block`, `Spark-EntityFinder-Block`, `Spark-HyperlinkButton-Block`, `Spark-Image-Block`, `Spark-InputCalculator-Block`, `Spark-LoginRegistration-Block`, `Spark-MeterReading-Block`, `Spark-MultipleChoice-Block`, `Spark-NumberInput-Block`, `Spark-PVRooftopNavigator-Block`, `Spark-Paragraph-Block`, `Spark-PaymentMethod-Block`, `Spark-PdfUserInputSummary-Block`, `Spark-PersonalInformation-Block`, `Spark-PreviousProvider-Block`, `Spark-ProductCategories-Block`, `Spark-ProductRecommendations-Block`, `Spark-Products-Block`, `Spark-ShoppingCart-Block`, `Spark-SingleChoice-Block`, `Spark-SuccessConfirmation-Block`, `Spark-TextInput-Block`, `Spark-Upload-Block`, `Spark-UserInputSummary-Block`.

### Step and Block Ids

To style one step or block of one journey, use its id. Ids differ per journey: find them with the browser's developer tools in the Design Builder's preview.

| Id | Part |
| --- | --- |
| `#Spark-Step---<id>` | A step |
| `#Spark-Step-Panel-<number>` | A step's content, by its position in the journey |
| `#Spark-Block---<id>` | A block |

The old design's `#Concorde-Step---…` and `#Concorde-Block---…` ids don't exist in the new design.

### Shared with the Old Design

These class names keep their `Concorde-` prefix in the new design:

- `Concorde-Dark`, on the `html` element in dark mode (see [Dark Mode](#dark-mode)).
- `Concorde-Custom-Block`, the wrapper of a custom block.

## Moving Rules from the Old Design

Most `Concorde-` class names have a `Spark-` counterpart with the same name, e.g. `Concorde-Paragraph-Block` becomes `Spark-Paragraph-Block`, and `Concorde-ActionBar__CTAButton` becomes `Spark-ActionBar__CTAButton`. These differ:

| Old design | New design |
| --- | --- |
| `Concorde-LinearProgress` | `Spark-JourneyStepper__ProgressBar` |
| `Concorde-ProductsRecommendations-Block` | `Spark-ProductRecommendations-Block` |
| `#Concorde-Step---<id>`, `#Concorde-Block---<id>` | `#Spark-Step---<id>`, `#Spark-Block---<id>` |
| `--concorde-` design tokens | `--spark-journey-` design tokens, see [Design Tokens](#design-tokens) |

**Check rules** in the Design Builder adds the `Spark-` selectors for you.

## Design Tokens

The new design reads its design as `--spark-journey-` tokens, which are set on the `.journey-spark` element around the journey. Set a token there to change it:

```css
.journey-spark {
  --spark-journey-primary: #0b5cad;
  --spark-journey-radius: 12px;
}
```

Each token reads its old design name first, so a `--concorde-` token set on `:root` still reaches the new design:

```css
/* Both designs */
:root {
  --concorde-primary-color: #0b5cad;
}
```

The old name only reaches the new design when it is set on `:root` or `html`: the journey token reads it on `.journey-spark`, so a `--concorde-` token set on a block or button doesn't reach it. On designs made in the new Design Builder, the design's own settings win over the old names. The old names are kept so existing stylesheets keep working; use the `--spark-journey-` names for new rules.

Setting `--spark-journey-primary` recolours everything that uses the primary colour: buttons, selected choices, checked boxes and the progress bar. To change a single shade of the new design's colour scale instead, set it on `.journey-spark` too, e.g. `--spark-9` for the solid primary fill. No `!important` is needed.

| Journey token | Old design name |
| --- | --- |
| `--spark-journey-primary` | `--concorde-primary-color` |
| `--spark-journey-on-primary` | `--concorde-button-default-text` |
| `--spark-journey-accent` | `--concorde-accent-color` |
| `--spark-journey-background` | `--concorde-default-background` |
| `--spark-journey-surface` | `--concorde-surface-background` |
| `--spark-journey-text` | `--concorde-primary-text` |
| `--spark-journey-text-secondary` | `--concorde-secondary-text` |
| `--spark-journey-divider` | `--concorde-divider-color` |
| `--spark-journey-outline` | `--concorde-outline` |
| `--spark-journey-error` | `--concorde-error-color` |
| `--spark-journey-warning` | `--concorde-warning-color` |
| `--spark-journey-success` | `--concorde-success-color` |
| `--spark-journey-success-text` | `--concorde-success-text` |
| `--spark-journey-signature-pen` | `--concorde-signature-pen-color` |
| `--spark-journey-radius` | `--concorde-border-radius` |
| `--spark-journey-font` | `--concorde-font-family` |
| `--spark-journey-secondary` | `--concorde-secondary-color` |
| `--spark-journey-primary-50` | `--concorde-primary-color-50` |
| `--spark-journey-topbar` | `--concorde-topbar-background` |
| `--spark-journey-input-label` | `--concorde-input-label-color` |
| `--spark-journey-primary-button` | `--concorde-primary-button-background-color` |
| `--spark-journey-primary-button-text` | `--concorde-primary-button-text-color` |
| `--spark-journey-primary-button-hover` | `--concorde-primary-button-hover-bg-color` |
| `--spark-journey-primary-button-hover-text` | `--concorde-primary-button-hover-text-color` |
| `--spark-journey-selected-choice` | `--concorde-toggle-button-selected-bg-color` |
| `--spark-journey-selected-choice-text` | `--concorde-toggle-button-selected-text-color` |
| `--spark-journey-card` | `--concorde-card-background-color` |
| `--spark-journey-card-border` | `--concorde-card-border-color` |
| `--spark-journey-summary` | `--concorde-summary-block-bg-color` |
| `--spark-journey-datepicker-day` | `--concorde-datepicker-day-color` |
| `--spark-journey-datepicker-day-name` | `--concorde-datepicker-day-name-color` |
| `--spark-journey-datepicker-selected` | `--concorde-datepicker-selected-bg-color` |
| `--spark-journey-datepicker-nav` | `--concorde-datepicker-header-navigation-icon-color` |
| `--spark-journey-datepicker-radius` | `--concorde-datepicker-border-radius` |
| `--spark-journey-text-xs` | `--concorde-text-xs` |
| `--spark-journey-text-sm` | `--concorde-text-sm` |
| `--spark-journey-text-base` | `--concorde-text-base` |
| `--spark-journey-text-lg` | `--concorde-text-lg` |
| `--spark-journey-text-xl` | `--concorde-text-xl` |
| `--spark-journey-text-2xl` | `--concorde-text-2xl` |
| `--spark-journey-text-3xl` | `--concorde-text-3xl` |
| `--spark-journey-spacing` | `--concorde-spacing` |
| `--spark-journey-custom-layout-max-width` | `--concorde-custom-layout-max-width` |
| `--spark-journey-content-gap` | `--concorde-content-gap` |
| `--spark-journey-two-columns-content-width` | `--concorde-two-columns-content-width` |
| `--spark-journey-two-columns-sidebar-width` | `--concorde-two-columns-sidebar-width` |
| `--spark-journey-disabled-opacity` | `--concorde-disabled-opacity` |
| `--spark-journey-topbar-height` | `--concorde-topbar-height` |
| `--spark-journey-logo-alignment` | `--concorde-topbar-logo-alignment` |
| `--spark-journey-logo-size` | `--concorde-logo-size` |

## Dark Mode

As in the old design, the `Concorde-Dark` class is on the `html` element while a journey shows in dark mode:

```css
/* Light mode only */
html:not(.Concorde-Dark) .Spark-Card {
  background-color: #f8f8f8;
}

/* Dark mode only */
.Concorde-Dark .Spark-Card {
  background-color: #1f2937;
}

/* A token in dark mode */
.Concorde-Dark .journey-spark {
  --spark-journey-primary: #7cb7ff;
}
```

Use the light and dark switch in the Design Builder's preview to check both.

## Examples

### Round the Next and Submit Buttons

```css
.Spark-ActionBar__CTAButton {
  border-radius: 999px;
}
```

### Larger Block Headings

```css
.Spark-BlockHeading__Title {
  font-size: 1.5rem;
}
```

### Card Background

```css
.journey-spark {
  --spark-journey-card: #f5f7fa;
}
```

### Maximum Width of the Journey Content

```css
.journey-spark {
  --spark-journey-custom-layout-max-width: 600px;
}
```

### Ratio Between the Content and Sidebar of a Two Column Layout

```css
.journey-spark {
  --spark-journey-two-columns-content-width: 50%;
  --spark-journey-two-columns-sidebar-width: 50%;
}
```

### One Block of One Journey

```css
#Spark-Block---987654321 .Spark-BlockHeading__Title {
  color: #0b5cad;
}
```

## Further Reading

- [Custom CSS](/docs/journeys/custom-css)
- [Design Builder](/docs/journeys/design-builder)
- [Concorde Design tokens](/docs/ui-design/concorde-design-tokens)
