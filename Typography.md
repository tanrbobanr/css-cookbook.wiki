### color
Coloring text can simply be done using the `color` property and takes any standard color value.

### font-family
Can be set with the `font-family` property.
```yaml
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

{name}|generic *[,{name}|generic]
```

### font-size
Can be set with the `font-size` property and uses length values.

### font-style
Can be set with the `font-style` property.
```yaml
normal|italic|oblique[ {degree}]
```

### font-variant
Can be set with the `font-variant` property.
```yaml
normal|small-caps|inherit
```

### font-weight
```yaml
generic : normal // same as 400
        : bold // same as 700
        : lighter
        : bolder

{INT 1:1000}|generic
```

### font
The font can be set using the CSS shorthand property `font` and can be used to set multiple font properties with a single line.
```yaml
[ {style}||{variant}||{weight}||{stretch}]? {size} [/{line-height}]? {family} *[,{family}]?
```
### text-align
```yaml
left|right|center|justify|inherit
```

### text-decoration
```yaml
none|underline|overline|line-trhough|inherit
```

### text-indent
```yaml
{LEN}
```

### text-shadow
```yaml
{LEN horizontal-offset} {LEN vertical-offset} {LEN blur-radius} {CLR}
```

### text-transform
```yaml
none|capitalize|uppercase|lowercase|inherit
```

### letter-spacing
```yaml
{LEN}
```

### word-spacing
```yaml
{LEN}
```

### Custom Fonts
Can be added using the `@font-face` at-rule, or more easily by going [here](https://fonts.google.com/), choosing a font, and adding the `<link>` to your `head` element.