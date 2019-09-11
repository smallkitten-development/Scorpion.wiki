# Using the `spnLight()` function.

You can use the `spnLight()` function to add lights to your scene. Currently, there are three light types available to choose from: Ambient, Directional, and Point. The differences for each type of light is explained well [here](https://threejs.org/docs/#api/en/lights/Light) in the three.js documentation.

`spnLight(type, color, x, y, z, intensity, shadow);`

Ambient lighting does not require setting a position, and it lights every object within your scene equally. The `shadow` variable is a true/false value that tells the engine if objects hit by the light should cast shadows,

If you set up your scene right using ambient lighting, you should see this:

![lighting example image](https://cdn1.imggmi.com/uploads/2019/9/10/d04708d7003b0e31199f5a87a86a2f93-full.png)