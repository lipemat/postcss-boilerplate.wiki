# Migrate From Version 2 to Version 3

Version 6 was designed to support Yarn PNP using `loose` mode as well as node 14. 

## Configuration Updates

#### package.json

The `css_folder` value no longer defaults to `""` and instead defaults to `"css/". If you previously did not have a value set for this key, you will need to add one.

```JSON
{
  "css_folder": ""
}
```
If you previously had this value set to `"css/"` you may optionally remove it.