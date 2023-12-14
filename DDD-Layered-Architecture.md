### Layered Architecture

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/71ad5f7e-f7ce-4a08-9fb9-7ddbd6c96d96 width=960>

**Why**
- 6주라는 시간 안에 복잡한 게시글 데이터를 다루기 위해, 유지 보수가 쉬운 구조를 목표로 했어요

**So**
- 도메인 주도 설계 (`DDD`)와 `Layered Architecture`를 기반으로 한 구조를 선택했어요.
- 데이터베이스에서 논리적 `Foreign Key`만을 적용했어요.

**Result**
- 각 계층이 명확한 역할과 책임을 가진 구조가 되었어요.

    → 테스트 코드 작성 시, 하위 계층을 `Mocking` 하는 방식으로 원할한 테스트가 가능했어요. 
        
- 변경이 발생할 때 각 계층이 독립적으로 변화할 수 있도록 도와줬어요.

    → 공간 데이터베이스를 도입할 때, 상위 계층의 코드 수정 없이 DB를 변경할 수 있었어요.
        
- 도메인 주도 설계로 각 도메인별로 비즈니스 로직을 분리할 수 있었어요.

    → 파일 서비스를 Microservice로 분리할 때, 레파지토리 작업 만으로 쉽게 분리할 수 있었어요.

