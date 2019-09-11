# Using the spnScene() function

Using the `spnScene()` function is an easy and effective way to draw a scene with only one line of code. Using this function creates a scene, a renderer, and a camera and attaches them to the page. There are 5 variables that are required to use the `spnScene()` function.

`spnScene(antialias, dyn, fov, x, y, z, backgroundColor)`

* **antialalias** = true/false
* **fov** = 1-360
* **x,y,z** = camera coordinates
* **dyn** = true/false** (variable that decides whether the scene scales dynamically)
* **backgroundColor = black/white or a custom HEX code**

The names of the objects created are different from the default names normally used in three.js. The names are as follows:

* **scene** = spnCreateScene
* **renderer** = spnRenderer
* **camera** = spnCamera

### Example Usage
`spnScene(true, true, 80, 0, 0, 0, black)`
-----------------
If everything works as it should, you should have a scene that looks like this:
![example image](https://cdn1.imggmi.com/uploads/2019/5/3/59a2cb8095b13a94ff0aa33c7f60a0cd-full.png)