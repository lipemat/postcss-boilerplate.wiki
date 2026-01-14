## New Defaults For package.json Configuration

The following keys have new defaults and should be specified in the project's package.json before updating:
1. `css_folder` changed to `./css/dist/` instead of `css/`.
2. `file_name` has been changed to `mainCssFileName`.
2. `combinedJson` removed entirely. Using `false` no longer has any effect.
3. `shortCssClasses` changed to `true` instead of `false`.
4. `brotliFiles` changed to `true` instead of `false`.
5. `cssEnums` changed to `true` instead of `false`.

## Removed Default Export From `package-config` Helper

The package configuration may now only be retrieved by calling the `getPackageConfig` function exported by `helpers/package-config.ts`.

## Remove `combinedJson: false` Option

The `combinedJson` configuration option has been removed in favor of always `true`. If your package is using `combinedJson: false` you must update your handling of the CSS module .json file to use version 5.