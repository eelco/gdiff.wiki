# How to trick `gdiff` into creation of effectful operations?

Normally `gdiff`'s `patch` operation is resulting in ADT-like data (i.e. _trees_). There are several avenues that we obtain an effectful result (i.e. `IO tree`)

## The lifting route: `Wrap :: Fam t ts -> Fam (IO t) (Map IO ts)`

this requires a `Monad`/`Applicative` that can be extracted. The technique is explained in the BoBConf presentation.

## The interpret pure `EditScript` into an effectful route: `patchA :: (forall t ts . Fam t ts -> Fam t (Map a ts)) -> EditScript Fam t t -> t -> a t`

I have not been able to write this function yet, mostly due to the proof obligation `Append (Map a txs) (Map a tys) ~ Map a (Append txs tys)`

## The rewrite edit script route: `EditScript Fam t t -> EditScript Fam t (a t)`

Again, the problem is the `Map`-`Append` equivalence and the `List Fam ts -> List Fam (Map a ts)` lifting of constraints.

# The _deletion_ problem

When we strive for effectful `patch` output, then we usually also want to cover deletions in an effectful manner. This means `Del` must be treated specially, i.e. a hook must be passed to `patch` that can rewrite certain _tombstones_ to incorporate removal effects for the vanishing nodes.

Something like this might work:
``` diff
diff --git a/src/Data/Generic/Diff.hs b/src/Data/Generic/Diff.hs
index d54ed37..58209a4 100644
--- a/src/Data/Generic/Diff.hs
+++ b/src/Data/Generic/Diff.hs
@@ -79,6 +79,15 @@ patchL (Cpy  c   d) = insert c .  patchL d . delete c
 patchL (CpyTree  d) = \(CCons x xs) -> CCons x . patchL d $ xs
 patchL End          = \CNil -> CNil
 
+-- | Underlying implementation of 'patchX', works with (heterogeneous) lists of
+-- values.
+patchLX :: forall f txs tys . (forall tx txs tys . List f tys => f tx txs -> Cons tx tys -> Cons tx tys) -> EditScriptL f txs tys -> txs -> ty
+patchLX el (Ins  c   d) = insert c .  patchLX el d
+patchLX el (Del  c   d) =             patchLX el d . delete c . el c
+patchLX el (Cpy  c   d) = insert c .  patchLX el d . delete c
+patchLX el (CpyTree  d) = \(CCons x xs) -> CCons x . patchLX el d $ xs
+patchLX el End          = \CNil -> CNil
+
 -- | Underlying implementation of 'diff', works with (heterogeneous) lists of
 -- values.
 diffL :: (Family f, List f txs, List f tys) => txs -> tys -> EditScriptL f txs tys
```
The elimination hook `el` would walk the tail of the effectful list (`tys`) and try to identify the _tombstones_ and rewrite them.

For example the empty list could result in a clean tombstone (which gets copied _en pack_ by `CpyTree`). The hook would locate this and add a new action.

_Note_: I have not tried yet if this idea works. Not sure whether the hook will ever get to grabbing the tombstone.

# Free Applicatives/Monads