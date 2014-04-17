# Setting Up Your Application

This tutorial will teach you the basics of setting up a KivEnt game app. By the end you will render one stationary sprite to the screen. The content of this tutorial will cover the directories: 

* kivent_tutorials/1_empty_kivy_app
* kivent_tutorials/1b_empty_kivent_app
* kivent_tutorials/2_basic_app

Prerequisites: You will need to have compiled cymunk and kivent, in addition to having kivy and all its requirements installed. Typically I build my cymunk and kivent in place and just put the compiled .so in my apps working directory for testing.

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
#:kivy 1.8.0

TestGame:

<TestGame>:
```

## Adding the GameWorld and the first GameSystem
First of all, let's add a GameWorld to our TestGame widget, we will also need at least one GameSystem: the PositionSystem components hold all the position data for Renderers, and will be required by basically every application. If you plan on having rotating, scaling, or color tinted sprites you should also include the RotateSystem, ScaleSystem, or ColorSystem GameSystems. GameSystems are added to the GameWorld like any other Widget in Kivy. You should pass a reference to your GameWorld to each GameSystem as the gameworld ObjectProperty. This ensures we can access the gameworld even if the GameSystem has been removed from the GameWorld.children because of the game state.

```kv
#:kivy 1.8.0
TestGame:

<TestGame>:
    gameworld: gameworld
    GameWorld:
        id: gameworld
        PositionSystem:
            system_id: 'position'
            gameworld: gameworld
```

## Adding the Camera System
We will need to setup the GameMap and GameView systems next, as they provide information for where in your GameWorld is currently being drawn. They also enable features such as a simple camera that follows an Entity, locking the scroll to the area of the GameMap, and several other niceties. Other GameSystems will expect to be able to interact with these systems.

```kv
<TestGame>:
    gameworld: gameworld
    GameWorld:
        id: gameworld
        PositionSystem:
            system_id: 'position'
            gameworld: gameworld
        GameView:
            system_id: 'gameview'
            focus_entity: False
            updateable: False
            gameworld: gameworld
            pos: root.pos
            do_scroll: False
            size: root.size
        GameMap:
            system_id: 'map'
            map_size: root.size
            gameworld: gameworld
```
We need to set the position and size of the GameView, for now we will set it to the size of your root widget so the GameView will take up the entire Window. If you set focus_entity or do_scroll to True, you should also set updateable to True. For the GameMap we should give it a size, for now we will set this to the Window size as well. If you set the size of the GameMap to smaller than the Window, your Game will be rendered in the center of the Window. 

On the python side of things, let's add an initialization function to our TestGame widget that will run setup code for our game, such as pre-loading assets, or loading levels. One of the things we need to do in this section is let the GameWorld know which map to use:

```python
import kivy
import kivent
from kivy.app import App
from kivy.uix.widget import Widget
from kivy.clock import Clock


class TestGame(Widget):
    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        Clock.schedule_once(self.init_game)

    def init_game(self, dt):
        self.setup_map()

    def setup_map(self):
        gameworld = self.gameworld
        gameworld.currentmap = gameworld.systems['map']
```
## Adding a Renderer
In order to use a Renderer, we must provide the system with a Kivy generated .atlas for it to pull texture data from (you must use a .atlas at the moment). We must also provide the Renderer with a suitable .glsl file.

```kv
<TestGame>:
    gameworld: gameworld
    GameWorld:
        id: gameworld
        PositionSystem:
            system_id: 'position'
            gameworld: gameworld
        GameView:
            system_id: 'gameview'
            focus_entity: False
            updateable: False
            gameworld: gameworld
            pos: root.pos
            do_scroll: False
            size: root.size
        GameMap:
            system_id: 'map'
            map_size: root.size
            gameworld: gameworld
        Renderer:
            gameworld: gameworld
            system_id: 'renderer'
            shader_source: 'assets/glsl/positionshader.glsl'
            atlas_dir: 'assets/'
            atlas: 'background_objects'
```

The .glsl file is a Kivy format that combines the header and body of a glsl shader. The one we are using looks like this:
```glsl
---VERTEX SHADER---
#ifdef GL_ES
    precision highp float;
#endif

/* Outputs to the fragment shader */
varying vec4 frag_color;
varying vec2 tex_coord0;

