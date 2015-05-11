# What are polymorphic containers

In Haskell parametrized data types can serve as polymorphic containers. The best known examples are lists (builtin syntax `[a]` for homogeneous linked lists) and `Maybe` for containers holding up to a single element.

# How to `diff` lists.

The `Fam` data type must mention the two list constructors `[]` and `(:)`:

``` haskell
data Fam t ts
  Nil' :: Fam [a] Nil
  Cons' :: Fam a ts -> Fam [a] (a `Cons` [a] `Cons` Nil)
```


