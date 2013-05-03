## Pictures Within Pictures

We started in 2 dimensions and have movedto 3 dimensions. Now we are going to move back to 2 dimensions again. This time, however, we will be putting 2D images on our 3D entities. In this tutorial, we take the box from the last tutorial and wrap it with an image. 

First, some theory. We know about shaders. We know we need to write one. So what exactly do we need to our shader? We know we will need send the vertices and , if we want lighting, the normals. But if we want to wrap our shape in a texture we also need to pass the texture and where on the texture the vertices should go.