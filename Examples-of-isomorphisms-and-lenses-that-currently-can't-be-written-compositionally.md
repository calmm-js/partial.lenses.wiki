Feel free to add examples of complex isomorphisms and lenses that you had to write from scratch using `L.iso` or `L.lens`.  The idea is to collect examples here so that it would be easier to recognize potential generalized combinators to be added to Partial Lenses.

## Selecting items from an object (or array?) based on a list of selected identifiers

By [@rikutiira](https://github.com/rikutiira)

```JavaScript
var selected = [{ group: 'group1', id: 1 }, { group: 'group2', id: 3 }]

var itemsByGroups = {
    group1: [
        { id: 1, name: 'foo' },
        { id: 2, name: 'bar' }
    ],
    group2: [
        { id: 3, name: 'bar2' }
    ]
}

// how to write a lens which gives me a flat array of items based on selected items
var selectedItems = L.get(...)
```