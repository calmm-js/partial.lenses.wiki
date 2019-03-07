Below are some sample answers to the exercises at https://calmm-js.github.io/partial.lenses/exercises.html

### Getter and Setter
```javascript
const lens = "part";
```

### Nested Objects
```javascript
const lens = [L.removable("inside"), "inside", L.removable("part"), "part"];
```

### Association List
```javascript
const valOf = key => [
  L.normalize(R.sortBy(L.get("key"))), 
  L.find(d => d.key === key), 
  L.valueOr({ key }), 
  L.removable("val"), 
  "val"
];
```