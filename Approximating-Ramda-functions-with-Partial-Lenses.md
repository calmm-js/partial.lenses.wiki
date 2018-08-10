Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best or closest possible implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gx6hQnxyMaklkgB8-AOaD0ywji01G88IuUAraYuQ5aYGvhoAPCNsR70AWxBCfFoKHHc6VxgvKy4lRkY1YE9vXX4mRhxk-kxGTH8IFNibRgB3egoIPnQsXAJiUnIKYth6MAokorTjdqyadFz8wujvDmtWgAcJklVkGqM0eimZlqUICBBgaoEoMbj6dc2ABXooAAtt2r3FTmBTtS8aSp8-NFAEzGBcAG0BvIL+mhBgUALo0b6PGCVEGrTizGDAKq+AwLOE4NAYxEsWHgKD0fCQB5dZHoECSHC-IH-YYECA4DwsMEjHHSUgAIQ6TloxNeoFZUAgAEE6dyctSitdYMFDls5mhJPkQAA3TCSmDSjbAE7nbYKwIqtXBJUiNQaGBabpoQx1NBGkRmFgWVaESQgCZqKIxS165WYIQTBW0fAeHBgR3Mw2uiYoA6wJye1Ik+WKlVCCDSWhBkNhiUKWBBxhQTCSB74ABGPP4PtTlOBNLQrLy63p5cZufGdAJ8JbFeZlqweS+FL+Q0BpTOJB7bYjec7YEIAEl55gPKXe16kwPPlBhTh6W4XtFy-uYPhtAB+U8wABcMFZxCDYEwhEBdfbcVojFORbA23eg5tT9vxIVZaDJABRehgAuJwPHwAAmaRK3QMDJEg6CW0Q19xRnDsJ2UbZrRwAAGVYREaShCIWcixGaNUQnA5hME6GAoBoORLSIghaEYrA+lY9jsXo5cPAAeVoIk+2RR9FxEoQuOEOkGXDGJhPIXUUz9dAv2gMjIGLOMYHCTxkJ2NNGHwYA-XcM9wQ8JlVNnAksEkHcEjUCJKlM2pzMs6yDyeYZHI7Aki0kCBpnC5inCCxNeRAD4h1rHCTzPNJ8BgS9viCkEbxgCEmRHUF30UWwQAJNRhnWQ90DKgkcHrN8YGqtUdMM9AFLa1Y8kJOUeogVqSAgJdiFXZAMuRfBBsgbUYJgd1kQmaaICOKM+AWvQltnfwlm2QJglCIRoJAEA+LG14sCGQVJEkCoUHwABrP0GUysUhjy9AlSYWRvFWfxMDaPaAbAIQ6z+4tDFNTQasWdZ8H0EH6lEJpNCdNV-GkQt8AmRhOSMs0LSTBSMaxnGwnMGBLDVJ99FOaKURtGm6dWMBwHp-iN1eVmn34orYpZkB2qtVEQH8HH8lEFmdTla01RACSZewJcVSikjVlF9SnAe4YQBh6stLQAM3TpDE0G18NdbllW9qCEIKDVCZTjmjrsAdp3wIARzUCYTJgXXOMEb4ff4fAlOnS3Z0d85RJLJwX3mzwYaIoPAS+xhZBjnBCGnBk3fOABlU5Q6DTAkSM7Jg5eonA+D4AHNWCZLIe72daThYjYmE2MU7i2G+x9nTdoOKGaO0WJlOv1B9+mAAHoZ5gI5+7vMB6EkDpaFZL58GsNAHfT4Bm6cSvh4CW3Dr5wEiImFTRkjhVpnnSTOf4HyagsqySJoUi7Ic2+OyNwg0gvjbAAUAm0YMHZrWQFHC4c8YAAAMO4ACp4FIEQMgRBTsUFoBgDAAAwiATGqgmAbBgGcegKoEGkDONgyBbpPbrXdh7OhEwY6MOjpIFhhcyAQBLmXGB3Di74FLiwsuOBO40H9kmf825hyGyjF3Q23hU7fVLkyCOHYFSAKspVOCVVTJgUYIQTIEA9E0EajhYKcQtFAMwAAJXhmcQy9IICh3MQYhKLo9xBQPGkLwocTzDFss1bCo5cLWMwLYbca5TL6zkU1dA45JxwTLDnP+ET9TswiAmPWmlfIfwiPgAA1DmcJih75fh0U4BUNBSjmJhq-NAO0oDQVLmYOQtT6lqgVCrLAVEbQ9OLKwNUtRLiu1nBAd+7NXHsQiM-F2NpJl+QahETAwSrGKAihZZxWBg4n2FosnG5AGqYGvl0iZRydzOJyWkb4eInqhiKDQF0bpHnMhBCM6QZYpBQWcQTNuiyvk-KHBTKmEzpD+EuBC0G1JVh4nwIkOUcTSJqnuezG51cbQBkwFmUMN84X0CejGRwRkMWvAUumTMwY8UlVgEWEl7T6mWlDgAERxQSZ8QhmmtLpAqcM6TFBSHwJCpFeSAinB5TgGeAA9AAOhAIpAAfeVRSAAkM99BCVnI2UuYjsgcUxUIBiTF+LfCZHIVY0gJiEDpmM3Ys404-T-AlACQhHWl1WMaTApR+lqiSb+Jw2QoAAqNTxE1QbwQwhYEAA) with the below code.

