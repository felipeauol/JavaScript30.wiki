# Array Methods

## .some()

The `some()` method tests whether at least one element in the array passes the test implemented by the provided function.

The callback function takes three arguments:

1. the element of the current iteration
2. the index of that element //optional
3. the entire array `some` was called on //optional

`some()` returns true if the callback function returns a truthy value for any array element; otherwise, false.

## .every()

The `every()` method tests whether all elements in the array pass the test implemented by the provided function. It takes the same arguments as `.some()` but only returns true if all the array elements meet the condition specified in the callback function.

## .find()

The `find()` method returns the value of the first element in the array that satisfies the provided testing function. Otherwise `undefined` is returned.

## .findIndex()

The `findIndex()` method returns the index of the first element in the array that satisfies the provided testing function. Otherwise `-1` is returned.