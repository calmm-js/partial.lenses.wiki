Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gwmjPjmA0AHhBZIAfP2Vqa6TI0wBbCJu0dwipgHd6FCH3RZcBYqXIV5d2HowClV1GC0dRH10IIojflMLK3CbBUCAB3SSQjcBTzR6TOz-LiUICBBgXI9bUvpyyoAFeigAC2rsWsVOYBbVLRoXSOi0UEYzYFwAbRMzS2M0RMsAXRopgZgXZZLu8Ch6fEh+62H+EEkcGcW55IIIHA0WVZSd2EJ8BqrkdEkLEAA3TBdN4fCrAZptXK-cwAoFpGCESQgdKqMAnPT8GHvWhxK7EWiHTCXbYLJYQZ4PGj4U74GAAHhgYBgAH4YNIwPjCTkAFzhE7AhFI9IoeqwZA4NEvDE-P6Ay7oTlgIlTEn8CCMfDAIkAWklTNZ7MVmB5MAADE9+fCCYwoJhJP18AAjdFRTEgbG4hWYAlK4ksUk3CkaKmnDROykwaks8IwXmG71cy0BOiHHLisPOqWu9yJSYAQXuEajrozRZ0rI0sbZHITSsIAaSSdKPsIAEka5X006XSMsBMoAWcGWMaXg5Hy5Gq-GfcaG-MXgLaIwWramd9RiBxphJkIlyuSK8YK1MPQ0-wAOaCc0CkQ+Si5S-5W9iPw3jsAeVoxyz+hb7eIGhCI+QgfA8LD+gu8KHOQUKysqXozn6CzLtA2xvlgkhijAOD4JoPZqoI7galqOFUNSawaM8EToXaA7jKouGbMkETSnk8poEaSFqsRRKMdSzwuE2iiHLakgQFkYmYKozHaKxYz9uxZI0MOrq0qyUzMcsVbrM8sxJFRqTJgAViAhzSTQ5SnOgJmHDgtzXI2MCWQKKFYegwHoK5h5mEc64+RALkkBA-6YJ2k6qYFkAQu0yAoq66SRRAjRCnwcX6Al8LmIUuRYvgOJCMArQgCAWAPKxWBJHmkiSM4KD4AA1kSjzRnplhVug-xMLI2iHuYJ5rpi-VCGSvV2peqiMDQkhWQU5T4OeYAgd4L5TTQjCHmA4BSeKYQsdmaCbb6YStTJG0gG5aAeRu5jpHMogbZC66PgKIBfk92DtoCkk4Ne8IgOYMHivVyQgDN0KwuxnEAN4AL4Qeg6RCvcaAo8DFowKDL1fTl7p5RQArpC0MUXp08KE20ACiACOqjpHhGMzcBUx0-woGPM8mNk0T772uK9YwCzzX7UzLMdV1mA8zghDo48BNEwAyi0HwEpgrg7TQguM4IzM0MAVGHukmr1bTINa-kiPIsjKPpNoNCc8mhtZKoKNoLQsnC4R13pCVRIu274EwAA9IHMCNPgTvsvQkghLQ7KTPgdhoATjDSMAxvioL7sjLl+UnQswHpBB1Fk78WQct+e29p76qakSpo0OaFEGQbSKEKnF0W23O4nS3yKpUTQchwABhb6QAFRD0giDICPRMT2gMAwAAwiA0iMDkTAVEe9CAjAQ+kK088E0K1P95TVPH8iPNn60POX+kitkBAKtqwLCtK8-+Cq-fr84DbdszXktuaYCMkY4BdjbeGaBOop1VhzQ8vwu7bWwhAMMyRTqsVoJuQgjA7JoIsnOU6ApEGp0wAAJXmq0LCDwIAfAIT+fgWD14XDsvTYs+gtBs3oeRJyhChKwF+EZYBDpMyVzdB6SGtZlSqhOkGEMI5wxjijAaGsM4TRjmLsmcGu9xSMUlGImUMI5R4ikVxIitdSKRgANRgBloZUopdlxalUL8GgDgLIzQ8JIxCAAiHxUCspQEKqrHAvx0buKcoeDwHQoAChrs48UtCaCYEYgYy61ceJ2UYikou9jFDiQ1AOah+is4wCmPsRqEoTg0ERMiKpLxlhxOkOYaozTho3EPPsfAKh1zaPghxUxKoIKmjQvCCpyD6lpJzp6AZiEhmELkeODEtIGT6hjHGVRiZILJnGSKRQ4oSlmyEPEnUepozTi5FWXUuTOmSHwC03pcFvGEhwH4gJLRgn3EDgAPQADoQCsQAH3+VYgAJIHc8TxDzSHSIQFoyCcyxPhDA7quQgHd2geLPJsB-hfwcA+bAQA) with the below code.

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
const flatten = L.collect(L.flatten)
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