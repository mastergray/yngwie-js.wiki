Extends [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) class for handling yngwie.js errors.

### Properties

Property|Type|Description
--------|----|-----------
msg | STRING | Message of error
data | STRING | Data that caused error

<a id="error" />

### CONSTRUCTOR :: STRING, * -> yngwieError
Creates instance of YngwieError with given message and data. Any value passed as "data" will be stored as a STRING.

```javascript
// Creates new yngwieError instance:
let error = new Yngwie.Transfrom("Something Failed", thisFailed);
```

<a id="error_log" />

### yngwieError.log :: VOID -> VOID
Consoles out error message, error stack, and what data was passed to yngwieError when exception was thrown.

```javascript
// From /test/example3.html

try {
  let node = Yngwie.Node.init(1000);
} catch (err) {

  err.log();

  /*

    What shows in console:

    Error: Value of YngwieNode must be STRING
    at new YngwieNode (main.js:15)
    at example3.html:177
    What Failed:  1000 (main.js:14)

  */

}
```