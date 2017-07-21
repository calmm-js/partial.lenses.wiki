Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#PTAEEEAdIJwewB4EsC2BDALkgdgc1ABYYaQDOAXCLkhgQK4BGAdAMZwrADWcANnACbYAnsFQo6GNAyQ8aQgLQEApj0hKYoAO40CoAApoYWND1AAZJdlJLSAKFtsrGUHUj9MS0AF5QAClKSGEoANKBwkACU3gB85kwYMGhWAGZwMCi+4aEBHhH2IKDyRaAA8mqJWHBWhUX2jgGgACSQdKS6PgikMaAA2mZMpHTJyUgIvgAMEaH91hhlvp0RALoOVQ2NdFYESMnOHV1esX1MsEojY5PTA0pzkAuky6tOTaSQsiyePr4ModihTADFt1jqR3kpvqEGABqbBTOKzeaLFb1ZyNWbeeE3MpPdabdFfAEnB7A-qwcKkXyEshw-owJQoOAANyUZWRa1RKHUuE+cTQpFISFw2GxKKaaGgPCEGP6DP4OyE2NsBSK8lAABV6W8PGEGAArJQsZxsFDSbCYNI1eR1dnq6VMBiJbAsAj5MAq0AAUQQaBQbxsltdoAABcHQy43B5fD0AOQIaNLUIAb2arQI5F60aE8YAvnlRWgMa53EEo7H46EU21S1mlhE8kqwCGm6Bw8XwSghEmEOnE0IewAvHtom7pgDs2YnoTQPYYQ5abXTPQAnEsJ7mcc4GIWIyXE9nQmrfInu6BewP08OML5RxFJ6Bp6fZ015wQoyvb7n6wVmyHW5GegAjKEABMoQAMwJqelZpr0AAsq55jaLDbm2UZAaAoGgBBFYvlG8F1oGP4tkW-7oZhiYPoBmEAaOoQAQArKukGJsBPYPsmrxgougF0XRYF0fBq4Tohzz8ChpEgUmlEAdRtGgAxTGhD0mGHhRF6cUgHy+OhOn8fJsG3ssX6NqGv4kbuD70ZC6Zgfuj5DuKbx9qACDdK5ABUGHCRuoA8uZ4JqaAVmgE+tkHkeT6NI5koLG5oCecBhnGaZYb+UelnWVhdnJpyMDcjO6YAGyhCwY7eaKyTiRZ6bBaFdmNLl3IRUVJVlQRDZ-ru2UdSGqRwA5EhwOAMCJM5iY9aG4wDRg-WnhNzYMIY01DSNaBjdBi5lqEmbRtt-Y5tm82gBOE0nQU66ivgPhpXuSkAER9XdoTjKEd2LTAT3PqmpZxttWZ7fGRmBv5TBKAgQTYPwvjRlF-D8JIv1+AjoRpIKOAmFEhxhDAaNmqYUJI2gHnY7jGMiesaBw2qRMYgj3RRRKQiZDj1B490qOsyYoAE74dOeRz6M8AR34pZ1AWgLAmlKOmMlgcdSaSx8Dlwwj6bjEwAAc5U2u0YtHhLONK-JwFy3ZqmK9LYpU0TEya0l9gAEpMEg-CWFgGBMxRwQ-CwwT8MEITJMEuDBAQuZAA)

```js
// Approximating https://github.com/kolodny/immutability-helper with Partial Lenses

const update = (state, op) => L.transform(op, state)

// --- Operations ---

const $push = xs => [L.suffix(0), L.setOp(xs)]
const $unshift = xs => [L.prefix(0), L.setOp(xs)]
const $splice = (b, n, ...xs) => [L.slice(b, b+n), L.setOp(xs)]
const $set = L.setOp
const $unset = (...ps) => [L.props(...ps), L.removeOp]
const $merge = L.assignOp
const $apply = L.modifyOp

// --- Template object combinator ---

const T = L.branch

// --- Examples ---

//        update(['x'], {$push: ['y']})
const a = update(['x'], $push(['y']))

//        update(my, {x: {y: {z: {$set: 7}}}, a: {b: {$push: [9]}}})
const b = update({}, T({x: {y: {z: $set(7)}}, a: {b: $push([9])}}))

//        update([1, 2, 3], {$push: [4]})
const c = update([1, 2, 3], $push([4]))

//        update([1, 2, {a: [12, 17, 15]}], {2: {a: {$splice: [[1, 1, 13, 14]]}}})
const d = update([1, 2, {a: [12, 17, 15]}], [2, T({a: $splice(1, 1, 13, 14)})])

//        update({a: 5, b: 3}, {b: {$apply: x => x * 2}})
const e = update({a: 5, b: 3}, T({b: $apply(x => x * 2)}))

//        update({a: 5, b: 3}, {$merge: {b: 6, c: 7}})
const f = update({a: 5, b: 3}, $merge({b: 6, c: 7}))

// update({}, {
//   foo: {$autoArray: {
//     0: {$auto: {
//       bar: {$autoArray: {$push: ['x', 'y', 'z']}}
//     }}
//   }}
// })
const g = update({}, ["foo", 0, "bar", $push(['x', 'y', 'z'])])

// update.extend('$addtax', (tax, original) => original + (tax * original))
const $addTax = tax => $apply(original => original + (tax * original))
//        update({ price: 123 }, {price: {$addtax: 0.8}})
const h = update({ price: 123 }, T({price: $addTax(0.8)}))

R.identity({a,b,c,d,e,f,g,h})
```