Defines transformations between instances of STRING, NODE, and YNGWIE

### Properties

Property|Type|Description
--------|----|-----------
_value | * | Value to transform
_type| STRING | Type of stored of value

<a id="transform" />

### CONSTRUCTOR :: NODE|STRING|yngwieNode -> yngwieTransform
Creates instance of YngwieTransform with given value. The only supported types for transformation are `STRING, NODE, and YngwieNode (or its subclasses)`.

```javascript
// Creates new yngwieTransform instance:
let transform = new Yngwie.Transfrom("<h1>Hello world!</h1>");
```

<a id="transform_toNode" />

### yngwieTransform.toNODE :: VOID -> NODE
Transforms stored value into a DOM Node. If type of stored value is UNDEFINED, then a YngwieError exception is thrown.

```javascript
// Create something to transform
let a = "<h1>Hello World!</h1>";
let b = Yngwie.Element("H2").text("Goodbye.");

// Create transforms:
let transformFromString = new Yngwie.Transform(a);
let transformFromYngwie = new Yngwie.Transform(b);

// Transform into DOM Nodes:
transformFromString.toNODE();
transformFromYngwie.toNODE();
```

<a id="transform_toString" />

### yngwieTransform.toNODE :: VOID -> STRING
Transforms stored value into a STRING. If type of stored value is UNDEFINED, then a YngwieError exception is thrown.

```javascript
// Create something to transform
let a = document.createElement("DIV");
let b = Yngwie.Element("H2").text("Goodbye.");

// Create transforms:
let transformFromNode = new Yngwie.Transform(a);
let transformFromYngwie = new Yngwie.Transform(b);

// Transform into STRINGs:
transformFromString.toSTRING(); // "<div></div>"
transformFromYngwie.toSTRING(); // "<h2>Goodbye</h2>"
```

<a id="transform_toYngiwe" />

### yngwieTransform.toNODE :: VOID -> yngiweNode
Transforms stored value into an instance of YngwieNode (or it's subclasses). If type of stored value is UNDEFINED, then a YngwieError exception is thrown.

```javascript
// Create something to transform
let a = document.createElement("DIV");
let b = "Hello World!";

// Create transforms:
let transformFromNode = new Yngwie.Transform(a);
let transformFromString = new Yngwie.Transform(b);

// Transform into YngwieNode instances:
transformFromNode.toYNGWIE();   // yngwieElement
transformFromString.toYNGWIE(); // yngwieTextNode
```

<a id="transform_init" />

### Yngwie.Transform.init :: NODE|STRING|yngiweNode -> yngwieTransform
Static factory method for YngwieTransform

```javascript
// Create transform:
let transform = Yngwie.Transform.init("<h1>Hello World</h1>");
```

<a id="transform_toNode_static" />

### YngwieTransform.toNODE :: NODE|STRING|yngiweNode -> NODE
Static method that transforms the given value into a NODE. If type of given value is UNDEFINED, then a YngwieError exception is thrown.

```javascript
// YngwieElement to transform:
let b = Yngwie.Element.init("H2").text("Goodbye.");

// Transforms into DOM Nodes:
Yngiwe.Transform.toNODE("<h1>Hello World!</h1>");
Yngwie.Transform.toNODE(b);
```

<a id="transform_toString_static" />

### YngwieTransform.toSTRING :: NODE|STRING|yngiweNode -> STRING
Static method that transforms the given value into a STRING. If type of given value is UNDEFINED, then a YngwieError exception is thrown.

```javascript
// Something to transform:
let a = document.create("DIV");
let b = Yngwie.Element.init("H2").text("Goodbye.");

// Transforms into STRINGs:
Yngiwe.Transform.toSTRING(a); // <div></div>
Yngwie.Transform.toSTRING(b); // <h2>Goodbye.</h2>
```

<a id="transform_toYngwie_static" />

### YngwieTransform.toYngwie :: NODE|STRING|yngiweNode -> yngwieNode
Static method that transforms the given value into a YngwieNode (or one of it's subclasses). If type of given value is UNDEFINED, then a YngwieError exception is thrown.

```javascript
// Create something to transform
let a = document.createElement("DIV");
let b = "Hello World!";

// Transform into YngwieNode instances:
Yngwie.Transform.toYNGWIE(a);  // yngwieElement
Yngwie.Transform.toYNGWIE(b);  // yngwieTextNode
```
<a id="transform_getType" />

### YngwieTransform.getType :: NODE|STRING|yngiweNode -> STRING|UNDEFINED
Static method that returns STRING of typename for given value. If type cannot be transformed, than UNDEFINED is returned.

```javascript
// Create something to transform
let a = document.createElement("DIV");
let b = "<h2>Hello World!";
let c = Yngwie.Element.init("H2").text("Goodbye");
let d = Yngwie.TextNode.init("Whatever.");
let e = 1000;

// Get types from values:
Yngwie.Transform.getType(a); // NODE
Yngiwe.Transform.getType(b); // STRING
Yngwie.Transform.getType(c); // YNGWIE
Yngwie.Transform.getType(d); // YNGWIE
Yngwie.Transform.getType(e); // UNDEFINED

// Transform into YngwieNode instances:
Yngwie.Transform.toYNGWIE(a);  // yngwieElement
Yngwie.Transform.toYNGWIE(b);  // yngwieTextNode
```
