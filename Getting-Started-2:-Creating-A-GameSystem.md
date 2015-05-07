#Creating A GameSystem

In this tutorial we will learn to create a simple Python GameSystem to handle a velocity update for our entities. We are going to start with the app we created in [Getting Started 1](https://github.com/Kovak/KivEnt/wiki/Getting-Started-1:-Setting-Up-an-App). 

##Python GameSystem

Creating a Python GameSystem is the fastest and simplest way to use KivEnt. These components are python objects and so we can enjoy all the regular duck typing of Python. To get started, we import GameSystem and override its update function to perform our own logic. For each component in the GameSystem:

 1. check that is not None (as that would be a non-active entity).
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
