* fmap 은 type 마다 다르게 정의 되어 있다.(Functor 로 정의 되어 있음)
* Functor 가 구현된 type은 fmap 이 정의 되어 있다.
* list 의 fmap 은 map 과 동일 하다.

* [Functor []]   (http://hackage.haskell.org/package/base-4.9.1.0/docs/src/GHC.Base.html#line-734)
* [Functor Maybe](http://hackage.haskell.org/package/base-4.9.1.0/docs/src/GHC.Base.html#line-652)
* [Functor (,) a](http://hackage.haskell.org/package/base-4.9.1.0/docs/src/GHC.Base.html#line-648)


# Example
```
-- list
> fmap (+2) [1,2,3,4]
[3,4,5,6]

-- Maybe
> fmap (+2) (Just 3)
Just 5

-- pair tuple : 두번째 원소에만 적용된다.
> fmap (+2) (1,2)
(1,4)
```