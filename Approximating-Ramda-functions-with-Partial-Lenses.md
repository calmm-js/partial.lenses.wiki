Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gx6hAFbTFyHLTA18NAB4QWSAHz8AtiEL5aFHHro6Yh+eEVNGfHMANHT-D28adExGTHMIX1cuJUYAd3oKCD50LFwCYlJyCmj3MAovH2c-RDN0enyg-lDwyOLc2HoAByaSQhSBdLRm1rBCBqUICBBgDrSON0ahkYAFeigACzHsCZjOYHmvQxok41L+UEYw4FwAbRCwiOC0GoiAXRpT7Zgku4HOKHp8SC2o-3QQJIcOcbpc6gQIDh9CwHvVVopQNJSAAhAqaWh-fboRGkCAAQUhGOqYKi8Ng1mmo2Q6Ek4RAADdMGSYBThsA5osOrTLIzmYRJCAml4nC5-mhuQzMMD0MRaN8pac3tcmrS5focGAYaSFOSBU0UPQNDANZiyuK6YzpWhZfLgUr+BBpLQ1RqtXCdXR8IwoJhJFt8AAjU38CWWkE2sAK+0XWrXJFhIZQwNulzMuV9f1B+pirDHM4xq78OILEhJgMpoxp76EACSfUw+kzwdSNROBJwUN0ezM+kDnZg+GMAH4BzAAFwwJERzCEa63Oqpj20RjzH1gDqHPNCZerkgDWiAgCi9GAS00vYATNJm2gD5Jj6ek1e5yT3ZMYCXlB0AOaCAAMAwiFklA-oIGSiNkgH1voADytC-Nm+zprW0FCL+XT4JC0IsNq77fOQXIWgqMqYOmUY4fwK7QG8zLfFgkiwJoDj6DeaRCBAjD4MAUp6IOjz6LCi54ZAvpQHiRxeA4SSsYI4akbaioUaknHcfYXawtJb4xN8PqSBArR6ZgXgLiUZqbpgJxWvOND9oO-j4DAI6nAudzjjATywgWECCZWHoqCA3zGTQQzdvw-nfDg4KgrGMAhcyVGMfw6FCAlAxhD81JoOlEDxSQEB1sQjbIA5+z4LlkAcmeMBCvsTTlRAMx6nwNVmHVHrmM0HSWNYthCKeIAgFgUI5pgtR4pIkiJCg+AANZStCjnErUbnoPSTCyEYAzmJgFRdTtYBCPOW2+r+XiMDQkiheUQz4N+B3gcB1AwJINCMAMYDgEZmhFKKWJoB9kZVF5uExB9iXoMl2IgOYTSXKI72cpl6HMiA8FI9gdaMoZOAASj5gEZoM11CAV3mjyxHWvJgMAN4AL5KWgKqCpCaCs0TbokyjWNdVYNgUMyTTzFVEMrB6guLIeACOXhNAYNAk2KyWnLL-CYVCHMDOLCwwX6miztVBik0rKuretmA6zg-SCZrQsAMrzJhcqYMk300CrC1-cbNDANbAtcTNMvE0bYGM3qLOs00Rjy5r+CtF4rO3qZSUh6AMODVKCe0JtMAAPQ5zAMyx0ZSL0JIBS0EiJz4G4aAC4w0jAAHmju0n6DdXzh2viLuBNBRQkxCqmC9O054yV0HFcVKf40AB-E+ZrAqEA34Oh1Yy+d7UC+Cs1Qu5-nAAGTNNAAVPvSCIMgh9C6faAwDAADCIDSIw7RMMMH70IyMD76QCw3wLeopY7wlpLABgodbAO1pIMBTR7ZkAgE7F21U7YOwQfgZ2MCkE4EjtHMU5lLIgiPuHRmUd+BrXrs7WEnMPS0iXtxYyvY6gmVJgeF+jBIqMOCi+GK-dFC0IbpgAASrdBYiUoQQEwlwxCZpWH8g7AuLs-hDBqxYrFLsUjgZaT4ZgFQFkxG9izL9M0oYKbTjtAzayRYSwHQMRWAYJjJI0BFK3MmkorRmMUtcCeqkHD4AANSannsyWksMTxfWNLSGgcRgqkzYnJMiOAABEiSGYdSgKeZ2OBaRumibFexmAsZYFAl0WkhS5DMjSMsKAFSVLhMig4TAzEXGQwwLU+pNBGl918u+fSnExJiOcaFU4nw5omnqDQfkgoxkuDuBU6Q5gxjzI3hEAYnwvSEXJu4qm5EZ40Q9CMupgzFYh0Hi6TUINFAHINEaaZzSQ6OmdPgdU5ytGwCkPgBZmUTFbISck1J8wMmQhzgAPQADoQD8QAH3BX4gAJDnb8MIBjSCaIQeY4SWzVI9OQjaG4QBHD0UIHFzsBj0nQXEYpQA) with the below code.

