### Creating a scene in Scorpion:
Creating a scene is **super** easy in Scorpion. With only one line of code, it is possible to create a scene, camera, and renderer and attach them to the body of your webpage. This page will walk you through using the `spnScene()` function and all of its abilities.

Input parameters:

`spnScene(alias, dyn, fov, x, y, z, backgroundColor)`

- `alias` - true/false - enables or disables antialiasing within the renderer
- `dyn` - true/false - enables or disables renderer scaling when the window size changes
- `fov` - number - camera field of view
- `x` - number - camera position on the x axis
- `y` - number - camera position on the y axis
- `z` - number - camera position on the z axis
- `backgroundColor` - color - the background color of the scene

### Created objects

spnScene - the scene to attach things to

spnRenderer - the renderer

spnCamera - the camera