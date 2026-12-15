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
npx @epilot/concorde-to-spark         # rewrite the files under src/
```

It rewrites the components that map one to one:

| Concorde | Spark UI | What is rewritten |
| --- | --- | --- |
| `ThemeProvider` | `Theme` | `theme` becomes the journey's color, radius and font |
| `Button` | `Button` | `label`, `leftIcon` and `rightIcon` become children; `variant`, `isDisabled`, `fullWidth` |
| `Card` | `Card` | `variant` |
| `Checkbox`, `Switch` | `Checkbox`, `Switch` | `onChange`, `isDisabled`, `isRequired` |
| `Divider` | `Separator` | name |
| `Skeleton` | `Skeleton` | size props become `style` |
| `LinearProgress` | `Progress` | name |
| `CircularProgress` | `Spinner` | name |

It also adds two files to your project: `journey-theme`, a small helper that turns the journey's `theme` into Spark UI theme props, and `spark.css`, the stylesheet a block on Spark UI imports once.

#### 2. Finish what the report lists

Everything the codemod cannot decide is reported, never guessed:

```text title="Example report"
1 place to finish by hand:
  src/ProviderAutocomplete.tsx:2  Autocomplete: Built from parts instead of options and render props (@epilot/spark-ui/autocomplete, @epilot/spark-ui/combobox)
```

- A component whose Spark UI counterpart is built differently (`TextField`, `Autocomplete`, `Modal`, `Dropdown`, `DatePicker`, …) keeps its Concorde import. The report names the Spark UI module to use instead.
- A prop without a Spark UI equivalent stays where it is, so your type check fails on that line instead of the block changing silently.
- `ThemeProvider` stays as long as any Concorde component is left, because those components need it. Run the codemod again once they are gone.

Concorde and Spark UI can live in one block while you finish. The [Spark UI documentation](https://spark-ui.epilot.io/docs/ui) has the API of every component.

#### 3. Set up the build

The report ends with the remaining steps:

```bash title="Install Spark UI"
npm install motion@^13
npm install @epilot/spark-ui tailwindcss @tailwindcss/vite tw-animate-css
```

Install `motion` first: Concorde depends on an older version, and npm cannot resolve both in one step.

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

#### 4. Keep the stylesheet inside your block

:::caution
Spark UI's stylesheet is global: it resets default browser styles and sets its design tokens on the page. Loaded into the journey's own page, it would change how the journey looks.
:::

A block from an app that registers its custom element **without a shadow root** can be rendered by the journey in an iframe, where its styles stay inside the block. Before you publish, open a journey with your block in development mode and check that the block sits in an iframe. If it is rendered directly in the journey's page, do not ship the Spark UI stylesheet yet.

### What stays the same

- The block's properties and the way it reads and writes journey data
- Component arguments, component mapping and the API Proxy
- The single `bundle.js` your app uploads

### Related

- [Custom Journey Blocks](../components/custom-journey-block.md)
- [How to build a custom Journey block](./build-a-custom-jb.md)
- [Concorde design tokens](../../ui-design/concorde-design-tokens.md)
