### Creating a wall in Scorpion
You can create a floor using the `spnWall()` function.

Input parameters:

`spnWall(material, width, height, x, y, z, xRotate, yRotate, triangles, clr, wirefrm, objectName)`

- `material` - basic/lambert/phong - the type of material you want applied to your wall plane
- `width` - number - width of your wall plane
- `height` - number - length of your wall plane
- `x` - number - the position of your wall plane on the x axis
- `y` - number - the position of your wall plane on the y axis
- `z` - number - the position of your wall plane on the z axis
- `xRotate` - number - the rotation of the wall on the x axis
- `yRotate` - number - the rotation of the wall on the y axis
- `triangles` - number - the number of triangles in your wall mesh
- `clr` - color - the color of the material applied to your wall plane
- `wirefrm` - true/false - enable/disable wireframe
- `objectName` - string - name of your wall plane