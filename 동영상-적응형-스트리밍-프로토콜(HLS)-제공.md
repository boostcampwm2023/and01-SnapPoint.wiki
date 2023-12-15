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

