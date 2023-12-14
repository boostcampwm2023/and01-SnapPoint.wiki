### Caching

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/105dfe1f-2299-4cac-9f28-79e83fea0eda width=960>

**Why**
- 모든 요청에서 데이터베이스를 조회하는 것은 성능 문제가 발생할 것이라 생각했어요.
    - 특히 주변 위치의 게시글을 찾아오는 작업은, 블록, 게시글, 게시글의 전체 블록의 4번의 DB 접근이 발생해요.

**So**
- `Redis` 로 사용자 데이터를 캐싱 해 반복적인 데이터베이스 조회 부하를 감소해주기로 하였어요.

**Result**
- 주변 게시물과 같은 요청에서 빠른 응답을 제공하고 전반적인 시스템 성능을 향상시킬 수 있었어요.
- 게시물 100개, 블럭 500개, 파일 데이터 100개 기준 약 50% 감소시킬 수 있었어요.
<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/b591bd86-f1bd-42ee-af6d-803f5c5d1951 width=480>
