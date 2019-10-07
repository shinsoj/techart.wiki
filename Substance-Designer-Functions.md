* [Transformation](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#transformation)
    * [Transform matrix](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#transform-matrix)
        * [Rotation](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#rotation)
        * [Scale](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#scale)
        * [Shearing](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#shearing-skew)

* [Crop](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#crop)
    * [Transform matrix](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#transform-matrix-1)
        * [Fixed aspect ratio](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#fixed-aspect-ratio-crop)
        * [Image size](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#image-size-dependency-on-the-crop-area-size)
    * [Offset](https://github.com/shinsoj/tools/wiki/Substance-Designer-Functions#offset)

# Transformation
It has transform matrix and offset parameters.

## Transform matrix

### Rotation
One way to do this is to create input parameter in your graph - _float1_ with _angle type_.

Create empty function in transformation matrix, add Get Float node, set it to the Rotation param, and simply connect your input to the _rotation matrix_, set is as the output. That's it.

The other way is to make it straightforward. Create input parameter in your graph _float1_ with _slider type_ and max value = 360, min -360.

```
Rotation matrix (clockwise):
| cosθ -sinθ |
| sinθ  cosθ |
```

Create empty function in transformation matrix, add `Get Float` node, set it to the `Rotation` param and connect it to the `Deg_to_rad` node.

Create cosine and sine nodes and plug `Deg_to_rad` node into them, connect `cos` to the `vector float2` node's first input, and `sin` multiplied by `-1` to the second, this sets the first row of the matrix.

Same way, connect cos to the first input of the `vector float2` node and sin to the second. Then connect the results to the `vector float4`:

SD pattern looks like this:
```
 cos - | vector |
-sin - | float2 | - | vector |
                    | float4 |
 sin - | vector | - |        |
 cos - | float2 |
```
or
```
 cos - | vector |
-sin - | float2 | - | vector |
 sin -------------- | float3 | - | vector |
 cos --------------------------- | float4 |

```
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
it means that we have to pull our `Scale` param into 1st input of the `vector to float2` and second input of `vector to float 4` nodes: _(the example setup image here)_

The confusing thing here is that the transformation is done to the _transformation manipulator itself_, not to the input image, which means that the input will be _scaled down_ on the output, instead of scaling up as you may expect. The 0,5 scale means the image scales up twice the size, the value set to 2 scales it down twice the size.

But the **Crop** node does the opposite with the same setup as we did above, the input image _scales up_. We will explain this below

Values below zero _flip_ the input image and start scaling it the same way.

### Shearing (Skew)
```
Skew matrix:
| 1 y |
| x 1 |
```


# Crop

## Transform matrix

### Fixed aspect ratio crop

```
Scale matrix:
| x 0 |
| 0 y |
```

For example we have 1024x1024 image. We need to crop 2x1 piece of it, `float4 = (2 0 0 1)`. And we set some custom value `s` as the multiplier for the area scale:
```
| 2s 0  |
| 0  1s |
```
This way we have a slider, which scales the area up and down with fixed aspect ratio 2x1.

Don't forget to set the Output size to the same ratio (Input size = -1 for width)

### Image size dependency on the crop area size

To prevent the scaling up thing, and have more logical scaled down cropped image on the output we need to connect our Crop node's Output size parameter to the cropped area's multiplier we did set up in the above section. Consider the Output size parameter be relative to Input.
```
(0 0) - (x x)
x = int(ceil(s)) - 1 
s = some multiplier of the crop scale
```
Simply subtract one float2 from another. Zeros (one or both) may be replaced with extra value y = multiplier for the output size value (Input x Y), like:
```
(y 0) - (x x)
```
For example we have 1024x1024 image, we crop the area with ratio 2x1 and `multiplier = 1.46`, the output will have the Output size `Width = -2` and `Height = -1` relative to Input, which gives 256x512.

## Offset
When building an atlas for example, you may need to offset the parts by proper value in pixels, while SD gives you the 0-1 slider.
```
Offset from the right edge = 0,5 - ((A + B) / C)
Offset from the left edge = -0,5 + ((A + B) / C)
* A = texture size in px divided by 2
* B = offset size in px
* C = atlas size in px
* 0,5 means the center of the texture will be on the edge of the atlas
```
for example, we have a texture `width = 256`, the atlas `width = 1024px`,  the offset we need it to have from the left edge is `16px`, so the in the Crop node we have `Offset = -0.3593`.

The same thing is with the Height.