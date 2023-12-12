## Backend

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


### 비동기 메세지 큐 기반 Adaptive Streaming 처리 인스턴스 구현

**Why? 이런 이유로 수행했어요.**
- 불안정한 모바일 네트워크 환경에서 동영상 미디어를 효율적으로 제공하기 위해, 네트워크 환경에 맞춰 다양한 동영상 Segment를 보여주는 **Adaptive Streaming을 구현**하고자 했어요.

**So: 이렇게 접근했어요.**
- `ffmpeg`을 사용해 비디오를 여러 화질로 트랜스코딩 하고, `HLS` 스트리밍을 지원하는 형태로 Cloud로 업로드 했어요.
- `Message Broker`를 이용해 각 작업을 해상도 별로 분배해, 효율적으로 CPU 자원을 사용할 수 있도록 설계했어요.

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/9ee2d6b7-166d-48d5-b691-e5c78f78bc45 width=960>

**Result: 결과는 다음과 같아요.**
- Message Broker 덕분에 각 모듈(파일, 미디어)의 결합도가 낮아져 작업을 병렬로 처리할 수 있게 되었어요.
    - 미디어 서버에 **Auto-Scaling을 적용**해 여러 Instance에 미디어 처리 작업의 부하를 분산했어요.
    - 미디어 처리 작업을 **약 10분에서 5분으로 단축**하고, **CPU 부하를 70%에서 41%로 해소**했어요.

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/e0916b10-7bcd-4f40-a7f2-74f988c16632 width=480>
<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/32b323a4-855e-48f8-b5d5-647b548b6faa width=480>
<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/0763ae5d-a935-4dfa-939e-ada69a56e831 width=480>
<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/4e3d1674-8724-425c-861a-3b8a8efdf18f width=480>


### Caching

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/105dfe1f-2299-4cac-9f28-79e83fea0eda width=960>

**Why**
- 모든 요청에서 데이터베이스를 조회하는 것은 성능 문제가 발생할 것이라 생각했어요.
    - 특히 주변 위치의 게시글을 찾아오는 작업은, 블록, 게시글, 게시글의 전체 블록의 4번의 DB 접근이 발생해요.

**So**
- `Redis` 로 사용자 데이터를 캐싱 해 반복적인 데이터베이스 조회 부하를 감소해주기로 하였어요.

**Result**
- 주변 게시물과 같은 요청에서 빠른 응답을 제공하고 전반적인 시스템 성능을 향상시킬 수 있었어요.
- 게시물 100개, 블럭 500개, 파일 데이터 100개 기준 약 50% 감소
<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/b591bd86-f1bd-42ee-af6d-803f5c5d1951 width=480>
