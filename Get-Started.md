# installation

### CDN
```html
<script src="https://cdn.skypack.dev/@unsetsoft/ryunix" type="module"></script>

```

# API

## .load(fn)

If the DOM is ready, run the function, otherwise wait until it is ready and then run the function.

```javascript
_r().load(() => {
   _r("nav").addClass("active")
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
const { tag } = _r('#hot').getDataSet()
```

## .getDataSets()

Same has `.getDataSet()` but, this get data from all elements.

```javascript
const { tag } = _r('button').getDataSets()
```

## .removeChildrens()

It removes all the children of the element.

## .hasClass(className)

This function returns true if the element has the class, and false if it doesn't.

```javascript
if (_r("nav").hasClass("active")){
  console.log("The nav is actived!")
}

```

## .toggleClass(className)

If the element has the class, remove it. If it doesn't have the class, add it.

## .style(obj / string, value)
If the first argument is a string, then set the style property of the element to the value of the second argument. If the first argument is an object, then set the style property of the element to the value of the object.

```javascript

_r("#box").style("opacity", 0.5)

// _r("#box").style("width", "200px")
/* _r("#box").style({
   width : "200px",
   height: "200px",
   background: "red"
})
*/
```

## .append(child)
The append function takes a child element and appends it to the current element. 

```javascript

const p = document.createElement("p")
_r("div").append("Hello world!",p)

```

## .remove()

The remove() function removes the element from the DOM.

## .useStore()

The function returns a new instance of a Store object with a specified value and hooks it. @param [val=null] - The val parameter is an optional initial value that can be passed to the Store constructor. If no value is provided, the store will be initialized with a null value.

```javascript
let [counter, setCounter] = _r().useStore(0);
_r("#count").insertTXT(`${counter}`);

_r("#increment").event("click", () => {
  counter++;
  setCounter(counter);
  _r("#count").insertTXT(`${counter}`);
});
```




***




# API Animate
With this, each element can have a predefined animation or create a custom one.

## .animate().fadeIn(opt)
Display the matched elements by fading them to opaque.

## .animate().fadeOut(opt)

Hide the matched elements by fading them to transparent.

## .animate().anime(keyframes, opt)

The animate function takes two arguments, keyframes and opt, and returns the element with the animation applied.

> The param `opt` is optional. but if is passed is an object with `duration` and  `iterations`

### Examples
```javascript
_r("div").animate().fadeIn({
         duration: 400,
         iterations: 1
})

_r("div").animate().fadeOut({
         duration: 400,
         iterations: 1
})

_r('#box').animate().anime([
   {transform: 'rotate(360deg)'}
])
```


***


# API Remote

this uses fetch, so the options are the same as fetch. However, method is already included by default; the other fetch options such as body, headers, mode etc. are available for inclusion. [Fetch options](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#supplying_request_options)

## .remote(url).get(options)

```javascript
 const r = await _r().remote("https://api.sampleapis.com/coffee/hot").get();
```

## .remote(url).post(options)

```javascript
 const r = await _r().remote("https://api.sampleapis.com/coffee/hot").post();
```

## .remote(url).put(options)

```javascript
 const r = await _r().remote("https://api.sampleapis.com/coffee/hot/1").put();
```

## .remote(url).delete(options)

```javascript
 const r = await _r().remote("https://api.sampleapis.com/coffee/hot/1").delete();
```

