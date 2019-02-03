# Creating Copies of Arrays

As opposed to numeric and string variables, when an array variable is assigned to another variable, the newly assigned variable contains a reference, and not a copy, of the original array. This means editing the new variable (adding, removing elements) will also update the original array.

There are several methods we can use to create a true independent copy of an array.

## .slice()

```javascript
    names2 = names.slice();
```

## Array spread operator

```javascript
    names2 = [...names];
```

## .concat()

```javascript
    numbers2 = [].concat(numbers);
```

## Array.from()

```javascript
    numbers2 = Array.from(numbers);
```

# Creating Copies of Objects

The same behavior observed in arrays applies to objects. There are a few ways to copy an object in javascript

## Object.assign()

```javascript
    ads2 = Object.assign({}, ads);
```

## Object spread operator

```javascript
address2 = {...address};
```

Object.assign() and the Object spread operator will only generate copies of first-level elements in an object (shallow copies). Further depth levels will use references of the original object.

## JSON.parse+JSON.stringify

```javascript
    people2 = JSON.parse(JSON.stringify(people));
```

[Source](https://flaviocopes.com/how-to-clone-javascript-object/)