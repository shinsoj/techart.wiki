Houdini
======

- Some tricks to know - [HOUDINI BAG OF TRICKS](https://houdinitricks.com/houdini-bag-of-tricks/)
- [Points and Verts and Prims](http://www.tokeru.com/cgwiki/index.php?title=Points_and_Verts_and_Prims)

VEX basics
------

- SideFX Documentation about [VEX](https://www.sidefx.com/docs/houdini/vex/snippets.html).
- Series of lessons about VEX: [JoyOfVex](http://www.tokeru.com/cgwiki/index.php?title=JoyOfVex)
- [Vex Attributes vs Variables](https://houdinitricks.com/vex-attributes-vs-variables/)
- [Few gotchas when writing vex](https://houdinitricks.com/few-gotchas-when-writing-vex/)

Attributes have @ before the name. Each statement must end with a semicolon (;). To get the attribute, type:

```csharp
@Cd = @N; //  Cd for color and N for normal
@Cd = @N.y; // take only y (green channel) of the normal
@Cd = set (1,0,0); // set the value for each channel manually
```

To define your own attribute it works the same:

```csharp
@my_attribute = 1;
```

The attribute by default is `float`. For other types, write the appropriate prefix:

```csharp
v@vector_attribute = {1,2,3}; // curly braces for numbers

i@integer_attribute = 2;

p@quaternion_attribute;  // quaternion
3@matrix_attribute; // 3x3 matrix

3@my_matrix = ident(); // you defined an identity matrix, so you can see nine matrix attributes in your Geometry Spreadsheet
```

> Don't forget telling the type when acessing your custom attribute as well, not only when defining it, or Houdini will treat is as a float any way.


Use __set()__ to define varying attributes:
```csharp
v@vector_attribute = set(N.x,0,1);
```

Defining __variable__:
```
matrix3 my_matrix = ident(); // create identity matrix, variable
```

### Wrangle UI Controls

- SideFX Documentation about [Spare Parameters](https://www.sidefx.com/docs/houdini/network/spare.html).

```Ruby
@scale_control = ch('scale');
```

In "Edit parameter interface" you can set the paramentera as you need, for example if you set the vector attribute:

```Ruby
v@my_color = chv('color_sampler');
```
Then go to parameter interface, choose your parameter, change Type to Color and Show Color as "RGB Sliders"



Math : Vectors
------

- Good video on [Vectors](https://www.youtube.com/watch?v=tnDqwcNG20Y)

Vectors do not have position, showing relative differences between things, magnitude and direction:

- __Magnitude__ is the length of the vector.
- __Direction__ is which way the vector is pointing.

3D vector is `float3` value [x, y, z]

__Negating__ a vector:

```
-[x y z] = [-x -y -z]
-[2 0 -5] = [-2 0 5]
```

__Multiplying__ a vector by a scalar:

```
a[x y z] = [ax ay az]
2[1 3 0] = [2 6 0]
```

Vector __magnitude__ (length):

```
||v|| = sqrt(square(vx) + square(vy) + square(vz))
```

__Normalizing__ a vector (normalized vector = vector / magnitude):
```
unit v = v / ||v||
```

### Dot product

```
a ⋅ b = [a1 a2 a3] ⋅ [b1 b2 b3] = a1b1 + a2b2 + a3b3

[2 1 5] ⋅ [0 3 2] = 0 + 3 + 10 = 13
```
```
a ⋅ (b + c) = a ⋅ b + a ⋅ c
```

* The result of the dot product is negative if the vectors point in a direction greater than pi/2 radians (90 degrees).
* If the dot product is zero the two vectors are orthogonal (perpendicular)
* If the vectors are unit length and the result of the dot product is 1, the vectors are equal.

With the dot product you can find the __angle between two vectors__:
```

```

__Back-face detection__ is simply the dot product of the surface normal against incoming light:
```
N ⋅ L = (N.x ⋅ L.x) + (N.y ⋅ L.y) + (N.z ⋅ L.z)
```


Vector __Cross Product__:

```
|x1|   |x2|   |y1z2 - z1y2|
|y1| x |y2| = |z1x2 - x1z2|
|z1|   |z2|   |x1y2 - y1x2|
```
The cross product creates a vector perpendicular to the original two vectors.

__Angle__ between two unit vectors:

```
θ = arccos(unit a ⋅ unit b)
```

### So what can we do with all that?

Set normals along curve:

```ruby
v@along_curve = normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum));
@N = v@along_curve;
```


__Tangent__:
```ruby
v@tangent_vector = (normalize(normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum)) + normalize(point(0, "P" , @ptnum) - point(0, "P" , @ptnum - 1))));

@N = v@tangent_vector;
```

Having normal along curve and tangent we can get the perpendicular vector (up vector) using the cross product. Set it to absolute to get positive direction only.

```ruby
v@along_curve = normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum));

v@tangent_vector = (normalize(normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum)) + normalize(point(0, "P" , @ptnum) - point(0, "P" , @ptnum - 1))));

@N = abs(normalize(cross(v@tangent_vector, v@along_curve)));
```

We may now get the perpendicular vector to the tangent and up vectors, this one will always point outside the spline. You can build a spiral staircase with that, for example.

```ruby
v@along_curve = normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum));

v@tangent_vector = (normalize(normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum)) + normalize(point(0, "P" , @ptnum) - point(0, "P" , @ptnum - 1))));

v@up_vector = abs(normalize(cross(v@tangent_vector, v@along_curve)));

@N = cross(v@up_vector, v@tangent_vector);
```

Find __angle__:

```ruby
v@unit_a = normalize(point(0, "P" , @ptnum - 1) - point(0, "P" , @ptnum));
v@unit_b = normalize(point(0, "P" , @ptnum + 1) - point(0, "P" , @ptnum));

@angle = degrees(acos(dot(v@unit_a, v@unit_b)));
```

### Visualizers

To visualize our vectors, RMB on Vizualizers > press on the plus (+) icon in Scene group, choose Marker and set it's style to `Vector` and attribute as your attribute name, in our case there are `tangent_vector` and `up_vector`, you can see kind of individual coordinate guides at each point now:




Matrices
------

Matrix from N and Up vectors
```ruby
matrix3 matrx = ident();
matrx = maketransform(@N,@up);
```

Quaternion from matrix:
```ruby
@orient = quaternion(matrx);
```

Matrix 4x4 from quaternion:
```
4@myTransform = qconvert(@orient);
```

* [Read about quaternions](http://www.tokeru.com/cgwiki/index.php?title=JoyOfVex17)
* [3blue1brown - What are quaternions](https://www.youtube.com/watch?v=d4EgbgTm0Bg)
