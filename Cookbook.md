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

`R` is [Ramda](https://github.com/ramda/ramda).

See it in action on the partial.lenses Playground: [JSON Pointer](https://goo.gl/DcuutU)

```JavaScript
const JSONPointer2Optic =
  R.o( R.ifElse( R.o( R.equals( 1 ) )
                    ( R.length )
               )
               ( _ => L.identity )
               ( R.o( R.map( R.cond( [ [ R.test( /^([0-9]|[1-9][d]+)$/ )
                                       , x =>
                                           L.iftes( y =>
                                                      !( y instanceof Object )
                                                      || Array.isArray( y )
                                                  , Number( x )
                                                  , x
                                                  ) 
                                       ]
                                     , [ R.equals( '-' )
                                       , x =>
                                           L.iftes( y =>
                                                      !( y instanceof Object )
                                                      || Array.isArray( y )
                                                  , L.append
                                                  , x
                                                  ) 
                                       ]
                                     , [ _ => true
                                       , R.o( R.replace( '~0' )( '~' ) )
                                            ( R.replace( '~1' )( '/' ) )
                                       ]
                                     ] 
                                   )
                           )
                    )
                    ( R.tail )
               )
     )
     ( R.split( '/' ) )
```
[^ Back to Top](#recipes)
