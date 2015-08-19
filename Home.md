Welcome to the angular-ckeditor wiki!

## Possible implementations of debug hooks :
```javascript
function rebindConsoleArgsWithPrefix(args, prefix) {
  if(typeof args[0] === 'string') {
    // concat our prefix in front of the leading str
    args[0] = prefix + ' ' + args[0];
  }
  else {
    // insert our prefix as 1st arg
    args.unshift(prefix);
  }
  return args;
}

function debugDraggable(scope, misc) {
  return;
  var args = Array.prototype.slice.call(arguments); // because arguments is not an array

  // 1st arg is scope
  var prefix = '[AngularD&D draggable #' + args[0].$id + ']';
  args.shift();

  rebindConsoleArgsWithPrefix(args, prefix);

  console.log.apply(console, args);
}

function debugDroppable(scope, misc) {
  return;
  var args = Array.prototype.slice.call(arguments); // because arguments is not an array

  // 1st arg is scope
  var prefix = '[AngularD&D drop #' + args[0].$id + ']';
  args.shift();

  rebindConsoleArgsWithPrefix(args, prefix);

  console.log.apply(console, args);
}
```