In D3 you are using enter, update and exit to create elements, update elements or remove elements from your visualization.
- The enter selection contains placeholder elements for any new elements.
- The update selection contains existing elements that have had their __data__ attributes updated.
- The exit selection which are the remaining elements that have not had their __data__ attributes updated.

## The enter selection
For the following example, I will use the following data:
```js
myData = [{
  firstName: Giovanni,
  surName: Kaaijk
}, {
  firstName: John,
  surName: Doe
}]
```
The following pattern is often used:
```js
svg.selectAll('Element')
  .data(myData)
  .enter()
  .append('text')
  .text((d) => { return 'Hello ' + d.firstName });
```
The element usually is a rect, circle or text element, but this can also be a class or id.
MyData is often an array of objects, containing data that belongs to a single element.
D3 checks how many items the MyData array contains, creating an element for each item, in this case a text element containing Hello + firstname.
Since the selectAll(Element) selection created an empty selection, the update and exit selections will be empty if used.

## Update
After this function has been run, elements will have been created in the svg. If we want to change these elements when their data changes, we use the following pattern:
```js
// First we create the elements (shown above)
svg.selectAll('Element')
  .data(myData)
  .enter()
  .append('text')
  .text((d) => { return 'Hello ' + d.firstName })

// Then we select these elements, bind new data and change the text value of these elements
svg.selectAll('Element')
  .data(myData)
  .enter()
  .selectAll('text')
  .text((d) => { return 'hello ' + d.surName })
```
First we select the same elements that we created above, then we rebind the data and change the first name for each element to the surname.

## Exit
For this example, we change the value of our first person in the data:
```js
myData[0].firstName = Foo
```
Now the first element of our array has changed, the second element has not. If we rerun the code shown above, we will enter the exit selection. The exit selection selects every element that has not been changed.
```js
// We run the same code as before, since we want to change the first name that we just changed
svg.selectAll('Element')
  .data(myData)
  .enter()
  .selectAll('text')
  .text((d) => { return 'hello ' + d.firstName })
// We now enter the exit selection, here 'John Doe' is selected because his data has not been changed. Then we remove the element from the visualization. remove() removes every element that has been selected.
  .exit()
  .remove()
```
Usually when you are using exit(), you also use remove() to remove these objects.