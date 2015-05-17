#Writing a Custom Renderer

If you have any cool ideas you want to try out for a new effect you will most likely end up writing a renderer with a different vertex format, shader, and custom update behavior. KivEnt tries to make this process and simple and pain-free as possible while keeping the rendering performant as it tends to eat up a huge amount of your frame time. In this tutorial we will write our own renderer to achieve this effect:

![Field of Stars](http://kivent.org/images/starfield.gif)

A user in #kivy wanted to animate between several starfields, I suggested that he just dynamically create the scene and he was a bit sceptical of Kivy being capable of handling enough objects to create a convincing star field. So let's do it.

##Considerations

With Kivy's canvas instructions directly we would do something like:

```python
self.instructions = []
with self.canvas:
    for x in range(number_to_make):
        col = Color((1., 1., 1., alpha)
        rect = Rectangle(size=(w, h), pos=(x, y), source='texture.png')
        instructions.append((col, rect))
```

and then somewhere later:
```python
for col, rect in self.instructions:
    col.a = new_alpha
    rect.pos = new_pos
```

However, when we are batching all our drawing into one call we can no longer do the Color as a separate instruction. Each Color instruction would apply to the entire batch, not just one entity inside of it. The alternative is to move this data into the vertex and upload it with the rest of our vertex data. 

##Modifying the Vertex Format

The default vertex format in KivEnt looks like this (all vertex formats can be found in kivent_core.rendering.vertex_formats.pxd:

```cython
ctypedef struct VertexFormat4F:
    GLfloat[2] pos
    GLfloat[2] uvs
```
Right now we receive the coordinate of the vertex, and the uv coordinate of the texture. We need to introduce a GLfloat[4] to store our colors. We should not call it 'color' because there is an existing Kivy uniform named this we expect most shaders to have.

So our new format:
```cython
ctypedef struct VertexFormat8F:
    GLfloat[2] pos
    GLfloat[2] uvs
    GLfloat[4] vColor
```

Now, in the vertex_formats.pyx we need to write a little code to allow us to interpret our vertex format from python. This is similar to how Kivy declares a vertex format, but contains an extra member in the (name, count, type) tuple that describes the starting position in bytes of the attribute (in C what would be the result of offsetof macro). We do not have access to the offsetof macro in cython, but we do have a slightly hack alternative. It looks like this:

```cython
from cython cimport Py_ssize_t
cdef extern from "Python.h":
    ctypedef int Py_intptr_t

cdef VertexFormat4F* tmp1 = <VertexFormat4F*>NULL
pos_offset = <Py_ssize_t> (<Py_intptr_t>(tmp1.pos) - <Py_intptr_t>(tmp1))
uvs_offset = <Py_ssize_t> (<Py_intptr_t>(tmp1.uvs) - <Py_intptr_t>(tmp1))

vertex_format_4f = [
    (b'pos', 2, b'float', pos_offset), 
    (b'uvs', 2, b'float', uvs_offset),
    ]
```

Let's make one for our new vertex format:

```cython
cdef VertexFormat8F* tmp3 = <VertexFormat8F*>NULL
pos_offset = <Py_ssize_t> (<Py_intptr_t>(tmp3.pos) - <Py_intptr_t>(tmp3))
uvs_offset = <Py_ssize_t> (<Py_intptr_t>(tmp3.uvs) - <Py_intptr_t>(tmp3))
color_offset = <Py_ssize_t> (<Py_intptr_t>(tmp3.vColor) - <Py_intptr_t>(tmp3))

vertex_format_8f = [
    (b'pos', 2, b'float', pos_offset), 
    (b'uvs', 2, b'float', uvs_offset),
    (b'vColor', 4, b'float', color_offset),
    ]
```

We need to b' the strings for Py2/3 compatibility as these should be bytestrings, not unicode since we will be sending them to GL. The format is (name, count, type, offset in struct). So for instance to represent r, g, b, a data we add a 4 float array.

##Modifying the Shader

This section will assume basic knowledge of the structure of a glsl shader. If you do not know about them [read here](https://github.com/kivy/kivy/wiki/Advanced-Graphics:-In-Progress).

The default shader for KivEnt looks like this:
```glsl
---VERTEX SHADER---
#ifdef GL_ES
    precision highp float;
#endif

/* Outputs to the fragment shader */
varying vec4 frag_color;
varying vec2 tex_coord0;

/* vertex attributes */
attribute vec2     pos;
attribute vec2     uvs;

/* uniform variables */
uniform mat4       modelview_mat;
uniform mat4       projection_mat;
uniform vec4       color;
uniform float      opacity;

void main (void) {
  frag_color = color * vec4(1.0, 1., 1.0, opacity);
  tex_coord0 = uvs;
  vec4 new_pos = vec4(pos.xy, 0.0, 1.0);
  gl_Position = projection_mat * modelview_mat * new_pos;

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
We are only going to modify the vertex shader today, the fragment shader will stay the same.

First, let's introduce the new vColor attribute:

```glsl
/* vertex attributes */
attribute vec2     pos;
attribute vec2     uvs;
attribute vec4     vColor;
```
Now, we modify the main so that frag_color takes into account our vColor:
```glsl
void main (void) {
  frag_color = vColor * color * vec4(1.0, 1., 1.0, opacity);
  tex_coord0 = uvs;
  vec4 new_pos = vec4(pos.xy, 0.0, 1.0);
  gl_Position = projection_mat * modelview_mat * new_pos;

}
```
New shader:

```glsl
---VERTEX SHADER---
#ifdef GL_ES
    precision highp float;
#endif

/* Outputs to the fragment shader */
varying vec4 frag_color;
varying vec2 tex_coord0;

/* vertex attributes */
attribute vec2     pos;
attribute vec2     uvs;
attribute vec4     vColor;

/* uniform variables */
uniform mat4       modelview_mat;
uniform mat4       projection_mat;
uniform vec4       color;
uniform float      opacity;

void main (void) {
  frag_color = vColor * color * vec4(1.0, 1., 1.0, opacity);
  tex_coord0 = uvs;
  vec4 new_pos = vec4(pos.xy, 0.0, 1.0);
  gl_Position = projection_mat * modelview_mat * new_pos;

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

