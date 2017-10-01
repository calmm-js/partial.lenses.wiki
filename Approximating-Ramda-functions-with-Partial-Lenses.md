Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gx6hAFbTFyHLTA18NAB4QWSAHz8AtiEL5aFHHro6Yh+eEVNGfHMANHT-D28adExGTHMIX1cuJUYAd3oKCD50LFwCYlJyCmj3MAovH2c-RDN0enyg-lDwyOLc2HoAByaSQhSBdLRm1rBCBqUICBBgDrSON0ahkYAFeigACzHsCZjOYHmvQxok41L+UEYw4FwAbRCwiOC0GoiAXRpT7Zgku4HOKHp8SC2o-3QQJIcOcbpc6gQIDh9CwHvVVopQNJSAAhAqaWh-fboRGkCAAQUhGOqYKi8Ng1mmo2Q6Ek4RAADdMGSYBThsA5osOrTLIzmYRJCAml4nC5-mhLNZbMD0MRaN9MMC3tdbhBYVDdHszPgYAAeGBgGAAfhgSNl8vaAC5nKSFOSBU0UPQNDAcCKSmU0NyGQqQWawD6lfwIIx8MAFQBaJwG42mzBy-2WmAABhhNsmdHwjCgmEkW3wACNMR6JTY7L64-LFSxlWC1foNf59AX1TB8MZjfoYFbY-HMIQ0zF4+1NE3C-UxVhjlACTgW23G83663284uya+hWEzXagPFEOAJIbzsjgtFoM1E4zuea5yLhvG7Xdje9-vEndw210RjzbMG6loQ4pyEWhvygX8BloQEAFF6GAJYTwAJmkM90EgyQYLgqF8CQ7crg-dMFkwZQOgAc0EFNmRELJKFIwQMlEbIBm+Yh9AAeVoX5x32A8jyEMiunwSFoWrfCYm+cguTpRlpTQP0AxE9Bv2gN5KMgHNYE0Bwl1FLFOiEYNQwVPQ20efRYRcVSsEkacji8BwkhQvTy17KtrgMsN7A1WEHNExRvmzSQIFaQLMC8OodI9QDMBOGSVRoa9-G1Y1TnCu41yeWELlqcyjGZFQQG+MKaCGG90Hy74cHBUF3xK5klI0-h+KEeqBjCH5-zaiA6pICBDxYvhtX2fBusgDl4JgIV9iaEaIBme0+Emsxps-cxmg6EspWxBYQBALAoQnTBajxSRJESFB8AAawVaEjTfCI13QekmFkIwBnMIi-wsD6hBVN6czIrxGBoSRSu6IZ8BIsAhCosRqBgSQaEYAYwHAULNCKCL+BR-0qiyvCLM-FGGvQJrsRAcwmkuURkc5f9+OZEAOLp7BD0ZEKcAoz9yYkzQLrqEBQa9aTnMrABvABfBS0Cae1ITQeW+dTGABYZtn1qsUtmSaeZxpJlZP21xYoIARy8JoDBoAWxSa05zf4QSoSVlWDZ11jc00V87Zu3Sbbtx7nswN2cH6cyBkNhYAGV5kEuVMGSdGaC90HfZoYBQ610MLrN-nk7o6XZZweXpaMS2w-wVovCL2h3UavPQAp3aFSr16YAAelbmAZnL0KkXoSQCloJETnwNw0C1xhpGALPNC9mv0A2uw8aqpqmhEgn0xlzBemHF1tLnvTUhDDykxoFNTJysOBUISfifzqwb5+sFL8FBadbbjuAAMZcFAAqD+kEQMgL+Os-5oBgDAAAwiAaQjB2hMGGDABY9BGQwA-qQBYoCtb2hNq-I2xssGCjdrghYbsCFNCjmQCAsd44TR1hQmO+A45kJoTgJoOcxRRRiiCb+bDC7yzYVLJ6E846wmdumWk18wxhSbHUcK+9IKwMYJVGRxVcJyIGBIyemAABKEMFgNShBAQSqiuIegUfyWc4UGz7EMA7JcdQTIwCqnFXysBaQqGigY0cjkF4yTkq5O6qp4pLnnDYu8y5bo9nNGuPeGipJoxdA4N0gt4l+M3PJNyR8jK6AANRgCVuvGItJKawQSTgWkNA4jFVBmkNJLkABE9SparSgHBOO5S5CwiqU4uJbMsC0S6LSPpchmRpGWFAUZWSwoOEwFpfepMMBZMqjMxxhTFBBRDNOAxyT-CnE+FdV0UQaD8kFIc+odxRnSHMGMK5j9agDE+JmSSPIfQynSQEpMKlPz7LKTs3SviRY41OIGJedZrFal1PqW6nYnxyVfGs2APzHTOjOZjPWXR3IRijJE580SrSRjXrlb5kh8DXP-ELV5sl3mNOafMNpkJW4AD0AA6EAckAB9WU5IACStxIjCAY0gmiEHmAk1I+t0xCJeh0ThXQpVxwGPSRhcQBlAA) with the below code.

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
const drop = (n, xs) => L.modify([L.define([]), L.elems], (x, i) => i < n ? undefined : x, xs)
const dropLast = (n, xs) => L.remove([L.define([]), L.slice(-n, n ? undefined : 0)], xs)
const filter = (xib, xs) => L.modify([L.define([]), L.elems], (x, i) => xib(x, i) ? x : undefined, xs)
const find = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? x : undefined, L.elems, xs)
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
const reject = (xib, xs) => L.modify([L.define([]), L.elems], (x, i) => xib(x, i) ? undefined : x, xs)
const remove = (i, n, xs) => L.remove([L.define([]), L.slice(i, i+n)], xs)
const replace = (re, w, s) => L.set([L.define(""), L.matches(re)], w, s)
const reverse = L.get(L.reverse)
const set = L.set
const slice = (si, ei, xs) => L.get(L.slice(si, ei), xs)
const splitAt = (n, xs) => [take(n, xs), drop(n, xs)]
const sum = L.sum(L.elems)
const tail = L.remove([L.define([]), 0])
const take = (n, xs) => L.modify([L.define([]), L.elems], (x, i) => i < n ? x : undefined, xs)
const takeLast = (n, xs) => L.get(L.slice(-n, n ? undefined : -n), xs)
const trim = L.remove([L.define(""), L.matches(/^\s+|\s+$/g)])
const update = L.set
const values = L.collect(L.values)
const view = L.get
```