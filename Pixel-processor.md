[Pixel processor](https://docs.substance3d.com/sddoc/pixel-processor-172825311.html) allows you to execute a custom [function](https://docs.substance3d.com/sddoc/functions-129368080.html) for every pixel.

Press **Ctrl+E** with the Node selected to enter the node Edit, or Press the Edit button in the node's parameters.

Output type depends on Node's Color Mode Parameter:
* float4 for color
* float1 for grayscale

**Sampler node** is used to get the input image. It has the `float2` Position input and it outputs RGBA values as XYZW. You can extract a value with **Swizzle node**, for example you want to take G channel for further modifications, plug in the Swizzle and set it to `Y`.

`$pos` gives the X and Y of a current pixel (remember that PP runs in parallel for each pixel). It serves as UV-coordinates.

