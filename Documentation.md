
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

***



SVGDocument has a list of definitions. **All elements with id goes to definitions**, so, your filters will be there, inside filter collections.
You can use the following functions to retrieve them

```
//Returns a list with the ids of all definitions
listDefinitions():Vector.<String> 

//Returns if a definition with that id exist
hasDefinition(id:String):Boolean

//Returns the definition, it may be a SVGFilterCollection, SVGElement, SVGGradient
getDefinition(id:String):Object 
```

Styles are also on the SVGDocument. Take a look on those functions:
```
//Returns a list of selectors of all style declarations
listStyleDeclarations():Vector.<String> 

//Get the style declaration
getStyleDeclaration(selector:String):StyleDeclaration  
```
Each style declaration is composed by the selector and the properties.
```
rect {
     fill: #000;
}
```
Take a look on: [StyleDeclaration](https://github.com/LucasLorentz/AS3SVGRenderer/blob/master/SVGRenderer/src/com/lorentz/SVG/data/style/StyleDeclaration.as)

***
**Changing Properties**

Example:
```
var rect: SVGRect = svgDocument.getDefinition("myRectId");
rect.svgWidth = "20%";
rect.style.setProperty("fill", "#000");
```
The library will detect the changes and render again only the affected parts.