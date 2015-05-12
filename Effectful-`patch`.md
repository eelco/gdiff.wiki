# How to trick `gdiff` into creation of effectful operations?

Normally `gdiff`'s `patch` operation is resulting in ADT-like data (i.e. _trees_). There are several avenues that we obtain an effectful result (i.e. `IO tree`)

## The lifting route: `Wrap :: Fam t ts -> Fam (IO t) (Map IO ts)`

this requires a `Monad`/`Applicative` that can be extracted. The technique is explained in the BoBConf presentation.

## The interpret pure `EditScript` into an effectful route: `patchA :: (forall t ts . Fam t ts -> Fam t (Map a ts)) -> EditScript Fam t t -> t -> a t

I have not been able to write this function yet, mostly due to the proof obligation `Append (Map a txs) (Map a tys) ~ Map a (Append txs tys)`

## The rewrite edit script route: `EditScript Fam t t -> EditScript Fam t (a t)`

Again, the problem is the `Map`-`Append` equivalence and the `List Fam ts -> List Fam (Map a ts)` lifting of constraints.

# The _deletion_ problem

When we strive for effectful `patch` output, then we usually also want to cover deletions in an effectful manner. This means `Del` must be treated specially, i.e. a hook must be passed to `patch` that can rewrite certain _tombstones_ to incorporate removal effects for the vanishing nodes.

# Free Applicatives/Monads