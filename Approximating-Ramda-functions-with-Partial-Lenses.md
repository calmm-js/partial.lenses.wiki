Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**NOTE: The below implementations are not necessarily perfect matches with similarly named Ramda functions and the below implementations are not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to gain some insight into expressiveness of the Partial Lenses library.

```js
const all = (c, xs) => L.all(c, L.elems, xs)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = L.set(L.append)
const assoc = L.set
const assocPath = L.set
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
const nth = L.get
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

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAhgGwTAvDAFMANDAHhASlQD4YAZAOkQUx0oFMF6BbCHfAgKFEljjACeqDNjyES5KoNqTGLNmK49o8AA6r6YACbDKEelHSU46zVqXgVcCBBDBdFfVG6W+NuwAU4UABYOnLrwwWgCW7vZolABOLCAAbvSBKqHhXr4OMczxicqwWlEgqsLoYOziKKSUWaEAZgLoANqUWvQ1IWD0jQC6BHQUcqxdOOi4OCFEFTAhMAA8MGAwAPwwAK7are30OgBceGUWQfmFZNawaCX7EtGxCY3NGx3dvZIQCCHAnQC0pfNLq+ttDo7GAABgIQ0USVgbQQUHoUWKuBCACNLpMqiBavUmhQWoDOg0en0BhAISMxhNSEjkeSpkRlrgYLs1njNlp9lCYICdOdqWjKo45MAoABBCDoWnjCTUyX0vBM-6soHEpisDm5LntLQASXWjN5KP5LyFovFsulKPNy2mzIBbJV8nVri5CG8cIWkQooCQ9GFRgoroAXvUYhFSABvDX0CDCHEknChroAbhgMSgKyiC0owB8IBA+hGEhFUSicAEFDCxdL9VwcujCsJBAAvgQDiofPQ4DzJABzAzoMGcrX0XAAeRqiKN3N1LVw-r7hkoYRGradQXaITOkky2TuuIeBKJkld0B6Q8g8K36BC7CNen7ejeH2vWHGOAauAhHHP+iioqQxQ3jAAgKBwVyCoYOJKoezyPu8nRAeMEIgWuKjtHCUQQBomH0MUoHlAK3pMH6caqgo5qTNMywNKBXQNp+DqDKhsAAFYgO0eE4DYlKSGx7ToAoDBkVxhCcieW6UAu-riW2sDMCYiIhAId4UNUIR1P68Z4EpzEwMwnYevMMaTBAKzMCU4gAPRGQGmg9r4nJgOknoLpyqjeH4LkGG5HkAKIAI7FKot4wCAPGSf2DTBZIy61hCYU+b4o4Iuc7IwNFtbgVJUV9HEiArPQyXoOYX6yelHkAMreGEbT1ucogZeFFDZdFwClW57wANZBQoYVZQ+FCqAUqjihQY0jc8CUaqoCArMA3XnBlBGSGpGlCY6vb9qozzftNMQaNok6KOBTj+q88EDjgYLvgxkJ7Zic0SYNBRaI9mlkWVQ2FA4rn3aoAVBSFfXos1kXRUu4pxTgU3Ol9qjJcUaXRcDAotbl+WFVExXgtDn3DVVUA1SEdUYKM6W4-1kGte1f3GRgI0UyDRG+pBlBw6N42EOjs3RvFZUxK9Hx4UiCj4U1NQgAgWg0BAItcYxYucgLc30AASiEPY+Fe+BhPLx0gxLUtYwJIVSpMOuQ3rb4wIJ-TCXdzoxCxLOKai+sCqt2L3PiTwK2SZNm1SloB3KLIHsCZO7Y7Ny4ecQE-GBIM7rcUEHr7LxPghYwANRgDjDtBPtrpC+cMQ4AA7lxTWnanPsAER17BqneDm0boDE+eVzbZXnSXGAQEB9BAYnqMDb3nQDzgQ87aJGpYW8opXgny0NFAcCdZ0y-PEcqgXIoXScqZzD+GZ73yGVa8hMgnrJwS3ubOnIJnhqa8b8UW-gZ7e7Qen61MaTFIJDTDmAsBkCow74jSlHIIr96AnBUOcD+IMpJwWfN8HAoDFThwVN8GeF8oghGPjfGO3804NybvJKArdxSWQAHoAB0IDZwAD6MOzgAEksj2cEZUViqC0N4WOxpnAajyjzOm2ZJbEUXBQMRBVCBAA).