/* vertex attributes */
attribute vec2     vPosition;
attribute vec2     vTexCoords0;
attribute vec2     vCenter;

/* uniform variables */
uniform mat4       modelview_mat;
uniform mat4       projection_mat;
uniform vec4       color;
uniform float      opacity;

void main (void) {
  frag_color = color * vec4(1.0, 1.0, 1.0, opacity);
  tex_coord0 = vTexCoords0;
  mat4 trans_mat = mat4(1.0, 0.0, 0.0, vCenter.x,
  						0.0, 1.0, 0.0, vCenter.y,
  						0.0, 0.0, 1.0, 0.0,
  						0.0, 0.0, 0.0, 1.0);
  vec4 pos = vec4(vPosition.xy*.5, 0.0, 1.0);
  vec4 trans_pos = pos * trans_mat;
  gl_Position = projection_mat * modelview_mat * trans_pos;

}


---FRAGMENT SHADER---
#ifdef GL_ES
    precision highp float;
#endif

/* Outputs from the vertex shader */
varying vec4 frag_color;
varying vec2 tex_coord0;

/* uniform texture samplers */
uniform sampler2D texture0;

void main (void){
    gl_FragColor = frag_color * texture2D(texture0, tex_coord0);
}
```

Finally, now that we have added our Renderer, we need to add the first state to our GameWorld. The state of your GameWorld controls which GameSystems are currently actively updating and added or removed from canvas.

For our first state, we will simply add Renderer to the canvas and make sure it is unpaused. 
```python
class TestGame(Widget):
    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        Clock.schedule_once(self.init_game)

    def init_game(self, dt):
        self.setup_map()
        self.setup_states()
        self.set_state()

    def setup_map(self):
        gameworld = self.gameworld
        gameworld.currentmap = gameworld.systems['map']

    def setup_states(self):
        self.gameworld.add_state(state_name='main', 
            systems_added=['renderer'],
            systems_removed=[], systems_paused=[],
            systems_unpaused=['renderer'],
            screenmanager_screen='main')
   
    def set_state(self):
        self.gameworld.state = 'main'

```

We need to add a GameScreenManager to our Widget Tree now.  You can use this ScreenManager to handle your UI elements.  We add it on top of our GameWorld widget so that we know it will render on top. We need to make sure GameWorld's gamescreenmanager ObjectProperty references our GameScreenManager, and we need to add at least one GameScreen with the name we referenced in our add state.


```kv
<TestGame>:
    gameworld: gameworld
    GameWorld:
        id: gameworld
        gamescreenmanager: gamescreenmanager
        PositionSystem:
            system_id: 'position'
            gameworld: gameworld
        GameView:
            system_id: 'gameview'
            focus_entity: False
            updateable: False
            gameworld: gameworld
            pos: root.pos
            do_scroll: False
            size: root.size
        GameMap:
            system_id: 'map'
            map_size: root.size
            gameworld: gameworld
        Renderer:
            gameworld: gameworld
            system_id: 'renderer'
            shader_source: 'assets/glsl/positionshader.glsl'
            atlas_dir: 'assets/'
            atlas: 'background_objects'
    GameScreenManager:
        id: gamescreenmanager
        size: root.size
        pos: root.pos
        gameworld: gameworld
        GameScreen:
            name: 'main'

```

Finally, let's add the update call to our Game so that things start happening, and draw something to screen.
To draw something we just need to provide our Renderer GameSystem with a dict args of {'texture': key for texture in atlas, 'size': (w, h) tuple}, and the PositionSystem with a tuple of (x, y), this will be the center of your sprite.
```python
    def init_game(self, dt):
        self.setup_map()
        self.setup_states()
        self.set_state()
        self.draw_some_stuff()
        Clock.schedule_interval(self.update, 1./60.)

    def draw_some_stuff(self):
        create_dict = {
            'position': (200, 200),
            'renderer': {'texture': 'asteroid1', 'size': (64, 64)},
        }
        self.gameworld.init_entity(create_dict, ['position', 'renderer'])

    def update(self, dt):
        self.gameworld.update(dt)
```

You should see:  

![You Should See](http://www.kivent.org/images/whatyouwillsee.png)

[Continue to Getting Started 2: Adding the Physics System](https://github.com/Kovak/KivEnt/wiki/Getting-Started-2:-Adding-the-Physics-System)