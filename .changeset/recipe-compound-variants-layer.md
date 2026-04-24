---
'@pandacss/generator': minor
'@pandacss/shared': minor
'@pandacss/core': minor
---

Move config recipe `compoundVariants` styles into the `@layer recipes` cascade and make the recipe sub-layer order explicit.

Previously, compound variant styles were emitted as atomic utilities in `@layer utilities`. This made it impossible to override individual properties from a compound variant using atomic styles passed through `cx()`, since atomic-vs-atomic ties were resolved by declaration order rather than user intent.

Each compound variant now produces a deterministic class name of the form `{recipe}--compound{separator}{index}` (or `{recipe}__{slot}--compound{separator}{index}` for slot recipes) and is emitted in the recipe layer. Atomic styles in the utilities layer reliably override compound-variant styles, matching the existing behavior of base and variant styles.

To make the recipe cascade explicit and robust against source-order changes, the contents of `@layer recipes` (and `@layer recipes.slots`) are now organized into three named sub-layers, declared in cascade order:

```css
@layer recipes {
  @layer _base, _variants, _compound;

  @layer _base { /* recipe.base styles */ }
  @layer _variants { /* recipe.variants styles */ }
  @layer _compound { /* recipe.compoundVariants styles */ }
}
```

Within `@layer recipes`, this guarantees `compoundVariants` > `variants` > `base`. Atomic utilities in `@layer utilities` continue to win against all of them via the existing top-level layer order.

Notes:

- `cva` (atomic recipes) is unchanged — its compound variants remain atomic by design.
- The generated runtime now joins compound variant class names instead of re-extracting their CSS, producing smaller runtime output for recipes with compound variants.
- Slot recipes preserve a stable compound index across all slots, so a single compound variant produces matching class suffixes on every slot it touches.
- The new `_base` / `_variants` / `_compound` sub-layer names are internal to `@layer recipes` and do not extend the user-configurable `cascadeLayers` config option.
