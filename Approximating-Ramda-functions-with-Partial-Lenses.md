Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gx6hAFbTFyHLTA18NAB4QWSAHz8AtiEL5aFHHro6Yh+eEVNGfHMANHT-D28adExGTHMIX1cuJUYAd3oKCD50LFwCYlJyCmj3MAovH2c-RDN0enyg-lDwyOLc2HoAByaSQhSBdLRm1rBCBqUICBBgDrSON0ahkYAFeigACzHsCZjOYHmvQxok41L+UEYw4FwAbRCwiOC0GoiAXRpT7Zgku4HOKHp8SC2o-3QQJIcOcbpc6gQIDh9CwHvVVopQNJSAAhAqaWh-fboRGkCAAQUhGOqYKi8Ng1mmo2Q6Ek4RAADdMGSYBThsA5osOrTLIzmYRJCAml4nC5-mhuQzMEImrTaPh9DgwCxSQpyQKmih6BoYIrMWVxXTGUIINJaHKFUqVZM6PhGFBMJItvgAEZ6-gSo0g27gtBIsJDKEumFWmJyvpO131MVYY5nC61a5xBYkQPO4Nw1U2voAST6mH0EbdqRqJwJOChuj2Zn0LorMHwxgA-PWYAAuGBI4hhzCEa7ekOKWiMeb2sAdQ6xoRDkckAa0QEAUXowCWmhrACZpEW0PPJEuV4HN32SRnrcnlB0AOaCAAMAxEWUoV8EGVE2Xvef0AHlaL8o-sw0IXNiAVdBry6fBIWhZVTxib5yC5Q0pXQYdoA-LBJFgTQHH0bc0mNRh8GAKU9AbR59FhFxmW+DCoDxI4vAcJI8JfDBCOI+xKx2OoqMzb57UkCBWkEzAvB4kp9QnTATmBeMrh1XD6yrFtm1OHi7jbGAnlhOSIEooxmRUEBvjEmghmU9AjO+HAfX7GBzOZVCsP4cChCcgYwh+ak0E8iBHJICBgPzPh8H8fB-MgDlVxgIV9iaCKIBmdU+Fisx4szcxmg6SxrFsIQVxAEAsChaNMFqPFJEkRIUHwABrKVoRgZtdM09B6SYWQjAGcxMAqbLerAIRvW6h1ry8RgaEkCzuiGfBL0G19H2oGBJBoRgBjAcBRM0IpRSxNBNrAKUil0gdYE25ywNY0BzCaS5RA2zlvPA5kQF-Z7sFzRkRJwO9XvMBDNFquoQGmj1kLQGVBUhNBYeBmDQde77sqsGwKGZJp5miq6oAxrGFwARy8JoDBoUGxVc04Sf4SCoXTRHM0xxYv0dTRexigxpsp6m2o6zAWZwfpKIGJmFgAZXmSC5UwZIdpoanGv27maGAYWMaI2riZBrnWKhpoYdh-WEZF-BWi8WGdwklzrpAW6iqlC3aC6mAAHoXZgGZTdEpF6EkApaCRE58DcNAMcYaRgE1zQFat9AcrRoaTxxnAmhg3jrRlTBenaNcWK6CB2KlG8aDvcj9JFgVCAjy7Icr6vE9qCvBRSrHXfdgADPWACp26QRBkE7rGe7QGAYAAYRAaRGHaJhhhgBZ6EZGB29IBZh4x9VCZbxZCY3wUWe3hYWb3poJbICBpdlmKsbPqX8Blk+r5T7WxSkmSQT1g3IaMa52vDmXYQM2tLSKuxExI1jqOJaa85p6MBshAsyx4EywUUCAiOmAABKc0FjOShBASCiD-z6hgfycsPFKz+EMLTRSdQyL2SQfJdOMRaQqGkrgmskY9r6nBrJUEyD0BJhTBw9MTDUFIUYjQEUscDQ8ghgXIiJFdAAGpLQoNgLSO6y5to6lpDQOIZlpr4TjvMFcMscC0hgvo+yAxaTfSwM+LotiHSsGZGkZYuNMzyLAZofBNBMA4Wka5VIhcbIOH8WnAyni7rkDxLgqRylTifHqrqeoNB+SChSS4O4rjpDmDGLkhuEQBifFtIhWRv1in0HqsKbcQTa6YHNIqCJlT6qam1JkwJrETRmnlE0s6MApD4Dyd5HhxioCmMhC7AAegAHQgEogAPnMpRAASF2l4WADGkE0Qg8xtHFg8daP+nVxwgCOGwoQxyZYDHpPfOIDigA) with the below code.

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
const drop = (n, xs) => L.remove(L.prefix(n), xs)
const dropLast = (n, xs) => L.remove(L.suffix(n), xs)
const filter = (xib, xs) => L.remove([L.elems, L.unless(xib)], xs)
const find = (xib, xs) => L.select([L.elems, L.when(xib)], xs)
const findIndex = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? i : undefined, L.elems, xs)
const flatten = L.collect(L.flatten)
const forEach = (xi2u, xs) => L.forEach(xi2u, L.elems, xs)
const head = L.get(0)
const identity = L.get(L.identity)
const indexOf = (x, xs) => findIndex(L.get(L.is(x)), xs)
const init = L.remove(L.last)
const insert = (i, x, xs) => L.set(L.slice(i,i), [x], xs)
const insertAll = (i, ys, xs) => L.set(L.slice(i, i), ys, xs)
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
const omit = (ks, o) => L.remove(L.props(...ks), o)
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
const reject = (xib, xs) => L.remove([L.elems, L.when(xib)], xs)
const remove = (i, n, xs) => L.remove(L.slice(i, i+n), xs)
const replace = (re, w, s) => L.set(L.matches(re), w, s)
const reverse = L.get(L.reverse)
const set = L.set
const slice = (si, ei, xs) => L.get(L.slice(si, ei), xs)
const splitAt = (n, xs) => [take(n, xs), drop(n, xs)]
const sum = L.sum(L.elems)
const tail = L.remove(0)
const take = (n, xs) => L.get(L.prefix(n), xs)
const takeLast = (n, xs) => L.get(L.suffix(n), xs)
const trim = L.remove(L.matches(/^\s+|\s+$/g))
const update = L.set
const values = L.collect(L.values)
const view = L.get
```