### Color
Coloring text can simply be done using the `color` property and takes any standard color value.

### Font Family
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

### Font size
Can be set with the `font-size` property and uses length values.

### Font style
Can be set with the `font-style` property.
```yaml
normal|italic|oblique[ {degree}]
```

### Font variant
Can be set with the `font-variant` property.
```yaml
normal|small-caps|inherit
```

### Font weight
```yaml
generic : normal // same as 400
        : bold // same as 700
        : lighter
        : bolder

{INT 1:1000}|generic
```
### `font` (property)
The font can be set using the CSS shorthand property `font` and can be used to set multiple font properties with a single line.
```yaml
[ {style}||{variant}||{weight}||{stretch}]? {size} [/{line-height}]? {family} *[,{family}]?
```