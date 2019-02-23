Explanations taken from [Pluralsight](https://app.pluralsight.com/library/courses/best-practices-angular/)
## Example 1
Original:
`this.currentUser.classes.push(classId);`

Immutable:
`this.currentUser = Object.assign({}, this.currentUser, {classes: this.currentUser.classes.concat([classId])});`

"Using the Object. assign to basically create a new object with all the properties from the currentUser object, and then we're replacing the classes property with a new array that was created using the concat array function. The concat function is like push, except that it accepts an array and adds all the items from the array, and it returns a new array instead of mutating the existing array."

***
## Example 2

Original:
` this.currentUser.classes = this.currentUser.classes.filter(c => c.classId !== classId);`