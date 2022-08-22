A pseudo-element is a keyword added to a selector that lets you style specific parts of the elements. A list of all pseudo-elements and what they do can be found [here](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements). For example, the below would only apply styling to the first letter of every paragraph tag.
```css
p::first-letter
```
It's also important to note that only one pseudo-element may be used in a selector. For example, the below would not work:
```css
div::after::first-letter
```