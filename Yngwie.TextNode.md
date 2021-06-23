Class that extends [Yngwie.Node](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Node) to implement a virtual text node.

## Yngwie.TextNode (YngwieNode => YngwieTextNode)
Virtual DOM Text Node that extends [YngwieNode](#yngwieNode) class

### Properties

Property|Type|Description
--------|----|-----------
_value | STRING | Text stored in node as STRING

<a id="textNode" />

### CONSTRUCTOR :: STRING -> yngwieTextNode
Creates instance of YngwieTextNode with the given STRING as it's text.

```javascript
// Create new YngwieTextNode instance with a value of "Hello World!";
let textNode = new Yngwie.TextNode("Hello World!");
```

<a id="textNode_text" />

### yngwieTextNode.text :: VOID -> STRING
Returns text stored in node.

```javascript
// Create text node:
let textNode = new Yngwie.TextNode("Hello World!");

// Returns "Hello World!"
textNode.text();
```
<a id="textNode_append" />

### yngwieTextNode.append :: STRING|yngwieTextNode -> this
Chainable method that appends STRING or stored value of another yngwieTextNode to the text stored in this text node.

```javascript
// Create some text nodes:
let a = new Yngwie.TextNode("a");
let b = new Yngwie.TextNode("b");
let c = new Yngwie.TextNode("c");
let d = new Yngwie.TextNode("d");

// Append text nodes:
a.append(b).append(c);

// Append more nodes and a STRING:
a.appends([d, "e"]);

// Returns "abcdef"
a.text();
```

<a id="textNode_render" />

### yngwieTextNode.render :: STRING|ELEMENT|VOID, OBJECT -> TEXT
Renders DOM [text node](https://developer.mozilla.org/en-US/docs/Web/API/Text_) from stored value within the given context. "Context", in this case means what's being used to initialize the TEXT node with and where to query the target if the target is a STRING. If target is UNDEFINED, the rendered TEXT node is returned. If context is UNDEFINED, then DOCUMENT is used by default.

```javascript
// Create some text nodes:
let a = new Yngwie.TextNode("a");
let b = new Yngwie.TextNode("b");
let c = new Yngwie.TextNode("c");
let d = new Yngwie.TextNode("d");

// Append text nodes:
a.appends[b,c,d];

// Creates DOM TextNode with a value of "abcd":
a.render();
```

<a id="textNode_clone" />

### yngwieTextNode.clone :: VOID -> yngwieTextNode
Creates clone of this text node.

```javascript
// Create some text nodes:
let a = new Yngwie.TextNode("a");
let b = new Yngwie.TextNode("b");
let c = new Yngwie.TextNode("c");
let d = new Yngwie.TextNode("d");

// Append text nodes:
a.appends[b,c,d];

// Create clone and append more text:
let clone = a.clone().append("e");

// Returns "abcd":
a.text()

// Returns "abcde":
clone.text();
```

<a id="textNode_init" />

### YngwieTextNode.init :: STRING -> yngwieTextNode
Static factory method for YngwieTextNode.

```javascript
// Create some text nodes and return "abcd":
Yngwie.TextNode.init("a").appends([
  "b",
  Yngwie.TextNode.init("c").append("d")
]).text();
```
