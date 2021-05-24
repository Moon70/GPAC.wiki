### Replacing colours

The most simple way to replace colours is just to replace each colour with the closest colour of the calculated palette.

There are images which really look better without any dithering.



### Dithering

One way of dithering is, again, replace the first pixel (top left corner) with the closest colour of the calculated palette, but to 'spread' the error (meaning the difference originalPixel - choosenPixel) to the surrounding pixel.

I´ve implemented a couple of common algorithms, in general they do all the same but how the error is spread is different.

I found this excellent site about [image dithering](https://tannerhelland.com/2012/12/28/dithering-eleven-algorithms-source-code.html) by Tanner Helland which helped me a lot to implement these algorithms:

- Floyd-Steinberg
- Jarvis, Judice and Ninke
- Stucki
- Atkinson
- Burkes
- Sierra
- Two-Row-Sierra
- Sierra Lite



