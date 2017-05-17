Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**NOTE: The below implementations are not necessarily perfect matches with similarly named Ramda functions and the below implementations are not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to gain some insight into expressiveness of the Partial Lenses library.

```js
const all = (c, xs) => L.all(c, L.elems, xs)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = (x, xs) => L.set(L.append, x, xs)
const assoc = L.set
const assocPath = L.set
const dissoc = L.remove
const dissocPath = L.remove
const drop = (n, xs) => L.modify([L.define([]), L.elems], (x, i) => i < n ? undefined : x, xs)
const dropLast = (n, xs) => L.remove([L.define([]), L.slice(-n, n ? undefined : 0)], xs)
const filter = (xib, xs) => L.modify([L.define([]), L.elems], (x, i) => xib(x, i) ? x : undefined, xs)
const find = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? x : undefined, L.elems, xs)
const findIndex = (xib, xs) => L.selectAs((x, i) => xib(x, i) ? i : undefined, L.elems, xs)
const flatten = xs => L.collect(L.lazy(rec => {const es = [L.elems, rec]; return L.choose(x => Array.isArray(x) ? es : [])}), xs)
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
const values = o => L.collect(L.values, o)
```

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAhgGwTAvDAFMANDAHhASlQD4YAZAOkQUx0oFMF6BbCHfAgKFEljjACeqDNjyES5KoNqTGLNmK49o8AA6r6YACbD0uduJSlKEelHSU46zVvYGl4FXAgQQwYSbPdHfF24AKcFAAFh4UplDevDBaAJZ+7miUAE4sIABu9FEqcQmBIWGpzBlZyrBaySCqumD2EpTFcQBmAugA2pRa9E2xYPTtALoEdBRyrAM4ejixREYwsTAAPDBgMAD8MACu2t299DoAXHj22eWVqmTOsGjotYr1FEUl7Z27fYPDkhAIscD9ALR3VYbbZdHp9Q4wAAMBAmilOMB6CCg9GSulwsQARnU5g0QM1Wh0KGC9h8RmMIHCpvNZqQMZjqTN1ngYEdQW99icyojejobvSccZwnJgFAAIIQdCM2l4LHS5m4VlbHbgzmyJisLk+HnaACSO0V-Kxgq+IvFkvlc3p8o2CzZKr2tnV8i10SaCCCKNWaHwD1ASHooosFA9AC9WqlEqQAN7c+gQYREik4SMDADcMFSUE2yVWlGAwRAIFMegkYuSyTgAgo8XLldauCIG3jSraQwAvp8OAjgvQ4HzJABzMzoGEI3n0XAAeSa6JN4K0+q6uGDw-MlHiegIXcI47AsWukiemRexI5ZMkHugQz3pmSh-QsTs91xwvX4R+f0fWBmODauDhbtuV6O9xSQXQnxgAQFA4B4IlPEl3jbT4TE-fpIJmOFoNdFRehRZIIA0Aj6F0GDDCFf0mCDJMNQUS1SAWDY2hggZWwA8laMA3duQAKxAXpSJwFwZUoPjenQBQGFooTuO1K9D0oNdg3khxomYKx0ViAQTTxAlg2TWVtPhblmD7b0VgTOYIE2ZhbnEAB6CyQ00QcQgRMACiSCg1wRVQglCLyfO5PyQgAUQAR10VRnxAETvJHNposkTdGzhWLfP8qc0RuJ0ksbB4lMSkZ0kQTZ6Cy9AtFhdhVJUELggAZSCeIehbG5RDyuLCqS4BANq2BVF+ABrKKFFigqR0oVRzklCg5tUQgcHS4KEE2YARpuPLyMkRpYhafTpKHEdVB3fqYGm+gNG0OcXyFeDUN+fooRwGE-3Y4ztWm-E1oUigvq0H6DvkM6vuqQKvGC84IqimKuoSpKN0lVKlpB84st0XKUYm8wiskErVvK5JKuqmBls+84mqgFrYjajB9HOrHX26nBepq3yZtGxmKJAANqKmmb0Dmv7Frx0r4zSs7UgBv5SIxBQyLipoea0GgIDloSOJdD7oiltb6AAJViQdggffB4g127JCVhAKilGDphlM2kYt38YEk0ZDqA7VUh4wNTeNS3dL2wlXlVC8pPkKl6aZK05WjptlUQ-YlXpr2dbSTIIJwO5YNfY9+iJJPw4-R7v3mABqMASbTlRUlUD0ZZuVIcAAdyEuL4ML88ACJu5Qih1KgAt43QVISbbt2zu+R7SMg+hINzoUlIer8IDn12a9gQifnFB8c+2tooDgIb+n3z4KiqW57AGBFrOYMI76B1gzqP2JkC8-OEPPZCXpvbkj5PjUHSA98TBy-mHH+zpxiTHjhIBYyxgQsntEnJ0m8YAAPoJcFQNwz7Y2DNPL8gJs7MnZKqSEgJToIigMkWI98P4ZwLqHUkvd+6D2HpKeyAA9AAOhAcuAAfXh5cAAk9lBywjOpsVQWgggkS8hEBE+MyqWVJn6HmVF3xKPjCjIAA).