---
title: "Prepare a Journey block for the new journey design"
hide_title: true
sidebar_position: 2
description: "What the new journey design built on Spark UI means for custom Journey blocks, what keeps working without changes, and how to move a block from Concorde to Spark UI with the concorde-to-spark codemod."
---

## Prepare a Journey block for the new journey design

:::info Coming soon
Journeys are getting a new design, built on [Spark UI](https://spark-ui.epilot.io/docs/ui), the component library behind epilot portals. It is switched on per journey. Journeys that are not switched keep the current design, built on Concorde.
:::

This guide is for developers of [Custom Journey Blocks](../components/custom-journey-block.md). It covers:

- what happens to an existing block in a journey on the new design
- how to move a block from Concorde to Spark UI, so it matches the blocks around it

### Your block keeps working

You do not have to change anything. In a journey on the new design, a custom block:

- receives the same properties as today (`value`, `setValue`, `theme`, `args`, `subscribe`, …)
- still gets the `--concorde-*` CSS variables for the journey's colors, border radius and font, so it follows the journey's design
- still renders the Concorde components it was built with

What differs is the look of the components themselves. A Concorde input or button inside your block keeps Concorde's shape and spacing, while the blocks around it use Spark UI. If your block is mostly your own markup, a map or a chart, you will hardly notice. If it is a form built from Concorde components, it will look slightly different from its neighbors.

### Move the block to Spark UI

Moving is optional. It makes the block look the same as the native blocks in a journey on the new design, and it keeps working in journeys on the current design.

:::caution Preview
The codemod and this guide are a preview. Test the migrated block in a journey before you publish a new version of your app.
:::

#### 1. Run the codemod

Commit your work, then run the codemod in the folder of your block:

```bash title="Preview and apply the changes"
npx @epilot/concorde-to-spark --dry   # show what would change
npx @epilot/concorde-to-spark         # rewrite the files under src/ and install what they need
```

It rewrites these components:

| Concorde | Spark UI | What is rewritten |
| --- | --- | --- |
| `ThemeProvider` | `Theme` | `theme` becomes the journey's color, radius and font |
| `Button` | `Button` | `label`, `leftIcon` and `rightIcon` become children; `variant`, `isDisabled`, `fullWidth` |
| `Input`, `Textarea` | `Field` around `Input` / `Textarea` | `label`, `helperText`, `isError`, `isDisabled` and `isRequired` become the parts and state of a `Field`; an `Input`'s adornments go into an `InputGroup` |
| `Autocomplete` | a generated component | Your code stays as it is. The codemod adds an Autocomplete built from Spark UI that takes Concorde's props for picking one option |
| `NumberInput` | a generated component | Your code stays as it is. The codemod adds a NumberInput built from Spark UI around `react-number-format` |
| `RadioGroup`, `Radio` | `RadioGroup`, `Radio` | A Radio's `label` becomes a `label` element around it; `onChange`, `isDisabled`, `isRequired` |
| `ToggleGroup`, `ToggleGroupItem`, `ToggleButton` | `ToggleGroup`, `Toggle` | `type` becomes `multiple`; a single choice still hands your code one value |
| `Typography` | the HTML element with Spark UI's text classes | `as="h2" variant="secondary"` becomes `<h2 className="text-2xl font-bold text-gray-light">` |
| `Tooltip` | `Tooltip`, `TooltipTrigger`, `TooltipContent` | The element inside becomes the trigger, `title` the content |
| `Modal`, `ModalHeader`, `ModalContent`, `ModalActions` | `Dialog` and its parts | `onClose` runs when the dialog closes; `showCloseButton` becomes a close button |
| `Popover`, `PopoverTrigger`, `PopoverContent`, `PopoverClose` | the same Spark UI parts | `asChild` becomes `render`; the arrow is removed |
| `List`, `ListItem`, `ListItemContent`, `ListItemAdornment` | `List` and its parts | A row with `onClick` becomes a button; adornments become the leading or trailing part of the row |
| `Menu`, `MenuItem`, `MenuItemContent`, `MenuItemAdornment` | `List` and its parts | Rendered as a list, without the arrow-key navigation of a listbox |
| `Card` | `Card` | `variant` |
| `Checkbox`, `Switch` | `Checkbox`, `Switch` | `onChange`, `isDisabled`, `isRequired` |
| `Divider` | `Separator` | name |
| `Skeleton` | `Skeleton` | size props become `style` |
| `LinearProgress` | `Progress` | name |
| `CircularProgress` | `Spinner` | name |

For example, an input with a label and an error message:

```tsx title="Before"
<Input label="Name" helperText={error} isError={Boolean(error)} isRequired />
```

```tsx title="After"
<Field>
  <FieldLabel required>Name</FieldLabel>
  <Input required />
  {Boolean(error) ? <FieldError>{error}</FieldError> : <FieldDescription>{error}</FieldDescription>}
</Field>
```

It also adds the files the rewritten code imports, next to your sources. They are yours to change:

- `journey-theme`: turns the journey's `theme` into Spark UI theme props
- `journey-autocomplete` and `journey-number-input`: the generated Autocomplete and NumberInput, if your block uses them
- `spark.css`: the stylesheet a block on Spark UI imports once

#### 2. Finish what the report lists

Everything the codemod cannot decide is reported, never guessed:

```text title="Example report"
2 places to finish by hand:
  src/Offer.tsx:3  DatePicker: InputDate with a Calendar popover (@epilot/spark-ui/input-date, @epilot/spark-ui/calendar)
  src/ProviderAutocomplete.tsx:137  Autocomplete: triggerProps: Not supported by the generated Autocomplete; remove it or extend journey-autocomplete
```

- A component whose Spark UI counterpart is built differently (`Dropdown`, `DatePicker`, `Accordion`, `Rating`, …) keeps its Concorde import. The report names the Spark UI module to use instead.
- A prop without a Spark UI equivalent stays where it is, so your type check fails on that line instead of the block changing silently. The same goes for a prop the generated Autocomplete does not take, such as `isMulti` or `freeSolo`.
- `ThemeProvider` stays as long as any Concorde component is left, because those components need it. Run the codemod again once they are gone.
- A rebuilt dialog needs a `DialogTitle`, and its close button is named "Close"; the report points at both.
- The generated Autocomplete names its icon buttons in English. Pass translated names with `clearLabel`, `openLabel` and `loadingLabel`.

Concorde and Spark UI can live in one block while you finish. The [Spark UI documentation](https://spark-ui.epilot.io/docs/ui) has the API of every component.

#### 3. Set up the build

The codemod installs the packages your block now needs (Spark UI, Tailwind and, for a NumberInput, `react-number-format`) with your package manager. Pass `--no-install` to do that yourself; the report then lists the commands.

Then add the Tailwind plugin to your Vite config and import the stylesheet once in your entry file:

```typescript title="vite.config.ts"
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), typescript(), tailwindcss(), cssInjectedByJsPlugin()],
  // …
})
```

```typescript title="src/main.tsx"
import './spark.css'
```

When no `@epilot/concorde-elements` import is left, remove the package with `npm uninstall @epilot/concorde-elements`.

Spark UI adds to the size of your bundle. Check it against the [bundle size limits](../components/custom-journey-block.md#performance-considerations) after the build.

#### 4. Know how the journey shows your block

Spark UI's stylesheet is global: it resets default browser styles and sets its design tokens on the page. So that it cannot change how the journey looks, the journey shows a block whose bundle contains Spark UI's stylesheet in a frame of its own. You do not have to set anything up for this, but three things follow from it:

- **Add the stylesheet when the bundle loads.** The setup above does: `vite-plugin-css-injected-by-js` adds it as soon as `bundle.js` runs. The journey looks for it at that moment.
- **Leave room for popups.** The frame is as tall as your block, so a popup that opens downward (a select, a date picker) has no room unless your block makes it. The generated Autocomplete keeps room for its options while they are open.
- **Build the block as an app.** The older Custom block, where the bundle URL is entered in the block settings, is not shown in a frame. Do not ship Spark UI's stylesheet in one.

### What stays the same

- The block's properties and the way it reads and writes journey data
- Component arguments, component mapping and the API Proxy
- The single `bundle.js` your app uploads

### Related

- [Custom Journey Blocks](../components/custom-journey-block.md)
- [How to build a custom Journey block](./build-a-custom-jb.md)
- [Concorde design tokens](../../ui-design/concorde-design-tokens.md)
