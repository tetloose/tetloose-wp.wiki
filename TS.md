Entry `src/app.ts`.

This will load in components either as preload or via the intersection observer.

# Observer

`src/utilities/observer.utilities`

This will observe the document, if a component hits the intersection it will load it. If a component has a data attribute of `data-preload="true"` it will be auto loaded before it's visible. This is useful for components like headers and footers.

## Components

Components are stored in `src/components`.

### PHP Component

- components-{component-name}.php
- {component-name}-component.php

These components can accept a few attributes:

- `data-module="ComponentName"` (optional)
- `data-preload="true"` (optional)
- `data-animation="animation-name"` (optional)
- `data-duration="animation-name"` (optional)
- `data-styles="scss-module-class-name"` (optional)
- `class="class-names"` (optional)

To add custom loading animations see: `src/scss/utils/load.scss`.

### TS Component

`{component-name}.component.ts`

This is a Class with the same name as data-module, e.g. `ComponentName`

```
import styles from './component-name.module.scss'
import { ComponentClass } from '@utilities'

export class ComponentName extends ComponentClass {
    constructor(module: HTMLElement) {
        super(module)

        this.css(module, styles)
        this.setState()
    }

    setState(): void {
        this.state = {
            position: 0
        }

        this.addEventListeners()
    }

    addEventListeners(): void {
        console.log('event listeners defined here')
    }
}

export default (module: HTMLElement) => new ComponentName(module)
```

See `src/utilities/component-class.utilities.ts` for the extended Class.

We need to now tell Webpack that we want to create a dynamic module for this component.

add a new key value to `src/config/modules.config.ts` object.

```
export const modules = {
    ComponentName: () => import(/* webpackChunkName: "component-name" */ '@components/component-name/component-name.component')
}
```

### SCSS Module (optional)

`{component-name}.module.scss`

Import this file into `component-name.component.ts`: `import styles from './component-name.module.scss'`

Reference the styles in the Constructor:

```
    constructor(module: HTMLElement) {
        this.css(module, styles)
    }
```

Reference the style names in your markup `data-styles="class-name"`, add **.class-name {background-color: hotpink}** to `./component-name.module.scss`.

The **css** function will loop though and apply the css module class name to any element with this data-attribute.

Webpack will auto generate a TypeScript Definition file for each class name added. `component-name.module.scss.d.ts`.

To use application variables, mixins, colors, fonts and typography you must include `@import 'path-to/settings';` within `component-name.module.scss`.

See [SCSS-MODULES >>](scss-modules).

### SCSS (optional)

`{component-name}.styles.scss`

For none css modules just include a style sheet in your ts file, it will load these styles. The naming convention needs to be `{component-name}.styles.scss`, this will tell Webpack to treat this file differently from a CSS Module.

To use application variables, mixins, colors, fonts and typography you must include `@import 'path-to/settings';` within `component-name.styles.scss`.

See [SCSS >>](scss).

### Tests

`{component-name}.test.ts`

Jest is set up for testing, the naming convention is `{component-name}.test.ts`. See [Vitest Docs >>](https://vitest.dev/guide/).

See [TESTING >>](testing).

# Navigation

[UTILITIES >>](utilities)
