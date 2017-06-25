**DynTkInter GuiDesigner**
----------------------

![enter image description here](https://www2.pic-upload.de/img/33401123/guidesigner_begin.gif)

One Gui Builder more? What for?
-------------------------------

This GuiDesigner isn't a normal Gui Builder, but a very special one. It's an add on for your application. You may run your tkinter application with an additional Toplevel Window. And this Toplevel Window is the DynTkInter GuiDesigner. With it you may modify your tkinter GUI or add something and then you may save the modified GUI and export it. This DynTkInter GuiDesigner is always a great help und very useful.

Very useful not only for the beginner but very useful also for building a complex GUI in tkinter. It let you do nearly all, whats possible in tkinter. It offers all layouts like pack, grid, and place.

You may read a lot about tkinter at web sites like effbot.org. But sometimes something important is missing. And reading isn't the same as knowing. By using this GuiDesigner you find out live about the behaviour of tkinter and don't need much time until you know it.

**Prerequesites for using the GuiDesigner:** 

 - python3 – any version
 - tkinter
 - Pillows, if you want to use also png or jpg images

**How to launch the GuiDesigner**

For example somebody has written some program. This could be a beginners first tkinter program

![enter image description here](https://www2.pic-upload.de/img/33401164/pack0.gif)

    try:
        import tkinter as tk
    except ImportError:
        import Tkinter as tk

    class Application(tk.Tk):

        def __init__(self,**kwargs):
            tk.Tk.__init__(self,**kwargs)
            self.labelFrame = tk.LabelFrame(self,text='LabelFrame')
            self.labelFrame.pack()
            self.input = tk.Button(self.labelFrame,text='Input')
            self.input.pack()
            self.output = tk.Button(self.labelFrame,text='Output')
            self.output.pack()
            self.load = tk.Button(self.labelFrame,text='Load File')
            self.load.pack()

    if __name__ == '__main__':
        Application().mainloop()

But it may also be a more complex program. This doesn't matter.

Here could be the question, how to give the buttons the same width? Shall the width for each button be set, but what, if there will be later a button which is more broad.

So it could be a good idea to launch the GuiDesigner in addition to this program. First we use a tkinter extension, which the GuiDesigner needs.

Instead of importing tkinter

    '''
    try:
        import tkinter as tk
    except ImportError:
        import Tkinter as tk
    '''

    import DynTkInter as tk

we import DynTkInter. This will not make any difference to this program. But DynTkInter has an extented functionality. And one extended functionality is an additional parameter for mainloop. Such an additional paramater will load a DynTkInter script and such a script is the GuiDesigner:

    if __name__ == '__main__':
        Application().mainloop('guidesigner/Guidesigner.py')

This program now has to be located in the GuiDesigner directory, where also is DynTkInter.py. And then in addition to the Application there also this Toplevel window is visible:

![enter image description here](https://www2.pic-upload.de/img/33401226/pack1.gif)

It's the GuiDesigner and it shows, that there is an application with a widget, which name is 'labelframe'. 'labelframe' is also the default name for a LabelFrame, for which no name was given. The orange arrow means, that this is a container widget and that we may look in it, if we press this arrow. Let's do it:

![enter image description here](https://www2.pic-upload.de/img/33401242/pack2.gif)

Now we see that we are inside this widget 'labelframe', that it's really a LabelFrame, that it has a pack layout and that we also could use a place layout instead. Further we see, that there are three widgets with the name 'button'.
When we select them, we see that they are really buttons and that they have a pack layout. OK, this wasn't interesting, because the application window shows that they are buttons. The question is, which button is which? 

For this purpose we press 'Config ON' in the menu and then we see which text this button has:

![enter image description here](https://www2.pic-upload.de/img/33401267/pack3.gif)

Because we later want to export the GUI with the variable names as before we rename this buttons:

![enter image description here](https://www2.pic-upload.de/img/33401283/pack4.gif)

This looks better now:

![enter image description here](https://www2.pic-upload.de/img/33401292/pack5.gif)

The config isn't interesting any more with menu 'Config OFF' we close it and with 'Layout ON' we look at the layout:

![enter image description here](https://www2.pic-upload.de/img/33401304/pack6.gif)

Side 'top' and anchor 'center' seem to be clear, but what is fill? Lets press the question mark:

![enter image description here](https://www2.pic-upload.de/img/33401326/pack7.gif)

fill 'x' seems to be a good option for trying.

And indeed this was it:

![enter image description here](https://www2.pic-upload.de/img/33401335/pack8.gif)

With File Save we save it as a Gui script, which we later may load again.

And for the export we should choose 'tkinter (names)',

![enter image description here](https://www2.pic-upload.de/img/33401363/pack9.gif)

because this spares us to rename the buttons the next time again.

The exported code is better structured – for each container widget a class - and when exported as 'tkinter (names)' contains the names, and also the uncommented import für DynTkInter and the mainloop with the parameter for launching the GuiDesigner:

    # -*- coding: utf-8 -*-

    try:
        import tkinter as tk
    except ImportError:
        import Tkinter as tk

    #import DynTkInter as tk # for GuiDesigner


    # Application definition ============================

    class Application(tk.Tk):

        def __init__(self,**kwargs):
            tk.Tk.__init__(self,**kwargs)
            # widget definitions ===================================
            self.labelframe = Labelframe(self,name='#0_labelframe')
            self.labelframe.pack()

    class Labelframe(tk.LabelFrame):

        def __init__(self,master,**kwargs):
            tk.LabelFrame.__init__(self,master,**kwargs)
            self.config(text='LabelFrame')
            # widget definitions ===================================
            self.input = tk.Button(self,name='#1_input',text='Input')
            self.output = tk.Button(self,name='#2_output',text='Output')
            self.load = tk.Button(self,name='#3_load',text='Load File')
            self.input.pack(fill='x')
            self.output.pack(fill='x')
            self.load.pack(fill='x')

    if __name__ == '__main__':
        #Application().mainloop('guidesigner/Guidesigner.py') # for GuiDesigner
        Application().mainloop()

The code is a little bit different than before. Pack doesn't follow immediately after the widget definition, because the widget definition is in z-order and the pack is in pack order. 



