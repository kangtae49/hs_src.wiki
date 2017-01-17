* State Monad 는 함수에 저장 공간을 하나 만들어 둔것과 같다.
* 함수 안에서만 사용가능 한 공간이 있다고 생각하면된다.
* 함수 안에서 또다른 함수를 호출한다면 그 함수도 저장 공간을 같이 사용할 수 있다. 


* import Control.Monad.State

* 우선 함수 하나를 만든다. 

```
-- 곱하기 2하는 함수, 아직 저장공간은 없다.
f1 :: Int -> Int
f1 a = do
          a*2

-- 저장 공간을 String 으로 만들려면, State String 을 시그니쳐에 추가하고 return 을 사용한다.
f1 :: Int -> State String Int
f1 a = so
          return $ a*2

-- 사용방법이 좀 특이 한데
-- runState 함수를 사용하여 실행하며, 초기 저장공간 값을 세팅할 수있다.

runState (f1 3) "abc"

-- 함수 내에서 저장공간을 가져오려면, get을 사용하고, 값을 넣을 때는 put 으로 넣는다.
import Control.Monad.State

f1 :: Int -> State String Int
f1 a = do
          t <- get  -- "abc"를 가져옴
          put $ "f1:" ++ t
          return $ a*2

> runState (f1 3) "abc"
(6, "f1:abc")
```
* State Monad를 사용하지 않더라도 함수만을 사용하여 저장공간을 인자로 계속 다른 함수에 전달해주면서 구현해도 되지만,
* 함수의 기본 인자를 수정하지 않고 상태값을 사용 할 수있는 장점이 있다.