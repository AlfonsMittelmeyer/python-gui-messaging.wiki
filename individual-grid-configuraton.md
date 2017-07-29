**Individual Grid Configuraton**
--------------------------------

If we select the checkbutton 'inidiv.' then the grid cell view show additionals gui elements for changing the configuration of rows and columns individually.

![enter image description here](https://www2.pic-upload.de/img/33628968/img6.gif)

The color also has a meaning. This yellow color means, that this row or column has the general grid and may be changed via the minsize, pad, and weight entries of the general grid layout gui. We see, that the column with the sticky button is marked by a canvas with it's default color. This means, that there is an individual setting for this column. This is also the reason, why the selectcolor if the 'indiv.' checkbox isn't white. In Linux there would additionally be an orange margin for this checkbox to see. So this checkbox shows also, whether an individual setting exists.

A right mouse button click at this grey canvas shows the individual setting

![enter image description here](https://www2.pic-upload.de/img/33629084/img7.gif)

Instead of using such a Toplevel element, we may also change the size by turning the mouse wheel, when the mouse pointer is positioned over the canvas.

Here the height of row with the separater was changed by using the mouse wheel

![enter image description here](https://www2.pic-upload.de/img/33629118/img8.gif)

A right mouse click shows now a minsize of 20

![enter image description here](https://www2.pic-upload.de/img/33629144/img9.gif)

But let change it to 0

![enter image description here](https://www2.pic-upload.de/img/33629159/img10.gif)

This view doesn't really show the size 0, because the canvas has a small padding and a borderwidth for its relief.

Such small remainings of a canvas can also be seen for column 2 and column 6. Column 2 has a vertical separator. But column 6 seemingly is empty. Could there be a purpose? Let's change the size.

![enter image description here](https://www2.pic-upload.de/img/33629229/img11.gif)

Column 6 has a weight. This is also be shown by the form of the arrow.

And there is a purpose. This grid layout gui is in a labelframe without text. And this labelframe has a border. And the right border of the labelframe shall be in one line with the right borders of the other layout parts, e.g. place layout. So the right border shall expand.

![enter image description here](https://www2.pic-upload.de/img/33629263/img12.gif)

And this needs a weight.