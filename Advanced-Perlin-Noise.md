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
![Screenshot 2021-04-21 115029](https://user-images.githubusercontent.com/60900273/115534462-17071180-a298-11eb-92e9-9e93b994244c.png)