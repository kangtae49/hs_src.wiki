* do 안에서 <- 는 포장속 값을 바인딩 할 수있다.
* do 안에서 return 은 값을 다시 포장한다.
* do 안에 <- 를 사용하면, 리턴값도 <- 우측과 같은 타입이어야 한다.

```
do
  text <- readFile "foo"
  writeFile "bar" txt

-- instead of
readFile "foo" >>= writeFile "bar"
   
```