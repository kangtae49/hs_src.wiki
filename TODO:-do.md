* action 은 모나드 (함수도 모나드)
 
```
do action1
   action2
   action3

-- then
action1 >> action2 >> action3

-- example
> putStr "Hello" >> putStr " World\n"
Hello World

do putStr "Hello"
   putStr " World\n"
```

* <- 를 사용하는 경우
* do 안에서 return 은 값을 다시 포장한다.


```
do
  text <- readFile "foo"
  writeFile "bar" txt

-- instead of
readFile "foo" >>= writeFile "bar"
   
```