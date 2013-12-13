## Valid colors

It is based on the HSV (hue, saturation, value) color's components. We modifie each component until find a valid contrast. 

Subjectively and after many tests, we have identified one constraint : the hue, saturation and brightness step in one loop. We have decided that a step is 10 percent for each component. 

The hue must be betwwen 0 and 360. The saturation and brightness between 0 and 100 percent.

For example : a color with this components : Hue (36), Saturation (32%), Brightness (45%), can modifie to obtain : Hue (72), Saturation (42%), Brightness (55%) or Hue (0), Saturation (22%), Brightness (35%), etc.

Then, we test the contrast between each modified with the no change color. If the contrast is valid, the modified color is given on the results table.


## Valid colors and very close to initial color

It is based on the RGB (red, green, blue) color's components. We modified each component until find a valid contrast. Like the first algorithm, we modifie each component until find a valid contrast.

The red, green and blue values must be betwwen 0 and 255.

For this algorithm, after many tests, we have identified several constraints :
* The component's step in one loop. We have decided that a step is one by one for each component.
* The max move for one component. We have decided to limit the maximum move 60.
* The hue bounder. Its target is to limit the hue. If you color to modifie is blue, we don't want to suggest a green.