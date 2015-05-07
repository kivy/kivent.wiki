#Creating A GameSystem

In this tutorial we will learn to create a simple Python GameSystem to handle a velocity update for our entities. We are going to start with the app we created in [Getting Started 1](https://github.com/Kovak/KivEnt/wiki/Getting-Started-1:-Setting-Up-an-App). 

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