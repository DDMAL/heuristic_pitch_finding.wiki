`Heuristic Pitch Finding` is comprised by two separate Rodan jobs.

## `Miyao Staff Finding`
Given an image, this job identifies horizontal lines and then does its best to interpret where staff groupings might exist. Then it outputs its findings into a `JSOMR` file.

### Input - Image
The input should be an image of staves. For convenience, the input accepts rgb, greyscale, or one-bit .png images, although all images are binarized so the type does not have an effect.

### Settings
#### Number of Lines
This property determines the number of lines the Miyao staff finding algorithm will expect to form a single staff. A value of 0 allows the algorithm to automatically determine this number, although it is unrecommended if the number is known and consistent among all lines. 

| Type    | Min | Max | Default |
|---------|-----|-----|---------|
| Integer |   0 |   8 |     4   |
