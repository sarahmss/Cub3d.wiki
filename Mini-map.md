###  Mini map
before we start 3D raycasting, we must know how our map looks. Besides that, move in 2D plane is quite easier than in 3D. So for,  to draw a mini map first we have to parse it and converts in a int matrix. Given a map, we can put it in a `int **cub_map` with height and width. To see this as a 2D plane we can represent each element 
![image](https://user-images.githubusercontent.com/62228465/178037705-19a19e14-f131-455c-ba30-4789f02fa04d.png) of matrix as square with ![image](https://user-images.githubusercontent.com/62228465/178037887-af54031d-6987-47fe-b465-1fea75b16413.png).
To draw it using minilibx we will draw a square in a img using brasenham to draw lines. `void	render_map(int **cub_map, int w, int h, t_image *img)`

### Player

`typedef struct s_player` <br/>
`{`<br/>
`    t_point	pos;`<br/>
`    double	radius;`<br/>
`    double	rotation_angle;`<br/>
`    int		move_speed;`<br/>
`    double	rotation_speed;`<br/>
`}				t_player;`<br/>
Now we have a map rendered we can put a player in game. Here we will draw a circle with minilibx puting pixels based in  circuference formula ![circuference](https://user-images.githubusercontent.com/62228465/178039581-2ae8c1cc-8799-4d0e-b1a1-5dcc91c03001.png) where ![image](https://user-images.githubusercontent.com/62228465/178039947-98feda3f-5ec6-4d18-b693-4867243cac10.png) corresponds to the position of N, S, W or E given in .cub file. Besides that, we can also draw a vector direction which indicates for where our player is moving for. 
![image](https://user-images.githubusercontent.com/62228465/178041900-bb81b579-d238-42d2-916c-17ed58655b4e.png) where ![image](https://user-images.githubusercontent.com/62228465/178041969-4347814a-dedd-4b16-8833-1aa3cd0f60c7.png) it is the rotation angle.

To update player position we must know in each direction we are moving. This info is stored in `double rotation_angle` whcih can decrease or increase as fast as `double rotation_speed`

![map](https://user-images.githubusercontent.com/62228465/178038583-ece7b924-214f-425c-87e4-71a35799669a.png)  ![mini_map](https://user-images.githubusercontent.com/62228465/178040888-5e4f6ec1-9a5c-45d9-a694-a36b31e655fd.gif)
### Rays
1. Calculate the number of rays 
![num_rays](https://user-images.githubusercontent.com/62228465/178158645-b780824a-2167-491b-bbd4-d5bbb387290a.jpeg =100x20)


![casting](https://user-images.githubusercontent.com/62228465/178158247-43ea25a0-e9a1-4db6-8a4f-12be6b4af08d.gif)





