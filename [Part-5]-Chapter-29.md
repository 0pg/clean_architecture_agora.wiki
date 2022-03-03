# 29. 클린 임베디드 아키텍처

클린 아키텍처
-> 세부사항으로부터 오염되지 말자.

클린 임베디드 아키텍처
-> 무엇으로부터 오염되지 말 것인가?

## 소프트웨어는 닳지 않지만, 펌웨어와 하드웨어는 낡아가므로 결국 소프트웨어도 수정해야 한다.
- 펌웨어는 왜 낡아가는가?
    - 하드웨어가 발전함에 따라 기술적으로 침체됨
- 하드웨어는 왜 낡아가는가?
    - 무어의 법칙..
- 소프트웨어는?
    - 펌웨어와 하드웨어에 대한 의존성을 관리하지 않으면 이로 인해 안으로부터 파괴된다.

> 의존성 관리를 제대로 하더라도 결국 소프트웨어는 사용자들의 수준과 요구사항에 점점 못 미치게 되면서, 또는 요구사항을 맞춰가면서 복잡도가 증가하고 불안정해지지 않나..?

## 세부사항으로부터 오염되지 말자.
펌웨어를 최대한 적게 작성한다.
- = 펌웨어 layer 에서 하는 일을 소프트웨어 layer 에서 작성하지 마라
- = 펌웨어 layer 와 소프트웨어 layer 를 명확하게 분리해라
- 펌웨어란..?
    - ROM 에 있는 코드들만이 펌웨어가 아니다.
    - 직접 하드웨어를 제어하는 소프트웨어
- 자꾸 펌웨어 layer 에서 하는 일을 소프트웨어 layer 에서 작성한다면 소프트웨어는 펌웨어가 된다.
- 소프트웨어에게 하드웨어는 세부사항이다.

## 왜 임베디드 소프트웨어들이 펌웨어로 변하는가?
- 동작하는데만 집중해서
- 빠르게 만드는데 너무 열중해서

## 켄트가 말하는 소프트웨어 구축 활동 세가지
- 먼저 동작하게 만들어라 (동작)
- 그리고 올바르게 만들어라 (리팩토링) : 유효수명을 늘린다.
- 그리고 빠르게 만들어라 (최적화)

## 유효수명을 늘리기
1. 코드들을 관련된 것끼리 묶는다.
    - 특정 장치에서만 사용되는 함수들을 따로 뺀다.
2. 특정한 장치, 마이크로프로세서 아키텍처 에서만 사용할 수 있는 툴 체인 사용을 피한다.
    - 예) 확장된 C 언어 [후술2]
    - 다른 하드웨어 환경으로 이식될 가능성을 열어둔다.
3. 테스트하기 쉽게 만들기 [후술1]

## 후술1 : 테스트하기 쉬운 임베디드 아키텍처
하드웨어 / 펌웨어 / 소프트웨어 경계를 명확하게 나눈다
- 하드웨어는 어차피 경계가 명확하다
- 펌웨어와 소프트웨어의 경계는 HAL (하드웨어 추상화 계층)
    - <img width="251" alt="image" src="https://user-images.githubusercontent.com/20185848/156592138-1a78e166-45e8-4d31-a3d4-0814db866365.png">
- 펌웨어는 하드웨어를 직접 제어하는 코드
    - (바이트 or 바이트 배열을 저장장치에 저장하는 코드)
- HAL 은 하드웨어를 간접적으로 제어하는 코드
    - (이름 / 값 쌍을 저장장치에 저장하는 코드)
- 소프트웨어는 HAL (api) 를 활용해서 개발된 코드
    - 세부사항인 “HAL부터 하드웨어까지의 모두”를 소프트웨어로부터 숨긴다

## 후술2 : 확장된 C 언어?
- 특정 프로세서만 제공하는 키워드를 사용할 수 있게 특수 툴 체인을 제공받아 사용하는 경우
    - 툴 체인의 컴파일러가 C 언어를 멋대로 변경하여 특정 프로세서만 사용할 수 있는 키워드를 쓸 수 있게 한다.
    - 더 이상 C언어라고 할 수 없다.
