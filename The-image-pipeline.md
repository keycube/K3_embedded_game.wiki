#### The bitmap problem

At the moment of developing this game, we used a external screen wired (Adafruit Sharp) as a display. This screen has a resolution of 400x280, but is not guaranteed to be the final screen used on the keycube, which means its resolutions may (and will) change in the future.

Since our game is main image based (we mainly draw images on the screen), and those cannot be resize during the game, we had to find a way to adapt the game to any resolution. 

Images used in the game are pixel perfect, which means each pixel on the image is drawn with exactly on physical pixel. This is the best way to achieve crisp looking visuals. If we used images 1.5x too big for our screen, and resized them during the game (which is not possible as far as we know), visual artefact would appear on the images, since there is no way to use antialiasing on a 1bit color display. 

The solution found was to create images for each screen resolution. However, these images must be hand drawn to fit our game, so there is no way for us to redraw the whole bundle of image each time the screen resolution changes. 

#### The vector image

Rather than drawing directly bitmap from our game, we would use a vector image as a template, which will be then export to the desired resolution of the screen. This means we only have to edit the vector image in order to modify the appearance of the game. We will use *.svg* file for this.

## How to use the SVG pipeline

### 1. Edit the SVG file

First you need a program which can edit .svg files. [Inkscape](https://inkscape.org/) is a good choice as it is a FOSS, and as powerful as other tools. If you want to learn more about using Inkscape, here's a great [youtube channel](https://www.youtube.com/@LogosByNick) for that.

When you edit the svg file, you need to configure what will be exported and how. For this, open the `Layer and Object` tab.

![Pasted image 20250612085611](https://github.com/user-attachments/assets/2b0e1fdd-c75c-4b9a-ac79-3ed21a535bb9)

In this menu, you can see the hierarchy of every shape present in the svg file. 
One key feature of the svg format is to group different shapes. For this you can use the keyboard shortcuts `ctrl + G` to group selected shapes, or `ctrl + shift + G` to ungroup them. Doing so will simulate that each in the group will act as on big shape. In the hierarchy, it appears as a folder containing all the shapes in the group. You can group a group as many times as you like, and it behaves exactly like any folder system on a computer.

The group feature is used to tell what shapes we want to export as images. Indeed, any group directly placed on the root of the hierarchy will be exported, if its name is prefixed by a underscore `_`. Note that each group will produce a different image, containing only what is inside this group. Subgroups are not considered for exportation, they behave just like content of their parent group. In addition, the group need not to be hidden in inkscape, otherwise it will render a fully transparent image. Note that it does not affect the layers : its content will be rendered whether it is hidden or not.

### 2. Required python packages for the pipeline

Here's are the dependencies used in the python script :
```
pip install cairosvg pillow lxml
```

Note that *cairosvg* needs a access to a library to work. If you are on windows, this can be quite troublesome to make it work. After some unsuccessful research, we decided to use a linux VM to make it work more easily. In either case, you need to add the library location in your path environnement variable.

### 3. The export script

Each exported group (prefixed with a `_`) will receive these operations : 
- Saved as a intermediate SVG file in the folder *split_svg*
- Rasterization according to the reference resolution in the python script. Note that each rendered shape is relative to the SVG canvas' size (the page background). 
- Rendered in grayscale
- Quantized to black and white with dithering to simulate intermediate colors.
- Transparent area colored to pure red.
- Cropped to the minimum size.
- Saved as .bmp in the *export* folder

### 4. The position file

In addition, a *positions.txt* file will be generated, containing positions the top left corner of each group on the canvas before it was cropped.
#### Layers

If a group is placed inside a layer inside the SVG file, the output file will be placed in a subfolder named according to that layer. In addition, each layer logs a header inside the *positions.txt* file, followed by the position of each sprite placed in this generated subfolder.

Exemple : 

![Pasted image 20250625231628](https://github.com/user-attachments/assets/275ea7cb-3d54-45b4-8a91-6370e487ad17)

The above SVG hierarchy will result with these entries inside the **position.txt** file :

```
=background
bg 0 0
=game
pause_button 100 100
warning 150 50
```

#### Advanced prefixes

Each group can receive an additional prefix to configure what is logged inside this file.

| prefix | name                |
| ------ | ------------------- |
| `_`    | Classic sprite mode |
| `_$`   | Tile mode           |
| `_!`   | Stamp mode          |
| `_?`   | Text position mode  |

##### Classic sprite

The minimum prefix for a group to be exported. Will render a cropped sprite and its position will be logged. 

##### Tile mode

Used for similar sprites with light variations. Similar to classic sprite, expect each of them need to be named with a number inside the SVG, in order to be easily retrieved and ordered inside the circuit python program.

Headers containing tiles will be names as such : 

```
$name_of_the_layer
0 100 100
1 170 100
2 170 170
...
```

##### Stamp mode

Used when you want to use the same sprite at different positions. The sprite is rendered only once, even though **it needs to be duplicated inside the SVG**, in order to get the different positions. The svg groups may contains different shapes, only the first encountered will be rendered.

Headers containing stamps will be names as such : 

```
!name_of_the_layer
0 100 100
1 170 100
2 170 170
...
```
##### Text position mode

Used when you want to mark a position without rendering any sprite. Mainly designed for dynamic text drawn at runtime, but can be used to mark any position. If you need to pass additional argument, such as the text size, place it inside the group name.

Headers containing text positions will be names as such (not affected by layer): 
```
?pos_only
Stext_a 100 100
Mtext_b 170 100
Ltext_c 170 170
...
```