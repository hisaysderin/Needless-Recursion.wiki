# Functions added in 1.0.0:

## `isEven(num: int)`
* Returns `true` if `num` is divisible by 2. Returns `false` in any other case.
* Time complexity: O(n)
* Space complexity: O(n)

## `isOdd(num: int)`
* Returns `false` if `num` is divisible by 2. Returns `true` in any other case.
* Time complexity: O(n)
* Space complexity: O(n)

## `linearSearch(inputList: list of int, inputValue: int)`
* Returns the index of `inputValue` if it is in `inputList`. Returns -1 if not.
* The classic linear search algorithm.
* Time complexity: O(n<sup>3</sup>)
* Space complexity: O(n<sup>2</sup>)

## `binarySearch(inputList: list of int, inputValue: int)`
* Returns the index of `inputValue` if it is in `inputList`. Returns -1 if not.
* The classic binary search algorithm - still faster than linear search!
* Time complexity: O(n<sup>2</sup>)
* Space complexity: O(n)

## `length(iterable: any iterable e.g. string or list)`
* Returns the number of items in `iterable`.
* Time complexity: O(n<sup>2</sup>)
* Space complexity: O(n<sup>2</sup>)

## `maximum(numA: int, numB: int)`
* Returns the larger of `numA` and `numB`.
* Time complexity: O(n)
* Space complexity: O(n)

## `minimum(numA: int, numB: int)`
* Returns the smaller of `numA` and `numB`.
* Time complexity: O(n)
* Space complexity: O(n)

## `isEqual(numA: int, numB: int)`
* Returns `true` if numA is the same as numB. Returns `false` otherwise.
* Time complexity: O(n)
* Space complexity: O(n)

## `sumList(inputList: list of addable items)`
* Returns the sum of all items in `inputList`.
* Time complexity: O(n<sup>2</sup>)
* Space complexity: O(n<sup>2</sup>)

## `rangeBetween(start: int, end: int)`
* Returns a list of numbers from `start` to `end` inclusive.
* Time complexity: O(n<sup>2</sup>)
* Space complexity: O(n)