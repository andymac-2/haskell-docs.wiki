<strong>`otherwise`</strong> is an alias for `True`

```haskell
otherwise -- returns True
```

## Syntax
### Type Signature

```haskell
otherwise :: Bool
```

### Invocation

```haskell
otherwise
```

## Description

`otherwise` is defined as `True`, It's purpose is to make guard statements easier to read. Guard statements will execute from top to bottom and fall through until one of the test expressions returns `True`. Since `otherwise` is always `True`, a guard statement will never fall through a statement which is `otherwise`. This allows `otherwise` to represent a default branch of a guard statement, once all other statements have failed.

```haskell
isBigNumber :: Int -> String
isBigNumber x
    | x > 100 = "It's a big number!"
    | x < 0 = "It's a a negative number!"
    | otherwise = "It's a small number!"
    
isBigNumber 105         
-- returns "It's a big number!": guard catches on first line

isBigNumber (-1)
-- returns "It's a negative number!": x is less than 100, so we fall through
-- the first clause, then we are caught by the second, since x is greater than 0

isBigNumber 50
-- returns "It's a small number!": x is less than 100, so we fall through.
-- x is grater than 0 so we fall through. x falls through to the default case
-- which is that it's a small number
```

Since `otherwise` always returns `True` guard expressions below an `otherwise` will never be executed :

```haskell
isBigNumber :: Int -> String
isBigNumber x
    | x > 100 = "It's a big number!"
    | otherwise = "It's a small number!"
    | x < 0 = "It's a a negative number!"
    
isBigNumber 105         
-- returns "It's a big number!": guard catches on first line

isBigNumber 50
-- returns "It's a small number!": x is less than 100, so we fall through.
-- since otherwise is always True, it must be a small number.

isBigNumber (-1)
-- returns "It's a small number!": x is less than 100, so we fall through the
-- first clause. we don't fall past the otherwise, so -1 must be a small number
```

## Examples

### Check if a number is even

```haskell
isEven :: Int -> Bool
isEven x
    | x `mod` 2 == 1 = False
    | otherwise = True
```

### Maximum function

```haskell
getMax :: Int -> Int -> Int
getMax x y
    | x > y = x
    | otherwise = y
```

## See Also

* [Data.Bool.Bool](Data.Bool.Bool): the boolean datatype