# Loopin elements 

## Buffer elements 
This elements read and write to a single [[Buffer]] object, mapped by the second component of their path. For instance `text/foo/` is used to render text to the [[Buffer]] named `foo`. Multiple elements can access the same [[Buffer]].
 
- [[Render]] **/render/:buffer_id/** - Render [[Layers|Layer]] to buffers. *This is the most important element in Loopin!*
- [[Buffer]] **/buffer/:buffer_id/** - Control of buffer parameters such as resolution and format.
- [[Text]] **/text/:buffer_id/** - Render text to buffers.
- [[Image]] **/image/:buffer_id/** - Load images from disk to buffers. 
- [[Save]] **/save/:buffer_id/** - Save buffers as still images to disk.

## Render elements
These elements are referenced by [[Layer]] elements, and orthogonally affect all rendering. Many [[Layer]] elements may use the same element.
- [[Mesh]] **/mesh/:mesh_id/** - Lists of vertices and indices, which may be 3D models. 
- [[Shader]] **/shader/:shader_id/** - GLSL shaders.

## Global elements
These elements control the global operation of the Loopin device outside of rendering.
- [[Clock]] **/clock/** - Control of time and frame parameters.
- [[Input]] **/input/** - Mouse, keyboard and touch inputs.
- [[OSD]] **/osd/** - On-screen display.
- [[Show]] **/show/** - Which buffer to show on screen.
- [[Window]] **/window/** - Window parameters such as window size, title and fullscreen.

