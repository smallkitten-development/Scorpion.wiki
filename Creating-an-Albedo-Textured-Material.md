# Using the `spnStandardTextureLoader()` to create custom materials with an albedo texture map.
This function can be used to create custom basic, lambert, and phong materials with custom albedo maps.

`spnStandardTextureLoader(material, texture, object)`

Currently, this is just for applying albedo maps to materials. A better material creation function will be added later.

This the object variable applies the custom material to the global mesh stored in the global variable. You can read more about this [here.](https://github.com/smallkitten-development/Scorpion-Engine/wiki/Swapping-a-Global-Mesh-Variable)