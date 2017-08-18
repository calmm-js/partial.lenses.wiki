Is it possible to compute running sums using optics?

For example, if you have an object `{x: 2, y: -1, z: 3}` you would sum the values from left-to-right and produce `{x: 2, y: 1, z: 4}`.

**Answer:** Yes, it is possible.  However, it requires somewhat advanced techniques.  Optic combinators do not accumulate results themselves.  What they can do, however, is to create monadic operations that can, among many others things, accumulate state while performing transformations.  The way to do this is to use [`L.traverse`](https://github.com/calmm-js/partial.lenses#L-traverse) with the [state monad](https://wiki.haskell.org/State_Monad) (actually, an [applicative](https://en.wikibooks.org/wiki/Haskell/Applicative_functors) is enough).

So, first we need a [Static Land](https://github.com/rpominov/static-land) compatible state monad implementation:

```js
// This helper just augments a monad with some required derivable functions
const Monad = m => {
  const {of, chain} = m
  return {ap: (x2yS, xS) => chain(x2y => chain(x => of(x2y(x)), xS), x2yS),
          map: (x2y, xS) => chain(x => of(x2y(x)), xS),
          ...m}
}

// The state monad definition
const StateM = Monad({
  of: result => state => ({result, state}),
  chain: (x2yS, xS) => state0 => {
    const {result, state} = xS(state0)
    return x2yS(result)(state)
  },
  mapState: fn => state => {
    const result = fn(state)
    return {result, state: result}
  },
  run: (state0, xS) => xS(state0).result
})
```

The above implementation is general purpose and not specific to just this problem.

We can then define a function that uses the state monad to keep the running sum in the state:

```js
const accumS = x => StateM.mapState(R.add(x))
```

And then we can use traverse to build up state monad operations to compute the running sums:

```js
StateM.run(0, L.traverse(StateM, accumS, L.values, {x: 2, y: -1, z: 3}))
// {x: 2, y: 1, z: 4}
```

Here is a [playground](https://calmm-js.github.io/partial.lenses/playground.html#PTAECpNAxBLAnAzgF1AdwKagCYYGawB2WAhqAMrInKwDGoAMiYdqLQPYC2ADtbAEYAbLCmpZO7QiVaRwAKDkhQAFQAWsRKFUZB3DPFAArAK4pQJYwHNOGQsk1kJU1mljJVoRFyzwMAR2MEDFZceFgANxIhLDxjQloaSUQ5DkIzAFlJaVAAXlBOXIA+UABvFKTUEvY8ABo2VRIiAF9c-LlfZGN4QlKSbgAuUAAKAA8AJgBPcjqR8gBKIvrGwlHJxdoGolHF6tWJ0bm5mfmZyZO5Tj7BveOFnOKN5e370F3x-ZHD25q5ADp-zhNORAxRgNQiKjIcRZEL4IhuWCScppVCUMTpVqZZxDMrVQa+RDGQSoF6iKGLHEEonIOpkjBNI4pTaEa7vaagWZ3Yp0gAMizKqTMJSpxNpkPprVmQ15c3aGE63Q5ZyGIuQc2l4tlTR+l24aKhgzwPVJ4v5yLMqtaRo1YllHS6PWFGEJos84vxzupQO17Ti115t0WUplv1VwNloIgUHBPUwoFMWHcELE+Rh6DcHmQ8BI4X0iET7HMtFoxk4RJTqs0sgUSjUGnyfQcPR0GBsdlAyELZDpqecrz02cSPXc1CLJbLgjEyUFqBIxdL5Eli31GHSv11K6GACVftJsAcI7X1Jp6yYzN3VOx4COWKA8FeGwBrIiWDvaHDOoKseBxQgvzylpoWbMIg97wJcQ7mqgP6EH+hCWOQgGtEMNKeFyFDimuMFDDydQML8wG5kgGBDCu6R1HO47sqhiCHDWYLaLGWC0Mw8b5m+Pi-v+hKcEB2ZpGBEGIrGGYfogX4dtmRGICQgjmLe2DUCQcg7rAuB2G4+xlMwACC8DZhM+JcfBiG8UM+F4JOyBQoQdQANoAIz2WMdQOQAuq5zl1AAzHUAAsHmgL5oB2QFdQAKxuYyzAAPL8IYGAJEZsEvqZiDmb8-D8RsOIAF6DHZgUjAVgWGSFbkMnUJTFUFdRlQAtE5oD5aAYwMuGQA) that explores this problem.