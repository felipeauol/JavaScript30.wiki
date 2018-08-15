# Flex Model

## Definition

`flex` causes the element that it applies to to become a flex container, and the element's children to each become a flex item. The items then participate in flex layout, and all of the properties defined in the [CSS Flexible Box Layout Module](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout) may be applied.

## Two Axis

When working with flexbox you need to think in terms of two axes — the main axis and the cross axis. The main axis is defined by the flex-direction property, and the cross axis runs perpendicular to it.

The main axis is defined by flex-direction, which has four possible values:

- row
- row-reverse
- column
- column-reverse

If you choose `row` or `row-reverse`, your main axis will run along the row in the inline direction.

If you choose `column` or `column-reverse` and your main axis will run from the top of the page to the bottom — in the block direction.

### Properties applied to flex items

To have more control over flex items we can target them directly. We do this by way of three properties:

- flex-grow     // causes the item to stretch and take up any available space on that axis, or a proportion of the available space if other items are allowed to grow too

- flex-shrink   // if flex-shrink is set to a positive integer the item can become smaller than the flex-basis.
- flex-basis    // the flex-basis is what defines the size of that item in terms of the space it leaves as available space.

You will very rarely see the `flex-grow`, `flex-shrink`, and `flex-basis` properties used individually; instead they are combined into the `flex` shorthand, which defines each property in that respective order.