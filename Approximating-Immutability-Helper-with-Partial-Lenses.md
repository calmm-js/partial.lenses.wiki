Link to [playground](https://calmm-js.github.io/partial.lenses/playground.html#PTAEBUAsEsGdTqAhgO2QB3QJwPYA9oBbJAF2hzRwDMAoEOsUUSEk9WALhAHNoTIArgCMAdAGMchYAGscAGxwATFAE9gRQgJJIh0OXxUBaSAFM56E1gYNQA2NBTdQABSRYySOaAAyJlLBNYESYAQVBpFBwAdzQA4hQyMVBFaCoqSz8xEwR4fhMbEiwTUkI-ElBqUAADARRFEyoHE0Uq4IhTItBiFVAhbJw8rFA41ESbFLSMlCzcyFJQMVRQfWkzHr7QRrxmkRoaCX9ynHZQAF5QAG8aABJ0O0gOUDx4U4A+UABtbxFYATToPAACgADABKAA0Ph+JhIAHl0IDnqCALrgm61WAwKgkR7PM7vL4ibANAEgiFQgJwhFI1E3WDofRZR5ubgvd7fAIAR0BLKCxARgI+QkhKEhInFz2RoPxnw5jJMgOFvQA1ChyRyYfDEbAUaCIXSYY8NVS0dcMYbQIDxUSdTLCdhjrAreL2OqREVCDgAG4meG066lLDcExGkRIWD2bgoeGmpCYOQqUOeiYqGM3Eg4bjcOQhy3Wqi2t4Ukzc-N8uOAqh2qiQ77J1Kp6kygCEeF1oJoAF89gdYOUM+AsKhYFQcFhCGcEIRNNpdPoSCoABJmCxDIsa7k0a2woQAKxMYhIIjKWGggUBGi0Oj0BmX5ksHZE-MBgtWKkhXs8AhMUpljo+b7IqAAD8FTsABJgqMigKfnI34do8HzAAAesCAA+HwAIyGAAnMiHzArhyIAFTXMAIgkIEJCAm+0qgd8qSUU6IRYEOKgiHALFsZCAByAiEH0WA0ZB5K0aAjxvmiA5Dv4o7jjBX4mO2PYUH2tjoIopDZOcgKKLAkLHNK64UTJI5joQgLScOckWYZkJ6R2NACBpWnHnglF1JOwnvpsap-uBgFedavJGeyT5KA2Wp4DKVAoM6YZBvpTx6nsICgIYGWgAAongSCEAygTpRlewKNwgKgJhkLOZplGCgA5HgdWopctz3IhdUqE1nbSo5pXlQATFVLm1RcnaQhceCPBciaXAAXlN1yUo8ADsnZrZCSBTUIC13JiiF4Wt3WgL1mblQAzENNUKlhkKDaAZ3NRcrV7Z8AAsyJHSdZWgK9l1aYKlWgHdFybZ8mF3Zhy2QphACsH2Pf1U2g099LyohN0VdDF0Ve9H1rT1JWnaAMN-SNoMk70jxnWNlzbS1cYMjN0VFtFxFA-jx2E2VAAFABspMKiDjwU3T1PjQGljBltjz8wsK0c451WuSY7l+IogJ1dcSBaDgdWQgpcEmAZe4HiQoVMErtU4Cbh6gGhaGXDTsHwR2lsmG5Hnq5r2sZlxSCdfrztGxUNtmzKbuAtb+62-bnzNUHKV9aAUPqVdgKjeNNCjjgC0+zgfszVcwK5zrU00EIbgl77rH+ztbWfA1eugB1Td1bNXXdmtXadylTnDe7KuexrWuKIo2iNfr48GaevAoJ45tjtAs+eKAyqWuPoBs4vy9yInRMABwC+noDYNATIVf1Z2gDTFyn+fT1IKP4+PMCIj7wrXPlThR9C5sngBDfa4GYsw5nakgLqPUgA)

```js
// This is an approximation of
//
//   https://github.com/kolodny/immutability-helper
//
// using Partial Lenses.  A known semantic difference is the
// treatment of `undefined`.  There may be other semantic
// differences that can likely be fixed.

const ops = {
  $push: xs => [L.suffix(0), L.setOp(xs)],
  $unshift: xs => [L.prefix(0), L.setOp(xs)],
  $splice: args => L.seq(args.map(([b, n, ...xs]) => [L.slice(b, b+n), L.setOp(xs)])),
  $set: L.setOp,
  $unset: (...ps) => [L.props(...ps), L.removeOp],
  $merge: L.assignOp,
  $apply: L.modifyOp,
  $toggle: (...fs) => L.seq(...fs.map(f => [f, L.modifyOp(x => !x)]))
}

const toTransform = immutabilityHelper => L.seq(
  ...Object.entries(immutabilityHelper)
  .map(([key, value]) => ops[key] ? ops[key](value)
       : [/^0|[1-9][0-9]*$/.test(key) ? L.iftes(Array.isArray, Number(key), key) : key,
          toTransform(value)]))

const update = (ds, op) => L.transform(toTransform(op), ds)

update.extend = (key, fn) => ops[key] = (...args) => L.modifyOp(x => fn(...args, x))

// --- Examples ---

log( 1, update(['x'], {$push: ['y']}) )

log( 2, update({}, {x: {y: {z: {$set: 7}}}, a: {b: {$push: [9]}}}) )

log( 3, update([1, 2, 3], {$push: [4]}) )

log( 4, update([1, 2, {a: [12, 17, 15]}], {2: {a: {$splice: [[1, 1, 13, 14]]}}}) )

log( 5, update({a: 5, b: 3}, {b: {$apply: x => x * 2}}) )

log( 6, update({a: 5, b: 3}, {$merge: {b: 6, c: 7}}) )

update.extend('$auto', (value, object) =>  update(object || {}, value))
update.extend('$autoArray', (value, object) => update(object || [], value))
log( 7, update({}, {
  foo: {$autoArray: {
    0: {$auto: {
      bar: {$autoArray: {$push: ['x', 'y', 'z']}}
    }}
  }}
}))

update.extend('$addtax', (tax, original) => original + (tax * original))
log( 8, update({ price: 123 }, {price: {$addtax: 0.8}}) )

log( 9, update({a: false}, {$toggle: ['a']}) )
```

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