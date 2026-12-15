# Crayon branch

This fork carries the Crayon (base16 runtime theme engine) integration for the
travel-router ROM.

- `normal` and `dayNight` drawables are generated with `@color/icon_color` (see
  `preparehelper/.../SvgConverter.java`).
- `icon_color` resolves through the Android system accent resources:
  light `@android:color/system_accent1_700`, night
  `@android:color/system_accent1_100`. Crayon's framework overlay overrides the
  `system_accent1_*` tones from the active base16 palette, so every icon follows
  the live system theme without rebuilding the pack.
- `Start.java` writes the `normal` drawables into the `normal` flavor's
  `drawable-anydpi` directory (the upstream path pointed at an unused `dark`
  directory), and `normal` uses minSdk 29 so resource-referencing vector
  drawables do not need build-time PNG generation.
