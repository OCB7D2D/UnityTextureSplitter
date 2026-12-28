# Split a texture

Create an asset via **Assets > Create > Texture Splitter**. Its name and folder are used
for the created files, so name it like the textures you want to get.

## Input

Select the texture to split. It must be readable, and should be uncompressed, as it
otherwise gets compressed twice. The Inspector shows buttons to fix both:

![Inspector with buttons to fix the import settings](../.images/import-fixes.png)

The texture is split in the size it has in Unity. If the file is larger than its **Max
Size**, increase that in the import settings first.

## Splits

**Splits Width** is the number of columns, and **Splits Height** the number of rows. Both
can be from 1 to 8. A sheet of 1024x1024 pixels with 2 columns and 2 rows gives four
textures of 512x512 pixels.

If the size can't be divided evenly, the remaining pixels at the right and the top are
left out.

## Offset

The offsets move the grid by up to 1024 pixels. A positive **Offset Width** moves it to
the right, a positive **Offset Height** moves it up. Parts that reach over the border
continue on the opposite side of the texture.

Use them for sheets that don't start at the corner. With 1 column and 1 row, you can also
move a texture that repeats, for example to look at its seams.

## Created files

**Create split textures** writes a PNG file for each part. The two numbers after the name
of the asset are the column and the row. Both start at 0, and row 0 is at the bottom:

![A texture with four parts, and the four created files](../.images/split-result.png)

Click the button again after changing the options or the texture. This overwrites the
files without asking, and can't be undone. If you select fewer splits than before, delete
the files that are no longer needed.

## Import settings

The new textures get these import settings from the source texture: type, sRGB, alpha
source and transparency, wrap mode, filter mode and aniso level. Set others, like the
compression and **Max Size**, yourself.

Normal maps are supported if the type of the source texture is **Normal map**. The
created files are normal maps in the usual blue format.
