## Flip
The flip module is a module which flips a coin and returns `heads` or `tails`.

**Example**:

```js
// Import module
const { flip } = require("easyscriptjs");

// Generate a result
const result = flip();

// Log result to console
console.log(result);
// tails
```

## Log
The log module lets you use a shortened version of `console.log` in Node.js. It also supports variables as well.

**Examples**:

Text:

```js
// Import module
const { log } = require("easyscriptjs");

// Logs text to console
log("Hello World");
// Hello World
```

Variable:

```js
// Import module
const { log } = require("easyscriptjs");

// Text to be logged
const text = "Hello World";

// Logs the "text" variable to console
log(text);
// Hello World
```

## ID
The id module generates a random id with the specified length.
  - Max length: `64`

**Example**:

```js
// Import module
const { id } = require("easyscriptjs");

// Generate an id with a length of 24
const newId = id(24);

// Logs id to console
console.log(newId);
// 4uqv9ahgcafo8gnw415surtz
```

## Print
The print module allows you to use `console.log` as if it was Python. It also supports variables as well.

**Examples**:

Text:

```js
// Import module
const { print } = require("easyscriptjs");

// Logs the text to console
print("Hello World");
// Hello World
```

Variable:

```js
// Import module
const { print } = require("easyscriptjs");

// Text to be logged
const text = "Hello World";

// Logs the "text" variable to console
print(text);
// Hello World
```

## Random
The random module allows you to generate a random number. By default the highest number is `100`, but you can change that by specifying a number in the function. The highest number supported is `2,147,483,647` as that is the 32-bit integer limit.

**Examples**:

Without Input:

```js
// Import module
const { random } = require("easyscriptjs");

// Generates a result from 1-100
const result = random();

// Generates a random number from 1 to 100 (the default)
console.log(result);
// 48
```

With Input:

```js
// Import module
const { random } = require("easyscriptjs");

// Generates a random number from 1 to 30
const result = random(30);

// Logs the result to console
console.log(result);
// 26
```

## Types
The types module has multiple submodules which convert one type to another.

### boolToNum
The boolToNum submodule converts a boolean into a number.

**Examples**:

true:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert true to number
const result = util.boolToNum(true);

// Log result to console
console.log(result);
// 1
```

false:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert false to number
const result = util.boolToNum(false);

// Log result to console
console.log(result);
// 0
```

### boolToStr
The boolToStr submodule converts a boolean into a string.

**Examples**:

true:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert true to number
const result = util.boolToStr(true);

// Log result to console
console.log(result);
// 'true'
```

false:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert false to number
const result = util.boolToStr(false);

// Log result to console
console.log(result);
// 'false'
```

### numToBool
The numToBool submodule converts a number into a boolean.

**Examples**:

0:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert 0 number to boolean
const result = util.numToBool(0);

// Log result to console
console.log(result);
// false
```

1:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert 1 number to boolean
const result = util.numToBool(1);

// Log result to console
console.log(result);
// true
```

### numToStr
The numToStr submodule converts a number into a string.

**Example**:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert 10 number to a string
const result = util.numToStr(10);

// Log result to console
console.log(result);
// '10'
```

### strToBool
The strToBool submodule converts a string into a boolean.

**Examples**:

true:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert "true" string to boolean
const result = util.strToBool("true");

// Log result to console
console.log(result);
// true
```

false:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert "false" string to boolean
const result = util.strToBool("false");

// Log result to console
console.log(result);
// false
```

### strToNum
The strToNum submodule converts a string into a number.

**Example**:

```js
// Import util
const { util } = require("easyscriptjs");

// Convert "10" string to a number
const result = util.numToStr("10");

// Log result to console
console.log(result);
// 10
```

## Util
The util module has useful utilities to make your code faster and easier to use.

### removeDuplicates
The removeDuplicates module removes duplicates and cleans up arrays

**Example**:
```js
const dirtyArray = [
    ""/** Empty string */,
    "I am a string", "I am a string", /* Duplicate strings */
    0, 0, -50, -50, 5, 5 /** Numbers */,
    [1, "Another string", 5], [10, [44]],/** Arrays */
    {}, /** Empty objects */,
    { key: "value", key2: "value 2" }, /** Object */
    () => { }, /** Functions  */
    , null /** Null */
    , undefined /** Undefined */
]

// Log to console
console.log(removeDuplicates(dirtyArray, true, true["numeric", "lengthwise", "alphabetic"]))
// Clean falsy values, delete useless data, retrieve data from arrays and sort then remove duplicates
// ['I am a string', -50, 0, 1, 5, 'Another string', 10, 44, { key: 'value', key2: 'value 2' }]

// Log to console
console.log(removeDuplicates(dirtyArray, false, false, "none")) 
// Sames as console.log(removeDuplicates(dirtyArray))
// Remove duplicate values only

// [ '', 0, 'I am a string', -50, 5, [1, 'Another string', 5], [10, [44]], {}, undefined, { key: 'value', key2: 'value 2' }, [Function(anonymous)], null ]
```

## UUID
The UUID module allows you to generate an ID using the format: `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`.

**Example**:

```js
// Import module
const { uuid } = require("easyscriptjs");

// Generate ID
const result = uuid();

// Log result to console
console.log(result);
// a807a029-ff82-4fb1-b353-c1d91266dfce
```