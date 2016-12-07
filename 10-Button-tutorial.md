# Creating a simple button

![button demo](http://i65.tinypic.com/11cf3vk.png)

## 0 Import stuff

    from pygame_standard.window import Window
    from pygame_standard.content import Screen, Button

## 1 Create the window

    size = (150,120)
    window = Window(size)

## 2 Create the interface screen for the button

    interface_screen = Screen(screen_id="interface")

## 3 Create the Button
Here broken up in several lines for pedagogic purposes, but easily written as one-liner.

    button_pos = (50,50)
    button_text = "Button"
    button_id = "buttonID"
    button = Button(button_pos,button_text,button_id)

## 4 Put everything together

    interface_screen.add_component(button)
    window.add_screen(interface_screen)

# 5 Easy peasy lemonsqueezy

    window.run()


Would you like to learn how to summon a [slider](https://github.com/MatthiasEngh/pygame_standard/wiki/11-Slider-tutorial)? 👍 

Or perhaps you would now like to [do something cool](https://github.com/MatthiasEngh/pygame_standard/wiki/20-Matplotlib-tutorial) with a button? 🎱 

You can also get back to [square one](https://github.com/MatthiasEngh/pygame_standard/wiki/00-O-V-E-R-V-I-E-W)



