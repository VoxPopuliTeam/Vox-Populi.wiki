Almost all VP textures follow the standards below for compression and mipmaps, informed by forum threads and by how the base game handles each kind of texture. About half of VP's icon atlases now use DXT5. Follow these guidelines when you add or replace a texture.

@Nutty on [civfanatics](https://forums.civfanatics.com/threads/different-compressions-dds.517648/):
* Use DXT1 when there's no alpha.
* Use DXT3 when there is limited alpha with sharp transitions (e.g., unit textures)
* Use DXT5 when there are alpha gradients or transparency with rounded edges (e.g., UI elements)

## By kind of texture

| Kind | Format | Mipmaps |
|---|---|---|
| Large images: leader backgrounds, wonder and project splash screens, great works, event images | **DXT1** (they rarely need alpha) | **No** |
| Model textures: units, buildings, improvements, resources | **DXT1, DXT3 or DXT5**, following Nutty; if in doubt, DXT5 | **Yes** |
| Textures drawn on the map that grow and shrink with the zoom: strategic view icons, resource and yield icons on the map | **DXT5** | **Yes** |
| Icon atlases and static UI elements (action icons, font icons, notification icons) | **DXT5** or **A8R8G8B8** (see below) | **No**, unless the UI draws the image smaller than its file size |

Mipmaps are smaller copies of a texture (half size, quarter size, ...) stored in the same file. The game uses them when it draws a texture smaller than its real size, which happens to models and map icons when you zoom out. Without them, fine detail flickers, shimmers or turns into the wrong colour at a distance. A UI image drawn at its own size never uses them, so they only add a third to the file's memory there. All but one of the base game's unit, building, improvement, feature and strategic view textures have mipmaps.

### Icon atlases: DXT5 or A8R8G8B8
The base game uses mostly uncompressed 32-bit **A8R8G8B8** for icon atlases and UI elements, and VP historically did the same. Testing by Balparmak showed that **DXT5** saves memory and that the loss in quality is not significant for small textures; VP has since switched many atlases to DXT5.
* An uncompressed texture takes four times the memory of the same texture in DXT5. In DX9 the game keeps a copy of its textures in its own memory, which has to fit in 4 GB (32-bit): in a test, eight 2048x2048 textures took 130 to 190 MB of it as A8R8G8B8 and at most 40 MB as DXT5. In DX11 the textures only use video memory, so the format did not change the game's own memory use there, but DXT5 still needs a quarter of the video memory.
* At normal size a DXT5 icon is hard to tell apart from the original; the differences are along hard edges and only show when you zoom into a screenshot.
* Keep an uncompressed copy of every atlas you compress, and edit that copy, not the DXT5 file: compressing an already compressed file again adds new artifacts each time. VP keeps such copies of its large promotion atlases in the repository; they are not part of the mod.

## Sizes
* **DXT1/3/5 need a width and height that are multiples of 4.** DX9 shows other sizes anyway, but DX11 draws nothing at all, with no error message. If your texture isn't like that, add empty pixels or atlas slots: a single 45x45 icon is a problem when compressed, but you can resize the canvas (not the icon) to 48x48.
* This applies to the full-size image only: the smaller mipmap levels of, for example, a 360x136 atlas are not multiples of 4, and that is fine.
* Uncompressed textures can have any size.
* Powers of 2 (64, 128, 256, ...) are not required: 60, 200 and 252 pixel DXT5 textures, with and without mipmaps, display correctly in DX9 and DX11. For model and map textures with mipmaps they are still the best choice, because each mipmap level is then exactly half of the previous one, and the base game uses them for all such textures.

## Checking a texture
Most image editors with DDS support show the format (DXT1, DXT5, A8R8G8B8, ...) and the number of mipmap levels when they open or save a DDS file, for example GIMP, Paint.NET, or Microsoft's texdiag (`texdiag info file.dds`). Check both before you add a texture.

## Best practices
* Instead of adding new atlases for new icons, use the empty slots in the existing ones.
* Do not have empty spaces and/or oversized atlases, they add up.
* Keep an uncompressed copy of anything you compress (see above).
* If in doubt, use DXT5.

## Troubleshooting
* **A texture works in DX9 but is invisible in DX11:** its width or height is not a multiple of 4 (see Sizes). Resize the canvas and compress it again.
* **A model or map icon flickers, shimmers or looks noisy when zoomed out:** it has no mipmaps. Save it again with mipmaps.
* **An icon looks blocky, or its soft edges turn hard:** it was compressed more than once, or saved as DXT1 although it has soft alpha (DXT1 keeps only fully transparent and fully opaque pixels). Compress it again from the uncompressed copy, with the format from the table above.
