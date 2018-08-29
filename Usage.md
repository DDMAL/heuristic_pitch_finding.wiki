`heuristic-pitch-finding` adds two Rodan jobs

---

## Miyao Staff Finding
Given an image, this job identifies horizontal lines and then does its best to interpret where staff groupings might exist. Then it outputs its findings into a `JSOMR` file.

### Inputs
**Image** - a .png image of staves  
For convenience, the input accepts rgb, greyscale, or one-bit .png images. All images are binarized before staff finding so the input type does not have an effect.

### Outputs
**JSOMR** - a [`JSOMR`](https://github.com/DDMAL/JSOMR2MEI/wiki/JSOMR) file that contains `page` and `staves`

### Settings
**Number of Lines** -  *The number of lines per staff*  
A value of 0 means this will be automatically detected from the image. However if the number of lines per staff is known and consistent, it is always better to specify.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer |  0  |  8  |    4    |

**Interpolation** - *Whether or not to interpolate missing points on each line*  
By default, the staff finding algorithm returns a list of a list of points that form each line in a staff. However the number of points may sometimes differ between lines. This is often caused in the staff layer during a pixelwise classification by neumes that leave holes on lines they were ontop of.

This only becomes a problem for the pitch finding algorithm which requires that each line in a staff must have the same number of points. Thus, an additional interpolation stage can be enabled to create phantom points for this purpose. If interpolation is disabled, the output staves will contain only points found in the image.

| Type    |  Default |
|:-------:|:--------:|
| Boolean |  True    |

---

## Heuristic Pitch Finding
Given a `JSOMR` file that contains `page` and `staves`, and a classified [`gamera_xml`](https://gamera.informatik.hsnr.de/docs/gamera-docs/xml_format.html) file, this job calculates the pitch information for each glyph and outputs a `JSOMR` file that contains `glyphs`, `page` and `staves`.

### Inputs
**JSOMR** - a [`JSOMR`](https://github.com/DDMAL/JSOMR2MEI/wiki/JSOMR) file that contains `page` and `staves`  
This will be the output of a Miyao Staff Finding job. It is not possible to run pitch finding without first running staff finding.

**Classified Components** - A classified GameraXML file  
The classification spec used does not have any effect on pitch finding.

### Outputs
**JSOMR** - a [`JSOMR`](https://github.com/DDMAL/JSOMR2MEI/wiki/JSOMR) file that contains `glyphs`, `page` and `staves`  
The pitch of each glyph corresponds to the y-position of the leftmost piece of the glyph. This means that for a complex neume shape, the pitch will be for its initial neume component. Relative pitches for multi-pitch glyphs will be calculated during mei generation.

### Settings
**Discard Size** - *The minimize size glyph to accurately find a pitch for*  
If the height or width of a glyph is less than this number of pixels, that glyph is ignored.

|  Type   | Min | Max | Default |
|:-------:|:---:|:---:|:-------:|
| Integer |  5  |  25 |    12   |
