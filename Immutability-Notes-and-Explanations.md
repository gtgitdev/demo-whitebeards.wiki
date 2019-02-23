Explanations taken from [Pluralsight](https://app.pluralsight.com/library/courses/best-practices-angular/)
## Example 1
Original:
```javascript
this.currentUser.classes.push(classId);
```

Immutable:
```javascript
this.currentUser = Object.assign({}, this.currentUser, {classes: this.currentUser.classes.concat([classId])});
```

"Using the Object. assign to basically create a new object with all the properties from the currentUser object, and then we're replacing the classes property with a new array that was created using the concat array function. The concat function is like push, except that it accepts an array and adds all the items from the array, and it returns a new array instead of mutating the existing array."

***
## Example 2

Original:
```javascript
this.currentUser.classes = this.currentUser.classes.filter(c => c.classId !== classId);
```

Immutable:
```javascript
this.currentUser = Object.assign({}, this.currentUser, {classes: this.currentUser.classes.filter(c => c.classId !== classId)});
```

## Example 3

Original:
```javascript
saveUser(user): Observable<any> {
    user.classes = user.classes || [];
    this.currentUser = user;

    return Observable.empty().delay(1000);
}
```
Immutable:
```javascript
saveUser(user): Observable<any> { 
    user.classes = user.classes || [];
    this.currentUser = Object.assign({}, user, {classes: user.classes || []});

    return Observable.empty().delay(1000);
}
```
This prevents the calling method from muting the user while it is being saved.

***

## Example 4

```javascript
  mutateFirstProfessor() {
    this.visibleClasses[0].professor = 'Zebraman';
  }

  // Create new array and change first element. Fill the array with the remaining members using the spread operator ...
  immutableMutateFirstProfessor() {
    this.visibleClasses = [
      Object.assign(this.visibleClasses[0], { professor: 'Zebraman' }),
      ...this.visibleClasses.slice(1)
    ]
  }
```