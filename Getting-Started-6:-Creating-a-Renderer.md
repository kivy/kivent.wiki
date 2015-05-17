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