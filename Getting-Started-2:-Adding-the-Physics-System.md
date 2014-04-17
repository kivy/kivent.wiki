# The Physics System

In this tutorial we will add physics objects to our example application from [Getting Started: 1](https://github.com/Kovak/KivEnt/wiki/Getting-Started-1:-Setting-Up-an-App). Three new GameSystem will be introduced: DynamicRenderer, RotateSystem and CymunkPhysics.

Our GameWorld currently looks like:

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
```

We need to add the RotateSystem as this is where the CymunkPhysics GameSystem will store data about the rotation of the entity. 

```kv
<TestGame>:
    gameworld: gameworld
    GameWorld:
        id: gameworld
        gamescreenmanager: gamescreenmanager
        PositionSystem:
            system_id: 'position'
            gameworld: gameworld
        RotateSystem:
            system_id: 'rotate'
            gameworld: gameworld
        GameView:
            system_id: 'gameview'
            focus_entity: False
            updateable: True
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
        DynamicRenderer:
            gameworld: gameworld
            system_id: 'physics_renderer'
            shader_source: 'assets/glsl/positionrotateshader.glsl'
            atlas_dir: 'assets/'
            atlas: 'background_objects'
            physics_system: 'physics'
        CymunkPhysics:
            gameworld: root.gameworld
            system_id: 'physics'
            viewport: 'gameview'
```

CymunkPhysics is a GameSystem that depends on having a GameView in order to retrieve some data required for operation. We must pass the system_id of the active GameView into our system using the viewport StringProperty. Finally, DynamicRenderer is designed specifically for rendering entities that belong to a CymunkPhysics system. We must pass the system_id of our physics system into the DynamicRenderer physics_system StringProperty. Finally, we must provide a appropriate shader for handling both positional and rotational data. The code for this shader is reproduced below: 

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
attribute float    vRotation;

/* uniform variables */
uniform mat4       modelview_mat;
uniform mat4       projection_mat;
uniform vec4       color;
uniform float      opacity;

void main (void) {
  frag_color = color * vec4(1.0, 1.0, 1.0, opacity);
  tex_coord0 = vTexCoords0;
  float a_sin = sin(vRotation);
  float a_cos = cos(vRotation);
  mat4 rot_mat = mat4(a_cos, -a_sin, 0.0, 0.0,
                    a_sin, a_cos, 0.0, 0.0,
                    0.0, 0.0, 1.0, 0.0,
                    0.0, 0.0, 0.0, 1.0 );
  mat4 trans_mat = mat4(1.0, 0.0, 0.0, vCenter.x,
              0.0, 1.0, 0.0, vCenter.y,
              0.0, 0.0, 1.0, 0.0,
              0.0, 0.0, 0.0, 1.0);
  vec4 pos = vec4(vPosition.xy*.5, 0.0, 1.0);
  vec4 trans_pos = pos * rot_mat * trans_mat;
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

Since DynamicRenderer also uses canvas, and both DynamicRenderer and CymunkPhysics are updateable we need to update the information for our 'main' state.

```python
    def setup_states(self):
        self.gameworld.add_state(state_name='main', 
            systems_added=['renderer', 'physics_renderer'],
            systems_removed=[], systems_paused=[],
            systems_unpaused=['renderer', 'physics_renderer'],
            screenmanager_screen='main')
```

Now we are ready to draw our new objects using the CymunkPhysics and DynamicRenderer system. The code below will draw several of the asteroids from the first tutorial as Circle Shapes in Chipmunk2d. We want to initialize the systems in the order of Position, Rotate, and then CymunkPhysics as this system depends on the PositionSystem and RotateSystem, and finally DynamicRenderer as it depends on all 3 other GameSystem.

```python
    def draw_some_stuff(self):
        size = Window.size
        for x in range(50):
            pos = (randint(0, size[0]), randint(0, size[1]))
            self.create_asteroid(pos)

    def create_asteroid(self, pos):
        x_vel = randint(-100, 100)
        y_vel = randint(-100, 100)
        angle = radians(randint(-360, 360))
        angular_velocity = radians(randint(-150, -150))
        shape_dict = {'inner_radius': 0, 'outer_radius': 32, 
            'mass': 50, 'offset': (0, 0)}
        col_shape = {'shape_type': 'circle', 'elasticity': .5, 
            'collision_type': 1, 'shape_info': shape_dict, 'friction': 1.0}
        col_shapes = [col_shape]
        physics_component = {'main_shape': 'circle', 
            'velocity': (x_vel, y_vel), 
            'position': pos, 'angle': angle, 
            'angular_velocity': angular_velocity, 
            'vel_limit': 250, 
            'ang_vel_limit': radians(200), 
            'mass': 50, 'col_shapes': col_shapes}
        create_component_dict = {'physics': physics_component, 
            'physics_renderer': {'texture': 'asteroid1', 'size': (64 , 64)}, 
            'position': pos, 'rotate': 0}
        component_order = ['position', 'rotate', 
            'physics', 'physics_renderer']
        return self.gameworld.init_entity(create_component_dict, component_order)
```

## Handling Collision

Right now if we let our simulation run forever, the asteroids eventually drift off into space for the most part. By default there are no boundaries to your physics world and things will continue to fall/float forever depending on how you set up your gravity. I want to make our asteroids wrap around like in the actual asteroids game. Let's add one giant physics box to represent our map, and if other entities quit colliding with it we will perform our calculation. We are going to add a new GameSystem to hold this logic and manage the creation of the box.

```python
class BoundarySystem(GameSystem):

    def generate_boundary(self):
        gameworld = self.gameworld
        map_pos = gameworld.pos
        map_size = gameworld.currentmap.map_size
        pos = (map_pos[0] + .5*map_size[0], map_pos[1] + .5*map_size[1])
        shape_dict = {'width': map_size[0], 'height': map_size[1], 'mass': 0}
        col_shape_dict = {'shape_type': 'box', 
            'elasticity': 0.0, 'collision_type': 2, 
            'shape_info': shape_dict, 'friction': 0.0}
        physics_component_dict = {'main_shape': 'box', 'velocity': (0, 0), 
            'position': pos, 'angle':0, 'angular_velocity': 0,
            'mass': 0, 'vel_limit': 0, 'ang_vel_limit': 0, 
            'col_shapes': [col_shape_dict]}
        boundary_system = {}
        create_component_dict = {
            'position': pos,
            'rotate': 0.,
            'physics': physics_component_dict, 
            'boundary': boundary_system}
        component_order = ['position', 'rotate', 
            'physics', 'boundary']
        self.gameworld.init_entity(create_component_dict, component_order)

    def clear(self):
        gameworld = self.gameworld
        remove = gameworld.timed_remove_entity
        for entity_id in self.entity_ids:
            Clock.schedule_once(partial(remove, entity_id))
```

For this particular system, we are not adding any data to the component at the moment. This is a convenient method of grouping entities, this way if the size of our map changes or something we can easily call BoundarySystem.clear, BoundarySystem.generate_boundary and know we have cleared all our previous boundaries and added the new ones based on whatever conditions have changed. This is also useful when loading new levels or clearing old ones. We could have also accomplished all of this logic inside the TestGame and dispensed with the new GameSystem entirely. I think it is cleaner to use a new GameSystem; plus, if you ever want to add more complex behaviour later, you're ready to go.

Next we add calling the generate_boundary method to our init_game function, and instantiate the new BoundarySystem in our kv definition:

```python
     def init_game(self, dt):
        self.setup_map()
        self.setup_states()
        self.set_state()
        self.setup_boundary()
        self.draw_some_stuff()
        Clock.schedule_interval(self.update, 0)

    def setup_boundary(self):
        boundary_system = self.gameworld.systems['boundary']
        boundary_system.generate_boundary()
```
```kv
    GameWorld:
        id: gameworld
        gamescreenmanager: gamescreenmanager
        PositionSystem:
            system_id: 'position'
            gameworld: gameworld
        RotateSystem:
            system_id: 'rotate'
            gameworld: gameworld
        BoundarySystem:
            system_id: 'boundary'
            gameworld: gameworld
```
Now if we startup our game, we will see all the asteroids quickly and unnaturally being shoved to each side.  
![Image of asteroids problem](http://www.kivent.org/images/result1.png)

This is because by default in cymunk objects are set to collide. This means that the physics system is trying to 'solve' the collision. We do not want this, in order to stop the objects from colliding we must set the begin_collision callback to return False between the asteroids and the boundary. We need to add a custom collision callback to handle this.

Let's add a callback to the BoundarySystem:
```python
class BoundarySystem(GameSystem):

    def begin_collide_with_boundary(self, space, arbiter):
        ent1_id = arbiter.shapes[0].body.data
        ent2_id = arbiter.shapes[1].body.data
        return False
```

All callbacks for the physics engine receive the args 'space', 'arbiter'. The space is the Cymunk Space object. Of more interest is the arbiter, this is a object that includes data about a collision. In Chipmunk2d, collisions occur between 'shapes' instead of bodies. So first we must access the shapes that happened in our collision, and then the body the shapes are attached to. The data attribute of the Cymunk Body has been bound to your entity_id by the CymunkPhysics GameSystem. For now, we just need to return False so that the asteroids go back to drifting as normal. 

Finally, we need to add another step to our initialization process. We must tell our physics system about the begin_collide_with_boundary callback, and which collision pairs to call it on. 

```python
     def init_game(self, dt):
        self.setup_map()
        self.setup_states()
        self.set_state()
        self.setup_boundary()
        self.setup_collision_callbacks()
        self.draw_some_stuff()
        Clock.schedule_interval(self.update, 0)

    def setup_collision_callbacks(self):
        systems = self.gameworld.systems
        physics_system = systems['physics']
        boundary_system = systems['boundary']
        physics_system.add_collision_handler(
            1, 2, begin_func=boundary_system.begin_collide_with_boundary)
```

Finally, we want to add another callback to this same pair, except on the separate event. 

Coming Soon: Working Out Some Bugs
