Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**NOTE: The below implementations are not necessarily perfect matches with similarly named Ramda functions and the below implementations are not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to gain some insight into the expressiveness of the Partial Lenses library.

```js
const all = (c, xs) => L.all(c, L.elems, xs)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = L.set(L.append)
const assoc = L.set
const assocPath = L.set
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
const map = (xiy, xs) => L.modify(L.elems, xiy, xs)
const mean = ns => sum(ns) / ns.length
const not = L.get(L.complement)
const nth = L.get
const omit = (ks, o) => L.remove([L.define({}), L.props(...ks)], o)
const path = L.get
const pathEq = (p, x, o) => L.get([p, L.is(x)], o)
const pathOr = (d, p, x) => L.get([p, L.valueOr(d)], x)
const pathSatisfies = (c, p, x) => L.get([p, c], x)
const pick = (ps, o) => L.get(L.props(...ps), o)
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
const slice = (si, ei, xs) => L.get(L.slice(si, ei), xs)
const splitAt = (n, xs) => [take(n, xs), drop(n, xs)]
const sum = L.sum(L.elems)
const tail = L.remove([L.define([]), 0])
const take = (n, xs) => L.modify([L.define([]), L.elems], (x, i) => i < n ? x : undefined, xs)
const takeLast = (n, xs) => L.get(L.slice(-n, n ? undefined : -n), xs)
const trim = L.remove([L.define(""), L.matches(/^\s+|\s+$/g)])
const update = L.set
const values = L.collect(L.values)
```

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAhgGwTAvDAFMANDAHhASlQD4YAZAOkQUx0oFMF6BbCHfAgKFEljjACeqDNjyES5KoNqTGLNmK49o8AA6r6YACbDKEelHSU46zVqXgVcCBBDBdFfVG6W+NuwAU4UABYOnLrwwPFBwAJaQwui47OIopJQgAE7oANoMTKx0FGEQ0QQAurEWQVq5tvZolEksIABu9IEqZe7AXr4ONcz1jcqwWkkgqlFgxRKU3WUAZgJplFr0UxH0aQUE2XKsRRgxMGFE8XswADwwYDAA-DAArtqLyzoAXHjFTf2DqmTWsGjoo4rjChdHpzCgLJZgFapNbZCAIMLAFYAWn+5yut3BDxgzwADIVXn0YEsEFB6EkorgwgAjMaHCYgaazdJg+6Q1brWSZCDbaI4fYSSlU3l7IhXXDYm53CH0LQE1xEiI6X6C2kJRxyYBQACCeWF-MOgr1orwEoxrJlGy5cqCEK0AEk7uLldTVZJ9ExNTr0EaBdSfVcwqapQ9LfJrSopghvKTzlUKKAkPRNUYKFGAF6zGqVUgAb0J9AgwmZmwUWYKAG4YDUoNckudKMAfCAQPpohItUkknABDkIB2u7NcMaCxLoQQAL4EEoqHz0OBKyQAcwM6Dxbz2joA8lMKa7bQ6FrgU8vDJRcvkORx1xEwj9JMCGqDMWyx9ko9A1tfIGS7+gwuxXT0Fc9HhRE-ywfYcFSXBtivQkIn0JJtSQKJ-xgAQFA4QEnCfc12VhUCVjQ-Ztgw8NYAiUkkggDRqPoKJMLiNUEw9QxiytHY+QOUhAyuVJMIKUcYNDLZyJgAArEAIgYnAbG4yRJIidAFAyMMYDk9d3zvSgTxTLTp1gZgTApMIBEAihJjCGYUxLdhTLE5g51jM5C0OCBrmYP5xAAehc1NNEXXx1zAEBtIoXSGxAZhVEyTQoAMs4OjjE91yi28ogAawUEB5OqWpH2ZZ8VhzSdslUD48goKqsvxGAcvXVRvD8ZKDAapqAFEAEcolUAC6ty8KV1SXrJHPIdtnqwlGt8TdyV+WUYBGodAV04bsjqRBrnoWb0HMWCEumnwAGVvFyJYR1+UQloG1aRuAfaGoRDKeuym7gIocqhkqqrVEIHBJvlGLrmAZ7fiWpjJEs6zVKyJcV1US9CAamoNG0XcATpdVT0cQjVxwPEoOExRkYZYGws+rQyZsrkDo+BwUqmj4up6vqcpWoaRrPPJxv+2mhlmqIFpGtnMdu9bNu2lI9t5knVBOqAzrCC7OMW3n2bYu6HsZr6XrVzGWKTNjKE+370Cqj6-skDaEC27kZcJGpKcRBjKQURiBqmEAEC0GgIFd2SRPd9dHeB+gACUwkXHxf3wXIA4xtVPe9lJlL6-VSFj7n48g9TA7EmpxMNkyaQTyGGSspl5jw19OXkHldnTvA-Qb40zWlJ4XmJh38vo340P+LDMYfKEq+lfC3Vx4iAGowFquD5RRqNnd+GocAAd1kgacMKvCACJd45CZvEbAt0BqWqN-UhK4QRXuMAgND6DQwe1QinHb+Ux+c-noIaPhbVfwDwhqkUIGUVhAI5AMIYfxigFHXO5Zg-gPLU3kAlUIYRkBxmHrhMeNccSfkJKAu+MDS70kZDg5Y48YZ2xVo3QMpw0QmmeG3EMXd5REK+CoX4ED1YphvmBFEOBGEsMhB3FEiM0FJDCIgrBPcKFsn3ofCyx9Zx5G8gAPQADoQCngAH20VPAAJN5RchQErXFUFobwd8gLOEJNbW2DgDbJkoA4gsBAgA).