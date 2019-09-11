To use Scorpion in your project, you must import it after three.js. Scorpion includes the `spnLoadThree(location)` function for loading three.js into your project without HTML, but it's unreliable.

In order to get the most consistent results, just import it into your project like you would any other library.

`<script src="scorpion.js"></script>`

Once you have both three.js and Scorpion imported into your project, you can start using scorpion in your project.

You can check if Scorpion was added to your project correctly by checking the console. You should see an output saying `scorpion x.x`. You can also check if Scorpion was added to your project by running the `exampleScene()` function, which will add a rotating wireframe cube and a light to a blank scene.

![example scene image](https://cdn1.imggmi.com/uploads/2019/9/10/6331c7f8ff758f430024e2faf93de800-full.png)

## Included engine colors

There are several colors built into the engine as variables, so they're easy to access for materials, lighting, ect.

* black
* white
* red
* orange
* yellow
* green
* blue
* purple