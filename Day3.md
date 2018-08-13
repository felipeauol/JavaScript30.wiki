
# CSS Variables

- CSS variables are entities defined by CSS authors that contain specific values to be reused throughout a document.

## Declaring a variable

```css
element {
  --main-bg-color: brown;
}
```

## Using a variable

```css
element {
  background-color: var(--main-bg-color);
}
```

## Values in JavaScript

Custom variables can be used like any other variable in JavaScript

```javascript
// get variable from inline style
element.style.getPropertyValue("--my-var");

// get variable from wherever
getComputedStyle(element).getPropertyValue("--my-var");

// set variable on inline style
element.style.setProperty("--my-var", jsVar + 4);
```

# \<html> (root) element

The HTML \<html> element represents the root (top-level element) of an HTML document, so it is also referred to as the root element. All other elements must be descendants of this element.

# Arrays vs Node Lists

- NodeList objects are collections of nodes such as those returned by properties such as Node.childNodes and the document.querySelectorAll() method

- Although NodeList is not an Array, it is possible to iterate on it using forEach(). It can also be converted to an Array using Array.from()

# Dataset element

The dataset property on the HTMLElement interface provides read/write access to all the custom data attributes (data-*) set on the element.

## Examples

```html
<div id="user" data-id="1234567890" data-user="johndoe" data-date-of-birth>John Doe</div>
const el = document.querySelector('#user');
```

```html
// el.id == 'user'
// el.dataset.id === '1234567890'
// el.dataset.user === 'johndoe'
// el.dataset.dateOfBirth === ''

// set the data attribute
el.dataset.dateOfBirth = '1960-10-03'; 
// Result: el.dataset.dateOfBirth === 1960-10-03

delete el.dataset.dateOfBirth;
// Result: el.dataset.dateOfBirth === undefined

// 'someDataAttr' in el.dataset === false
el.dataset.someDataAttr = 'mydata';
// Result: 'someDataAttr' in el.dataset === true
```