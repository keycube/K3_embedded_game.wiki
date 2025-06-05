
For our game, we chose to display a 3D perspective of a cube seen from the inside. 
Since it's a rather simple shape to draw, we considered two approach :
- Use pre drawn bitmaps to display shapes.
- Create render on-the-go by drawing shapes (primitives)
  
### Using bitmaps

We already experimented how to use bitmaps in previous examples. So this solution is the easiest as we only need to edit images in order to alter the game look.

The main idea is to have a main background image displaying the blank cube (without any key pressed), and then drawing a smaller image for each key above the main image. This way, we can avoid to store a bitmap for each key combination.

### Using primitives

One drawback of using bitmap is, if we want to animate anything, we need several images. In this case, this means using much more memory and we are quite limited on this point.
An alternative to using prerendered bitmaps is using a library providing shape draw functions. 
Indeed, we could draw the same perspective cube shape we wanted, only by using lines during run time. 
This method has the advantage to be more flexible, as it provides the ability to "interpolate" between two images. This way we can create animations more easily just by lerping lines positions from one value to another.

## The shape drawing library

This library is quite easy to use. 
Just include the shape you want to draw, call it, and it generates a bitmap for you.
We can this in the code example `primitive_test`