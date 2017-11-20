The <strong>`not`</strong> function takes one argument of type `Bool` and returns the logical negation of their result.

```haskell
not True
-- returns False
```

See also: [Prelude.id](Prelude.id) for the identity function.

## Syntax
### Type Signature

```haskell
not :: Bool -> Bool
```

### Invocation

```haskell
not value
```

### Parameters

*   `value :: Bool`

    A boolean argument to be negated

### Return Value

The negation of `value`

## Description

`not` is the logical negation of it's value. The result of `not a` is the opposite of `a`. A complete description is given below:

```haskell
not True = False
not False = True
```

## Examples

### Check if a list has values in it

```haskell
hasElements :: [a] -> Bool
hasElements = not . null

hasElements []                  -- returns False
hasElements [1, 2]              -- returns True
hasElements (tail [1])          -- returns False
hasElements (tail [1, 2])       -- returns True
```

## See Also

* [Data.Bool.(||)](Data.Bool.(||)): the logical OR
* [Data.Bool.(&&)](Data.Bool.(&&)): the logical AND
* [Data.Bool.Bool](Data.Bool.Bool): the boolean datatype