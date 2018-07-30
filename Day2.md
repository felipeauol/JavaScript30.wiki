# CSS transforms

- CSS transforms is a module of CSS that defines how elements styled with CSS can be transformed in two-dimensional or three-dimensional space.

- CSS transforms are implemented using a set of CSS properties that let you apply linear transformations to HTML elements.

## Using CSS transforms

### CSS transforms properties

Two major properties are used to define CSS transforms:

- transform-origin: Specifies the position of the origin. By default it is at the center of the element

- transform: Specifies the transforms to apply to the element. It is a space separated list of transforms, which are applied one after the other

### Examples

#### Rotating

```html
<img style="transform: rotate(90deg);
            transform-origin: bottom left;"
     src="https://mdn.mozillademos.org/files/12539/Screen%20Shot%202016-02-16%20at%2015.53.54.png">
```