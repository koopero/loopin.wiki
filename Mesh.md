# Mesh Properties

## /mesh/:meshId/mode 

### Values
- **triangles** - *default* - Draw as a series of triangles. Equivalent to `OF_PRIMITIVE_TRIANGLES`.
- **points** - Draw as a series of points. Equivalent to `OF_PRIMITIVE_POINTS`.

# Mesh Editing 

## /mesh/:meshId/index
## /mesh/:meshId/vertex

# Mesh Creation

## /mesh/:meshId/plane

Replaces the contents of the mesh with a unit plane. 

### Options 
- **cols** - *integer* - The number of columns in the plane grid. *Default: 1*
- **rows** - *integer* - The number of rows in the plane grid. *Default: 1*
- **split** - *boolean* - Whether each quad of the plane grid should have its own vertices. *Default: false*
- **weave** - *boolean* - Whether to use an alternate pattern for the plane grid. *Default: false*

### Vertex Attributes
- *x, y, z* - Position on the grid, in range ( -1, -1, 0 ) - ( 1, 1, 0 )
- *u, v* - Texture coordinates, range ( 0, 0 ) - ( 1, 1 )
- *r* - Horizontal position of vertex within quad. 0: left, 1: right, 0.5: centre ( when using weave ) 
- *g* - Vertical position of vertex within quad. 0: top, 1: bottom, 0.5: centre ( when using weave ) 
- *b, a* - Centre position of quad. Same for all vertices within quad.
- *nx* - Number of columns in plane.
- *ny* - Number of rows in plane.
- *nz* - 1.0

*Note that the values r, g, b and a will not be valid when split==false, since vertices will be shared amongst adjacent quads.*

## /mesh/:meshId/scatter

Replaces the mesh content with randomly generated points. `mode` is set to `points`

### Options 
- **count** - *integer* - The number of points to create. *Default: 256*
- **seed** - *integer* - A random seed to allow repeatable generation. If the value is less than `0`, the seed will be randomize on creation. *Default: -1*

### Vertex Attributes
- *x, y, z* - Each randomized in range -1.0 to +1.0
- *u* - 
- *v* - 
- *r, g, b* - Each randomized in range 0.0 to +1.0
- *a* - The density of the scatter: 1.0 / `count`
- *nx, ny, nz* - A random point on the unit sphere. 