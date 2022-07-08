###  Mini map
before we start 3D raycasting, we must know how our map looks. Besides that, move in 2D plane is quite easier than in 3D. So for,  to draw a mini map first we have to parse it and converts in a int matrix. Given a map, we can put it in a `int **cub_map` with height and width. To see this as a 2D plane we can represent each element 
![image](https://user-images.githubusercontent.com/62228465/178037705-19a19e14-f131-455c-ba30-4789f02fa04d.png) of matrix as square with ![image](https://user-images.githubusercontent.com/62228465/178037887-af54031d-6987-47fe-b465-1fea75b16413.png).
To draw it using minilibx we will draw a square in a img using brasenham to draw lines. `void	render_map(int **cub_map, int w, int h, t_image *img)`

### Player

Now we have a map rendered we can put a player in game. Here we will draw a circle with minilibx puting pixels based in  circuference formula ![circuference](https://user-images.githubusercontent.com/62228465/178039581-2ae8c1cc-8799-4d0e-b1a1-5dcc91c03001.png) where ![image](https://user-images.githubusercontent.com/62228465/178039947-98feda3f-5ec6-4d18-b693-4867243cac10.png) corresponds to the position of N, S, W or E given in .cub file.

![map](https://user-images.githubusercontent.com/62228465/178038583-ece7b924-214f-425c-87e4-71a35799669a.png)  ![mini_map](https://user-images.githubusercontent.com/62228465/178040888-5e4f6ec1-9a5c-45d9-a694-a36b31e655fd.gif)






