Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gx6hAFbTFyHLTA18NAB4QWSAHz8AtiEL5aFHHro6Yh+eEVNGfHMANHT-D28adExGTHMIX1cuJUYAd3oKCD50LFwCYlJyCmj3MAovH2c-RDN0enyg-lDwyOLc2HoAByaSQhSBdLRm1rBCBqUICBBgDrSON0ahkYAFeigACzHsCZjOYHmvQxok41L+UEYw4FwAbRCwiOC0GoiAXRpT7Zgku4HOKHp8SC2o-3QQJIcOcbpc6gQIDh9CwHvVVoprNNRsh0JJwiAAG6YeGwRHDYBzRYdNGWLE4mCESQgJpeJwuf5oSzWWzA9DEWjfTDAt7XW4QWFQ3R7Mz4GAAHhgYBgAH4YNI+pgOWBMO0AFzOKLkynUlD0DQwHB0kplNAkzFckHszncljXCCMfDALkAWicUtl8qtyrVMAADDDNQpYBzGFBMJItvgAEZ-fboJk2OyWxXW0486pggX6IX+fTRwUwfDGWX6GDqz0p72ByZ0b7tTR5mP1BlYY5QACCkILRdz+ezheLzjLcoVSpVvLB1ZiSsIAEkFaWG9HYybW5gTp2cN3hc4+znZaLy6POYQJ7Up4paIx5mGpSi0Ic20IrzeSANaICAKL0YBLJcAJmkFd+A-SRv1-KF8EAs8rjhIMYAWTBlA6ABzQR-XJEQskoVDBAyURsgGOtMH0AB5WhfmbfYZ3nYh9CENCunwSFoVtOCa2+chiXRLFWTQL0LXTdBr2gN5MMgcNYE0Bx+3pONOiEe1HS5PQi0efRYRccSsEkDsji8BwkmA1JBGTMcbTtB0nXsIVYSM9iYm+MNJAgVoXMwLw6jkk1H3XM4LnPA1+x7fZRVlU4vLuYcnlhAL7gvWAVBAb5PJoIYd3QJLvhwcFQUC9LyREqT+EYoQioGMIfnvSqIEKkgIFoki+FFUK6sgQk-xgGl9iaNqIBmKluq6-xevg8xmg6BMWXQX8QBALAoRbTBanbSRJESFB8AAay5aEZQzWph3QDEmFkIwBnMJC7wsK6hD5C7wzQrxGBoSQMu6IZ8BQsAhCwsRqBgSQaEYAYwHADzNCKbz+DB5UqjiryjHJMHivQUqZpAcwmkuURQaJe9GPJEAKIJ7B5yxdycAw+DMa4zQtrqEB3rNXizOtABvABfNj0CaQbITQQWGYDGAmaJinJqsRNySaeZOrRlZ4NlxZPwARy8JoDBoJmGVK05Nf4ZioRFsWlbl0iI00U8uoMd69YN47TswC2cH6TSBmVhYAGV5mYjlMGSSGaANvb5PtmhgHdmXHS2jXGbtvC0D56kBcFpojG1j38FaLxBbQWhjRKxPQCx+auTzguWGMAB6auYBmbOPPlehJAKWh5ROfA3DQGXGGkYBY80EPC-jKXpry2CFdwJo2K0pW0V6esguMhTUisrlfRof11M0pH56sfvUaTqlCEPu6wQ9wa+E9mBa5gAADZOmgAKnvpBEGQR+5dftAYBgABhEA0hGDtCYMMBC9AsQP1IAsH+MtBpq2vnLNW8DqQWyQYsC2qCmg+zIBAf2gcupy1wX7fAAdsGEJwOnTODJfInD4k-VOScM78BOn3AOsJTY1jRKfJ0nk8x1ERu9D8IDGA5QEWlGCQjyQ8P7pgAASl9BYxUoQQGYpIqiJoRGUi3F5HM+xDBG37HUNSMBcp8gSoDTAKg-KRibNDUezIkxskrIJHmE9+Q0G3L2KM3iPTHm9MOWSe9uE8QhgaBwRpmZhL4gJCy-AlLWQcPgAA1GAEWc9QnYx-OEnAaIaBxDSu9NIsTXE4AAETlPceNKAv4A55LkLCQpZiBhpGWFAckiTclqJoJgGSI80DowwOvHKDg+mzxCTEVyDoOwqKif4U4nwdqGiiDQbUTQVn1DuJ06Q5gxi7PPrUAYnx8CeHvCzC0LjzJpjYr6MS8Elm5PmfJKazj+JlJuVIrM+iRTiklPtUsR4BLW0yTER5up9SbIcYMxOXScCuhoO6EcwLhyugmccyQ+A9nnJiWzOGlTqnzDqZCauAA9AAOhAFJAAfSlKSAAk1cUIwgGNIJohB5jhJMh0+CbCzodDoV0PlAcBgYjIXEXCUAgA) with the below code.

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