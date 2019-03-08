Below are some sample answers to the [exercises](https://calmm-js.github.io/partial.lenses/exercises.html).
## Lenses
### Getter and Setter [*](https://calmm-js.github.io/partial.lenses/exercises.html#getter-and-setter)
```js
const lens = L.lens(whole => whole.part, (part, whole) => ({...whole, part}))
```
```javascript
const lens = "part"
```

### Nested Objects [*](https://calmm-js.github.io/partial.lenses/exercises.html#nested-objects)
```javascript
const lens = [L.removable("inside"), "inside", L.removable("part"), "part"]
```

### Association List [*](https://calmm-js.github.io/partial.lenses/exercises.html#association-list)
```javascript
const valOf = key => [
  L.normalize(R.sortBy(L.get("key"))),
  L.find(d => d.key === key),
  L.valueOr({ key }), 
  L.removable("val"), 
  "val"
]
```

### Dimorphic Ranges [*](https://calmm-js.github.io/partial.lenses/exercises.html#dimorphic-ranges)
```javascript
const customEnd = L.lens(
   whole => whole.start + whole.num,
   (end, whole) => ({
     start: whole.start,
     num: end - whole.start
   })
)
const end = L.choices("end", [L.props("start", "num"), customEnd])
```

Nowadays it is also possible to use [`L.add`](https://github.com/calmm-js/partial.lenses/#l-add) and avoid the custom [`L.lens`](https://github.com/calmm-js/partial.lenses/#l-lens):

```js
const end = L.choices("end", L.choose(({start}) => ["num", L.add(start)]))
```

## Traversals
### Xces [*](https://calmm-js.github.io/partial.lenses/exercises.html#xces)
```javascript
const xs = [L.elems, L.removable("x"), "x"]
```

### Nested Properties [*](https://calmm-js.github.io/partial.lenses/exercises.html#nested-properties)
```javascript
const nonObjects = L.lazy(rec => L.ifElse(
    d => typeof d === "object",
    [L.values, rec],
    L.identity)
)
```

## Isomorphisms
### Inverse Puzzle [*](https://calmm-js.github.io/partial.lenses/exercises.html#inverse-puzzle)
```javascript
const iso = L.conjugate(L.json(), L.pick({bar: ["foo", L.array(L.complement)]}))
```

At the time the exercise was written [`L.conjugate`](https://github.com/calmm-js/partial.lenses/#l-conjugate) didn't exist, so one would have written:

```javascript
const iso = [
    L.json(),
    L.pick({bar: ["foo", L.array(L.complement)]}),
    L.inverse(L.json())
]
```

## Transforms
### Increment and Decrement [*](https://calmm-js.github.io/partial.lenses/exercises.html#increment-and-decrement)
```javascript
const trn = L.branch({
    xs: [L.values, L.modifyOp(d => d + 1)],
    ys: [L.elems, L.modifyOp(d => d - 1)]
})
```