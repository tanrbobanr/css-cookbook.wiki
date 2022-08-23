### Floats
The `float` property allows us to take an element, remove it from the normal flow of a page, and position it to the left or right of its parent element. All other elements on the page will then flow around the floated element. The `float` property relies on having the `display` property be set to `block`. Any element (even inline-level elements, such as `span`) that is floated will have its `display` property set to `block`.
Below are the valid options for floats:
1. `left`
2. `right`

If we want more than two columns, all elements that you want to have side-by-side should be floated to the same side, and have their widths account for that.