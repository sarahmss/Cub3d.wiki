# Raycasting

Raycasting is a rendering technique to create a 3D perspective in a 2D map.

***

### Basic Idea:
* Map is a 2D square grid
* Either grid can be 0: no wall or 1: Wall
* For every pixel in screen, send out a ray that starts at the players's position and depend on both:
    1. Player's looking direction
    2. x-coordinate of the screen

![image](https://user-images.githubusercontent.com/62228465/177057377-c0c3ac07-0c16-475a-a08d-e5c1fdb62e79.png)

### Attributes
1. Player's height
   * half of the wall height 
2. Player's field of vision (FOV)
   * determines how wide the player sees the world in front of him/her.
3. Player's position
   * To put the player inside the world, we need to define the player's x and y coordinates.
4. Projection plane's dimension
   * to project what the player sees into the projection plane we can use a 320X200 rectangle
5. Relationship between player and project plane
![FOV](https://user-images.githubusercontent.com/62228465/177058325-405c60dc-19c1-4936-b93b-360ab296e195.jpeg)




***
### Useful links
[Raycasting.pdf](https://github.com/sarahmss/Cub3d/files/8992694/Cub3d_220627_110029.pdf.PDF)
