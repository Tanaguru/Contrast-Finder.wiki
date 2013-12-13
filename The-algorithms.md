## Valid colors

It is based on the HSV (hue, saturation, value) color's components. 
The hue value ranges from 0 to 360. The saturation and brightness range from 0 to 100 percent.

Every component is modified of more or less 10 percent.

```java

Color computeHsvColor(Color initialColor, Color keptColor) {
  Color modifiedColor = initialColor;

  while (modifiedColor.getHue() < 360 && modifiedColor.getHue() > 0) {
     modifiedColor.setHue += 10%
     while (modifiedColor.getSaturation() < 100 && modifiedColor.getSaturation() > 0) {
             modifiedColor = changeSaturation(modifiedColor, true);
             modifiedColor = changeSaturation(modifiedColor, false);
        while (modifiedColor.getBrightness() < 100 && modifiedColor.getBrightness() > 0) {
                modifiedColor = changeBrightness(modifiedColor, true);
                modifiedColor = changeBrightness(modifiedColor, false);
        }
     }

     modifiedColor.setHue -= 10%
     while (modifiedColor.getSaturation() < 100 && modifiedColor.getSaturation() > 0) {
             modifiedColor = changeSaturation(modifiedColor, true);
             modifiedColor = changeSaturation(modifiedColor, false);
        while (modifiedColor.getBrightness() < 100 && modifiedColor.getBrightness() > 0) {
                modifiedColor = changeBrightness(modifiedColor, true);
                modifiedColor = changeBrightness(modifiedColor, false);
        }
     }
  }
  return (modifiedColor);
}

Color changeSaturation(Color modifiedColor, boolean increment) {
  if (increment)
     modifiedColor.setSaturation() += 10%;
  else
     modifiedColor.setSaturation() -= 10%;
  testContrast(modifiedColor, keptColor);
  return modifiedColor;
}

Color changeBrightness(Color modifiedColor, boolean increment) {
  if (increment)
     modifiedColor.setBrightness() += 10%;
  else
     modifiedColor.setBrightness() -= 10%;
  testContrast(modifiedColor, keptColor);
  return modifiedColor;
}
```


Each component is modified until a valid contrast is found. 

For example : a color with this components : Hue (36), Saturation (32%), Brightness (45%), can be modifie to obtain : Hue (72), Saturation (42%), Brightness (55%) or Hue (0), Saturation (22%), Brightness (35%), etc.

Then, we test the contrast between each modified with the no change color. If the contrast is valid, the modified color is given on the results table.


## Valid colors and very close to initial color

It is based on the RGB (red, green, blue) color's components. We modified each component until find a valid contrast. Like the first algorithm, we modifie each component until find a valid contrast.

The red, green and blue values must be betwwen 0 and 255.

For this algorithm, after many tests, we have identified several constraints :
* The component's step in one loop. We have decided that a step is one by one for each component.
* The max move for one component. We have decided to limit the maximum move 60.
* The hue bounder 5%. Its target is to limit the hue. If you color to modifie is blue, we don't want to suggest a green.
* The maximum coefficient. Its target is to limit de contrast ratio. If you want a ratio 4.5, we want to suggest the best ratio at the 0.001 range.

For example : an initial color with this components : Red (35), Green (74), Blue (87) is limited between : Red (0-95), Green (14-134), Blue (27-147). The initial color's hue is 194. The hue bounder will limit the result's hue between  146 and 212 (194 +- 5%). In this example, the initial color is the foreground and its background is black, the contrast ratio is 2.1886. If you want a ratio 3, the maximum coefficient limit the result between 3 and 3.001.