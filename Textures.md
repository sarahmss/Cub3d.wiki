# Textures

### Texture mapping
To add textures in our world we will use a technique called texture mapping where we will be painting a bitmap/texture onto a surface. Here,a two-dimensional (2-D) surface, called a texture map, is "wrapped around" a three-dimensional "3D" object. Texture mapping is the electronic equivalent of applying wallpaper, paint,or veneer to a real object [1]. On the ray-casting world that we are creating, texture mapping is just a matter of scaling a slice (a column) of bitmap.

<div align="center">

![image](https://user-images.githubusercontent.com/62228465/181377121-6b46ddb3-c573-4915-85b8-8c42fb39e40e.png)
![image](https://user-images.githubusercontent.com/62228465/181378963-d901b440-813c-4562-a4e2-373f754757bb.png)

</div>

### xpm file
X PixMap (XPM) is an [image file format](https://en.wikipedia.org/wiki/Image_file_formats) used by the [X Window System](https://en.wikipedia.org/wiki/X_Window_System)[2]

### How to do that using minilibx 
First of all, minilibx has some functions

<div align="center">

|  minlibx functions |  Definition   |
| ------------------- | ------------------- |
| mlx_xpm_file_to_image           | Converts an xpm file to a new image instance.|
| mlx_xpm_to_image           | Converts xpm data to a new image instance.|

</div>

### Sources
* [1] [texture-mapping](https://www.techtarget.com/whatis/definition/texture-mapping)
* [2] [X pix map](https://en.wikipedia.org/wiki/X_PixMap)
* [3] [ray-casting-tutorial-10](https://permadi.com/1996/05/ray-casting-tutorial-10/)