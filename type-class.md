하스켈의 "Type Class" 는 마치 oop의 추상 클래스처럼 느껴진다.
oop 에서 추상 클래스를 상속받아 다른 클래스를 생성하듯이,
type class 를 사용하여 다른 type 을 생성한다.
 
하스켈은 type에따라 사용가능한 function들이 있으며, 
function은 type 마다 다르게 동작하기도한다.

하스켈의 Functor, Monoid, Monad, Applicative 의 모든 개념은 type class를 기본으로 한다.