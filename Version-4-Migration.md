## Live Reload
Live reload will be loaded via https when `certificates` are provided via `package.json`.
URL for livereload must be updated to use `https` and the certificate's origin domain for projects with the `certificates` provided.

[More information here](https://github.com/lipemat/postcss-boilerplate#certificates).

If you are using [wordpress-libs](https://github.com/lipemat/wordpress-libs), the `live_reload` method now supports passing a domain for SSL.


## .revision Generation
The package no longer supports `regenerate_revision`. If you were using it, you must find an alternative.

## `theme_path` in package.json
The default `theme_path` has been changed from `../wp-content/themes/core/` to `./`. 
1. If you have not previously specified it, set it to `../wp-content/themes/core/`.
2. You may remove the declaration if currently set to `./`.