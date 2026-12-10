---
sidebar_position: 10
---

# Custom CSS for the New Journey Design

Journeys in the new design (Spark) read the same custom CSS as journeys in the old design (Concorde), but they use their own class names. This page lists the class names and design tokens the new design supports, and how to move rules written for the old design.

For how custom CSS works in general, what is not supported and more examples, see [Custom CSS](/docs/journeys/custom-css).

:::info
Custom CSS is available on the **Professional** pricing plan and above.
:::

## One Stylesheet for Both Designs

A design has one custom CSS stylesheet. Each rule reaches the journeys whose class names it uses:

- Rules with `Concorde-` class names style journeys in the old design.
- Rules with `Spark-` class names style journeys in the new design.
- Rules without either prefix, e.g. on `h1`, style both.

To style a part in both designs, list both selectors in one rule:

```css
.Concorde-ActionBar__CTAButton,
.Spark-ActionBar-Block .Spark-Button__Primary {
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
| `Spark-StepHeader` | The step's heading |
| `Spark-StepHeader__RequiredLabel` | The required fields note under the step heading |
| `Spark-Topbar` | The top bar with the logo |
| `Spark-JourneyStepper` | The step indicator |
| `Spark-JourneyStepper__ProgressBar` | The progress bar |
| `Spark-Group-Layout` | A group of blocks |
| `Spark-DarkModeToggle` | The dark mode switch in the top bar |
| `Spark-UserAvatarMenu`, `Spark-UserAvatarMenu__Menu` | The signed-in user's menu |
| `Spark-UserSessionIcon` | The signed-in user's icon |
| `Spark-Launcher`, `Spark-Launcher__Container`, `Spark-Launcher__OuterWrapper` | A journey launcher |
| `Spark-ModernLauncher`, `Spark-ModernLauncher__Picker` | The modern journey launcher |

### Components

| Class name | Part |
| --- | --- |
| `Spark-BlockHeading`, `Spark-BlockHeading__Title`, `Spark-BlockHeading__Subtitle` | A block's heading |
| `Spark-BlockContent`, `Spark-BlockContent--card` | A block's content, and content shown in a card |
| `Spark-Button`, `Spark-Button__Primary`, `Spark-Button__Outlined`, `Spark-Button__Ghost` | Buttons |
| `Spark-Card` | Cards |
| `Spark-Icon` | Icons |
| `Spark-DatePicker`, `Spark-DatePicker__Calendar`, `Spark-DatePicker__Day`, `Spark-DatePicker__TextField` | The date picker |

### Blocks

Every block has a wrapper class named after the block:

`Spark-Account-Block`, `Spark-ActionBar-Block`, `Spark-Address-Block`, `Spark-App-Block`, `Spark-AttributeEditor-Block`, `Spark-AvailabilityCheck-Block`, `Spark-BinaryInput-Block`, `Spark-Cards-Block`, `Spark-Consents-Block`, `Spark-Contact-Block`, `Spark-ContractStartDate-Block`, `Spark-Date-Block`, `Spark-DigitalSignature-Block`, `Spark-EntityFinder-Block`, `Spark-HyperlinkButton-Block`, `Spark-Image-Block`, `Spark-InputCalculator-Block`, `Spark-LoginRegistration-Block`, `Spark-MeterReading-Block`, `Spark-MultipleChoice-Block`, `Spark-NumberInput-Block`, `Spark-PVRooftopNavigator-Block`, `Spark-Paragraph-Block`, `Spark-PaymentMethod-Block`, `Spark-PdfUserInputSummary-Block`, `Spark-PersonalInformation-Block`, `Spark-PreviousProvider-Block`, `Spark-ProductCategories-Block`, `Spark-ProductRecommendations-Block`, `Spark-Products-Block`, `Spark-ShoppingCart-Block`, `Spark-SingleChoice-Block`, `Spark-SuccessConfirmation-Block`, `Spark-TextInput-Block`, `Spark-Upload-Block`, `Spark-UserInputSummary-Block`.

### Shared with the Old Design

These class names keep their `Concorde-` prefix in the new design: `Concorde-Custom-Block`, `Concorde-Dark`, `Concorde-DottedLine`, `Concorde-Layout-Container`, `Concorde-Layout-Content`, `Concorde-Layout-Footer`.

## Moving Rules from the Old Design

Most `Concorde-` class names have a `Spark-` counterpart with the same name, e.g. `Concorde-Paragraph-Block` becomes `Spark-Paragraph-Block`. These differ:

| Old design | New design |
| --- | --- |
| `Concorde-ActionBar__CTAButton` | `Spark-ActionBar-Block Spark-Button__Primary` |
| `Concorde-ActionBar__BackButton` | `Spark-ActionBar-Block Spark-Button__Outlined` |
| `Concorde-LinearProgress` | `Spark-JourneyStepper__ProgressBar` |
| `Concorde-ProductsRecommendations-Block` | `Spark-ProductRecommendations-Block` |

The two action bar buttons are two elements in the new design, the bar and the button, so write them as a descendant selector:

```css
.Spark-ActionBar-Block .Spark-Button__Primary {
  border-radius: 999px;
}
```

**Check rules** in the Design Builder adds these selectors for you.

## Design Tokens

The new design reads these `--concorde-` design tokens. Other `--concorde-` tokens only style the old design, and the editor marks them.

`--concorde-accent-color`, `--concorde-border-radius`, `--concorde-content-padding`, `--concorde-custom-layout-max-width`, `--concorde-datepicker-day-color`, `--concorde-datepicker-day-name-color`, `--concorde-datepicker-header-navigation-icon-color`, `--concorde-datepicker-selected-bg-color`, `--concorde-default-background`, `--concorde-divider-color`, `--concorde-error-color`, `--concorde-font-family`, `--concorde-input-label-color`, `--concorde-layout-max-width`, `--concorde-logo-size`, `--concorde-outline`, `--concorde-primary-button-background-color`, `--concorde-primary-button-hover-bg-color`, `--concorde-primary-button-hover-text-color`, `--concorde-primary-button-text-color`, `--concorde-primary-color-50`, `--concorde-primary-text`, `--concorde-secondary-text`, `--concorde-signature-pen-color`, `--concorde-spacing`, `--concorde-success-color`, `--concorde-success-text`, `--concorde-summary-block-bg-color`, `--concorde-surface-background`, `--concorde-text-xs`, `--concorde-text-sm`, `--concorde-text-base`, `--concorde-text-lg`, `--concorde-text-xl`, `--concorde-text-2xl`, `--concorde-topbar-background`, `--concorde-topbar-height`, `--concorde-topbar-logo-alignment`, `--concorde-warning-color`.

Their `-dark` variants apply in dark mode, e.g. `--concorde-default-background-dark`.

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
```

Use the light and dark switch in the Design Builder's preview to check both.

## Examples

### Round the Next and Submit Buttons

```css
.Spark-ActionBar-Block .Spark-Button__Primary {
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
.Spark-Card {
  background-color: var(--concorde-surface-background);
}
```

## Further Reading

- [Custom CSS](/docs/journeys/custom-css)
- [Design Builder](/docs/journeys/design-builder)
- [Concorde Design tokens](/docs/ui-design/concorde-design-tokens)
