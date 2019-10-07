* [Transformation](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#transformation)
    * [Rotation](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#rotation)
    * [Scale](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#scale)
    * [Shearing (Skew)](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#shearing-skew)
* [Crop & Offset](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#crop--offset)

## Transformation
It's done with transform matrix in Transformation Node.


### Rotation
One way to do this is to create input parameter in your graph - _float1_ with _angle type_.

Create empty function in transformation matrix, add Get Float node, set it to the Rotation param, and simply connect your input to the _rotation matrix_, set is as the output. That's it.

The other way is to make it straightforward. Create input parameter in your graph - _float1_ with either _angle type_ or _slider type_.

```
Rotation matrix:
| cosθ  sinθ |
| -sinθ cosθ |
```

> Keep in mind that the matrix rotates in the counterclockwise direction, it's considered as the positive. You should inverse the angle input if you want it to rotate clockwise.

Create empty function in transformation matrix, add Get Float node, set it to the Rotation param, create cosine and sine nodes, cpnnect cos to the vector/vector float2 node's first input, and connect sine to the second, this sets first row of the matrix, then connect vector float2 output to the first input of the vector float3 node and sine multiplied by -1 to the second input. Then connect the result and cosine to the vector float4:

_image with the matrix setup here_

> In SD 2018 the Normal Transform couldn't rotate normals properly, but in 2019 it has the option "Normals Affected by Scale and Skew", so you can do the same with exposing normal rotation.

_a gif with normal rotation here_

### Scale
Now you know how to set the matrix, so to perform the other transform you simply duplicate your setup and replace the input nodes by the pattern:
```
Scale matrix:
| x 0 |
| 0 y |
where X and Y are separate sliders
but can be set as a single one as well, for the uniform scaling.
```
it means that we have to pull our Scale param into 1st input of the vector to float2 and second input of vector to float 4 nodes: _(the example setup image here)_

The confusing thing here is that scaling is done to the _transformation manipulator itself_, not to the input image, which means that the input will be scaled down on the output, instead of scaling up as you may expect. The 0,5 scale means the image scales up twice the size, the value set to 2 scales it down twice the size.

Values below zero **flip** the input image and start scaling it the same way.

### Shearing (Skew)
```
Skew matrix in X
| 1 0 |
| s 1 |
and in Y:
| 1 s |
| 0 1 |
```

## Crop & Offset

When building an atlas for example, you may need to offset the parts by proper value in pixels, while SD gives you the 0-1 slider.
```
Offset from the right edge = 0,5 - ((A + B) / C)
Offset from the left edge = -0,5 + ((A + B) / C)
* A = texture size in px divided by 2
* B = offset size in px
* C = atlas size in px
* 0,5 means the center of the texture will be on the edge of the atlas
```
for example, we have a texture width = 256, the atlas width we put it onto = 1024px,  the offset we need it to have from the left edge is 16px, so the Offset value in the Crop node would be = -0.3593.

The same thing is with the Height.
