Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gwmjPjmA0AHhBZIAfP2Vqa6TI0wBbCJu0dwipgHd6FCH3RZcBYqXIV5d2HowClV1GC0dRH10IIojflMLK3CbBUCAB3SSQjcBTzR6TOz-LiUICBBgXI9bUvpyyoAFeigAC2rsWsVOYBbVLRoXSOi0UEYzYFwAbRMzS2M0RMsAXRopgZgXZZLu8Ch6fEh+62H+EEkcGcW55IIIHA0WVZSd2EJ8BqrkdEkLEAA3TBdN4fCrAZptXK-cwAoFpGCESQgdKqMAnPT8GHvWhxK7EWiHTCXbYLJYQZ4PGj4U74GAAHhgYBgAH4YNIwPjCTkAFzhE7AhFI9IoeqwZA4NEvDE-P6Ay7oTlgIlTEn8CCMfDAIkAWklTNZ7MVmB5MAADE9+fCCYwoJhJP18AAjdFRTEgbG4hWYAlK4ksUk3CkaKmnDROykwaks8IwXmG71cy0BOiHHLisPOqWu9yJSYAQXuEajrozRZ0rI0sbZHITSsIAaSSdKPsIAEka5X006XSMsBMoAWcGWMaXg5Hy5Gq-GfcaG-MXgLaIwWramd9RiBxphJkJlwAvOK-L4jYCtEAgLAPDF5ySSZzCCA3u9xR7Rq5kmhH5ZVlUsP8C1pMHoNN+AAc0Ec0BREHxKFycD8mgsQ-CgjsAHlaGOLN9BbdtiA0IR4KED4Hj-JtFEOcgoVlZUvRnP0FmXaBthQrBJDFGAcHwTQezVQR3A1LVOKoak1g0Z4IhYu0B3GVQuM2ZIImlPJ5TQI16LVASiTk6lnhcMjYEOW1JAgLJjMwVQFO0JSxn7FSPw4sdi30WlWSmBTv15dZnlmJJxNSZMACsQEOCyaHKU50CCw4cFua5GxgcKBUY9j0EI9BkteGAzCOddsogJKSAgXDME7SdXXwArIAhdpkBRV10kqiBGiFPg6v0Br4XMQpcixfAcSEU9z0vTte0wJIn2cFB8AAayJV9WR8ywq3Qf4mFkbRMvMIC10ZVxXQgaRzAlKyAHpdrQbLQLaAUtskcDVEYT8IoKcp8FAsAiO8JDPxoRhMrAcBzPFMJFOzNAAd9MJFss-6QBStA0o3cx0jmUR-shdd4IFEAMMx7B20BMycEg+EQHMSjxWm5IQGe6FYRUtSAG8AF9-X4dIhXuNBuapi0YBp7HCZ690+ooAV0haGqwM6eEJbaABRABHVR0m4-nnsIqZVf4YjHmeAXZcl1D7XFesYG118wc17WVrWzBjZwQg+cecXJYAZRaD4CUwPaOLCC2NcELWaGAcTMvSTVppV6nA-yDnkS57n0m0GgDeTCOslUbm0FoKyrb4pH0gvIls9zv8YBOs7GnwTP2XoSQQlodlJnwOw0HFxhpGAKPxQtvORl6-roYWQj0jZiTZd+LIOUw0HRvydVNSJU0aHNUS-PDpFCC7+H4+3ndoc35FWsliuzoAA3j9IACpz6QRBkEvyXb7QGAYAAYRAaRGByJgKhgVo9BAQwHPqQVoL9xZCiVifBWitIHImNjA1oxt4HpA9mQCA3tfZy1aOgr2+AfaoN9jgZOqdno2W3NMdAV9E5oGTmzW2ncfb60yr8feQMOIQDDMkGGSlaCbkIIwGK3CwpzhhgKNhXdMAACU3qtHYg8CAHxRFYX4Pwn+FwYpqycikXWKiRIJTEfpGAvwAqUIdJmOeboPQM1rMqVU0MgwhhHOGRyE5pxcirGOCeyY6bAPFHJSUViZQwjlHiOx6l+JLyEpGAA1GAZ2-lShT2XFqVQvwaAODCs9Dwti6IACJ8kMLQF1KAp4fY4F+HzLJCVMoeA6FAAUi80niiUTQTAclgkIwLs0okbSYAdPHkkxQJkNQDgUUE-uMApj7FmhKE4NBETInmS8ZYTTDrVEOkIMkmV9j4BUOuPxNFVIRN-KvZi8JZkcJWV0wenoTl0TOQkQMNBhzlXpIyaMlY4w1hnGbHxpQrkikUOKSZschC9JwLqGg+pqxGhNLqIZuzJD4HMFRUJxy1KFOKaU8p9wToAD0AA6EBYkAB8SWxIACQnVAk8TK0h0iEBaBwnMjT4SrSYb7dAFCD5oE5etTK-wCEODgtgIAA) with the below code.

```js
const F = L.set(L.identity, false)
const T = L.set(L.identity, true)
const all = (c, xs) => L.all(c, L.elems, xs)
const always = L.set(L.identity)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = L.set(L.append)
const assoc = L.set
const assocPath = L.set
const concat = (xs, ys) => L.collect([L.elems, L.elems], [xs, ys])
const contains = (x, xs) => L.or([L.elems, L.is(x)], xs)
const dissoc = L.remove
const dissocPath = L.remove
const drop = (n, xs) => L.modify([L.define([]), L.elems], (x, i) => i < n ? undefined : x, xs)
const dropLast = (n, xs) => L.remove([L.define([]), L.slice(-n, n ? undefined : 0)], xs)
const filter = (xib, xs) => L.modify([L.define([]), L.elems], (x, i) => xib(x, i) ? x : undefined, xs)
const find = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? x : undefined, L.elems, xs)
const findIndex = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? i : undefined, L.elems, xs)
const flatten = L.collect(L.lazy(rec => L.choose(x => Array.isArray(x) ? [L.elems, rec] : [])))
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
const mean = ns => sum(ns) / ns.length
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