# UnityTextureSplitter

Unity Package to split texture into grid cells

https://github.com/OCB7D2D/UnityTextureSplitter.git#upm@master

### Use specific version

You may also use a specific version by specifying a release:

https://github.com/OCB7D2D/UnityTextureSplitter.git#upm@0.6.5

See https://github.com/OCB7D2D/UnityTextureSplitter/branches

### Add as dependency to your unity project

If you want to add this exporter as a dependency to your project,
you can either do that by using the package manager, or you could
also just edit/create `Packages/manifest.json` with the following:

```json
{
  "dependencies": {
    "ch.ocbnet.texturechannelpacker": "https://github.com/OCB7D2D/UnityTextureSplitter.git#upm@master",
  }
}
```

## Changelog

### Unreleased

- Fix wrong pixels or an error if the texture or its parts aren't square
- Fix missing import settings for grids with more rows than columns
- Fix created normal maps being almost fully transparent

### Version 0.1.0

- Initial version