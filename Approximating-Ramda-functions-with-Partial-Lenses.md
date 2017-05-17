Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**NOTE: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to gain some insight into the expressiveness of the Partial Lenses library.

```js
const all = (c, xs) => L.all(c, L.elems, xs)
const any = (c, xs) => L.any(c, L.elems, xs)
const append = L.set(L.append)
const assoc = L.set
const assocPath = L.set
const compose = L.compose // Lens composition can also compose unary functions.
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
const not = L.get(L.complement)
const nth = L.get
const omit = (ks, o) => L.remove([L.define({}), L.props(...ks)], o)
const over = L.modify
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

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAhgGwTAvDAFMANDAHhASlQD4YAZAOkQUx0oFMF6BbCHfAgKFEljjACeqDNjyES5KoNqTGLNmK49o8AA6r6YACbDKEelHSU46zVqXgVcCBBDBdFfVG6W+NuwAU4UABYOnLrwwoMyqIPoOIWERAPQx5JoQwSCh4QCWUGngwfzwCLbJqREArmBwAE5CAGalwJmWFIEqPMDewuj4OALiKKSUoEj0degA2gxMrHQUcqwAujgjnTDdsxZBPFBwaZDtuOw9fRQg5aPj8lNpEB0E84pNsFqXtvZolOUsIABu9Pcwj+7ALy+BzvZhfH7KB7lECqdpgfZEXqSMGPKoCU4ULT0KrbeijVZTGYQW4dHBpRGkNIwAA8MDAMAA-DBSlicWB6DoAFx4BG-LTQ1RkaywNDoeGKCRvD7fDGs3H4ghTCAINLAPEAWnF9KZLOxuK5MAADDdeZCYDiEFB6OVdmkAEYIyUUFFpNGyvXshWEibEnCkmDkiS4e3+wNM3Awbm6tkc02uc3bHSi4MOiVIvRyOoAQSuoYpeBDewDRHDkeZ2g9sdkPrjQTZWgAkhWI8n7Y7045M1Ac+g80HC2SSwGy9H9d7znczVUEN4rfTXhQBkxhpQZwAvdHvF6kADeZvoSTQY2mNZgW9mAG4zwZiuV6f0fCBwniW6Qs+VynABBRLu-P+jcCHA8yxGVYAF8CDWFQfHoOAk0kABzAx0GNX5E3oXAAHkql2dtSHrJssVwIwKCQwxKEua5FUneNtgyEFpTxY85U9UDqNXYVVjQyBrRFDA0nYPDJCcEjlVVPEBPJBZcFuDhuP0cpuyQdoBOWBQOCdETmMrL1hJVNV0FU8lbm6WsVG2K1yggDQrPodp1IOSQlyGQxjyJP0i0DJEqSZEZ1NmECZPHOYzNgAArEBtnsnAbHzSgIu2dAFDOSYYFi34ZxUBcyJIzKoCg2AmB2BciogDLEkIjDhCpbzysgIE-DQWEkVUOqIA8AVhGa0hWrNZgTFtAQhMoF03RS9S0iGmigmYWD5zpQ9SAgYpmDFcR4kgCgioQ3xfjAEA+MoHL+hSVQJk0fK9uBbKDF+FJ6NFABrBQQDiihQXBd0Y3QHcIKmVQBSuChgeek0YFeu7vhtBdRoEX5VG8RrENus0Ed8ABRABHdpVEE8G3pykZcckSjANuCHUcRzDoYwLQcGJwCnUJ4nKE+RBinoan0HMWSCpgNGfAAZW8S4cWA0VRAZgnkKJnBgF5+HVUenGXul8iKABmEgeB1RCBwCn4zO4pgGV0UGcckaQFRdFxqmHLVGouTUfeDRtFwtNDhEvR9LxQ0cGNaTZMIeHoS0Y3Do10Pw5Iok+c15rkecZ2YSxnG8depmZZZn8rjJ-W44Fan2jp-n88z1zs7ZhAOa5nn85DmFhcyCAxcPDAi2JjOO2ZuWFeT3WVbLjtnOGY94+1jW9ckKuOd9fHfneMO1Xs4MFAct6qhABAtBoCBV5i4L14XjljfoAAlNIEJ8PiOggS4D49yRN+3k4krxrzSHwUmH6ktLD9C68YUXK2lTBpDssMvryjYofEknl8wpj7DqCsMYDRFidvGD63wVI4HFGAw4mCmKUBYkxAkelxKGTJAAajAGDdBQQXYzmXqKd4OAADuMU3paSITpAARDw9izpvDABglcd4YN2FpT5k4fwKN4xiSYRgO+OB6CqTwYnUSPskqqRUY7YOZprIqm7DfXBjkRibEeniEx1F+QwjFAiWYvxlrMH8CtGOPo+abDSMgBcBDIGsVIYaLiZpzF2VFFYp0EDtLfWgdWeQsDBwSCpLSbUeARzILHNNFQIShRZQwOE7uyFvbkM1Dgxk5ZiEGk1Lojx5Q0jOJ8YxPxeI+ECP6lAYRB50AxAAHoAB0ICUIAD79MoQAEhiAhG4fNiiqC0N4UJwlZFBBnuLJyW9lzqxWXo+Mnw0j0FYQ4MiQA).