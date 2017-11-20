The <strong>`||`</strong> function takes two arguments of type `Bool` and returns the logical OR of their result.

```haskell
True || False
-- returns True
```

See also: [Data.Bool.(&&)](Data.Bool.(&&)) for a logical AND.

## Syntax
### Type Signature

```haskell
(||) :: Bool -> Bool -> Bool
```

### Operator Precedence

```haskell
infixr 2
```

### Invocation

```haskell
value1 || value2
(||) value1 value2
```

### Parameters

*   `value1 :: Bool`

    The first argument of a logical OR

*   `value2 :: Bool`

    The second argument of a logical OR

### Return Value

The logical OR betweeen `value1` and `value2`

## Description

`||` Pronounced "or" is the logical disjunction of it's two values. The result of `a || b` is `True` if and only if one or more of `a` and `b` are `True`. If both `a` and `b` are `False` then the result is `False`. A complete description of all possible results of `a || b` is provided below:

```haskell
True || True    -- returns "True"
True || False   -- returns "True"
False || True   -- returns "True"
False || False  -- returns "False"
```

### Associativity and laziness

`||` is right associative, which means that the expression `a || b || c || d` is equivalent to `a || (b || (c || d))`. If any element in a chain of `||` is `True`, then the entire chain will result in `True`. For example, given the following expression:

```haskell
a || b || c || d -- equivalent to a || (b || (c || d))
```

If `b` were equal to `True`, then the entire chain would return `True`. This would mean that `c` and `d` do not need to be calculated. If `a` were `True`, the entire expression would return `True` regardless of the values of `b`, `c`, or `d`. Therefore, none of `b`, `c`, or `d` would need to be evaluated to find the result of the expression. In practice, a chain of `||` will only evaluate to the first occurrence of `True`

The nature of `||` may result in a terminating expression if used to fold every element in an infinite structure. As soon as the first `True` is encountered, the expression will return `True`. If all the elements in an infinite structure evaluated to `False` then the expression will diverge, meaning the expression will never finish computing.

## Examples

### Arithmetic Expressions:

```haskell
between3and7 :: (Ord a, Num a) => a -> Bool
between2and7 a 
    | a < 2 || a > 7 = False
    | otherwise = True

between2and7 3  -- returns True
between2and7 5  -- returns True
between2and7 10 -- returns False
between2and7 1  -- returns False
```

### Check if any elements in a structure satisfy a predicate:
```haskell
-- Are any numbers less than 100?
foldr1 (||) . map (<100) $ [50, 150, 250, 350]    -- returns True
foldr1 (||) . map (<100) $ [150, 250, 350, 450]   -- returns False

-- Do any strings start with 'H'?
foldr1 (||) . map ((=='H') . head) $ ["Bash", "Python", "C", "Java"]
-- returns False
foldr1 (||) . map ((=='H') . head) $ ["Haskell", "Ruby", "JavaScript", "Assembly"]
-- returns True
```

See also: [Data.Monoid.Any](Data.Monoid.Any)

## See Also

* [Data.Bool.(||)](Data.Bool.(||)): the logical OR
* [Data.Monoid.All](Data.Monoid.All): a Monoid of `&&` in `Bool`
* [Data.Foldable.foldr1](Data.Foldable.foldr1): a right associative fold with no base case.