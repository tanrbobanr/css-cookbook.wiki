There are two main ways to represent length: **absolute** and **relative**.

### Absolute
Absolute lengths are measured in pixels (1/96th of an inch):
```css
{
    font-size: 10px;
}
```
### Relative
Relative lengths can be represented in a few different ways:

#### Percentage
```css
{
    width: 50%;
}
```
#### Em
which is a unit equivalent to the element's font size
```css
{
    font-size : 14px;
    width     : 5em;
}
```
In the above case, `5em` would be equavlent to `70px`.