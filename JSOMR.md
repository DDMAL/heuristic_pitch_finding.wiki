A [JSON](http://json-schema.org/) format for temporarily storing [OMR](https://en.wikipedia.org/wiki/Optical_music_recognition) attributes of a page before [MEI](http://music-encoding.org/) generation

---

## General Structure
All JSOMR files contain one or several of the following keyword sections.


```
{
    "glyphs": [...],
    "page": {...},
    "staves": [...],
}
```

## Sections
**`glyphs`** - an array of glyph properties\
Each element contains `glyph` and `pitch` keywords as shown. `glyph` is generated from a GameraXML image, while `pitch` is constructed through the pitch finding process.

`glyph` keywords

| Keyword   | Meaning |
|-----------|---------|
| "nrows"   | glyph height in pixels |
| "ncols"   | glyph width in pixels |
| "ulx"     | x position of upper left corner in pixels |
| "uly"     | y position of upper left corner from top in pixels |
| "state"   | state of classification (`AUTO`, `MANUAL`, `UNCLASSIFIED`)|
| "name"    | class name |

`pitch` keywords

| Keyword   | Meaning |
|-----------|---------|
| "strt_pos"| on which line/space is this glyph |
| "clef_pos"| on which line/space is this glyph's clef |
| "note"    | name of pitch |
| "octave"  | octave of pitch |
| "offset"  | ulx of this glyph |
| "clef"    | which clef type determines this glyph's pitch |
| "staff"   | on which staff is this glyph



The `JSOMR` output of Heuristic Pitch Finding will contain this section. 

```
"glyphs": [
    {
      "glyph": {
        "bounding_box": {
          "nrows": 140,
          "ulx": 741,
          "uly": 599,
          "ncols": 43
        },
        "state": "MANUAL",
        "name": "clef.c"
      },
      "pitch": {
        "strt_pos": "3",
        "clef_pos": "None",
        "note": "None",
        "octave": "None",
        "offset": "741",
        "clef": "None",
        "staff": "1"
      }
    },
    {
      "glyph": {
        "bounding_box": {
          "nrows": 44,
          "ulx": 884,
          "uly": 643,
          "ncols": 41
        },
        "state": "MANUAL",
        "name": "neume.punctum"
      },
      "pitch": {
        "strt_pos": "7",
        "clef_pos": "7",
        "note": "c",
        "octave": "3",
        "offset": "884",
        "clef": "clef.c",
        "staff": "1"
      }
    },
]
```

**`page`** - attributes of the original image

The `JSOMR` output of Miyao Staff Finding will contain this section. 

```
"page": {
    "bounding_box": {
      "nrows": 6993,
      "ulx": 0,
      "uly": 0,
      "ncols": 4414
    },
    "resolution": 0.0
}
```

**`staves`** - an array of staff properties


The `JSOMR` output of Miyao Staff Finding will contain this section. 

```
"staves": [
    {
      "staff_no": 1,
      "line_positions": [
        [
          [
            754,
            499
          ],
          [
            755,
            497
          ],
          [
            840,
            497
          ],
          [
            1050,
            495
          ],
          [
            1261,
            495
          ],
          [
            1471,
            497
          ],
          [
            1539,
            499
          ]
        ],
        [
          [
            754,
            553
          ],
          [
            755,
            551
          ],
          [
            840,
            551
          ],
          [
            1050,
            549
          ],
          [
            1261,
            549
          ],
          [
            1471,
            551
          ],
          [
            1539,
            553
          ]
        ],
        [
          [
            754,
            607
          ],
          [
            755,
            605
          ],
          [
            840,
            605
          ],
          [
            1050,
            603
          ],
          [
            1261,
            603
          ],
          [
            1471,
            605
          ],
          [
            1539,
            607
          ]
        ],
        [
          [
            754,
            660
          ],
          [
            755,
            659
          ],
          [
            840,
            659
          ],
          [
            1050,
            659
          ],
          [
            1261,
            659
          ],
          [
            1471,
            659
          ],
          [
            1539,
            659
          ]
        ],
        [
          [
            754,
            730
          ],
          [
            755,
            728
          ],
          [
            840,
            728
          ],
          [
            1050,
            721
          ],
          [
            1261,
            720
          ],
          [
            1471,
            719
          ],
          [
            1539,
            718
          ]
        ],
        [
          [
            754,
            791
          ],
          [
            755,
            791
          ],
          [
            840,
            790
          ],
          [
            1050,
            781
          ],
          [
            1261,
            781
          ],
          [
            1471,
            781
          ],
          [
            1539,
            782
          ]
        ],
        [
          [
            754,
            853
          ],
          [
            755,
            853
          ],
          [
            840,
            852
          ],
          [
            1050,
            843
          ],
          [
            1261,
            843
          ],
          [
            1471,
            843
          ],
          [
            1539,
            844
          ]
        ],
        [
          [
            754,
            915
          ],
          [
            755,
            915
          ],
          [
            840,
            914
          ],
          [
            1050,
            905
          ],
          [
            1261,
            905
          ],
          [
            1471,
            905
          ],
          [
            1539,
            906
          ]
        ]
      ],
      "bounding_box": {
        "nrows": 188,
        "ulx": 754,
        "uly": 603,
        "ncols": 785
      },
      "num_lines": 4
    }
]
```