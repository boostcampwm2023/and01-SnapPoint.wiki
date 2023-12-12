## Android

### Room을 사용하여 로컬 데이터베이스에 게시글 저장

Room은 클래스 간의 객체 참조를 허용하지 않기 때문에 Table을 Join 하거나 TypeConvert로 변환해야 합니다.
![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/b99c4369-6f61-44e4-9464-7241b91162ca)

데이터 항목은 위의 구조를 가집니다.

모든 클래스를 Table로 만들어서 foreign key로 연결할 수 있으나 uuid 하나에 Post 하나만 연결되고, Block 하나는 한 Post에서만 사용되기 때문에 객체간 관계 정의의 필요성이 없어보였습니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/7413054c-f522-4bb8-99d2-d9fb8b0d27e6)

TypeConverter로 객체를 Json으로 변환하고 데이터 항목에 문자열로 저장했습니다.

통신은 Json으로 하기 때문에 통신 결과를 바로 Room Database에 추가할 수 있습니다.

### 경로가 전부 보이도록 Zoom Level 조정

Google Maps Api에는 화면의 중심을 어떤 point로 이동하게 하는 기능만 있습니다.

하지만 경로의 중심과 화면의 중심에는 차이가 있어서 그대로 사용할 수 없었습니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/94141f22-2afe-4b6b-8dec-d2007db34ab2)

화면을 경로의 중심으로 이동시키면 경로의 아래 절반이 가려집니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/6ee1bd47-3c31-408c-89ad-737c55258b6e)

다른 UI에 가려지는 만큼 경로 위 아래로 Bound를 늘려줘야 지도의 중심과 경로의 중심이 일치하게 됩니다

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/7f0e1736-2fec-41e1-a0d9-a7dd0365967e)

위 아래로 늘려줘야 하는 길이는 비례식으로 계산할 수 있습니다.

![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/c578670e-c06f-4576-997b-8cf13bb84245)

UI 높이로 계산했기 때문에 두 기기에서 모두 경로가 잘 보이는 것을 확인할 수 있습니다.

### 게시글 작성 로직 [PR](https://github.com/boostcampwm2023/and01-SnapPoint/pull/85)

게시글을 작성할 때 텍스트, 이미지, 비디오 블록을 추가하여 하나의 게시글을 작성하는 로직으로 게시글 작성 기능을 구현하였는데, 모든 블록에는 텍스트를 작성할 수 있는 EditText가 존재합니다. EditText 내의 텍스트가 변경될 때 내용을 ViewModel의 데이터에 바로 반영하기 위해 처음에는 afterTextChanged 같은 리스너를 추가하여 구현하려고 했었습니다.

하지만 해당 블록이 화면에서 사라질 때, 즉 onViewDetachedFromWindow가 호출될 때 EditText 내의 텍스트 값은 없어지지만, 리스너는 살아있기 때문에 없어진 텍스트 값이 ViewModel의 데이터에 반영되는 문제를 발견하였습니다.

그래서 TextWatcher를 구현하고 인스턴스를 생성한 후 itemView가 attach 될 때 addTextChangedListener(textWatcher) 메소드를 통해 textWatcher를 함께 추가해주고, detach 될 때 removeTextChangedListener(textWatcher) 메소드를 통해 textWatcher를 함께 제거해주는 방식으로 해당 문제를 해결하였습니다.

### 이미지 최적화 [PR](https://github.com/boostcampwm2023/and01-SnapPoint/pull/214)

이미지가 포함된 게시글을 작성할 때, 4000*3000 이미지 원본을 업로드하는 경우 해당 이미지를 byteArray로 변환하는데 약 5초, 업로드하는데 약 1.5초가 소요된다. 이는 매우 비효율적이라는 생각이 들어 업로드할 때 이미지 사이즈와 압축률을 여러 가지로 조정해보고 가장 적절한 타협점을 찾아보았다.

먼저 이미지의 사이즈는 가로를 기준으로 리사이징하였다. 1920, 1600, 1280, 1440, 1080, 720 등으로 리사이징해봤고, 그 중 1280이 스마트폰이나 태블릿 모두에서 가장 적절한 크기라고 판단하였다.

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/dd84f137-6550-4359-97b0-49b34993b4e8 width=960>

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/3610eb01-60b7-4ad5-b163-ffe39b3aa62e width=320>

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/f28171fb-d5ef-4fa5-841b-6eff6a2365a0 width=320>

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/71426636-68d4-4b6a-a57e-57fb8ff2ca5b width=320>

이미지의 용량은 원본 5.64MB를 기준으로 915KB로 감소하였다. 변환 및 업로드 속도도 0.24초, 0.4초로 감소하였다.

그 다음은 압축률을 조정해보았는데, 80%일 때가 화질의 변화가 거의 없으면서도 용량이 가장 많이 줄어드는 것을 확인할 수 있었다.

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/f223f369-db9b-4ae8-8d31-9df8b97f0398 width=320>

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/021e9296-a833-487e-88aa-f5769c8c6702 width=320>

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/8831ae95-1c30-4993-8b14-e61e7dce7e06 width=320>

순서대로 100%, 80%, 50% 입니다. 

용량은 100% - 915KB를 기준으로 80% - 106KB 50% - 61.3KB 로 80%가 용량과 화질의 타협점이라고 생각하여 80%로 압축하기로 결정하였다.

### 마커 최적화 [PR1](https://github.com/boostcampwm2023/and01-SnapPoint/pull/227) [PR2](https://github.com/boostcampwm2023/and01-SnapPoint/pull/203)

처음에는 UiState가 업데이트되면 모든 마커를 지우고 다시 새로 그려주도록 로직을 구현하였다. 하지만 그렇게 하면 UiState의 다른 속성이 바뀔 때도 마커가 전부 다시 그려져 불필요한 연산이 많이 수행되게 된다. 

그래서 일단 1차적으로 UiState에서 선택된 마커의 인덱스 정보를 분리하여 따로 관리하였다. 그러면 UiState의 다른 속성이 바뀌어도 마커는 다시 그려지지 않아 1차적으로 문제를 해결할 수 있었다.

그 다음으론 선택된 마커가 변경될 때 마커 아이콘도 변경이 필요한데, 이를 이전에 선택된 마커는 지우고 이번에 선택된 마커를 선택된 아이콘으로 다시 그려주는 방법으로 해결하였다. 

- 필요한 마커만 다시 그리는 경우: CPU 사용량 최고 16%, 메모리 9MB 증가
- 모든 마커를 다시 그리는 경우: CPU 사용량 최고 47%, 메모리 57MB 증가

클러스터링을 적용하기 전에는 마커를 따로 보관해뒀다가 필요할 때 접근하여 지우는 로직으로 구현하였다가, 클러스터링을 적용하면 모든 아이템을 clusterManager에서 관리하게 되는데 이를 통해 해당 마커에 접근할 수 있게 되서, 마커에 접근하여 아이콘을 변경하는 방식으로 해결하였다.

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/3a34fc37-efe8-4c90-8832-4d8c62afd1b0 width=270>

<img src=https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/2295371e-2c8a-433f-97bb-1f6a12c8b3b3 width=270>