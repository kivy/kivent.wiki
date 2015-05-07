#Creating A GameSystem

In this tutorial we will learn to create a simple Python GameSystem to handle a velocity update for our entities. We are going to start with the app we created in [Getting Started 1](https://github.com/Kovak/KivEnt/wiki/Getting-Started-1:-Setting-Up-an-App). This tutorial will cover both the python and cython examples found in:
* examples/3_creating_a_gamesystem

##Python GameSystem

Creating a Python GameSystem is the fastest and simplest way to use KivEnt. These components are python objects and so we can enjoy all the regular duck typing of Python. To get started, we import GameSystem and override its update function to perform our own logic. For each component in the GameSystem:

 1. Check that is not None (as that would be a non-active entity).
 2. Retrieve the entity_id from the component.
 3. Get the entity from the GameWorld.entities object.
 4. Retrieve the position component and update its values with the value of the velocity.

```python
from kivent_core.systems.gamesystem import GameSystem

class VelocitySystem2D(GameSystem):
    
    def update(self, dt):
        entities = self.gameworld.entities
        for component in self.components:
            if component is not None:
                entity_id = component.entity_id
                entity = entities[entity_id]
                position_comp = entity.position 
                position_comp.x += component.vx * dt
                position_comp.y += component.vy * dt
```

We must also Factory.register our new GameSystem due to a complication in KivEnt's implementation compared to a basic Kivy widget which does this for you automatically.

```python
from kivy.factory import Factory

Factory.register('VelocitySystem2D', cls=VelocitySystem2D)
```

Next we update the kv tree, adding our new GameSystem and marking it as updateable:

```kv
    GameWorld:
        id: gameworld
        gamescreenmanager: gamescreenmanager
        size_of_gameworld: 100*1024
        size_of_entity_block: 128
        system_count: 4
        zones: {'general': 10000}
        PositionSystem2D:
            system_id: 'position'
            gameworld: gameworld
            zones: ['general']
            size_of_component_block: 128
        VelocitySystem2D:
            system_id: 'velocity'
            gameworld: gameworld
            updateable: True
        Renderer:
            gameworld: gameworld
            system_id: 'renderer'
            zones: ['general']
            frame_count: 2
            updateable: True
            size_of_batches: 512
            size_of_component_block: 128
            shader_source: 'assets/shaders/positionshader.glsl'
```

Finally, we modify the entity creation code to include our new system. Since our python components use 
duck typing we need to pass in the arguments to the new velocity component named after what we are expecting in our velocity update loop, mainly to find component.vx and component.vy. The default behavior for a GameSystem is to have the keys of the initializing dict setattr onto the component.

```python
    def draw_some_stuff(self):
        init_entity = self.gameworld.init_entity
        for x in range(1000):
            pos = randint(0, Window.width), randint(0, Window.height)
            vert_mesh_key = choice(['star1-4', 'star1-4-2'])
            create_dict = {
                'position': pos,
                'velocity': {'vx': randint(-75, 75), 'vy': randint(-75, 75)},
                'renderer': {'texture': 'star1', 
                    'vert_mesh_key': vert_mesh_key},
            }
            ent = init_entity(create_dict, ['position', 'velocity', 
                'renderer'])
```

Don't forget to add the name of the GameSystem to the list arg of the GameWorld.init_entity function. Similarly, we must add our new GameSystem to the state definition:

```python
    def setup_states(self):
        self.gameworld.add_state(state_name='main', 
            systems_added=['renderer'],
            systems_removed=[], systems_paused=[],
            systems_unpaused=['renderer', 'velocity'],
            screenmanager_screen='main')
```

and to the initialization function:

```python
    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        self.gameworld.init_gameworld(
            ['renderer', 'position', 'velocity'],
            callback=self.init_game)
```

###Full Python GameSystem Code

The full code for this version of our GameSystem is here:

```python
from kivy.app import App
from kivy.uix.widget import Widget
from kivy.clock import Clock
from kivy.core.window import Window
from random import randint, choice
import kivent_core
from kivent_core.gameworld import GameWorld
from kivent_core.systems.position_systems import PositionSystem2D
from kivent_core.systems.renderers import Renderer
from kivent_core.systems.gamesystem import GameSystem
from kivent_core.managers.resource_managers import (
    texture_manager, model_manager)
from kivy.properties import StringProperty
from kivy.factory import Factory


texture_manager.load_atlas('assets/background_objects.atlas')
model_manager.load_textured_rectangle(4, 7., 7., 'star1', 'star1-4')
model_manager.load_textured_rectangle(4, 10., 10., 'star1', 'star1-4-2')


class VelocitySystem2D(GameSystem):
    
    def update(self, dt):
        entities = self.gameworld.entities
        for component in self.components:
            if component is not None:
                entity_id = component.entity_id
                entity = entities[entity_id]
                position_comp = entity.position 
                position_comp.x += component.vx * dt
                position_comp.y += component.vy * dt


Factory.register('VelocitySystem2D', cls=VelocitySystem2D)


class TestGame(Widget):
    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        self.gameworld.init_gameworld(
            ['renderer', 'position', 'velocity'],
            callback=self.init_game)

    def init_game(self):
        self.setup_states()
        self.set_state()
        self.draw_some_stuff()

    def draw_some_stuff(self):
        init_entity = self.gameworld.init_entity
        for x in range(1000):
            pos = randint(0, Window.width), randint(0, Window.height)
            vert_mesh_key = choice(['star1-4', 'star1-4-2'])
            create_dict = {
                'position': pos,
                'velocity': {'vx': randint(-75, 75), 'vy': randint(-75, 75)},
                'renderer': {'texture': 'star1', 
                    'vert_mesh_key': vert_mesh_key},
            }
            ent = init_entity(create_dict, ['position', 'velocity', 
                'renderer'])

    def setup_states(self):
        self.gameworld.add_state(state_name='main', 
            systems_added=['renderer'],
            systems_removed=[], systems_paused=[],
            systems_unpaused=['renderer', 'velocity'],
            screenmanager_screen='main')

    def set_state(self):
        self.gameworld.state = 'main'


class DebugPanel(Widget):
    fps = StringProperty(None)

    def __init__(self, **kwargs):
        super(DebugPanel, self).__init__(**kwargs)
        Clock.schedule_once(self.update_fps)

    def update_fps(self,dt):
        self.fps = str(int(Clock.get_fps()))
        Clock.schedule_once(self.update_fps, .05)


class YourAppNameApp(App):
    def build(self):
        Window.clearcolor = (0, 0, 0, 1.)


if __name__ == '__main__':
    YourAppNameApp().run()
```

```kv
#:kivy 1.9.0

TestGame:

<TestGame>:
    gameworld: gameworld
    test: 'test'
    GameWorld:
        id: gameworld
        gamescreenmanager: gamescreenmanager
        size_of_gameworld: 100*1024
        size_of_entity_block: 128
        system_count: 4
        zones: {'general': 10000}
        PositionSystem2D:
            system_id: 'position'
            gameworld: gameworld
            zones: ['general']
            size_of_component_block: 128
        VelocitySystem2D:
            system_id: 'velocity'
            gameworld: gameworld
            updateable: True
        Renderer:
            gameworld: gameworld
            system_id: 'renderer'
            zones: ['general']
            frame_count: 2
            updateable: True
            size_of_batches: 512
            size_of_component_block: 128
            shader_source: 'assets/shaders/positionshader.glsl'
    GameScreenManager:
        id: gamescreenmanager
        size: root.size
        pos: root.pos
        gameworld: gameworld

<GameScreenManager>:
    MainScreen:
        id: main_screen

<MainScreen@GameScreen>:
    name: 'main'
    FloatLayout:
        DebugPanel:
            size_hint: (.2, .1)
            pos_hint: {'x': .225, 'y': .025}


<DebugPanel>:
    Label:
        pos: root.pos
        size: root.size
        font_size: root.size[1]*.5
        halign: 'center'
        valign: 'middle'
        color: (1,1,1,1)
        text: 'FPS: ' + root.fps if root.fps != None else 'FPS:'
```

On my desktop this can handle about 8000 entities with the velocity component before performance begins to rapidly fall off:

* 6000 - 60 FPS
* 8000 - 40 FPS
* 9000 - 25 FPS
* 10000 - 3 FPS

Let us see what we can do by cythonizing our new GameSystem and making the component data static.

##Cython GameSystem

A cython file is a bit more complicated because we are going to have to include compilation instructions, a header file, and the actual code. This will result in us introducing more structure to our project:
* velocity_module/__init__.py  <- we must include an __init__ just like any other submodule
* velocity_module/velocity.pyx <- the equivalent of our .py file in cython
* velocity_module/velocity.pxd <- the header file for our new cythonized system
* setup.py <- the instructions for compiling our new cython module

###The Header
The file declares what types and classes are exposed by this module for cimporting into other modules. Anything we want to use from other cython modules should be included here. A simple one for our GameSystem will look like
```pxd
from kivent_core.systems.staticmemgamesystem cimport (StaticMemGameSystem, 
    MemComponent)


ctypedef struct VelocityStruct2D:
    unsigned int entity_id
    float vx
    float vy


cdef class VelocityComponent2D(MemComponent):
    pass


cdef class VelocitySystem2D(StaticMemGameSystem):
    pass
```