Below is a non-exhaustive list of functions in the style of [Ramda](http://ramdajs.com/) implemented using only Partial Lenses.

**IMPORTANT: The below implementations are not necessarily perfect matches with similarly named Ramda functions.  The below implementations are also not necessarily the best implementations of those functions in terms of Partial Lenses.**

The intention is to give the reader one way to *gain some insight* into the expressiveness of the Partial Lenses library.

It should also be noted that this is not how Partial Lenses are designed to be used.  The idea with Partial Lenses is to compose an optic that targets a number of elements in a data structure and then lets you perform various operations on those elements, while also maintaining invariants of said data structure.  Most of the below examples encapsulate the used optics, which means that they can no longer be used as optics, which essentially defeats the advantages that optics can provide for manipulating more complex data structures in a compositional manner.

Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAYjAvDAMgOggUygCnQSwBNMwp8oBPAGhgDMBDAGywEoAoUSWAFSVQ2x40REmUo0oAJwCumdp2gx6hAFbTFyHLTA18NAB4QWSAHz8AtiEL5aFHHro6Yh+eEVNGfHMANHT-D28adExGTHMIX1cuJUYAd3oKCD50LFwCYlJyCmj3MAovH2c-RDN0enyg-lDwyOLc2HoAByaSQhSBdLRm1rBCBqUICBBgDrSON0ahkYAFeigACzHsCZjOYHmvQxok41L+UEYw4FwAbRCwiOC0GoiAXRpT7Zgku4HOduRgZP30AHNBOgPjg0KDvix3uAoPR8JAtlF-OgQJIcOcbpc6gQIDh9CwHvVVopQNJSAAhAqaWgI35oYmkCAAQWxVOqGKihNg1mmo2Q6Ek4RAADdMByYFzhsA5osOvzLMLRYRJCAml4nC5EWhZULMEImvzaPh9DgwCx2QpOUqmih6BoYMbqWVNQLhUIINJaAajSazZM6PhGFBMJItvgAEYO-hal1o26YtAksJDHFhvE+mIGvoh8P1DVYY5nC61a5xBYkZOh1ME81+voAST6mH0WYjqRqJyZOBxuj2Zn0Ya7MHwxgA-IOYAAuGAk4gZzCEa6xtOKWiMeaBsAdQ75oQrtckAa0ZEAUXowCWmj7ACZpC20IfJCez8nrwu2VXfaXlB0AbgAAwDEQskob9AWETIxByUUbCPZhMEKCQaDkDUfyEaDYKqKBEIhKCG30AB5Wh4RzfYM0IetiCNf5QPwbFcVNd8YlhcgZWdHV0FXaAAMgINYE0Bx9FvNJXUYfBgB1PQh0efR8RcHCsEkKAGSOLwHCSQTQIgESxPsbsdjqWTq1hQNJAgVoTLgzR9JKR0t0wE5UULK47QEwcezHUdTn0u4JxgJ58UciAZKMUUVBAWEvDqIY3PQULYRwONFxgKLRQ43j+BQ9ibSgAYwjhXk0FyiAUpICByMbPh8H8fBisgKVzxgFV9iaGqIBmS0+Easxmurcxmg6SxrFsIQzxAEAsBxXNMFqBlJEkRIUHwABrHVcRgUcAp89BBSYWQjAGcxMAqfrDrAIRY32oMAS8RgaEkaLuiGfA-lOjJRGyW6aEYAYwHACy7SKdUaR+sAdSKAKl1gH60qorpQHMJpLlEb7pXyn9RRAQjUewethXMnB-3R8xmM0Ra6hAe6ozYtA9WVbFQTQUn6PJ9Hcf6qwbAoUUmnmeqYa5nmjwARy8JoDBocnkMEU5Rf4GicUrZnq25xY8ODTR5wagx7pQ6Xrm2xhZFVnB+hkgZlYWABleYaINTAfn+mgZdWmkdZl4BTa50TFpFsntdAmmmjp0FA6Zs38FaLx6doaz0tAuGmjGnUo72mAAHpU5gGZw7gkl6EkApaBJE58DcNAuYN4Bvc0J2Y-QAaObOt8YZwJp6IM309UwXpPmc9Suk00SdV-Gh-ykoKzaVQhpBODoaan+yAon5UOp5tOM4AAwDgAqdekEQZBN55ne0BgGAAGEQGkRh2iYYYYAWehhRgdfSAWY+uctIWV8WIWP+VVXv4LFVn-JoVsyAQFtvbc2YCbb4DtiA+2LdfYalsvZNEAcg7UyMHrHadt8SK19Pyeef14p9kireQ819GCkJojQBKb524xCIdPTAAAlJ6Cw0o4ggLQpKFCQDXxRPFMWrl-CGDli5Ookk+GsiLAxRQ-IVB2S4X2bMgNHSUwcuiOR6ASxllUZWRhCjWIqRoGqWuTo5RUwHtpBw+AADU3p5GwH5AjU8JD+Q0DiHQ+6Qk67zDPHbHA-J6LeKSgMfkuMsAgS6JEoMrBRRpGWFARJWkSE8MQvxCxGUMBpPig4TA0ijGwFMiJRSXDzFuVONCZa9p6g0EVMqOpLg7iJOkOYMY7TG61AGNCf0LErH416fQZaqpbw5M7p6Y0bdgrVhqZga0tpmnZI0u6KZTjikwCkPgDp+VNH+KgIE7EqcAB6AAdCA9iAA+Fz7EABJU5-GwtWBMdtEFFCQi7aitAYLjSKKcfEcgBjSCaIQeYf1WwpOrPrXam4BHbi2rg2ZvpBRwLiDE0UeiNyaCKNlSWXQ0J-IQr5N4LAgA) with the below code.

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
const cond = cs => L.get(L.cond(...cs))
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
const unless = (c, e) => L.get(L.ifElse(c, [], e))
const update = L.set
const values = L.collect(L.values)
const view = L.get
const when = (c, t) => L.get(L.ifElse(c, t, []))
```