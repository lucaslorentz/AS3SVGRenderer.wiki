
**Accessing Elements**<br>
Every svg container has the methods: getElementAt, and numElements. Using that you can iterate through the children of an element.

If you want to do that on a SVGDocument, it would be:
```
for(var i = 0; i < document.numElements; i++){
     var element = document.getElementAt(i);
     //do something with element
}
```
It is like a tree, not a flat list. To visit all elements, you will need to do a recursive function.
