

In any 2D plan, if we connect two points (x0, y0) and (x1, y1) we get a line segment. In computer graphics, we can't draw a line without the coordinate of each point who composes it.

![line](https://user-images.githubusercontent.com/62228465/174505285-f487ed73-2d8f-474e-bcd7-472ae7acc12f.gif)
To calculate the intermediate points we can use an algorithime.
Some assumptions to keep algorithm simple:
1. Lines are drwaned left --to--> right
2. xi < xf and yi < yf
2. 0 < m < 1 ; f(x) = mx + b 

### Digital Differential Analyzer

1.  given  (xi, yi) and (xf, yf) define dx and dy
`dx = xf - xi;` 
`dy = yf - yi;`

2. choose the number of steps to put pixel
`    steps = max(abs(dx), abs(dy));`

3. Calculate increment for each step
`x_inc = dx / (float)steps`
`y_inc = dy / (float)steps`

4. Use a function to put pixels 
 `for (int i = 0; i <= steps; i++)
{
    putpixel (round(X),round(Y),WHITE);
    X += Xinc;
    Y += Yinc;
}`

### Brasenham's line algorithm
1. Always increase x by 1 and choose if keep in y or go to y + 1 this means
> from any position (Xk, Yk) we need to choose (based in point that is closer to the original line) between (Xk + 1, Yk) and (Xk + 1, Yk + 1)
![image](https://user-images.githubusercontent.com/62228465/174507093-b6d0df0e-7fa0-47e3-ad14-29bad84f304a.png)

