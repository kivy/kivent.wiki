To start off with, we will begin with an empty kivy app
main.py
```python
import kivy
from kivy.app import App
from kivy.uix.widget import Widget

class TestGame(Widget):
    pass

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
```

We are going to add a GameWorld widget to our root widget. The GameWorld will handle creation and deletion of all of our game entities. The Gameworld also controls and updates all of our game systems. GameWorld also needs a GameScreenManager which provides with a way to sync your UI screens with the rest of your game systems. 

We will declare our GameWorld and GameScreenManager in the kv file:
basic.kv
```python
<TestGame>:
	gameworld: gameworld
	pos: root.pos
	size: root.size
	GameWorld:
		id: gameworld
		gamescreenmanager: gamescreenmanager
		GameScreenManager:
			id: gamescreenmanager
			size: root.size
			pos: root.pos
			gameworld: root.gameworld

<GameScreenManager>:
	MainScreen:
		id: main_screen
```

Our root widget will need some methods to setup the GameWorld and it's current state:

in main.py:

```python
class TestGame(Widget):

    def __init__(self, **kwargs):
        super(TestGame, self).__init__(**kwargs)
        Clock.schedule_once(self.init_game)

    def init_game(self, dt):
        self.setup_states()
        self.set_state()
        Clock.schedule_interval(self.update, 1./60.)

    def update(self, dt):
        self.gameworld.update(dt) 

    def setup_states(self):
        self.gameworld.add_state(state_name='main', systems_added=[], 
            systems_removed=[], 
            systems_paused=[], systems_unpaused=[],
            screenmanager_screen='main')

    def set_state(self):
        self.gameworld.state = 'main'
```
The GameWorld's state allows you to control which GameSystems are shown on screen, what is or isn't paused, and which UI elements are associated with these GameSystems
We need a GameScreen corresponding to the 'main' screen to finish this off, we're going to add in a fps counter to start with because you should always know what your fps is when you are testing.

Debug Panel 
.py:
```python
class DebugPanel(Widget):
    fps = StringProperty(None)

    def __init__(self, **kwargs):
        super(DebugPanel, self).__init__(**kwargs)
        Clock.schedule_interval(self.update_fps, .1)

    def update_fps(self,dt):
        self.fps = str(int(Clock.get_fps()))
```
.kv

```python
<DebugPanel>:
    Label:
        pos: root.pos
        size: root.size
        halign: 'center'
        valign: 'middle'
        color: (1,1,1,1)
        text: 'FPS: ' + root.fps if root.fps != None else 'FPS:'
```

Now let's create the GameScreen and add it to ScreenManager:
```python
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
```


Full Code:

.py
```python
import kivy
from kivy.app import App
from kivy.uix.widget import Widget
from kivy.properties import (StringProperty)
from kivy.clock import Clock
import kivent_cython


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
        Clock.schedule_once(self.init_game)

    def init_game(self, dt):
        self.setup_states()
        self.set_state()
        Clock.schedule_interval(self.update, 1./60.)

    def update(self, dt):
        self.gameworld.update(dt) 

    def setup_states(self):
        self.gameworld.add_state(state_name='main', systems_added=[], 
            systems_removed=[], 
            systems_paused=[], systems_unpaused=[],
            screenmanager_screen='main')

    def set_state(self):
        self.gameworld.state = 'main'


class BasicApp(App):
    
    def build(self):
        pass

if __name__ == '__main__':
   BasicApp().run()
```

.kv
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


