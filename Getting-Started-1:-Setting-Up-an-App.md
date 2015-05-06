# Setting Up Your Application

This tutorial will teach you the basics of setting up a KivEnt game app. By the end you will render one stationary sprite to the screen. The content of this tutorial will cover the directories: 

* examples/0_empty_kivy_app
* examples/1_empty_kivent_app
* examples/2_basic_app

Prerequisites: You will need to have compiled kivent_core, in addition to having kivy and all its requirements installed.

## An Empty Application
Let's start with an empty kivy application, plus we will import kivent:
main.py
```python
import kivy
import kivent
from kivy.app import App
from kivy.uix.widget import Widget


class TestGame(Widget):
    pass


class YourAppNameApp(App):
    def build(self):
        pass


if __name__ == '__main__':
    YourAppNameApp().run()
```

and then your corresponding yourappname.kv:
```kv
#:kivy 1.9.0

TestGame:

<TestGame>:
```

## Adding the GameWorld

We will introduce 2 widgets, a GameWorld which will manage your game data, and a GameScreenManager which will allow us to sync our Kivy UI to the state of the GameWorld. Screens added to the GameScreenManager will work with GameWorld's state management. 

```kv
<TestGame>:
    gameworld: gameworld
    GameWorld:
        id: gameworld
        gamescreenmanager: gamescreenmanager
        size_of_gameworld: 100*1024
        size_of_entity_block: 128
        system_count: 8 
        zones: {'general': 10000}
    GameScreenManager:
        id: gamescreenmanager
        size: root.size
        pos: root.pos
        gameworld: gameworld
        GameScreen:
        	name: 'main'
```

We must configure a few options on the GameWorld. **size_of_gameworld** is the number of Kibibytes that will be allocated to hold static component data (the non-python components that have been cythonized extensively). **size_of_entity_block** is the size of the individual blocks (in kibibytes) of the memory pools for the GameWorld's entity memory. **system_count** is the maximum number of GameSystem with components. The size of the entities memory will be sum of the count for all zones * system_count + 1. The **zones** dict specifies which regions to reserve in memory and how large to make the regions. This allows you to organize your efficiencies by processing pattern so that our GameSystem can process a more contiguous arrangement of data. To learn more [read here](http://kivent.org/docs/memory_handlers.html).

When creating a GameWorld we need to call init_gameworld before using it to finalize memory allocation and avoid kv creation races with our GameWorld widget tree. The first argument in this function is a list of the system_id for GameSystem we need to ensure have initialized before commencing the init_gameworld function. The callback kwarg allows you to set a function to be called after the initialization has finished.

```python
import kivy
from kivy.app import App
from kivy.uix.widget import Widget
import kivent_core


class TestGame(Widget):
    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        self.gameworld.init_gameworld([], callback=self.init_game)

    def init_game(self):
        self.setup_states()
        self.set_state()

    def setup_states(self):
        self.gameworld.add_state(state_name='main', 
            systems_added=[],
            systems_removed=[], systems_paused=[],
            systems_unpaused=[],
            screenmanager_screen='main')

    def set_state(self):
        self.gameworld.state = 'main'


class YourAppNameApp(App):
    def build(self):
        pass


if __name__ == '__main__':
    YourAppNameApp().run()
```

Setting up the gameworld state. The **add_state** function allows us to define states which will control which GameSystem have been added or removed from the widget tree, and are paused or unpaused, controlling the flow of your update loop. In addition you can specify the screen in the GameScreenManager to associate with this state. We must then set our GameWorld to one of the states we create to start the flow of our game.

On starting up your application you should receive a black screen (as we haven't added anything yet) and see some log output that looks like: 

[INFO   ] [KivEnt      ] We will need 384 KiB for game, we have 102400 KiB

This is the total space we have reserved for our game, and the amount that we are actually using between all initialized GameSystems and the entity array itself. While not a count of the total memory your app will consume, as any python logic and the interpreter itself will take up a significant amount of memory as well, but it will help you reason about the size of the data your game logic is introducing and processing. This will ensure we do a minimum amount of memory allocation as a result of the game logic we will be introducing. Here we see only the amount of memory that will be required to hold 10,000 entities with 8 components each in the entities array.


[Continue to Getting Started 2: Adding the Physics System](https://github.com/Kovak/KivEnt/wiki/Getting-Started-2:-Adding-the-Physics-System)