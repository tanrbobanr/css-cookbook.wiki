### Sides
1. `top`
2. `right`
3. `bottom`
4. `left`

### Corners
1. `top-right`
2. `bottom-right`
3. `bottom-left`
4. `top-left`

### Border styles
1. `solid`
2. `dotted`
3. `dashed`
4. `outset`
5. `inset`
6. `groove`
7. `double`
8. `ridge`

*detailed information on borders can be found [here](https://www.quackit.com/html/codes/html_borders.cfm)*
### Display
Most elements are displayed on a *new line* when they are rendered. This is the `block` display, which allows for all box properties to be used. There is also `inline`, which is displayed right next to the previous element (not on a new line). `inline-block` is like `inline`, but allows for box properties to be used.
```css
{
    display: block;
    display: inline;
    display: inline-block;
}
```

### Width & Height
```css
{
    width  : len;
    height : len;
}
```
### Margins & Padding

*`margin` can simply be replaced with `padding` in any of the below examples; they have the same value syntax. Additionally, `auto` can be used in place of any length, in which case the browser will decide a suitable margin to use.*
```css
{
    margin        : len
    margin        : top_btm_len lft_rgt_len;
    margin        : top_len rgt_len btm_len lft_len;
    margin-[side] : len;
}
```
### Borders
```css
{
    border                 : len stl clr;
    border-[side]          : len stl clr;
    
    border-style           : stl;
    border-style           : top_btm_stl lft_rgt_stl;
    border-style           : top_stl rgt_stl btm_stl lft_stl;
    border-[side]-style    : stl;
    
    border-color           : clr;
    border-color           : top_btm_clr lft_rgt_clr;
    border-color           : top_clr rgt_clr btm_clr lft_clr;
    border-[side]-color    : clr;

    border-width           : len;
    border-width           : top_btm_len lft_rgt_len;
    border-width           : top_len rgt_len btm_len lft_len;
    border-[side]-width    : len;

    border-radius          : len;
    border-radius          : toplft_btmrgt_len toprgt_btmlft_len;
    border-radius          : toplft_len toprgt_len btmrgt_len btmlft_len;
    border-<corner>-radius : len;
}
```
### Box Sizing
**Sizing options:**
- `content-box`
    The default box sizing.
- `padding-box`
    Includes padding within the width/height. Should not be used.
- `border-box`
    Includes the border and padding within the width/height. Generally the best option, as it makes calculations a bit easier (if we want our element to be 400 pixels wide, it will remain 400 pixels wide no matter our border or padding sizes).

**Sizing keywords for specific browsers:**
```css
{
    -webkit-box-sizing: siz; /* Chrome and Safari */
       -moz-box-sizing: siz; /* Firefox */
        -ms-box-sizing: siz; /* Internet Explorer */
            box-sizing: siz;
}
```