

## Using the package for a scientific interface
---
![sample image](http://i65.tinypic.com/x1yqv5.png)
---
### 0 Import stuff

You'll see why:

    import pygame
    from pygame_standard.window import Window
    from pygame_standard.content import Screen, Button
    from pygame_standard.engines import MatplotlibEngine, ArrayField
    from pygame_standard.colors import GRAY, WHITE
    import numpy as np

### 1 Create a window

Self explanatory:

    size = (600,600)
    window = Window(size)


### 2 Add the plotting engine

Create a field containing plot data:

    plot_data = np.random.random(100)
    data_field_id = "plot_data"
    data_field = ArrayField(data_field_id,plot_data)

Add a response to add function to the field:

    plot_response_id = "plot"
    def data_field_response(*args,**kwargs):
    	return np.random.random(100)

Put everything together:

    plotting_engine = MatplotlibEngine(screen_id="plot",plot_size=(400,400),data_field=data_field,plot_pos=(100,100))
    plotting_engine.add_response(plot_response_id,data_field_response,data_field_id)
    window.add_engine(plotting_engine)


### 3 Add an interface with a Button to activate the response

Create the interface:

    interface_screen = Screen(screen_id="interface")

Create the Button:

    cb_pos =(50,50)
    cb_text = "Calculate"
    cb = Button(cb_pos,cb_text,plot_response_id)

Put everything together:

    interface_screen.add_component(cb)
    window.add_screen(interface_screen)


### 4 Run

Easy peasy lemonsqueezy:

    window.run()


Get back to [square one](https://github.com/MatthiasEngh/pygame_standard/wiki)


