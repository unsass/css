# @unsass/css

[![npm version](https://img.shields.io/npm/v/@unsass/css?style=flat-square)](https://www.npmjs.com/package/@unsass/css)
[![npm downloads](https://img.shields.io/npm/dm/@unsass/css?style=flat-square)](https://www.npmjs.com/package/@unsass/css)
[![License](https://img.shields.io/npm/l/@unsass/css?style=flat-square)](https://github.com/unsass/css/blob/main/LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-unsass.dev-blue?style=flat-square)](https://unsass.dev/css/getting-started)

[![@unsass/css](https://raw.githubusercontent.com/unsass/css/main/.github/banner.svg)](https://unsass.dev/css/getting-started)

A Sass toolkit for emitting CSS declarations and selectors consistently — with built-in support for defining
and consuming CSS custom properties.

## Installation

```shell
npm install @unsass/css
```

Requires Dart Sass `>= 1.95.0`.

## Usage

```scss
@use "@unsass/css";
@use "@unsass/css/custom-properties" as cp;

.foo {
    @include css.declaration(color, cp.create("brand", darkcyan));
}
```

```css
.foo {
    color: var(--brand, darkcyan);
}
```

## API

### Mixins

| Mixin | Description |
|---|---|
| [`declaration($property, $value, $important)`](https://unsass.dev/css/mixins#declaration-property-value-important) | Emits a declaration, with custom-property support. |
| [`selector($key, $separator, $suffix, $selector)`](https://unsass.dev/css/mixins#selector-key-separator-suffix-selector) | Prefixed or suffixed class selector. |

### Functions — `@unsass/css/custom-properties`

| Function | Description |
|---|---|
| [`cp.create($name, $fallback)`](https://unsass.dev/css/functions#cp-create-name-fallback) | Builds a custom-property reference. |
| [`cp.get-varname($custom-prop)`](https://unsass.dev/css/functions#cp-get-varname-custom-prop) | Name of a reference. |
| [`cp.get-fallback($custom-prop)`](https://unsass.dev/css/functions#cp-get-fallback-custom-prop) | Fallback of a reference. |
| [`cp.is-custom-prop($value)`](https://unsass.dev/css/functions#cp-is-custom-prop-value) | Whether a value is a reference. |
| [`cp.create-var($custom-prop)`](https://unsass.dev/css/functions#cp-create-var-custom-prop) | Resolves a reference into `var()`. |

## Documentation

Full reference, examples and best practices on **[unsass.dev](https://unsass.dev/css/getting-started)**.

## License

[MIT](https://github.com/unsass/css/blob/main/LICENSE.md)
