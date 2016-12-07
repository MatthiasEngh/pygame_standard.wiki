
# An example demonstrating a simple slider element

![slider demo](http://i65.tinypic.com/e8wmdu.png)

## 0 import stuff

    from pygame_standard.window import Window
    from pygame_standard.content import Screen, VerticalSlider


## 1 Create small window

    size = (100,200)
    window = Window(size)

## 2 Create an interface screen for the element

    interface_screen = Screen(screen_id="interface")

## 3 Create the element

    pos = (50,50)
    length = 100
    slider = VerticalSlider(pos,length,"test_slider")

## 4 Put everything together

    interface_screen.add_component(slider)
    window.add_screen(interface_screen)

## 5 Easy peasy lemonsqueezy

    window.run()


Get back to [square one](https://github.com/MatthiasEngh/pygame_standard/wiki/00-O-V-E-R-V-I-E-W)
