Binds event listener for a specific event to an instance of [YngwieElement](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Element)

### Properties

Property|Type|Description
--------|----|-----------
_evtName | STRING | Event to listener for
_fns| [(EVENT, ELEMENT) -> VOID] | Array of functions used by the listeners bound to the stored event when this listener is rendered

<a id="listener" />

### CONSTRUCTOR :: STRING, [(EVENT, ELEMENT -> VOID)] -> yngwieListener
Creates instance of YngwieListener with the given event name and array of functions to bind to that event.

```javascript
// Creates new yngwieListener instance that binds the given functions to a "click" event with instance is rendered:
let listener = new Yngwie.Listener("click", [
  function (evt, elem) {
    console.log(this); // Consoles context of listener at time of render
  },
  function (evt, elem) {
      console.log(elem); // Consoles ELEMENT this listener is bound to at time of render
    }
  }
]);
```
<a id="listener_add" />

### yngwieListener.add :: (EVENT, ELEMENT -> VOID) -> this
Chainable method for adding a function to the listener of the event stored by this listener.

```javascript
// Create a listener:
let listener = new Yngwie.Listener("click");

// Add listeners:
listener.add(function (evt, elem) {
  console.log(this); // Consoles context of listener at time of render
}).add(function (evt, elem) {
  console.log(elem); // Consoles ELEMENT this listener is bound to at time of render
});
```

<a id="listener_clone" />

### yngwieListener.clone :: VOID -> yngwieListener
Creates a clone of this listener, including all of the functions to bind to this listener when the listener is rendered.

```javascript
// Create a listener:
let listener = new Yngwie.Listener("click", [
  function (evt, elem) {
    console.log(this); // Consoles context of listener at time of render
  }
]);

// Clones first listener and adds second handler:
let listener2 = listener.clone().add(function (evt, elem) {
    console.log(elem); // Consoles ELEMENT this listener is bound to at time of render
});
```

<a id="listener_render" />

### yngwieListener.render :: ELEMENT, OBJECT -> ELEMENT
Creates event listener and binds it to given DOM ELEMENT, calling function of listener in given context. "Context", in this case means the context in which the function of the listener is called in. If context is UNDEFINED, function is called in the context of the ELEMENT the listener is bound to. If function of listener is an arrow function, then that function is called in the context of WINDOW.

```javascript
// Create a listener:
let listener = new Yngwie.Listener("click", [
  function (evt, elem) {
    console.log(this); // Consoles context of listener at time of render
  },
  function (evt, elem) {
    console.log(elem); // Consoles ELEMENT this listener is bound to at time of render
  }
]);

// Create an element:
let div = Yngwie.Element("DIV", {"id":"test"});

// Render element:
let body = Yngwie.Element.renderTo("body", [elem]);

// Initialize listener by binding to BODY and calling from DIV
listener.render(body, div);
```

<a id="listener_init" />

### YngwieListener.init :: STRING, [(EVENT, ELEMENT -> VOID)] -> yngwieElement
Static factory method for YngwieListener.

```javascript
// Create an element:
let div = Yngwie.Element("DIV", {"id":"test"});

// Render element:
let body = Yngwie.Element.renderTo("body", [elem]);

// Create and intialize listener:
Yngwie.Listener.init("click").add(function (evt, elem) {
  // Console element if event target has same id as bound yngwieElement:
  if (evt.target.hasAttribute("id")) {
    if (evt.target.getAttribute("id") === this.getAttribute("id")) {
      console.log(elem);
    }
  }
}).render(body, div);
```
