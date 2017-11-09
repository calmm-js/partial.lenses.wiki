This page contains a collection of 'recipes', simple examples of partial.lenses-based solutions to common problems.

In the examples on this page, `L` is [partial.lenses](https://github.com/calmm-js/partial.lenses) and `R` is [ramda](http://ramdajs.com/docs/).

### Recipes
* [Isomorphic Conversion between an Array of Objects and a Single Object](#isomorphic-conversion-between-an-array-of-objects-and-a-single-object)
* [Convert JSON Pointer to Optic](#convert-json-pointer-to-optic)

### Isomorphic Conversion between an Array of Objects and a Single Object
[Isomorphism (L.iso)](https://github.com/calmm-js/partial.lenses#L-iso) that converts between a structure like this:
```
[ { id: 'a', val: 1 }, { id: 'b', val: 2 } ]
```
and one like this:
```
{ a: 1, b: 2 }
```  
See it in action on the [partial.lenses Playground](https://goo.gl/i4m42Y)

```javascript
const data = [ { id: 'a', val: 1 }, { id: 'b', val: 2 } ]

const arrayToObjectL = ( keyProp, valProp ) => xs =>
  xs.reduce( ( acc, x ) => { acc[ x[ keyProp ] ] = x[ valProp ]; return acc }, {} )
const objectToArrayL = ( keyProp, valProp ) => obj =>
  Object.keys( obj ).map( x => ( { [ keyProp ]: x, [ valProp ]: obj[ x ] } ) )
const arrayToObjectIsoL = ( keyProp, valProp ) =>
  L.iso( arrayToObjectL( keyProp, valProp ), objectToArrayL( keyProp, valProp ) )

const d1 = L.get( arrayToObjectIsoL( 'id', 'val' ), data )
const d2 = L.modify( [ arrayToObjectIsoL( 'id', 'val' ), L.values ], R.inc, data )

R.identity( { d1, d2 } )

// result:
{ "d1": { "a": 1, "b": 2 },
  "d2": [ { "id": "a", "val": 2 }, { "id": "b" "val": 3 } ]
}
```
[^ Back to Top](#recipes)

### Convert JSON Pointer to Optic
This function converts a [JSON Pointer](https://tools.ietf.org/html/rfc6901) in [JSON String Representation format](https://tools.ietf.org/html/rfc6901#section-5) to a valid partial.lenses optic.

See it in action on the partial.lenses Playground: [JSON Pointer](https://calmm-js.github.io/partial.lenses/playground.html#MYewdgzgLgBAJgQygmBeAUAb3QIgGYgg4BcMA2jgEYIBOOANDFQgF44C69uJMADFzgQB6SjwCMA4AFI4PAEwCApgD08PAMwCA5gB8AFjwAsAgJYAdMwCseAVgEBrMzgA2PAGwCmpAOwCAtgB+YDwAHAK8PACc6AC+6OigkLAADiAmYFCKNGgwEGgAfFgwidAwIDl4BTBaVXpVeAAUWg16AJStCeClJhAAgjQ0CACeOQAeVQCEDePp0AhgwIoglQDylJaKwFCtMDo6MP2DQwB0PYfD0x00ilAArjRgDegg03mohWJoqKgwoxDHzkUYC0UD06AA-DAADKnOBAqAmKBDdCkF5DN6FdHHPwIZLTAroITKBpkXgAWki7B0ZDEFPYZDg7AA1K0ACRCY6ZaCXCHQ054ACizggigaZwGw0YADlbn5KFlLoxRh1SAByMmqr4-Ua8mEmQXC0Xio6MGG45JAuBKlVlBojd4wE7XZLOBCLBqqgK8VWMT2q9roO1VJ2KF1u0WesQ+mCqoT+jo8joJ8YO0bHCDOEzusQB15JwPJKrJdMuxEeuO5iD5uKdJIwa6wDAAfQJT2wQiEMAABUwcN3+z3BzAYB2YKDFDAAO56ECA+AgYCy+HoVXT2cTuAL1WkGFaG4NGCpdKZGgHnB91qMRDIGAdUc9phCAhEAf9ijUOiMZhsdjoX3v2gGCYagf23Pk9ygA8jwyBVH2fC8ryQFA707B8cCfQghAiV9mDoP8YA-HdjggqC0hg084Mw7DL3gJDb0JVDh3QvshyHPh8NVb0iJIw8yJPM8hAQ2ibxQ-tHwQAIxFEV8YDEDio24-deOPWD0IkqShOvZCGLE9DpFkV8ezkDi5DA3clOg-jH30zS6NEtChBUNRDJgdQOPUMziIsvjVMc1RbJEnSHN0AwXMMDjDE8njLN8kKAu0+8mKEcwrBYsSbA4mwou8lSKPQlLrFvRDAsSx9HBcNKHzcDi3GyyDlPIgTytcIrhISxjHyYFye28DjvDq0jcoErqaK0+jSvQwJeGCGSQg4kIBoaqzJq9GbRrsoKkuwtjol9SJFpivKsPi8aOpwMlKpk24wDhPB0kUOAOOu277rgA6fKO58hAu1qxo6OIOnQAAlWF4URIYDwbBodlaIA)

```JavaScript
const pointer = s =>
  { const o = f => g => h => f(g(h))
    const isArray = x => !(x instanceof Object) || Array.isArray(x)
    return(
      o(xs =>
           1 === xs.length
             ? L.identity
             : o(ys =>
                    ys.map(x =>
                             /^([0-9]|[1-9][d]+)$/.test(x)
                               ? L.ifElse(isArray, Number(x), x)
                               : '-' === x
                               ? L.ifElse(isArray, L.append, x)
                               : o(y => y.replace('~0', '~'))
                                  (y => y.replace('~1', '/'))
                                  (x)
                          )
                )
                (x => x.slice(1))
                (xs)
       )
       (p => p.split('/'))
       (s)
    )  
  }
```
[^ Back to Top](#recipes)
