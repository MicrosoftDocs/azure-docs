---
title: Bicep functions - lambda
description: Describes the lambda functions to use in a Bicep file.
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/14/2026
---
# Lambda functions for Bicep

This article describes the lambda functions to use in Bicep. [Lambda expressions (or lambda functions)](/dotnet/csharp/language-reference/operators/lambda-expressions) are essentially blocks of code that can be passed as an argument. They can take multiple parameters; the body must be a single expression, which can span multiple lines (for example, a multi-line object or array literal). In Bicep, a lambda expression uses this format:

```bicep
<lambda variable> => <expression>
```

> [!NOTE]
> The core lambda functions (`filter`, `map`, `reduce`, `sort`) require [Bicep CLI version 0.10.X or higher](./install.md), and `toObject` requires version 0.14.X or higher. Newer additions—such as `groupBy`, `mapValues`, and optional index parameters—require later Bicep CLI versions.

## Limitations

Bicep lambda function has these limitations:

- Lambda expression can only be specified directly as function arguments in these functions: [`filter()`](#filter), [`groupBy()`](#groupby), [`map()`](#map), [`mapValues()`](#mapvalues), [`reduce()`](#reduce), [`sort()`](#sort), and [`toObject()`](#toobject).
- Using lambda variables (the temporary variables used in the lambda expressions) inside resource or module array access isn't currently supported.
- Using lambda variables inside the [`listKeys`](./bicep-functions-resource.md#list) function isn't currently supported.
- Using lambda variables inside the [reference](./bicep-functions-resource.md#reference) function isn't currently supported.

## filter

`filter(inputArray, lambda expression)`

Filters an array with a custom filtering function.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputArray |Yes |array |The array to filter.|
| lambda expression |Yes |`(item[, index]) => bool` |The lambda expression applied to each input array element (with an optional zero-based `int` index). Must return a `bool`. If `true`, the item is included in the output array; otherwise, the item is discarded.|

### Return value

An array.

### Examples

The following examples show how to use the `filter` function.

```bicep
var dogs = [
  {
    name: 'Evie'
    age: 5
    interests: ['Ball', 'Frisbee']
  }
  {
    name: 'Casper'
    age: 3
    interests: ['Other dogs']
  }
  {
    name: 'Indy'
    age: 2
    interests: ['Butter']
  }
  {
    name: 'Kira'
    age: 8
    interests: ['Rubs']
  }
]

output oldDogs array = filter(dogs, dog => dog.age >=5)
output dogNameIndex array = filter(dogs, (val, i) => i < 2 && substring(val.name, 0, 1) == 'C')
```

The outputs from the preceding example:

| Name | Type | Value |
| ---- | ---- | ----- |
| oldDogs | Array | [{"name":"Evie","age":5,"interests":["Ball","Frisbee"]},{"name":"Kira","age":8,"interests":["Rubs"]}] |
| dogNameIndex | Array | [{"name":"Casper","age":3,"interests":["Other dogs"]}] |

**oldDogs** lists the dogs that are five or older; **dogNameIndex** identifies the dogs whose index number is less than two and whose name starts with the letter "C". 

```bicep
var itemForLoop = [for item in range(0, 10): item]

output filteredLoop array = filter(itemForLoop, i => i > 5)
output isEven array = filter(range(0, 10), i => 0 == i % 2)
```

The outputs from the preceding example:

| Name | Type | Value |
| ---- | ---- | ----- |
| filteredLoop | Array | [6, 7, 8, 9] |
| isEven | Array | [0, 2, 4, 6, 8] |

**filteredLoop** shows the numbers in an array that are greater than 5; and **isEven** shows the even numbers in the array.

## groupBy

`groupBy(inputArray, keySelector, [valueSelector])`

Creates an object with array values from an array, using a key-selector lambda expression and an optional value-selector lambda expression. Grouping keys are compared case-insensitively.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputArray |Yes |array |The array for grouping.|
| keySelector |Yes |`item => string` |The lambda expression applied to each input array element to compute the grouping key. Must return a `string`. Keys are grouped case-insensitively.|
| valueSelector |No |`item => any` |An optional lambda expression applied to each input array element to transform the values stored in each group's array. If omitted, the original elements are stored.|

### Return value

An object whose property values are arrays of grouped (and optionally transformed) elements.

### Examples

The following example shows how to use the `groupBy` function, both with and without the optional `valueSelector` parameter.

```bicep
var inputArray = ['foo', 'bar', 'baz']

output outObject object = groupBy(inputArray, x => substring(x, 0, 1))
output upperGrouped object = groupBy(inputArray, x => substring(x, 0, 1), x => toUpper(x))
```

The output from the preceding example:

| Name | Type | Value |
| ---- | ---- | ----- |
| outObject | Object | {"f":["foo"],"b":["bar","baz"]} |
| upperGrouped | Object | {"f":["FOO"],"b":["BAR","BAZ"]} |

**outObject** groups the array elements by their first letters, and **upperGrouped** also converts each grouped value to uppercase.

## map

`map(inputArray, lambda expression)`

Applies a custom mapping function to each element of an array.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputArray |Yes |array |The array to map.|
| lambda expression |Yes |`(item[, index]) => any` |The lambda expression applied to each input array element (with an optional zero-based `int` index), in order to generate the output array.|

### Return value

An array.

### Example

The following example shows how to use the `map` function.

```bicep
var dogs = [
  {
    name: 'Evie'
    age: 5
    interests: ['Ball', 'Frisbee']
  }
  {
    name: 'Casper'
    age: 3
    interests: ['Other dogs']
  }
  {
    name: 'Indy'
    age: 2
    interests: ['Butter']
  }
  {
    name: 'Kira'
    age: 8
    interests: ['Rubs']
  }
]

output dogNames array = map(dogs, dog => dog.name)
output sayHi array = map(dogs, dog => 'Hello ${dog.name}!')
output mapArray array = map(range(0, length(dogs)), i => {
  i: i
  dog: dogs[i].name
  greeting: 'Ahoy, ${dogs[i].name}!'
})
output mapArrayIndex array = map(dogs, (x, i) => { index: i, val: x.name})
```

The outputs from the preceding example are:

| Name | Type | Value |
| ---- | ---- | ----- |
| dogNames | Array | ["Evie","Casper","Indy","Kira"]  |
| sayHi | Array | ["Hello Evie!","Hello Casper!","Hello Indy!","Hello Kira!"] |
| mapArray | Array | [{"i":0,"dog":"Evie","greeting":"Ahoy, Evie!"},{"i":1,"dog":"Casper","greeting":"Ahoy, Casper!"},{"i":2,"dog":"Indy","greeting":"Ahoy, Indy!"},{"i":3,"dog":"Kira","greeting":"Ahoy, Kira!"}] |
| mapArrayIndex | Array | [{"index":0,"val":"Evie"},{"index":1,"val":"Casper"},{"index":2,"val":"Indy"},{"index":3,"val":"Kira"}] |

**dogNames** shows the dog names from the array of objects; **sayHi** concatenates "Hello" and each of the dog names; **mapArray** and **mapArrayIndex** create another two arrays of objects.

## mapValues

`mapValues(inputObject, lambda expression)`

Creates an object from an input object, using a lambda expression to map values.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputObject |Yes |object |The object to map.|
| lambda expression |Yes |`value => any` |The lambda expression applied to each property value of the input object (keys aren't passed to the lambda).|

### Return value

An object.

### Example

The following example shows how to use the `mapValues` function.

```bicep
var inputObject = { foo: 'foo', bar: 'bar' }

output mapObject object = mapValues(inputObject, val => toUpper(val)) 
```

The output from the preceding example is:

| Name | Type | Value |
| ---- | ---- | ----- |
| mapObject | Object | {"foo":"FOO","bar":"BAR"} |

**mapObject** creates another object with the values in upper case.

## reduce

`reduce(inputArray, initialValue, lambda expression)`

Reduces an array with a custom reduce function.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputArray |Yes |array |The array to reduce.|
| initialValue |Yes |any |Initial value.|
| lambda expression |Yes |`(cur, next[, index]) => any` |The lambda expression used to aggregate the accumulated value (`cur`), the next element (`next`), and an optional zero-based `int` index.|

### Return value

Any.

### Example

The following examples show how to use the `reduce` function.

```bicep
var dogs = [
  {
    name: 'Evie'
    age: 5
    interests: ['Ball', 'Frisbee']
  }
  {
    name: 'Casper'
    age: 3
    interests: ['Other dogs']
  }
  {
    name: 'Indy'
    age: 2
    interests: ['Butter']
  }
  {
    name: 'Kira'
    age: 8
    interests: ['Rubs']
  }
]
var ages = map(dogs, dog => dog.age)
output totalAge int = reduce(ages, 0, (cur, next) => cur + next)
output totalAgeAdd1 int = reduce(ages, 1, (cur, next) => cur + next)
output oddAge int = reduce(ages, 0, (cur, next, i) => (i % 2 == 0) ? cur + next : cur)
```

The outputs from the preceding example are:

| Name | Type | Value |
| ---- | ---- | ----- |
| totalAge | int | 18 |
| totalAgeAdd1 | int | 19 |
| oddAge | int | 7 |

**totalAge** sums the ages of the dogs; **totalAgeAdd1** has an initial value of 1, and adds all the dog ages to the initial values. **oddAge** sums the ages of dogs that are located at even indices, specifically **5** (Evie) and **2** (Indy).

```bicep
output reduceObjectUnion object = reduce([
  { foo: 123 }
  { bar: 456 }
  { baz: 789 }
], {}, (cur, next) => union(cur, next))
```

The output from the preceding example is:

| Name | Type | Value |
| ---- | ---- | ----- |
| reduceObjectUnion | object | {"foo":123,"bar":456,"baz":789} |

The [union](./bicep-functions-object.md#union) function returns a single object with all elements from the parameters. The function call unionizes the key value pairs of the objects into a new object.

## sort

`sort(inputArray, lambda expression)`

Sorts an array with a custom sort function.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputArray |Yes |array |The array to sort.|
| lambda expression |Yes |`(a, b) => bool` |The lambda expression used to compare two array elements for ordering. Must return a `bool`. If `true`, the second element is ordered after the first in the output array.|

### Return value

An array.

### Example

The following example shows how to use the `sort` function.

```bicep
var dogs = [
  {
    name: 'Evie'
    age: 5
    interests: ['Ball', 'Frisbee']
  }
  {
    name: 'Casper'
    age: 3
    interests: ['Other dogs']
  }
  {
    name: 'Indy'
    age: 2
    interests: ['Butter']
  }
  {
    name: 'Kira'
    age: 8
    interests: ['Rubs']
  }
]

output dogsByAge array = sort(dogs, (a, b) => a.age < b.age)
```

The output from the preceding example sorts the dog objects from the youngest to the oldest:

| Name | Type | Value |
| ---- | ---- | ----- |
| dogsByAge | Array | [{"name":"Indy","age":2,"interests":["Butter"]},{"name":"Casper","age":3,"interests":["Other dogs"]},{"name":"Evie","age":5,"interests":["Ball","Frisbee"]},{"name":"Kira","age":8,"interests":["Rubs"]}] |

## toObject

`toObject(inputArray, lambda expression, [lambda expression])`

Converts an array to an object with a custom key function and optional custom value function. See [items](bicep-functions-object.md#items) about converting an object to an array.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputArray |Yes |array |The array used for creating an object.|
| keySelector |Yes |`item => string` |The lambda expression used to compute each property key. Must return a `string`, and all generated keys must be **case-insensitively unique**; duplicate keys fail at deployment time (or with `BCP338` when evaluated in a `.bicepparam` file) rather than overwriting earlier entries. Use [`groupBy()`](#groupby) when multiple elements share a key.|
| valueSelector |No |`item => any` |The optional lambda expression used to compute each property value. If omitted, the array element itself is used as the value.|

### Return value

An object.

### Example

The following example shows how to use the `toObject` function with the two required parameters:

```Bicep
var dogs = [
  {
    name: 'Evie'
    age: 5
    interests: [ 'Ball', 'Frisbee' ]
  }
  {
    name: 'Casper'
    age: 3
    interests: [ 'Other dogs' ]
  }
  {
    name: 'Indy'
    age: 2
    interests: [ 'Butter' ]
  }
  {
    name: 'Kira'
    age: 8
    interests: [ 'Rubs' ]
  }
]

output dogsObject object = toObject(dogs, entry => entry.name)
```

The preceding example generates an object based on an array.

| Name | Type | Value |
| ---- | ---- | ----- |
| dogsObject | Object | {"Evie":{"name":"Evie","age":5,"interests":["Ball","Frisbee"]},"Casper":{"name":"Casper","age":3,"interests":["Other dogs"]},"Indy":{"name":"Indy","age":2,"interests":["Butter"]},"Kira":{"name":"Kira","age":8,"interests":["Rubs"]}} |

The following `toObject` function with the third parameter provides the same output.

```Bicep
output dogsObject object = toObject(dogs, entry => entry.name, entry => entry)
```

The following example shows how to use the `toObject` function with three parameters.

```Bicep
var dogs = [
  {
    name: 'Evie'
    properties: {
      age: 5
      interests: [ 'Ball', 'Frisbee' ]
    }
  }
  {
    name: 'Casper'
    properties: {
      age: 3
      interests: [ 'Other dogs' ]
    }
  }
  {
    name: 'Indy'
    properties: {
      age: 2
      interests: [ 'Butter' ]
    }
  }
  {
    name: 'Kira'
    properties: {
      age: 8
      interests: [ 'Rubs' ]
    }
  }
]
output dogsObject object = toObject(dogs, entry => entry.name, entry => entry.properties)
```

The preceding example generates an object based on an array.

| Name | Type | Value |
| ---- | ---- | ----- |
| dogsObject | Object | {"Evie":{"age":5,"interests":["Ball","Frisbee"]},"Casper":{"age":3,"interests":["Other dogs"]},"Indy":{"age":2,"interests":["Butter"]},"Kira":{"age":8,"interests":["Rubs"]}} |

## Next steps

- See [Bicep functions - arrays](./bicep-functions-array.md) for more array-related Bicep functions.
