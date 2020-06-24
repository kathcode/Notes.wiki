# Closure

It allow you to have access to the scope of the parent.

Example:
```javascript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() { // The closure
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```