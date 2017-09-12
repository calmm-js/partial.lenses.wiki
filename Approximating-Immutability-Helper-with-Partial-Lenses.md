Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#PTAEEEAdIJwewB4EsC2BDALkgdgc1ABYYaQDOAXCLkhgQK4BGAdAMZwrADWcANnACbYAnsFQo6GNAyQ8aQgLQEApj0hKYoAO40CoAApoYWND1AAZJdlJLSAKFtsrGUHUj9MS0AF5QAClKSGEoANKBwkACU3gB85kwYMGhWAGZwMCi+4aEBHhH2IKDyRaAA8mqJWHBWhUX2jgGgACSQdKS6PgikMaAA2mZMpHTJyUgIvgAMEaH91hhlvp0RALoOVQ2NdFYESMnOHV1esX1MsEojY5PTA0pzkAuky6tOTaSQsiyePr4ModihTADFt1jqR3kpvqEGABqbBTOKzeaLFb1ZyNWbeeE3MpPdabdFfAEnB7A-qwcKkXyEshw-owJQoOAANyUZWRa1RKHUuE+cTQpFISFw2GxKKaaGgPCEGP6DP4OyE2NsBSK8lAABV6W8PGEGAArJQsZxsFDSbCYNI1eR1dnq6VMBiJbAsAj5MAq0AAUQQaBQbxslutzz4+B89V4SiYwddoAABaBYy43B5fD0AOQIVNLUIAb2arQI5F6qaEmYAvnlg75QABGUKudxBFPpzOhPNtJslpYRKJ5JVgONxxMN8EoIQ5hCF7NCScAL0naJuhYA7KXV6E0JOGPOWm1Cz0AJxLVfl2yV0AAJjrScb2dLoTVvmzE9AU9nhYXGF8S4ia9AG5fW5NDuBApoeP7lj20YDvG9bJj0tYXqEADMWYvm2Ba9AALEeFZwLgVZIVew4pghl6gChrbASm2HdqAvYFNBQ5waROb-vBZHVkuoTVgArEeqHZuek7-rmrxgnu8HcdxhE1thR6rrh+GgJhRHMaEZHZmx1YcVxNZ8aWqE9GRD6ae+YlIB8vgIdZMnVphP7LJBfYJoOsE3v+PGQoWSF3gB87im806gAg3QhQAVBeCmnnhVaeUx7mFnFgE+fej6AY0AWSgsoWgBF54OU5DEJvF4KmaASXeb5uacjA3KboWABsoQsMuUVnk1JWPh5Xnkb5jQ1dyaWNc1rW0fRYBuaVVXOXGqRwP5EhwOAMCJEF2YzQm4wLRg80vht0EMIY21LStaBrehe7NqExaptdM5lqW+2gKuG0vQUJ5nrpk2Pr5PQAERzX9oTjKEf2HTAQNAfmTYZtdJZ3Zmjl0dGk1MEoCBBNg-C+KmGX8Pwkiw34hOhGkgo4CYUSHGEMDk2aphQsTaDhTTdOU3kop4-warMxihPdBlEpCJktPUPT3Rk2LJigIzvj8xFksUzw3Ybd92agLAFlKIW2lIc9Oaax8-n44ThbjEwAAcbUxaAFuqTeGu00bNbnnrvkmYb2tivjPMXJbBV0UAA)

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

const log = console.log

//      update(['x'], {$push: ['y']})
log( 1, update(['x'], $push(['y'])) )

//      update(my, {x: {y: {z: {$set: 7}}}, a: {b: {$push: [9]}}})
log( 2, update({}, T({x: {y: {z: $set(7)}}, a: {b: $push([9])}})) )

//      update([1, 2, 3], {$push: [4]})
log( 3, update([1, 2, 3], $push([4])) )

//      update([1, 2, {a: [12, 17, 15]}], {2: {a: {$splice: [[1, 1, 13, 14]]}}})
log( 4, update([1, 2, {a: [12, 17, 15]}], [2, T({a: $splice(1, 1, 13, 14)})]) )

//      update({a: 5, b: 3}, {b: {$apply: x => x * 2}})
log( 5, update({a: 5, b: 3}, T({b: $apply(x => x * 2)})) )

//      update({a: 5, b: 3}, {$merge: {b: 6, c: 7}})
log( 6, update({a: 5, b: 3}, $merge({b: 6, c: 7})) )

// update({}, {
//   foo: {$autoArray: {
//     0: {$auto: {
//       bar: {$autoArray: {$push: ['x', 'y', 'z']}}
//     }}
//   }}
// })
log( 7, update({}, ["foo", 0, "bar", $push(['x', 'y', 'z'])]) )

// update.extend('$addtax', (tax, original) => original + (tax * original))
const $addTax = tax => $apply(original => original + (tax * original))
//   update({ price: 123 }, {price: {$addtax: 0.8}})
log( 8, update({ price: 123 }, T({price: $addTax(0.8)})) )
```