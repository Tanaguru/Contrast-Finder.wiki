## What is Tanaguru Contrast Finder ?

There are lot of tools to find a good contrast on the web, but no one to suggest valid contrasts.

Tanaguru Contrast Finder is a tool which compute the contrast between two colors (a background and a foreground) and check if the contrast is valid.

When the contrast is not valid, the main target is to suggest for webdesigners, professionals e-accessibility or others some correct color contrasts.

## How to use this tool ?

The user interface is very simple ! We want to provide users a simple experiment.

So, the interface is just a form, with only five fields.

* The foreground

It is the text color. You can fill this field with an hexadecimal value.
i.e. #AABBCC color (Note that #ABC work also, we complete automatically the field with #AABBCC)
You can use this field also without the '#'character, so FFF or FFFFFF works perfectly !
On the right of the field, you can see a preview of the color.

* The background

It is the background color.
This field work as the foreground field.

* Component to edit

It is either the foreground or the background. Default is the foreground.
The component you choose will be modified until we founded a valid color.
The other color won't change.

* The ratio

If you don't know the signification of each ratio (3, 4.5, 7) and you can not choose the contrast, see the explanations on this websites :

http://www.w3.org/TR/WCAG20/#visual-audio-contrast-contrast

http://www.w3.org/TR/WCAG20/#contrast-ratiodef

http://www.w3.org/TR/WCAG20/relative-luminance.xml

* The algorythms 

The first, "valid colors" is based on the HSV (hue, saturation, value) color's components. We modified each component until found a valid color. The result is a wide range of colors.
This algorythm is very helpful if you are not sure about the hue of your initial color.

But, if you want to use your initial color, you could use ..

The second, "valid colors and very closed to initial color" is based on the RGB (red, green, blue) color's components. We modified in this case one by one each components (0 to 255). The result is a list of color close to the original color. The target is to have a valid color with a contrast the most possible close to your selected ratio (At the 0.001 range). 