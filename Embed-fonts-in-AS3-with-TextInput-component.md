Because this was such a headache, I’m documenting it here:

From the Libray panel flyout menu, choose “New Font...”:

![screenshot 2015-11-09 15 32 05](https://cloud.githubusercontent.com/assets/218624/11049987/23b565c0-86f7-11e5-80ad-dbe8f6e4d21a.png)

Self-explanatory settings:

![screenshot 2015-11-09 15 33 52](https://cloud.githubusercontent.com/assets/218624/11050008/51ea56a8-86f7-11e5-999c-0513555e0899.png)

![screenshot 2015-11-09 15 33 54](https://cloud.githubusercontent.com/assets/218624/11050009/51ebb8ae-86f7-11e5-8ed0-3034e9a0ad1f.png)

Here’s the code:

```as3
var format:TextFormat = new TextFormat();
var klass:Class = getDefinitionByName('DynaFont') as Class;
var chars:Font = new klass(); // Or, just `new DynaFont()`.

format.color = _color;
format.size = _size;
format.font = chars.fontName;
format.align = _align; // Default left alignment.
format.bold = _bold;

this.setStyle('embedFonts', true);
this.setStyle('textFormat', format); // Apply style changes.
```