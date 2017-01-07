Applicative

정의

```
class Functor f => Applicative f where
    -- | Lift a value.
    pure :: a -> f a

    -- | Sequential application.
    (<*>) :: f (a -> b) -> f a -> f b

    -- | Sequence actions, discarding the value of the first argument.
    (*>) :: f a -> f b -> f b
    a1 *> a2 = (id <$ a1) <*> a2
    -- This is essentially the same as liftA2 (const id), but if the
    -- Functor instance has an optimized (<$), we want to use that instead.

    -- | Sequence actions, discarding the value of the second argument.
    (<*) :: f a -> f b -> f a
    (<*) = liftA2 const
```



Applicative []
```
instance Applicative [] where
    pure x    = [x]
    fs <*> xs = [f x | f <- fs, x <- xs]
    xs *> ys  = [y | _ <- xs, y <- ys]
```

```
> [(*2), (+3)] <*> [1,2]
[2,4,4,5]

> [(*), (+)] <*> [1,2] <*> [3,4]
[3,4,6,8,4,5,5,6]

-- [(1*),(2*),(1+),(2+)] <*> [3,4]
-- [(1*3),(1*4),(2*3),(2*4),(1+3),(1+4),(2+3),(2+4)]
```

Applicative Maybe
```
instance Applicative Maybe where
    pure = Just

    Just f  <*> m       = fmap f m
    Nothing <*> _m      = Nothing

    Just _m1 *> m2      = m2
    Nothing  *> _m2     = Nothing
```

fmap 은 Functor Maybe 에 정의 되어있음.
```
instance  Functor Maybe  where
    fmap _ Nothing       = Nothing
    fmap f (Just a)      = Just (f a)
```

```
> Just (*2) <*> Just 5
Just 10
> Just (+) <*> Just 2 <*> Just 3
Just 5
```



