## Transformation
It's done with transform matrix in Transformation Node.


### Rotation
One way to do this is to create input parameter in your graph - _float1_ with _angle type_

Create empty function in transformation matrix, add Get Float node, set it to the Rotation param, and simply connect your input to the _rotation matrix_, set is as the output. That's it.

The other way is to make it straightforward. Create input parameter in your graph - _float1_ with _slider type_.
'''
Rotation matrix:
|cos  sin|
|-sin cos|
'''
> In SD 2018 the Normal Transform couldn't rotate normals properly, but in 2019 it has the option "Normals Affected by Scale and Skew", so you can do the same with exposing normal rotation.

_a gif with normal rotation here_

### Scale
create a Scale param

matrix for scale looks like this:
| 1 0 |
| 0 1 |
it means that we have to pull our Scale param into 1st input of the vector_to_float2 and second input of vector_to_float_4 nodes: