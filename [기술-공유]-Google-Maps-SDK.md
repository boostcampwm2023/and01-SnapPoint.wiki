# 구글 지도 SDK

- API Key 발급받기
  - [문서](https://console.cloud.google.com/google/maps-apis/api-list?project=eng-archery-405105&supportedpurview=project) | [참고](https://velog.io/@sukqbe/API-%EA%B5%AC%EA%B8%80-%EC%A7%80%EB%8F%84Google-Map-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0-API-Key%EB%B0%9C%EA%B8%89%EB%B0%9B%EA%B8%B0-qumur49u)
    
- Android SDK 설치 - Google Play Service
![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/5f2117a0-49af-49c4-a00e-30463ddc9726)
    

# 구글 지도 클래스

[지도 추가 | Android용 Maps SDK | Google for Developers](https://developers.google.com/maps/documentation/android-sdk/map?hl=ko)

- `GoogleMap` 클래스
    
    문서: [GoogleMap  |  Android용 Maps SDK  |  Google for Developers](https://developers.google.com/maps/documentation/android-sdk/reference/com/google/android/libraries/maps/GoogleMap?hl=ko)
    
    객체를 직접 만들 수는 없으며 `MapFragment` 또는 `MapView` 안에 `getMapAsync()` 함수로 불러와야 합니다.
    
- `OnMapReadyCallback`
    
    문서: [OnMapReadyCallback  |  Android용 Maps SDK  |  Google for Developers](https://developers.google.com/maps/documentation/android-sdk/reference/com/google/android/libraries/maps/OnMapReadyCallback?hl=ko)
    
    지도를 사용할 준비가 되었을 때를 위한 콜백 인터페이스입니다.
    
    지도를 사용할 준비가 되면 `onMapReady(googleMap: GoogleMap)`이 호출됩니다.
    

# 구글 지도 추가하기

[지도 추가  |  Android용 Maps SDK  |  Google for Developers](https://developers.google.com/maps/documentation/android-sdk/map?hl=ko#maps_android_map_fragment-kotlin)

### 지도 정적으로  추가하기

문서: https://developers.google.com/maps/documentation/android-sdk/configure-map?hl=ko#configure_a_map_after_adding_it_statically

- 레이아웃에 프래그먼트 추가
    
    ```kotlin
    <fragment xmlns:android="http://schemas.android.com/apk/res/android"
        **xmlns:map="http://schemas.android.com/apk/res-auto"**
        **android:name="com.google.android.gms.maps.SupportMapFragment"**
        android:id="**@+id/map**"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
    ```
    
- Activity 구현하기
    
    ```kotlin
    class MainActivity : AppCompatActivity(), **OnMapReadyCallback** {
    
        override fun onCreate(savedInstanceState: Bundle?) {
            
            ...
            
            val mapFragment = supportFragmentManager.findFragmentById(R.id.**map**) as? SupportMapFragment
            mapFragment?.getMapAsync(this)
        }
    
        override fun **onMapReady(googleMap: GoogleMap)** {
    
            googleMap. ...
    
        }
    }
    ```
    

### 지도 동적으로 추가하기

문서: https://developers.google.com/maps/documentation/android-sdk/configure-map?hl=ko#configure_a_map_after_adding_it_dynamically

- 프래그먼트를 동적으로 추가
    
    ```kotlin
    val mapFragment = SupportMapFragment.newInstance()
    supportFragmentManager
        .beginTransaction()
        .add(R.id.my_container, mapFragment)
        .commit()
    ```
    

# 마커 추가하기

- 마커 옵션으로 커스터마이징
    
    ```kotlin
    MarkerOptions()
        .position(LatLng(0.0, 0.0))
        .title("Title")
        . ...
    ```
    
    - 위치: `position(LatLng)`
    - 제목: `title(String)`
    - 설명: `snippet(String)`
    - 이미지: `icon(Bitmap or BitmapDescriptorFactory)`
        
      ![image](https://github.com/boostcampwm2023/and01-SnapPoint/assets/85796984/0a183bed-742b-4fe1-af4d-53aee569e051)
        
    - 드래그가능: `draggable(Boolean = false)`
    - 마커 표시하기: `visable(Boolean = true)`
- 지도에 마커 추가
    
    ```kotlin
    val marker: Marker? = googleMap.addMarker(MarkerOptions)
    ```
    
- 마커에 데이터 연결하기
    
    ```kotlin
    // 마커에 데이터 저장하기
    marker?.tag = Any
    
    // 마커에 저장된 데이터 불러오기
    val data: MyData? = marker?.tag as? MyData
    data?.let {
       ...
    }
    ```
    
- 마커 드래그 이벤트
    
    참고: [GoogleMap.OnMarkerDragListener  |  Google Play services  |  Google for Developers](https://developers.google.com/android/reference/com/google/android/gms/maps/GoogleMap.OnMarkerDragListener)
    
    - 인터페이스의 함수 3개를 구현한 다음 지도 객체에 `setOnMarkerDragListener`로 전달합니다.
        
        ```kotlin
        googleMap.setOnMarkerDragListener(object : GoogleMap.OnMarkerDragListener {
        
            override fun onMarkerDrag(p0: Marker) {
                Log.d("LOG", "DRAG: " + p0.position.toString())
            }
        
            override fun onMarkerDragStart(p0: Marker) {
                Log.d("LOG", "Start: " + p0.position.toString())
            }
        
            override fun onMarkerDragEnd(p0: Marker) {
                Log.d("LOG", "End: " + p0.position.toString())
            }
        })
        ```
        

# 카메라 설정

- 위치 변경
    
    ```kotlin
    val naver = LatLng(37.3586926, 127.1051209)
    
    googleMap.moveCamera(CameraUpdateFactory.newLatLng(naver))
    googleMap.moveCamera(CameraUpdateFactory.newLatLngZoom(naver, 17.5f))
    ```
    
- 확대/축소 수준 변경
    
    ```kotlin
    googleMap.moveCamera(CameraUpdateFactory.zoomBy(17.5f))
    ```
    
- 지도 경계 설정
    
    ```kotlin
    val australiaBounds = LatLngBounds(
        LatLng((-44.0), 113.0),  // SW bounds
        LatLng((-10.0), 154.0) // NE bounds
    )
    map.moveCamera(CameraUpdateFactory.newLatLngBounds(australiaBounds, 0))
    ```