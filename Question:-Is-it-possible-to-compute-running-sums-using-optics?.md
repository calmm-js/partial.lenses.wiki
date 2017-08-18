Is it possible to compute running sums using optics?

For example, if you have an object `{x: 2, y: -1, z: 3}` you would sum the values from left-to-right and produce `{x: 2, y: 1, z: 4}`.

**Answer:** Yes, it is possible.  However, it requires somewhat advanced techniques.  Optic combinators do not accumulate results themselves.  What they can do, however, is to create operations that can, among many others things, accumulate state while performing transformations.  The way to do this is to use [`L.traverse`](https://github.com/calmm-js/partial.lenses#L-traverse) with the [state applicative](https://wiki.haskell.org/State_Monad).

So, first we need a [Static Land](https://github.com/rpominov/static-land) compatible state applicative implementation:

```js
const State = {
  of: result => state => ({state, result}),
  ap: (x2yS, xS) => state0 => {
    const {state: state1, result: x2y} = x2yS(state0)
    const {state, result: x} = xS(state1)
    return {state, result: x2y(x)}
  },
  map: (x2y, xS) => State.ap(State.of(x2y), xS),
  mapState: fn => state => {
    const result = fn(state)
    return {state: result, result}
  },
  run: (s, xS) => xS(s).result
}
```

The above implementation is general purpose and not specific to just this problem.

We can then define a function that uses the state applicative to keep the running sum in the state:

```js
const accum = x => State.mapState(R.add(x))
```

And then we can use traverse to build up operations and run them to compute the running sums:

```js
State.run(0, L.traverse(State, accum, L.values, {x: 2, y: -1, z: 3}))
// {x: 2, y: 1, z: 4}
```

Here is a [playground](https://calmm-js.github.io/partial.lenses/playground.html#PTAECpNAxBLAnAzgF1AdwKagCYYGawB2WAhqAMrInKwDGoAMiYdqLQPYC2ADtbAEYAbLCmpZO7QiVaRwAKDkhQAFQAWIqslLdugunwBuWXAUKwakuR0IoKmrAF5QAbzns8ALlDwMiAK6CqA4AfKCiWqAhoAAUzuEYADTevgHIAL4AlAlyJNxe0QAeAEwAnuRJBeQZkaHxAAw1LlaStnH2XvEAjEk+-oFexSVpkaCD5NH1Gc02qG1iPSn9o8NOlRP2nVM+yH7whC7xC33IA6WFGWlyadmcufmDFVWNlGIAdLnRL1qv7oWlWaMqjdcl8MF48PsovFGq5rLZeqkRhD1mIthgdnsDu1kscjqlLtc5PA-IR8ohHtUomtEBlXgjAlcFEpZCp1PtMKA-IgsMh1GF7KAJFJWGhzKpQMh4CQjEgeexQCRaLQ-JwAmIcalEBBIEywGpYFrbtwtcxQBhhJwMIRUMh5WRoULpKB2NwMFKLPtedQFUqVWqtIhprZFcrOCMCs97K8jaDogAld7YbDnKaKPWqA2gTMAKy5qHtqnY8C9LFAeCLgpIAGsiABzCV83CIBAYVjEwhmQj1-ycLWS5iIcvwW4eoOodud2vkFVapzRZBJGmRt7t6J1JIMV79mXcz72JIhlVJBdhDKppRqK3oLC0U1cnl8id1sIziVSmxDkewSToMU4Xwtqw25uogJCCAqpbYNQJByAmsC4Na5glLEOSEAAgvAUolF4T5dtOvbRJueCCNQWiEEkADa3SgBRRRJJ0AC69GUXRoAAMxJAALEx7GUdxSQAKwMVkqEAPL8NmGC0Cc3gkpO+GIIRrz8O+tCqLEABeXgUTxBTaTx2E0QxmRJM4em8aAhkALTUVpoBFJkVwZEAA) that explores this problem.