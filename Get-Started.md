# installation

### CDN
```html
<script src="https://cdn.jsdelivr.net/gh/Neyunse/kquery/dist/kquery.browser.min.js"></script>
```

### npm / yarn

```
coming soon
```

# API

## .load(fn)

If the DOM is ready, run the function, otherwise wait until it is ready and then run the function.

```javascript
_k().load(() => {
   _k("nav").addClass("active")
})
```

## .getElements()

It returns a NodeList of all the elements that match the selector.

## .getElement()

The function getElement() is a method of the class ElementHandler. It returns the single element.

## .event(event, callback)

The event function takes two arguments, the first being the event type and the second being the callback function. The event function then returns the event listener.

## .insertHTML(html)

The function takes a string of HTML as an argument, and inserts it into the innerHTML of each element in the collection.

## .disableElement(boolean)

The function takes a boolean as an argument. this add disable state to the element.

## .addClass(className)

It adds a class to the element.

## .removeClass(className)

The function removes a class from the element.

## .replaceClass(className, newClassName)

This function replaces the class name of the element with the new class name

## .getDataSet()

This function returns the dataset of the single element.

```javascript
const { tag } = _k('#hot').getDataSet()
```

## .getDataSets()

Same has `.getDataSet()` but, this get data from all elements.

```javascript
const { tag } = _k('button').getDataSets()
```

## .removeChildrens()

It removes all the children of the element.

## .hasClass(str)

This function returns true if the element has the class, and false if it doesn't.

```javascript
if (_k("nav").hasClass("active")){
  console.log("The nav is actived!")
}

```

# API Remote

this uses fetch, so the options are the same as fetch. However, method is already included by default; the other fetch options such as body, headers, mode etc. are available for inclusion. [Fetch options](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#supplying_request_options)

## .remote(url).get(options)

```javascript
 const r = await _k().remote("https://api.sampleapis.com/coffee/hot").get();
```

## .remote(url).post(options)

```javascript
 const r = await _k().remote("https://api.sampleapis.com/coffee/hot").post();
```

## .remote(url).put(options)

```javascript
 const r = await _k().remote("https://api.sampleapis.com/coffee/hot/1").put();
```

## .remote(url).delete(options)

```javascript
 const r = await _k().remote("https://api.sampleapis.com/coffee/hot/1").delete();
```

