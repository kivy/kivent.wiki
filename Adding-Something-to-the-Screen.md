We're going to render an entity to the screen. First off grab the star.png from the 3rd tutorial.

We need a few things setup prior to actually adding our first entity.

First we will add a GameView and a GameMap to the GameWorld. These let your game detect what is and isn't on screen so that it knows what to draw, as well as allow you to scroll your world.

We'll add them to GameWorld:
```python
	GameWorld:
		id: gameworld
		gamescreenmanager: gamescreenmanager
		GameView:
			focus_entity: False
			updateable: False
			gameworld: root.gameworld
			pos: root.pos
			size: root.size
		GameMap:
			system_id: 'map'
			map_size: (2000, 2000)
			gameworld: root.gameworld
```

The GameView can bet set to allow scrolling or to focus on a specific entity. We will set focus_entity to False so that the user can scroll around freely. If focus_entity is set to True you will also want to set updateable to True as the camera will have to update itself to track the movement of the entity.

We also need to tell the GameWorld which map to use, in main.py adjust the init_game function and add a setup_map function:
```python
    def setup_map(self):
        self.gameworld.currentmap = self.gameworld.systems['map']

    def init_game(self, dt):
        self.setup_states()
        self.set_state()
        self.setup_map()
```

If you run this now, you'll notice that it fails on first startup because the kv widget tree is still getting loaded. Let's setup a simple retry if this happens.
```python
def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        Clock.schedule_once(self._init_game)

    def init_game(self, dt):
        self.setup_states()
        self.set_state()
        self.setup_map()
        Clock.schedule_interval(self.update, 1./60.)

    def _init_game(self, dt):
        try: 
            self.init_game(0)
        except:
            print 'failed: rescheduling init'
            Clock.schedule_once(self._init_game)
```


Finally, we are going to need a renderer and a GameSystem to keep track of our stars' positions. 
Let's add 2 more systems to our GameWorld:
```python
		QuadTreePointRenderer:
			system_id: 'quadtree_renderer'
			render_information_from: 'position'
			gameworld: root.gameworld
		GameSystem:
			system_id: 'position'
			gameworld: root.gameworld
```
We are going to choose a QuadTree renderer so that our stars are indexed using a quadtree, this is used to determine what is or isn't drawn on screen. We need to tell the renderer which system it pulls position information from, we set this using render_information_from property.

Since our renderer draws things to screen, it matters whether or not it is added to the gameworld. We will adjust the setup_states function to let the gameworld know this:
```python
    def setup_states(self):
        self.gameworld.add_state(state_name='main', systems_added=['quadtree_renderer'], 
            systems_removed=[], 
            systems_paused=[], systems_unpaused=['quadtree_renderer'],
            screenmanager_screen='main')
```
If we were to add 'quadtree_renderer' to systems_removed for a state, the renderer's canvas would be removed and not displayed.

Finally, let's draw some stars to the screen. We'll make a function that randomly generates a number of stars and their positions and then use GameWorld's init_entity function to create our entities.

```python
    def load_star(self):
        star_graphic = 'star.png'
        star_size = (28, 28)
        for x in xrange(50):
            rand_x = random.randint(0, self.gameworld.currentmap.map_size[0])
            rand_y = random.randint(0, self.gameworld.currentmap.map_size[1])
            create_component_dict = {'position': {'position': (rand_x, rand_y)}, 
            'quadtree_renderer': {'texture': star_graphic, 'size': star_size}}
            component_order = ['position', 'quadtree_renderer']
            self.gameworld.init_entity(create_component_dict, component_order)
```

We initialize entities by passing in a pairing of system_id's and a dictionary of the data values a system requires. Our 'position' system needs just one value, a tuple of (x, y) position. The renderer needs to know the texture to use as well as the size we want to render the texture at. 

Finally, add the load_stars to our init function:
```python
    def init_game(self, dt):
        self.setup_states()
        self.set_state()
        self.setup_map()
        self.load_star()
        Clock.schedule_interval(self.update, 1./60.)
```

Full code:
main.py
```python
import kivy
from kivy.app import App
from kivy.uix.widget import Widget
from kivy.properties import (StringProperty)
from kivy.clock import Clock
import kivent_cython
import random


class DebugPanel(Widget):
    fps = StringProperty(None)

    def __init__(self, **kwargs):
        super(DebugPanel, self).__init__(**kwargs)
        Clock.schedule_interval(self.update_fps, .1)

    def update_fps(self,dt):
        self.fps = str(int(Clock.get_fps()))


class TestGame(Widget):

    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        Clock.schedule_once(self._init_game)

    def init_game(self, dt):
        self.setup_states()
        self.set_state()
        self.setup_map()
        self.load_star()
        Clock.schedule_interval(self.update, 1./60.)

    def _init_game(self, dt):
        try: 
            self.init_game(0)
        except:
            print 'failed: rescheduling init'
            Clock.schedule_once(self._init_game)

    def setup_map(self):
        self.gameworld.currentmap = self.gameworld.systems['map']

    def load_star(self):
        star_graphic = 'star.png'
        star_size = (28, 28)
        for x in xrange(50):
            rand_x = random.randint(0, self.gameworld.currentmap.map_size[0])
            rand_y = random.randint(0, self.gameworld.currentmap.map_size[1])
            create_component_dict = {'position': {'position': (rand_x, rand_y)}, 
            'quadtree_renderer': {'texture': star_graphic, 'size': star_size}}
            component_order = ['position', 'quadtree_renderer']
            self.gameworld.init_entity(create_component_dict, component_order)

    def update(self, dt):
        self.gameworld.update(dt) 

    def setup_states(self):
        self.gameworld.add_state(state_name='main', systems_added=['quadtree_renderer'], 
            systems_removed=[], 
            systems_paused=[], systems_unpaused=['quadtree_renderer'],
            screenmanager_screen='main')

    def set_state(self):
        self.gameworld.state = 'main'


class BasicApp(App):
    
    def build(self):
        pass

if __name__ == '__main__':
   BasicApp().run()
```

basic.kv
```python
#:kivy 1.8.0

TestGame:

<TestGame>:
	gameworld: gameworld
	pos: root.pos
	size: root.size
	GameWorld:
		id: gameworld
		gamescreenmanager: gamescreenmanager
		GameView:
			focus_entity: False
			updateable: False
			gameworld: root.gameworld
			pos: root.pos
			size: root.size
		GameMap:
			system_id: 'map'
			map_size: (2000, 2000)
			gameworld: root.gameworld
		QuadTreePointRenderer:
			system_id: 'quadtree_renderer'
			render_information_from: 'position'
			gameworld: root.gameworld
		GameSystem:
			system_id: 'position'
			gameworld: root.gameworld
		GameScreenManager:
			id: gamescreenmanager
			size: root.size
			pos: root.pos
			gameworld: root.gameworld

<GameScreenManager>:
	MainScreen:
		id: main_screen
	
<MainScreen@GameScreen>:
	name: 'main'
	FloatLayout:
		BoxLayout:
			size_hint: (.2, .1)
			pos_hint: {'x': .4, 'y': .1}
			orientation: 'vertical'
			DebugPanel:

<DebugPanel>:
    Label:
        pos: root.pos
        size: root.size
        halign: 'center'
        valign: 'middle'
        color: (1,1,1,1)
        text: 'FPS: ' + root.fps if root.fps != None else 'FPS:'
```