- 다른 아키텍처에서도 돌아갈 수 있게 분리해야한다.
- 어떻게?
    - 예시 : acmetypes.h
    ```cpp
    // acmetypes.h
    #ifndef _ACME_STD_TYPES
    #define _ACME_STD_TYPES
    
    #if defined(_ACME_X42)
    typedef unsigned int    Uint_32;
    typedef unsigned short  Uint_16;
    typedef unsigned char   Uint_8;
    
    typedef int             Int_32;
    typedef short           Int_16; 
    typedef char            Int_8;
    
    #elif defined(_ACME_A42)
        typedef unsigned long  Uint_32;
        typedef unsigned int   Uint_16;
        typedef unsigned char  Uint_8;
        
        typedef long           Int_32;
        typedef int            Int_16;
        typedef char           Int_8;
    
    #else
        #error <acmetypes.h> is not supported for this environment
    #endif
    
    #endif
    ```
    - 그대로 써서 Uint_32 이런걸 소프트웨어에 쓰면
    - ACME의 DSP 에 종속된 프로그램이 되어버림 => 오염
    ```cpp
    // stdint.h
    #ifndef _STDINT_H_
    #define _STDINT_H_
    
    #include <acmetypes.h>
    
    typedef Uint_32 uint32_t;
    typedef Uint_16 uint16_t;
    typedef Uint_8  uint8_t;
    
    typedef Int_32  int32_t;
    typedef Int_16  int16_t;
    typedef Int_8   int8_t;
    
    #endif
    ```
    - stdint.h 를 사용해서 uint32_t 를 대신 사용한다.
    - ACME 타깃이 아닌 하드웨어에서도 정상적으로 테스트할 수 있다.
- 어떻게? 2
    - 예시 : say hi
    ```cpp
    void say_hi()
    {
        IE = 0b11000000;
        SBUF0 = (0x68);
        while(TI_0 == 0);
        TI_0 = 0;
        SBUF0 = (0x69);
        while(TI_0 == 0);
        TI_0 = 0;
        SBUF0 = (0x0a);
        while(TI_0 == 0);
        TI_0 = 0;
        SBUF0 = (0x0d);
        while(TI_0 == 0);
        TI_0 = 0;
        IE = 0b11010000;
    }
    ```
    - c언어에서는 0b11000000 을 지원하지 않는다 ㅎ;
    - 그리고 특수한 비트 (IE, SBUF0, TI_0 은 특정 마이크로 컨트롤러에 내장된 주변장치에 접근할 수 있는 특수 비트) 들을 조종하게 된다.
    - 얘네도 다 분리할 수 있는 것들이다.
    - 이처럼 펌웨어 안에서도 Processor 추상화 레이어 (PAL) 의 경계를 만들 수 있다.
- 어떻게? 3
    - 소프트웨어는 다시 소프트웨어와 운영체제와 분리할 수 있다.
    - <img width="217" alt="image" src="https://user-images.githubusercontent.com/20185848/156594878-9a23876e-6b70-4ad9-81cc-c92e5dc5f42c.png">
    - OS 가 품질이 낮아지거나, 요구사항이 달라지거나, 사용료가 오르거나, … ?
        - 그러면 OS도 분리하자
        - <img width="310" alt="image" src="https://user-images.githubusercontent.com/20185848/156594944-83aa9689-4fdd-49fe-bb4f-d46323be6eed.png">

## YAGNI 위배 아닌가..?
- 이러다가 코드가 너무 비대해지는 것 아닌가요?
    - OSAL, PAL, HAL 모두 결국 사용하는 쪽에서 볼 때, 공통 구조를 가지도록 힘쓰는 일이기 때문에 결국은 오히려 압축효과
    - 추상화 레이어들이 테스트 지점을 만드는 데 도움을 준다.
    - 소프트웨어는 타깃 OS, 펌웨어는 타깃 프로세서, 타깃 하드웨어와 별개로 테스트할 수 있도록 해주는 경계층을 갖게 된다.
    - DRY 도 지킬 수 있다
        - 예를 들면 어떤 임베디드 소프트웨어가 #ifdef BOARD_V2 라는 구문이 수천번 사용된 케이스
            - 소프트웨어는 OSAL 까지만 알면 되고
            - 펌웨어는 PAL 까지만 알면 되고 …
            - 이러면 BOARD_V2 라는 애가 PAL 안에 있는거라면, 소프트웨어에서는 #ifdef 할 필요가 없으니 DRY 이 지켜진다.

## layered architecture ; 인터페이스를 통해 프로그래밍하자는 발상
- printf 도 인터페이스로 뚫어버릴 수 있다.
