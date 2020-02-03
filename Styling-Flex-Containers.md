### flex-direction - Creating Row and Column Layouts
- All the child elements inside a Flexbox are not going to listen to what you tell them by a float.

main-axis => horizontal
flex-direction: row (default)
flex-direction: row-reverse

main-axis => vertical
flex-direction: column
flex-direction: column-reverse

### justify-content - Justifying Items Along the Main Axis
- justify-content property work on the main axis.

justify-content: flex-start (default) => align left or right based on flex-direction and never changes order of element.
justify-content: flex-end => align left or right based on flex-direction and never changes order of element.
justify-content: center => center the element.
justify-content: space-around => space evenly between elements.
justify-content: space-between => space evenly between elements as well as remove start and end spaces.


**Use flexboxfroggy.com site to learn Flexbox interactively with examples.

### align-items - Aligning Items Along the Cross Axis
align-items: stretch (default) => stretch the element to its parent height.
align-items: flex-start => align top of the cross axis.
align-items: flex-end => align end of the cross axis.
align-items: center => center the cross axis.
align-items: baseline => to keep baseline same for all elements event their font size etc are different.