Welcome to the GPAC wiki!

*Implementing an algorithm is just work to do, but playing around with own ideas can be great fun, though.*

GIF is a lossless graphics file format but limited to 256 colours. Therefore, when converting a 24-bit-truecolour image to GIF, a colour-reduction has to be applied to the image first, so that it uses at most 256 colours.

Reducing the number of colours of an image takes two steps:

- find the most important colours
- replace all other colours 'in some way' with those 'important colours'



For the first step, GPAC uses an interpretation of the [Median cut algorithm](https://github.com/Moon70/GPAC/wiki/Colour-quantizing).

The second step either replaces all colours with 'the closest colour of the generated colour palette (step 1)', which is called 'no dithering', or applies a dithering algorithm.
Please see [colour replacing](https://github.com/Moon70/GPAC/wiki/Colour-replacing) for further information.