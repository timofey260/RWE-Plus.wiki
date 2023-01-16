# UI's

RWE+ by default have 3 different UI(classic, official and classic_noicons)

All ui's are stored in `files/ui` folder


***


# Changing existing UI

To change current ui, you need to open `files/graphics.json` file and replace the `uifile` property

![image](https://user-images.githubusercontent.com/69044246/212680052-3b681e25-6413-4822-baed-2414bc73b46b.png)

Once, you've changed it, you can save file(ctrl + s) and relaunch RWE+

If you do this right, then ui will be changed

![official ui](https://cdn.discordapp.com/attachments/788349108678688792/1064520605745037403/image.png)

# Making new UI

To make a new ui, you need to start with template, copy any of UI and change it's name

Change current ui to your new ui as I showed before

then you can open it in text editor(I'm using sublime text)

## Global

Global is json section with all major ui settings(such as font, button roundness, window size and others)

info about params:
- `color` - Primary editor color, by default is #828282
- `color2` Secondary editor color, by default is #606060
- `width` - Window width, by default is 1280
- `height` - Window height, by default is 720
- `fullscreen` - Fullscreen, by default is false
- `fontsize` - Default font size, by default is 30
- `colormul` - Button fade decrement, decrease color of hovered button, by default is 10

Example: button with color = [240, 240, 240] and colormul = 10 on hover will be [240 - 10, 240 - 10, 240 - 10] = [230, 230, 230]

color can't be negative

- `size` - Default cell size, by default is 30
- `font` - Default font, by default is defaultfont.ttf
- `titlefont` - Default title font, works for lables, which text is "RWE+", by default is Rodondo.otf
- `roundbuttons` - Roundness of button edges, by default is  10
- `doublerect` - Second rectangle(shadow) button, stays behind buttons, by default is true
- `doublerectoffsetx` Second rectangle x offset from button, by default is 4
- `doublerectoffsety` Second rectangle y offset from button, by default is 4
- `primarylayeralpha` - Geometry editor main layer alpha, by default is 255
- `secondarylayeralpha` - Geometry editor non main layer alpha, by default is 50

### Colors

RWE+ have list of colors, which is RGB value

list of colors:

- `cursor` - Cursor color: [255, 0, 0],
- `cursor2` - Mirror cursor + grid custom color: [50, 0, 255],
- `mirror` - Mirror color: [100, 0, 0],

- `bftiles` - Buffer tiles zone color: [255, 255, 255],
- `border` - Border color: [0, 0, 0],
- `canplace` - Can place tile color: [0, 255, 0],
- `cannotplace` - cannot place tile color: [255, 0, 0],
- `select` - Select cursor color: [255, 0, 0],

- `layer1` - Tile first layer color: [255, 0, 0],
- `layer2` - Tile second layer color: [0, 0, 255],
- 
- `mixcol_empty` - Effect empty color: [119, 7, 171, 200],
- `mixcol_fill` - Effect filled color: [22, 166, 0, 200],
- 
- `camera_border` - Camera border color: [50, 50, 50],
- `camera_held` - Held camera color: [255, 10, 5],
- `camera_notheld` - Non-held camera color: [50, 250, 40],
- 
- `slidebar` - Rlidebar color: [150, 0, 0],
- `rope` - Rope segment color: [255, 0, 0],
- 
- `grid` - Grid color: [160, 0, 0]

that's all for now) wait for updates