```js
const F = L.set(L.identity, false)
const T = L.set(L.identity, true)
const adjust = (fn, i, xs) => L.modify(i, fn, xs)
const all = (c, xs) => L.all(c, L.elems, xs)
const always = L.set(L.identity)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = L.set(L.append)
const assoc = L.set
const assocPath = L.set
const concat = (xs, ys) => L.collect([L.elems, L.elems], [xs, ys])
const contains = (x, xs) => L.or([L.elems, L.is(x)], xs)
const countBy = (f, xs) => L.countsAs(f, L.elems, xs)
const dissoc = L.remove
const dissocPath = L.remove
const drop = (n, xs) => L.remove([L.define([]), L.prefix(n)], xs)
const dropLast = (n, xs) => L.remove([L.define([]), L.suffix(n)], xs)
const filter = (xib, xs) => L.remove([L.define([]), L.elems, L.unless(xib)], xs)
const find = (xib, xs) => L.select([L.elems, L.when(xib)], xs)
const findIndex = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? i : undefined, L.elems, xs)
const flatten = L.collect(L.flatten)
const forEach = (xi2u, xs) => L.forEach(xi2u, L.elems, xs)
const head = L.get(0)
const identity = L.get(L.identity)
const indexOf = (x, xs) => findIndex(L.get(L.is(x)), xs)
const init = L.remove([L.define([]), L.last])
const insert = (i, x, xs) => L.set(L.slice(i,i), [x], xs)
const insertAll = (i, ys, xs) => L.set([L.define([]), L.slice(i, i)], ys, xs)
const intersperse = (s, xs) => L.collect([L.elems, (x, i) => i ? [s, x] : [x], L.elems], xs)
const join = (s, ss) => L.join(s, L.elems, ss)
const last = L.get(L.last)
const lens = L.lens
const lensIndex = i => i
const lensPath = p => p
const lensProp = p => p
const map = L.modify(L.choose(x => L.seemsArrayLike(x) ? L.elems : L.values))
const mean = L.mean(L.elems)
const merge = (l, r) => L.assign(L.identity, r, l)
const none = (c, xs) => L.none(c, L.elems, xs)
const not = L.get(L.complement)
const nth = L.get
const of = L.getInverse(0)
const omit = (ks, o) => L.remove([L.define({}), L.props(...ks)], o)
const over = L.modify
const path = L.get
const pathEq = (p, x, o) => L.get([p, L.is(x)], o)
const pathOr = (d, p, x) => L.get([p, L.valueOr(d)], x)
const pathSatisfies = (c, p, x) => L.get([p, c], x)
const pick = (ps, o) => L.get(L.props(...ps), o)
const pipe = (...fs) => L.get(L.compose(...fs)) // Pipe unary functions.
const pluck = (p, xs) => L.modify(L.elems, L.get(p), xs)
const prepend = (x, xs) => L.set(L.slice(0, 0), [x], xs)
const product = L.product(L.elems)
const prop = path // `prop*` === `path*`.  Could also have `nth*`.
const propEq = pathEq
const propOr = pathOr
const propSatisfies = pathSatisfies
const props = (ps, o) => L.collect([L.props(...ps), L.values], o)
const reduce = (sxis, s, xs) => L.foldl(sxis, s, L.elems, xs)
const reduceRight = (xsis, s, xs) => L.foldr((s, x, i) => xsis(x, s, i), s, L.elems, xs)
const reject = (xib, xs) => L.remove([L.define([]), L.elems, L.when(xib)], xs)
const remove = (i, n, xs) => L.remove([L.define([]), L.slice(i, i+n)], xs)
const replace = (re, w, s) => L.set([L.define(""), L.matches(re)], w, s)
const reverse = L.get(L.reverse)
const set = L.set
const slice = (si, ei, xs) => L.get(L.slice(si, ei), xs)
const splitAt = (n, xs) => [take(n, xs), drop(n, xs)]
const sum = L.sum(L.elems)
const tail = L.remove([L.define([]), 0])
const take = (n, xs) => L.get(L.prefix(n), xs)
const takeLast = (n, xs) => L.get(L.suffix(n), xs)
const trim = L.remove([L.define(""), L.matches(/^\s+|\s+$/g)])
const update = L.set
const values = L.collect(L.values)
const view = L.get
```