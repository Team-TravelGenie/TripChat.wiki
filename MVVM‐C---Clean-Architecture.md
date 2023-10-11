![](https://hackmd.io/_uploads/SkNiTbEba.png)

### 고민한 점
기존에는 GoogleCustomSearchAPI만을 사용해 이미지를 가져왔으나, 추가로 TripAdvisorAPI도 사용하게 되었습니다 (두 개의 API 모두 사용). 이 과정에서 `사진을 가져오는 기능`을 두 가지 API를 사용해 구현하게 되었기 때문에 Repository, Use Case, View Model을 어떻게 디자인해야 할 지에 대해 고민하게 되었고, 각각의 역할에 대해 토의하여 다음과 같이 정의했습니다.

### View Model
- 데이터의 현재 상태(current state)를 가지며, 이 state는 View에 bind된다.
- 비즈니스 로직에 해당하는 여러 개의 Use Case를 갖는다.
    - `ImageSearchUseCase` 프로퍼티 소유
- 사용자의 특정 action에 반응해 사진을 가져와서`item`을 생성하는 `createRecommendationItem` 메서드 호출
    - `createRecommendationItem` 메서드 내부에서 `ImageSearchUseCase`의 `searchImage` 메서드 호출
    - 실제 사진을 가져오는 로직은 Use Case에서 정의
    - 사진을 가져와서 `item`을 만들면, `recommendationItems` 배열에 저장

### Use Case
- 사진을 가져오는 로직(비즈니스 로직) 정의
    - `searchImage` 메서드 내에서 `handleLocationSearch`, `handleLocationPhotoSearch`, `handleGoogleImageSearch` 메서드를 이용해서 사진을 가져오는 로직을 정의
    - `handleLocationSearch`의 응답값이 존재할 경우 `handleLocationPhotoSearch`를 사용해 사진을 가져오고,
존재하지 않을 경우 `handleGoogleImageSearch`를 이용해 사진을 가져오도록 정의
- 로직 구성에 필요한 3개의 Repository를 가지고 있음

### Repository
- 받아온 데이터를 DTO로 가공하는 역할 (예: JSON 디코딩)
- 유즈케이스/엔티티 모델 ↔ DB/웹 데이터 변환