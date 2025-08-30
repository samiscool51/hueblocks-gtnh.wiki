# Items needed

- A folder of block textures.
- Blox2RGB. (plus it's requirements found in it's [README.MD](https://github.com/samiscool51/hueblocks-gtnh/blob/legacy/data/!!%20blox2rgb/README.md))
- HueBlocks-GTNH running locally (a web server isn't required, you can download the project as a zip and run it locally via the `index.html` file)

# Things to note:

- The BlockSet is just a folder containing the textures.
- The BlockSet directory must have all the textures within them, sub-directories are not supported. You must move textures from sub-directories (renaming if necessary, making sure it's understandable) into the BlockSet directory.
- Blox2RGB doesn't like fully transparent textures (Partially transparent textures are not affected). The texture **must** have something in it (Partially transparent or not), or Blox2RGB will stop with the error `ZeroDivisionError: division by zero`

# Lets get started:

1. Get your folder filled with textures, this'll be out new BlockSet, we'll call ours `blocks_example`.
2. Within `blocks_example` ensure all textures are within the root directory, move any textures from sub-directories into the parent `blocks_example` directory. (renaming if necessary)

How it should look:
```
../blocks_example
    ../example.png
    ../example2.png
    ../example3.png
```

How it shouldn't look:

```
../blocks_example
    ../example/
         ../example.png
    ../example2/
         ../example2.png
    ../example3.png
```

3. Copy `blox2rgb.py` to the directory containing your BlockSet directory
4. Run `blox2rgb.py` in a terminal. You'll be presented with this prompt:
```
[][][][][] blox2rgb v3 [][][][][]

funny
Welcome! Enter the blockset's directory name to convert and press Enter... 
```
4. type in the BlockSet directory name, for our example it'll be `blocks_example`, forwardslashs or backslashs aren't needed.
5. Hit Enter and wait for it to process.
6. After it's finished, you'll be left with a new file called `blocks_example.js`. This is a list of blocks and their average RGB values that the site can use.
7. Copy both `blocks_example.js` **AND** the `blocks_example` BlockSet folder to the site's `blockset` folder, i.e `directory_youve_saved_the_project/data/blocksets/`
8. In the root of the project, open `index.html` and go to the very bottom.
9. You'll see some lines like `<script src="./data/blocksets/blocks_vanilla.js"></script>`
10. Copy one and add it at the end of these lines, renaming it to the blockset js file. e.g `<script src="./data/blocksets/blocks_example.js"></script>`
11. Save the `index.html` file then open up `index.js`.
12. Within the file, find the `blockVis()` function (around line 230).
13. At the end of the function, copy the template, pasting it under the other ones, removing the comments `/*` and `*/`
14. Rename parts to fit your blocksetname. for our example:
```
if ($('#blocksPresetDD').val() == 'blocks_example') {
		stepVis.attr('src', item?.imageData ? item.imageData : './data/blocksets/' + blockset_example+ '/' + stepLeaders[stepCount]);
	}
```
15. Scroll down till you find the `/* default values for block types and data */` entry, it'll be somewhat after line 300.
16. At the end, copy the template and paste it, make sure you comment above it saying what it is. example:
```
//example
var blockset_example = 'blocks_example';
var blockData_example = eval('blocks_example');
```
17. At the function `presetImport()` arround line 330. scroll down and copy the template, pasting at at the end. The `text` value should be a friendly name. example:
```
if (blockset_example == 'blocks_example') {
		$('#blocksPresetDD').append(
			$(document.createElement('option')).prop({
				value: 'blocks_example',
				text: 'Example Blocks'
		}));
	$('#blocksPresetDD').val('blocks_example');
	blockData_example = eval( $('#blocksPresetDD').val() );
	}
```
18. Save `index.js` and open `index.html` in your browser.
19. Click on the dropdown next to `Palette:` and select your BlockSet. for our example, it'll be called `Example Blocks` since we called it that in the `text` value in `index.js`
20. Click on `GENERATE BLOCKS GRADIENT` and you'll get your custom BlockSet pallet/gradient.

I don't blame you if you fucked up, I probably got a few things wrong while typing (sorry), but pressing `F12` and opening your browser's dev console will show any errors if you made some.