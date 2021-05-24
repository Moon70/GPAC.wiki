## Usage:

Quantize an image to 256 colours without dithering, and save as GIF:

```java
BufferedImage image=ImageIO.read(new File("the-image-file-to-load"));
new GPAC().quantizeColours(image,256);
ImageIO.write(image, "GIF", new File("the-GIF-file-to-save"));
```



Quantize an image to 256 colours with Floyd-Steinberg dithering, and save as GIF:

```java
BufferedImage image=new GPAC()
	.setDitheringAlgorithm(DitheringAlgorithms.FLOYD_STEINBERG)
	.quantizeColours(new File("the-image-file-to-load"),256);
ImageIO.write(image, "GIF", new File("the-GIF-file-to-save"));
```
