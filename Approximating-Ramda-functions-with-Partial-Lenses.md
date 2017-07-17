Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAhgGwTAvDAFMANDAHhASlQD4YAZAOkQUx0oFMF6BbCHfAgKFEljjACeqDNjyES5KoNqTGLNmK49o8AA6r6YACbDKEelHSU46zVqXgVcCBBDBdFfVG6W+NuwAU4UABYOnLrwwPMDewuj4OALiKKSUoEj0wIYA2gxMrHQUcqwAujgpkTDRuRZBPFBwAJaQ4bjsMXEUIABO6GnZGQqUVRARBPmKgSpavbb2aJQtLCAAbvTDsKPuwF6+DtPMcwvKSy0gquFgDUSxklujAGYC7ZRa9Jc19O2lWTkQgxE4VaekVTAAHhgYBgAH4YABXbQPJ46ABceBOixgWn2qjI1lgaHQx0UEimM3mtwo90eYGeKVekggCCqwGeAFpcSDwVDSbCYAiAAwDJG7GCPBBQegtOpVABGJ3xFAuVWuxPZ5JeBDeXU+9RgPwkuAlX01RHBuE5kOhZPoWj5rgFNR02J1krxZz0cmSAEE+nqtWd7Z6DXhjWyYeSLbIupagmStABJaFGu0SqVOxwuqDu9C+7W6jVa8H-BGBs0h9LycMqS4IbzCkGTCgJJjJIwUCsALxu0wmTWAPhAIH0EQkrpaLTgAgovUHw5uuD9HXeOHbuWNlIIK+RPnocFtkgA5gZ0DzkTb6LgAPKXOqJ0iRmP3XCN3eGHp9acqob8mpVLGSTbbBVBilUpQFbQKUh6QCKX7oFU7CXtSe56LS9JQVgPwFLggwcGB+gtKmSDhNBxQKBw0pOH+ZrKlkNJ0s8BE-IM0SlrANTCi0EAaKx9DhERjSSHWSSpMWmQYNmvyamCMApERi4IoUgyCR8jEwAAViANRcTgNiiZQKk1Og3SdCWMCaciwFfpQD6NqZZQqEwtQ1rZEAmZoEA3sewj-GcVROZAax+GghxnKo3kQB4aLCAFpBBfyzAmA4sryvE3a9s8cZNPo8gTiOZBVAA1ilfrycalCzIgEL0IQ1mwMwG7VsCEASBAELMDi4gAPR1U2mjbr4yLVS0u7hAg85acmj4UKoaJ9BQ00nuKSn8RQeXROgLQrvOOAIJVwLgJx2KiMRSZgDtMjyYpR1mRQFnxCAzCqBkmhQFtYDrDWD7Ijdn7hDlCggCNP5Eh0irPAA3gAvq+lATQcU3Td9vIwL973zKKNbxQIyKqN4fk7gYGNYwAogAjuEqgwQjI0WSkpOSL0-SDIj-KY74J4oxgIbU9O0qU9TxWlfQLPoOYGFbUzPgAMreL0jzleEogcxTe5UzgwDCxjdI5STP0K2NUOqDD42EDgDNWqoVQaOE00UJcPHmfBtY3aoyXoJb1srjArXtR4ZucVCcAtEIlxQskVSWBQGMIBCwAa9iHM2zKIBXDcp044YqivphjPTBo2gXo6aV21RSFcjgPJoRhhAY-sWiRxdUPVw28ki2F-lY+77UAAa6wAVO3qAoGgndYz3FAwDAADCIAQggOiILYMA+HA8wwO3z0+MPlcHET4UE4TG+qCz2-My0e8S1AUtVDLLe+Kf5-lXv9Ux1r0p8Q2HS6-resQxQJUR+V9NbdMeuu0MAQB1AobiI1LggGnjQUBvQNKqkMhnK0gDI70AAEpVG3D4SC+B4FGVgpQKB082h6TJl6UgeDnwIP1DQ5OyCgjTHmskMUDoDpNDRmRJ4FFQzyHVN8USPoRLiQLByBEGoGEqH+sA5CwJCEUGkVwpUy5KKIRot8AA1GAeGkjYBZwrPScI0wcAAHcNIjVIoDf86AABENiv4xSgF2cqK16DwzMUZLaTh-C435IXGREACL0AIuwlOjZ-F6SCahN8Vo2K0lTJBXEoSUiVDyjiE4OBUQHHSYoXIyJGrMH8E1Rs7wtqVCqMgGsiirHkRUTALkoF+SpJkUkuOnCancLqfJfh+oJD-CBCyf0+ZTSwkUs0jEKhsStO1uEtR6AmQ4EGaI4MxomTpwrk0loVRClVMJBSO41i7EOO8M4vorUAB6AAdCAGiAA+1yNEABJWrbgGFtCEqgtDeGAc6Zw-If5lQfrxaB9YxoAvKltWYF8TEOAfEAA) with the below code.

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
const flatten = L.collect(L.lazy(rec => L.choose(x => Array.isArray(x) ? [L.elems, rec] : [])))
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
const map = L.modify(L.choose(x => L.seemsArrayLike(x) ? L.elems : L.values))
const mean = ns => sum(ns) / ns.length
const merge = (l, r) => L.set(L.props(...Object.keys(r)), r, l)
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