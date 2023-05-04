# Code Convention

## 🧑‍⚖️ 기본적으로 [네이버 자바 컨벤션](https://naver.github.io/hackday-conventions-java/#1-var-per-declaration)을 따른다.

1. **의미없는 변수명 ❌**
2. **메서드명은 동사로 시작하면 좋다.**
    
    ex) getNum(), createRoom(), …
    
3. **변수, 메서드명은 `CamelCase`**
4. **패키지명은 소문자로만 한다.**
5. **클래스명은 대문자로 시작**
6. **변수, 메서드명은 소문자로 시작**
7. **상수는 대문자로만 한다.**
    
    ex) MAX_VALUE, LIMIT, …
    

## 👏 클린코드

[클린코드 핵심 요약 및 정리](https://mangkyu.tistory.com/132)

1. **한 메서드에 오직 한 단계의 들여쓰기만 허용했는가?**
2. **else를 쓰지 않았는가?**
    
    오류코드 보다는 예외를 활용하자.
        
3. **코드 한 줄에 점(.)을 하나만 허용했는가?**
    
    디미터 법칙
    
    디미터의 법칙이란, 호출하는 객체의 속사정을 몰라야 한다는 것
    
    객체는 자료를 숨기고 함수만을 공개해야한다.
    
    - 안 좋은 예시 👎
        
        ```java
        final String outputDir = FileManager.getInstance().getOptions().getModule().getAbsolutePath();
        ```
        
    - 좋은 예시 👍
        
        ```java
        Options options = ctxt.getOptions();
        File scratchDir = opts.getScratchDir();
        final String outputDir = scratchDir.getAbsolutePath();
        ```
        
4. **메서드의 인자 수를 제한했는가?**
    
    4개 이상의 인자는 허용하지 않는다.
    
5. **getter / setter 없이 구현했는가?**