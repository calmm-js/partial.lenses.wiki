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

Here is a [playground](https://calmm-js.github.io/partial.lenses/playground.html#PTAECpNAxBLAnAzgF1AdwKagCYYGawB2WAhqAMrInKwDGoAMiYdqLQPYC2ADtbAEYAbLCmqlu3QXT4A3LJHAAoRSFAAVABYiqycZOk05OfEVg12hRR0IoKOrAF5QAb0Xs8ALlDwMiAK6CqA4AfKCiuqAhoAAUzuEYADTevgHIAL4AlAmKJNxe0QAeAEwAnuRJBeQZkaHxAAw1LlYWtnH2XvEAjEk+-oFexSVpkaCD5NH1Gc02qG1iPSn9o8NOlRP2nVM+yH7whC7xC33IA6WFGWmKadmcufmDFVWNlGIAdLnRL7qv7oWlWaMqjdcl8MF48PsovFGq5rLZeqkRhD1mIthgdnsDu1kscjqlLtdFPA-IR8ohHtUomtEBlXgjAldlKoFOotPtMKA-IgsMgtGF7KBcvpaLIsGgzBpQMh4CQ5EgeexBbRaH5OAExDjUogIJAmWBNLBtbduNrmKAMMJOBhCKhkIqyNChVIRYYsOxuBgZeZ9rzqEqVWrBGJENNbCRlaqRgVnvZXsbQdEAErvbDYc5TFT6jSG0A5gBWXNQDo07HgvpYoDwpdAtwA1kQAOZSvm4RAIDCsYmEQiNsKq7XS5iIKvwW7e0OoLs9wgN8j9kbRZBJGkxt5d6J1JIMV6DuXcz72JLhgNJJdhDIZ1Saa3oLAi-Zcnl8qe9-ycAcymwjsewCzoCXGG2PisLunqICQgiChW2DUCQijJrAuA2mYJSxDkhAAILwDKJReC+M5zu+0TbngQbILohBJAA2t0oBUUUSSdAAuox1EMaAADMSQACwsZx1G8UkACsTFZOhADy-B5hgtAnN4JLTrO-bEa8-CfrQGixAAXl4VF8QUul8bhdFMZkSTOAZ-GgMZAC0tE6aARSZFcGRAA) that explores this problem.