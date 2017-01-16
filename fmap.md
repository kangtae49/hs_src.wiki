* fmap 은 type 마다 다르게 정의 되어 있다.(Functor 로 정의 되어 있음)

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