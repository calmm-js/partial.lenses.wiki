Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**NOTE: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to gain some insight into the expressiveness of the Partial Lenses library.

```js
const all = (c, xs) => L.all(c, L.elems, xs)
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
const flatten = L.collect(L.lazy(rec => {const es = [L.elems, rec]; return L.choose(x => Array.isArray(x) ? es : [])}))
const head = L.get(0)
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
const map = (xiy, xs) => L.modify(L.elems, xiy, xs)
const mean = ns => sum(ns) / ns.length
const none = (c, xs) => L.none(c, L.elems, xs)
const not = L.get(L.complement)
const nth = L.get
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
const prop = L.get
const propEq = (p, x, o) => L.get([p, L.is(x)], o)
const propOr = (d, p, o) => L.get([p, L.valueOr(d)], o)
const propSatisfies = (x, p, o) => L.get([p, c], x)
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

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAhgGwTAvDAFMANDAHhASlQD4YAZAOkQUx0oFMF6BbCHfAgKFEljjACeqDNjyES5KoNqTGLNmK49o8AA6r6YACbDKEelHSU46zVqXgVcCBBDBdFfVG6W+NuwAU4UABYOnLrwwPMDewuj4OALiKKSUoEj0wIYA2gxMrHQUcqwAujgpkTDRuRZBPFBwAJaQ4bjsMXEUIABO6GnZGQqUVRARBPmKgSpavbb2aJQtLCAAbvTDsKPuwF6+DtPMcwvKSy0gquFgDUSxklujAGYC7ZRa9Jc19O2lWTkQgxE4VaekVTAAHhgYBgAH4YABXbQPJ46ABceBOixgWn2qjI1lgaHQx0UEimM3mtwo90eYGeKVekggCCqwGeAFpcSDwVDSbCYAiAAwDJG7GCPBBQegtOpVABGJ3xFAuVWuxPZ5JeBDeXU+9RgPwkuAlX01RHBuE5kOhZPoWj5rgFNR02J1krxZz0cmSAEE+nqtWd7Z6DXhjWyYeSLbIupagmStABJaFGu0SqVOxwuqDu9C+7W6jVa8H-BGBs0h9LycMqS4IbzCkGTCgJJjJIwUCsALxu0wmpAA3vz6BBhB13jh27kANwwaZQCEtEHxHwgED6CISV0tFpwAQUXortc3XB+3vGykEAC+BDKKh89DgtskAHMDOgecibfRcAB5S51ROkSMx+64Rt70MHo+j3FUhn5GoqixSRNm2BUgwpKlKAraBSmfSARRg9AqnYb9qQfPRaXpHCsB+ApcEGDgMP0FpUyQcJcOKBQOGlJwELNZUshpOlniYn5BmiUtYBqYUWggDRxPocIWMaSQ6ySVJi0yDBs1+TUwRgFIWNyQ9KNVeQqMIZEACsQBqGScBsdTKDMmp0G6ToSxgazkVQmDKCAxt3PPWAmFqGt-IgNzNAgP9X2Ef4ziqELIDWPw0EOM5VFiiAPDRYQktIFL+WYEwxQEfDKFleVlJYqpCogq1mCvatgT7M4IAhZgcXEAB6eqm00W9fGRMBwGk7FRFYpN+qVUQyuE4EQA8igvPiEBmFUDJNCgXzgXWGsgORRboPCABrBQQBsig4KJDpFWeTtTyyVQ0T6ChHsO3kYGOnb5lFGsSoEZFVG8BK7wMX7-oAUQAR3CVQ8Nek6vJSKHJF6fpBje-k-t8N9PowEMEb3aU4YRyhZkQCF6Ex9BzCo9b0Z8ABlbxekeA8hpwXHYYfeGcGAKnfrpfbIaO9ngIoO6Dgex7VEIHBUatVQqg0cJHooS45M8wja0W1QF2eJWVbPGA2o6jx5ekqE4BaIRLihZIqksChfoQCFgH57FcdVmUQCuG5JsBwxVHA6i0emDRtC-R0mnYojeMfHAeQoozqf2LQndm0Xk4bMrE4OBxtqDg5wch6HjvxjnCc3UCXploJRdUTHwhx6WhfaMvicdsm2kpxvfrRemoEZqpmdU1nG5L1IEe59gs8lgWR6TBSGw6GvxZFqXJFb0mPi7-lpnTwaMAgHUFFkk7LhABAtBoA-eisgyVMDq0d6d+gACUqlvHxsPwa+XKK5Wz9RdMLFvjqS-qBG++pwE+3vkEaYJlFJigdCNJo30OJPC4qGQyOAMzeizMAzSBYOQIg1NAlQZ096kWBL-MhqClRHm4sRPi3wADUYAXokNgMHCs9JwjTBwAAdysiddiF1ELoAAERiPAsVbwwBLx9GmC9ARLl1pOH8EDfkPFuHYggExegTEkG+0bJo54OicB6IDsZDRy1oKumwriAxKRKj7WePY1eqIDg4hOLkZETVmD+Gao2d461KhVGQDWahIjOJ0JgFydC-InHkNcSdFBkS0HRLKuqPB0VATAk0kafMppYRTQSRiFQ2IkmjyMQw9ATIcAshNJdeEMAmQWOCS0KofjwmEgpHcUREipEyhkXI9AbUAB6AAdCATCAA+kymEABI2q3gGOtCEqgtDeD3s6Zw-J16DwWokDOFA9mWKtLMAefCc4GCAA).