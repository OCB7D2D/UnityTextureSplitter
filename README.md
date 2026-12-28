# UnityTextureSplitter

Unity package to split a texture into a grid of smaller textures. Use it for texture
sheets, or to cut a large texture into tiles.

## Installation

Add this Git URL using the Unity Package Manager:

https://github.com/OCB7D2D/UnityTextureSplitter.git#upm@master

### Use a specific version

Use a release branch to install a specific version, for example:

https://github.com/OCB7D2D/UnityTextureSplitter.git#upm@0.1.2

See the [available branches](https://github.com/OCB7D2D/UnityTextureSplitter/branches).

### Add as a dependency to your Unity project

Add the Git URL using the Unity Package Manager, or add it to
`Packages/manifest.json`:

```json
{
  "dependencies": {
    "ch.ocbnet.texturesplitter": "https://github.com/OCB7D2D/UnityTextureSplitter.git#upm@master"
  }
}
```

## Quick start

1. Create an asset via **Assets > Create > Texture Splitter**.
2. Select the texture to split as **Input**.
3. Click the buttons that start with **Fix**, if there are any.
4. Select the number of columns (**Splits Width**) and rows (**Splits Height**).
5. Click **Create split textures**.

![Inspector of a texture splitter](.images/texture-splitter.png)

The new textures are stored next to the asset:

![A texture with four parts, and the four created files](.images/split-result.png)

## Documentation

- [Split a texture](Docs/split-a-texture.md): all options, file names and import
  settings
- [Troubleshooting](Docs/troubleshooting.md): common problems

## Changelog

### Version 0.1.2

- Fix wrong pixels or an error if the texture or its parts aren't square
- Fix missing import settings for grids with more rows than columns
- Fix created normal maps being almost fully transparent

### Version 0.1.1

- Switch package version for master to 9999.0.0

### Version 0.1.0

- Initial version
