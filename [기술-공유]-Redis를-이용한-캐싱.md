# Redis를 이용한 캐싱

# 문제 상황

현재 위치 근처 게시물 탐색 로직

1. 현재 스냅핀 목록 반환이 특정 범위 내 스냅핀 탐색
2. 스냅핀이 속한 게시물 탐색
3. 해당 게시물에 속한 블럭들 탐색
4. 스냅핀들에 속한 미디어들 탐색

이 경우 디비에 총 4번 접근하게 됨

배치 쿼리를 사용해도 만족스럽지 않은 속도

## 자료형??

### Sets

- set 사용시 문제점
    - 여러 `sets` 들을 한번에 가져올 수 없음
        - 반복문 필수
    - 내부 데이터를 개별로 저장
    - 내부 모든 데이터를 가져오려면 `smembers` O(N)
    - 추후 개별로 가져오는 것이 필요할 것이라 예상했지만 없을것 같음
    - 해당 게시물에 속한 블럭들 탐색 `sets` 사용
        - key: `block:{postUuid}`
        - value:
        
        ```
        postUuid
        | -> { 실제 블럭 데이터 }
        | -> { 실제 블럭 데이터 }
        | -> { 실제 블럭 데이터 }
        | -> { 실제 블럭 데이터 }
        ```
        

### String

[Feature(): Redis 캐싱 key, value 형태 수정 by joojae02 · Pull Request #235 · boostcampwm2023/and01-SnapPoint](https://github.com/boostcampwm2023/and01-SnapPoint/pull/235)

string 으로 모든 배열 데이터를 문자열로 저장

→ `get` O(1)

- `mget` , `mset` 으로 여러 데이터를 한번에 처리 가능함

```tsx
postUuid : "[{ 실제 블럭 데이터 }, { 실제 블럭 데이터 }, { 실제 블럭 데이터 }, { 실제 블럭 데이터 },]"

```

### 그래서 어떤 자료형??

`string` 사용

- `mget` , `mset` 을 이용한 배치

캐싱 한 후 응답시간

## 캐시 전략

****Look Aside + Write Around****

### ****Look Aside****

- 데이터를 찾을때 우선 캐시에 저장된 데이터가 있는지 우선적으로 확인하는 전략
    - 캐시에 데이터가 없으면 DB에서 조회함.

만일 redis가 다운 되더라도 DB에서 데이터를 가져올수 있어 서비스 자체는 문제가 없음.

****Write Around****

- 모든 데이터는 DB에 저장
- 대신 이때 Redis의 캐시 삭제
![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/56969647/33296125-8ac5-4a11-b1ce-d54cd797e4ba)

## 결과
![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/56969647/88ab4fe0-2727-47b0-b89c-40dcf1cd0f98)

