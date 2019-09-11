# Using the spnCube() function
Creating an untextured cube is easy with the `spnCube()` function. Using this function, you can draw a textureless cube fast and easy. You can create cubes with either a basic, lambert, or phong material and a static color using this function.

`spnCube(material, color, length, width, depth, x, y, z, wireframe)`

The currently available materials in Scorpion are basic, lambert, and phong. You can find out the differences between these materials by reading [this article](https://threejsfundamentals.org/threejs/lessons/threejs-materials.html).

If you set up your scene right using a basic material and an ambient lightm you should see a cube.

![example scene function](https://cdn1.imggmi.com/uploads/2019/9/10/6331c7f8ff758f430024e2faf93de800-full.png)

### Cube Names

These are the names of cubes that you may need for adding animation to them:

* spnBasicCube
* spnLambertCube
* spnPhongCube
