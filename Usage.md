`Heuristic Pitch Finding` is comprised by two separate Rodan jobs.

---

## `Miyao Staff Finding`
Given an image, this job identifies horizontal lines and then does its best to interpret where staff groupings might exist. Then it outputs its findings into a `JSOMR` file.

### Input
##### Image
The input should be an image of staves. For convenience, the input accepts rgb, greyscale, or one-bit .png images, although all images are binarized so the type does not have an effect.

### Output
###### JSOMR
The output is a `JSOMR` file that contains `page` and `staves`. Read more about the `JSOMR` format [here](JSOMR).

### Settings
#### Number of Lines
This property determines the number of lines expected to form a single staff. A value of 0 means this will be automatically detected. However if the number of lines per staff is known and consistent across staves, it is better to specify. 

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer |  0  |  8  |    4    |

#### Interpolation
By default, the staff finding algorithm returns a list of a list of points that form each line in a staff. However the number of points may sometimes differ between lines. This is often caused in the staff layer during a pixelwise classification by neumes that leave holes on lines they were ontop of.

This only becomes a problem for the pitch finding algorithm which requires that each line in a staff must have the same number of points. Thus, an additional interpolation stage can be enabled to create phantom points for this purpose. If interpolation is disabled, the output staves will contain only points found in the image.

| Type    |  Default |
|:-------:|:--------:|
| Boolean |  True    |

---

## `Heuristic Pitch Finding`
Given a `JSOMR` file that contains `page` and `staves`, and a classified [`gamera_xml`](https://gamera.informatik.hsnr.de/docs/gamera-docs/xml_format.html) file, this job calculates the pitch information for each glyph and outputs a `JSOMR` file that contains `glyphs`, `page` and `staves`.

### Inputs
##### JSOMR
The input should be an image of staves. For convenience, the input accepts rgb, greyscale, or one-bit .png images, although all images are binarized so the type does not have an effect.

### Output - JSOMR
The output is a `JSOMR` file that contains `glyphs`, `page` and `staves`. Read more about the `JSOMR` format [here](JSOMR).
