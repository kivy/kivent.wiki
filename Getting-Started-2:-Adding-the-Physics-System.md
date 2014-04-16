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

Coming Up Soon: We will stop all your asteroids from drifting away.