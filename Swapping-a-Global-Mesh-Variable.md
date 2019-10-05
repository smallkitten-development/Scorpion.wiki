`spnSwapGlobalFromArray(object, ID)`

This function can be used to swap the global mesh data that Scorpion functions use to modify meshes. Only the data for the most recently created created mesh type and material are stored within an objects global variable. For example, if you make two cubes using a basic material and apply an animation using the `spnAnimate()` function, only the most recently created cube will be animated.

A workaround for this problem is swapping the mesh data stored in the global variable so that the proper mesh is the one affected by the function.

Using the `spnSwapGlobalFromArray()` function requires the ID for the object you would like to replace the current global mesh with.

The ID's for each mesh are available within an array based on mesh and material type. For example, all spnBasicCube objects created with the `spnCube()` function are available using the `spnBasicCubeArray` array.

![array](https://i.imgur.com/eqmodUS.png)