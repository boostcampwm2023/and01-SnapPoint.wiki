Google Maps Api에는 화면의 중심을 어떤 point로 이동하게 하는 기능만 있습니다.

하지만 경로의 중심과 화면의 중심에는 차이가 있어서 그대로 사용할 수 없었습니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/3a25a90d-442a-49ad-a85d-921b103f9975)

화면을 경로의 중심으로 이동시키면 경로의 아래 절반이 가려집니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/1d81bfb9-de3d-4829-908b-bb610d3554ac)

다른 UI에 가려지는 만큼 경로 위 아래로 Bound를 늘려줘야 지도의 중심과 경로의 중심이 일치하게 됩니다

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/b2c7efaa-cccc-4286-aee7-f7bb41201962)

위 아래로 늘려줘야 하는 길이는 비례식으로 계산할 수 있습니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/c578670e-c06f-4576-997b-8cf13bb84245)

UI 높이로 계산했기 때문에 두 기기에서 모두 경로가 잘 보이는 것을 확인할 수 있습니다.