```js
const F = L.set(L.identity, false)
const T = L.set(L.identity, true)
const add = (l, r) => L.get(L.add(r), l)
const adjust = (fn, i, xs) => L.modify(i, fn, xs)
const all = (c, xs) => L.all(c, L.elems, xs)
const always = L.set(L.identity)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = L.set(L.append)
const assoc = L.set
const assocPath = L.set
const concat = (xs, ys) => L.collect([L.elems, L.elems], [xs, ys])
const cond = cs => L.get(L.cond(...cs))
const contains = (x, xs) => L.or([L.elems, L.is(x)], xs)
const countBy = (f, xs) => L.countsAs(f, L.elems, xs)
const dissoc = L.remove
const dissocPath = L.remove
const divide = (l, r) => L.get(L.divide(r), l)
const drop = (n, xs) => L.remove(L.prefix(n), xs)
const dropLast = (n, xs) => L.remove(L.suffix(n), xs)
const filter = (xib, xs) => L.remove([L.elems, L.unless(xib)], xs)
const find = (xib, xs) => L.select([L.elems, L.when(xib)], xs)
const findIndex = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? i : undefined, L.elems, xs)
const flatten = L.collect(L.flatten)
const forEach = (xi2u, xs) => L.forEach(xi2u, L.elems, xs)
const head = L.get(0)
const identity = L.get(L.identity)
const ifElse = (c, t, e) => L.get(L.ifElse(c, t, e))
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
const multiply = (l, r) => L.get(L.multiply(r), l)
const negate = L.get(L.negate)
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
const split = (sep, s) => L.get(L.split(sep), s)
const splitAt = (n, xs) => [take(n, xs), drop(n, xs)]
const subtract = (l, r) => L.get(L.subtract(r), l)
const sum = L.sum(L.elems)
const tail = L.remove(0)
const take = (n, xs) => L.get(L.prefix(n), xs)
const takeLast = (n, xs) => L.get(L.suffix(n), xs)
const test = (re, s) => L.isDefined(L.matches(re), s)
const trim = L.remove(L.matches(/^\s+|\s+$/g))
const unless = (c, e) => L.get(L.ifElse(c, [], e))
const update = L.set
const values = L.collect(L.values)
const view = L.get
const when = (c, t) => L.get(L.ifElse(c, t, []))
```