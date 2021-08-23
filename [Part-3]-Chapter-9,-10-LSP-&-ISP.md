# LSP
## Subtype
```
Type o1;
SubType o2;

o1.doSomething();
// o1을 o2로 치환해도 행위가 변하지 않는다.
// o2.doSomething();
```

### 행위가 변하는 예시
```
Rectangle r;
Square s;

r.setW(5);
r.setH(2);
assert(r.area() == 10); // 5 * 2
// s.setW(5);
// s.setH(2);
// s.area() // == ?
```

## 상속
![](https://uchanlee.dev/static/2602e08dd5e4b86d136e5860b7726449/1bba8/image-9.1.png)
```
Billing(License l).calcFee();
Billing(PersonalLicense p).calcFee();
Billing(BusinessLicense b).calcFee();
```

모든 서브타입이 License를 치환할 수 있고, `Billing`의 행위가 서브타입 중 어느 것을 사용하냐에 의존하지 않는다.

- LSP가 처음 등장했을 때 LSP는 **상속을 사용하는 방법** 정도의 취급을 받았다.
- 현재는 인터페이스와 구현체에도 적용되는 더 광범위한 소프트웨어 설계 원칙으로 확장되었다.

## 설계
### 택시 호출 서비스
자훈이의 택시 URI
```
taxi.com/driver/jahun
```

택시 호출하기
```
PUT taxi.com/driver/jahun
    /address/Gangnam-gu Sinsa-dong
    /time/1234
    /destination/DevSisters
```

그런데 (주)우빈택시회사 의 개발자가 `destination` 필드를 `dest`라고 줄여 쓰기 시작했다. 그러면 카카오택시에서 우빈택시를 부를 때는

```
if (driver.getDispatchUri().startsWith("woobintaxi.com"))...
```

그런데 (주)우빈택시회사가 (주)김일식택시회사를 인수했다. 그런데 김일식택시회사의 시스템은 아직 `destination`필드를 쓰고 있는데 이건 그대로 두고 `woobintaxi.com`을 같이 쓰기로 했다.

## 결론
LSP는 아키텍처 수준까지 반드시 확장해야만 한다. 그렇지 않으면 상당량의 별도 매커니즘을 추가해야 하기 때문이다.

# ISP
![](https://uchanlee.dev/static/d04224ae81a5b9b85f371bba0709b1c1/3ddad/image-10.1.png)
- OPS는 정적 타입 언어로 작성된 클래스이다.
- User1은 op1, User2은 op2, User3은 op3만 쓰는 상황에서,
- op1, op2, op3 중 어느 한 가지가 바뀌면 user 1,2,3 전부 새로 컴파일해서 배포해야 한다.

![](https://uchanlee.dev/static/d943bf2bf4a9daa8e6a22a613bfccd2c/80d71/image-10.2.png)
인터페이스를 분리해서 User1은 op1, User2은 op2, User3은 op3에만 의존하고 OPS에는 의존하지 않도록 한다.

## IPS와 언어
언어 종류에 따라 영향을 받는 정도가 다르다.
- `include`, `import`, `use` 정적 타입 언어에서는 재컴파일 또는 재배포가 강제된다.
- 자바는 late binding을 해서 사실 별 상관없다. 시그니처가 변경되면 다시 컴파일해야 하고 구현만 바뀐 거면 안해도 된다.
- 루비나 파이썬은 런타임에 추론한다. 재컴파일과 재배포가 필요없다.
  - 유연하고 결합도가 낮은 시스템을 만들 수 있다.

## IPS와 아키텍처
```
System S => Framework F => Database D
```

S와는 전혀 관계 없고 F에도 전혀 필요하지 않는 D의 새로운 기능을 추가할 때도 F를 그리고 S를 재배포해야 할 수 있다. 더 심각한 문제는 D에서만 필요한 쓸모없는 기능에 문제가 생겨도 S를 재배포해야 한다는 것이다.