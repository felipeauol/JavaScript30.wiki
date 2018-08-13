# Array Methods

## .map()

The `map` method can be called on any array and takes a callback function as an argument. This methods executes that callback for each element in the array and returns an array containing the result of each operation

The callback function takes three arguments:

1. the element of the current iteration
2. the index of that element //optional
3. the entire array `map` was called on //optional

### .map Examples

```javascript
    const array = [1,2,3,4];

    const double = array1.map( function(e,index,array) {
        return e * 2;
    });

    // double => [2,4,6,8]
```

Using arrow notation:

```javascript
    const array2 = array.map(e => e * 2);
```

## .filter()

The `filter` method returns a new array with elements that return `true` for a established condition. Like the `map` method, it takes a callback function as its first argument, which in turn takes the same three arguments as the `map` callback.

### .filter Examples

```javascript
    const array = [1,2,3,4];

    const even = array.filter( function (e) {
        return e % 2 == 0;
    });

    //  even => [2,4]
```

Using arrow notation:

```javascript
    const even = array.filter( e => e % 2 == 0);
```

## .reduce()

The `reduce` method iterates over all the elements of an array, combining them however specified in its callback function. `reduce` passes the following arguments to the callback function:

1. the current value
2. the previous value
3. the current index
4. the original array `reduce` was called on

Besides a callback, `reduce` can be passed an initial value to start off calculations. This is important since on the first iteration there is no previous value.

### .reduce Examples

```javascript
    const array = [1,2,3,4];

    const sum = array.reduce(function (current,previous) {
        return current + previous;
    }, initialValue = 0);

    //  sum => 10;
```

```javascript
    const sum = array.reduce((current,previous) => current + previous, 0)
```

## .sort()

The `sort` method sorts array elements in an alphabetical ascending order by default. Optinally, `sort` can be passed a callback function to determine how the array elements are ordered based on comparison of pairs of elements.

### .sort Examples

```javascript
    const array = ["Tina","Seth","Amy"];

    array.sort();
    // array = ["Amy","Seth","Tina"];

    const array2 = [13, 54, 245, 782, 1];

    array2.sort((a, b) => return a > b ? 1 : -1);
    //array2 = [1,13,54,245,782]
```