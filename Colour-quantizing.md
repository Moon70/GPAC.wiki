### Median cut algorithm

24-bit truecolour means we have 8 bit for each colour component Red/Green/Blue.

Now imagine a cube with three axis R/G/B instead of X/Y/Z.

We put all pixel of an image into that cube, and while doing so, we notice the lowest and highest value of each component (R/G/B).

Next is to check, which is the longest axis. Let´s say it´s red, meaning that the value 'highestRed-lowestRed' is bigger than both 'highestGreen-lowestGreen' and 'highestBlue-lowestBlue'.

We calculate the centre of this axis and split this first cube into two new cubes, putting all pixel 'lower than the centre of the axis' in one and all other pixel in the other.

Now we have two new cubes, the very first one is no longer needed. 

After repeating this procedure, we get 4, then 8, then 16, then 32, then 64, then 128, then 256 cubes.

For each of those 256 cubes, we calculate the average colour of all contained pixel.

That´s it, we´ve got the 256 colour palette needed to convert a 24-bit truecolour image to GIF format.



#### Additional notes

Of course, a cube can only be split in two new cubes, if it contains at least two colours (pixel).

So i added a check 'only split a cube if it contains at least two colours'.

When playing around with a series of different images, i noticed that i get better results when splitting only cubes containing at least 100 colours.

Next, i tried even higher values. At 500 colours, i noticed that some images looked the same, some a little better, and some a little worse.

At the moment, i use 'the square root of the number of unique colours' which gives best result at least for all of my test images.







