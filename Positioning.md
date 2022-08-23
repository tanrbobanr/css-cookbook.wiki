### Floats
The `float` property allows us to take an element, remove it from the normal flow of a page, and position it to the left or right of its parent element. All other elements on the page will then flow around the floated element. The `float` property relies on having the `display` property be set to `block`. Any element (even inline-level elements, such as `span`) that is floated will have its `display` property set to `block`.
Below are the valid options for floats:
1. `left`
2. `right`

If we want more than two columns, all elements that you want to have side-by-side should be floated to the same side, and have their widths account for that.
### Clearing Floats
In order to return the page back to its natural flow after some floated elements, we use the `clear` property. It has three values, `left`, `right` and `both`. `left` will clear left floats, `right` will clear right floats, and `both` will clear both left and right floats.
### Clearfix
Clearfix, or `cf`, is a way of clearing floats dynamically. More information can be found in the `Containing Floats` section [here](https://learn.shayhowe.com/html-css/positioning-content/).
### Inline block
You can also use inline-block to position elements, by setting `display` to `inline-block` and messing with the widths. By default, there is a whitespace between each inline block. To remove this, you can do the following:
```html
<section>
...
</section><!--
--><section>
...
</section>
```
or
```html
<section>
...
</section><section>
...
</section>
```
So long as there is no spaces between the end of one inline block element and the beginning of another.
### `position` property
By default, the `position` property is set to `static`. We can instead set it to `relative` or `absolute` to edit its position.

By setting it to `relative`, elements will flow around the original position as usual, but position of what is rendered will be offset (which is in the same syntax as the box model; that is, `top`, `right`, `bottom` and `left`).

By setting it to `absolute`, the element will not appear in the normal flow of the document, and the original space and position of the element will not be preserved. Absolutely positioned elements are moved in relation to their closest relatively positioned parent element. If one is not found, it is moved in relation to the `body` element instead.