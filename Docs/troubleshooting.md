# Troubleshooting

| Problem | Solution |
| --- | --- |
| Nothing is created, and the console shows an error that the texture is not readable | Click **Fix: Mark readable**. |
| The parts are black or mixed up, or the console shows an `IndexOutOfRangeException` | Update the package. Version 0.1.1 and older only support square textures with square parts. |
| The parts are smaller than expected | Increase **Max Size** in the import settings of the source texture. |
| The parts have visible blocks | Click **Fix: Mark uncompressed**, and create them again. |
| The parts are cut in the wrong place | Check the splits and offsets. The size of the sheet should be a multiple of the splits. |
| The parts are in the wrong order | The first number is the column and the second one the row, counted from the bottom. |
