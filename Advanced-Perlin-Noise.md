## Introduction
Starting off with this project my first goal was to understand the inner workings of the 'Advanced Perlin Noise' algorithm since this would act as input for my 'Marching Cubes' algorithm.
Now, this noise acts as a scalar field meaning that it associates a scalar value for each point in space. The idea behind this is to then set a surface value (a value that basically acts as a threshold to consider what values are considered to be either inside or outside the shape) and then use Marching Cubes to assemble that shape.

### Small note aside
I will go through the individual points that make up this algorithm showing it in code but bear in mind that I will cut a little shorter on the theory, since there many great sources that explain all of this in a much greater detail way beyond what I am capable of here. You can also just go to the sources
page and use the same sources I used, they are all great!

## Implementation

Starting off, I want to get a single value for a point in 3D space. So my input will be a 3D vector. It is important to understand that this algorithm works based on unit cubes (a cube with x,y,z being 1). So the first thing I do is to take that 3D coordinate, limit it to a range between 0-255 and get the integer part of the coordinate, which basically acts as the coordinate for the unit cube. This looks like this:                         
![Screenshot 2021-04-21 115029](https://user-images.githubusercontent.com/60900273/115534462-17071180-a298-11eb-92e9-9e93b994244c.png)

I then extract the coordinates inside the unit cube. It's the location of the coordinate within the cube itself, which is basically the decimal place of the coordinate.
![Screenshot 2021-04-21 115622](https://user-images.githubusercontent.com/60900273/115534990-a01e4880-a298-11eb-9e32-87ad4606d3f0.png)

Next, I put the previously mentioned coordinates inside a fade function, which is basically an ease-curve to create smoother results and not just use plain linear interpolation.
![Screenshot 2021-04-21 115953](https://user-images.githubusercontent.com/60900273/115539639-7ddaf980-a29d-11eb-99ec-0243347ec698.png)

After this I put the integer coordinates of all 8 points of the unit cube in a hash function, to retrieve a pseudorandom value for all points. The hash function uses a permutation table, which is a table of 256 numbers all between 0-255. This means that for all 256 units in space this function will repeat the same 'random' series. The hash function used for this algorithm can be seen in the picture below.                                   
![Screenshot 2021-04-21 122815](https://user-images.githubusercontent.com/60900273/115539645-7fa4bd00-a29d-11eb-91a9-5b48aeaa2462.png)

Once I've obtained these hash values in use a GradientVector function to receive a so-called 'Gradient Vector'. These gradient vectors are vectors from the center of the cube to all 12 edges of the cube. They look like this (1,1,0), (-1,1,0), (1,-1,0), (-1,-1,0), (1,0,1), (-1,0,1), (1,0,-1), (-1,0,-1), (0,1,1), (0,-1,1), (0,1,-1), (0,-1,-1). Next, I calculate the vectors from the specific point of the cube to the coordinate inside the unit cube. Then I calculate the dot product of the gradient vector and the vector to the coordinate inside the cube, which gives me the final influence value of that vertex. While I am here I want to mention a small 'weirdness' I've encountered while writing this: it's said that this algorithm returns values between -1 and 1, yet I can theoretically have a value inside the cube of (0.99, 0.99, 0.99), then this is put in the dot product using a gradient vector. Now using the example gradient vector (1,1,0) and the coordinate mentioned before this will give me a value of 1.98. I fixed this by normalizing the value, but it definitely got me wondered.

Now that I have all eight influence values I lerp them together using the influence values and lerp them by the values I put into the Fade function previously (so the eased values), which then give me the final value for that point.
![Screenshot 2021-04-21 121724](https://user-images.githubusercontent.com/60900273/115539653-816e8080-a29d-11eb-8401-9115458344fb.png)