### color
Coloring text can simply be done using the `color` property and takes any standard color value.

### font-family
Can be set with the `font-family` property.
```jq
generic : serif
        : sans-serif
        : monospace
        : cursive
        : fantasy
        : system-ui
        : ui-serif
        : ui-sans-serif
        : ui-monospace
        : ui-rounded
        : emoji
        : math
        : fangsong

{name}|generic [,{name}|generic]*?
```

### font-size
Can be set with the `font-size` property and uses length values.

### font-style
Can be set with the `font-style` property.
```jq
normal|italic|oblique|oblique {degree}
```

### font-variant
Can be set with the `font-variant` property.
```jq
normal|small-caps|inherit
```

### font-weight
```jq
generic : normal // same as 400
        : bold // same as 700
        : lighter
        : bolder

{INT 1:1000 incl}|generic
```

### font
The font can be set using the CSS shorthand property `font` and can be used to set multiple font properties with a single line.
```jq
[ {style}||{variant}||{weight}||{stretch}]? {size} [/{line_height}]? {family} *[,{family}]?
```
### text-align
```jq
left|right|center|justify|inherit
```

### text-decoration
```jq
none|underline|overline|line-trhough|inherit
```

### text-indent
```jq
{LEN}
```

### text-shadow
```jq
{LEN horizontal_offset} {LEN vertical_offset} {LEN blur_radius} {CLR}
```

### text-transform
```jq
none|capitalize|uppercase|lowercase|inherit
```

### letter-spacing
```jq
{LEN}
```

### word-spacing
```jq
{LEN}
```

### Custom Fonts
Can be added using the `@font-face` at-rule, or more easily by going [here](https://fonts.google.com/), choosing a font, and adding the `<link>` to your `head` element.