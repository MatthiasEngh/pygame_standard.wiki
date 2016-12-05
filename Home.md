Welcome to the pygame_standard wiki!

## Using the package for a scientific interface
---
### 0 Import stuff
    import pygame
    from pygame_standard.window import Window
    from pygame_standard.content import Screen, Button
    from pygame_standard.engines import MatplotlibEngine, ArrayField
    from pygame_standard.colors import GRAY, WHITE
    import numpy as np

### 1 Create a window

    size = (600,600)
    window = Window(size)


### 2 Add the plotting engine

Create a field containing plot data

    plot_data = np.random.random(100)
    data_field_id = "plot_data"
    data_field = ArrayField(data_field_id,plot_data)

Add a response to add function to the field

    plot_response_id = "plot"
    def data_field_response(*args,**kwargs):
    	return np.random.random(100)

Put everything together

    plotting_engine = MatplotlibEngine(screen_id="plot",plot_size=(400,400),data_field=data_field,plot_pos=(100,100))
    plotting_engine.add_response(plot_response_id,data_field_response,data_field_id)
    window.add_engine(plotting_engine)


### 3 Add a Button to activate the response



### 4 Run

    window.run()


---


