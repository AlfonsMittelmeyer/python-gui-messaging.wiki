**Grid again**
------------------------------------------------------------------------

If a widget had a already a grid layout, but when then an unlayout - *grid_remove()* - was done:

![enter image description here](https://www2.pic-upload.de/img/33627265/again1.gif)

then the widget isn't visible any more

![enter image description here](https://www2.pic-upload.de/img/33623862/img17.gif)

Pressing the button 'grid'

![enter image description here](https://www2.pic-upload.de/img/33627303/again2.gif)

makes the widget visible at it's former grid position with all it's grid parameters as before. 

![enter image description here](https://www2.pic-upload.de/img/33627335/again3.gif)


A typical case for grid_remove() and grid() are alternate gui parts of different size. If it's the same size, also lift() and positioning in trhe same grid cell may be used.

![enter image description here](https://www2.pic-upload.de/img/33627440/again4.gif)

Here a minsize is only defined for the column width. The row height is configured with 0. So labelframe1 or 2 may vanish without something remaining visible.

Here the layout was removed from labelFrame2 combined with grid() for labelFrame1

![enter image description here](https://www2.pic-upload.de/img/33624118/img21.gif)

And here from labelFrame1 combined with grid() for labelFrame2

![enter image description here](https://www2.pic-upload.de/img/33624125/img22.gif)
