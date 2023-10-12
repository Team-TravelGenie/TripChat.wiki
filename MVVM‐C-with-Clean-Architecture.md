## 채택 이유
### MVVM-C
- ViewController는 화면 구현, ViewModel은 상태 관리 및 Presentation Logic 처리를 담당하게 함으로써 역할이 잘 분리된 객체를 작성할 수 있었습니다.
- Coordinator가 화면 전환을 담당함으로써 ViewController간 결합도를 낮출 수 있었습니다.

### Clean Architecture
- 계층 간 의존성을 낮추고, 추상화를 통해 변경에 유연한 구조를 구현할 수 있었습니다.
  - 예: 채팅 기록 저장소의 원격 저장소를 변경하고 싶을 때, Data 계층에 `ChatStorage` 프로토콜을 채택하는 저장소를 새로 생성한 후 해당 저장소를 UseCase에 주입하는 것만으로 저장소 변경이 가능

## 고민한 점
기존에는 GoogleCustomSearchAPI만을 사용해 이미지를 가져왔으나, 추가로 TripAdvisorAPI도 사용하게 되었습니다 (두 개의 API 모두 사용). 이 과정에서 `사진을 가져오는 기능`을 두 가지 API를 사용해 구현하게 되었기 때문에 Repository, UseCase, ViewModel을 어떻게 디자인해야 할 지에 대해 고민하게 되었고, 각각의 역할에 대해 토의하여 다음과 같이 정의했습니다.

### ViewModel
- 데이터의 현재 상태(current state)를 가지며, 이 state는 View에 bind된다.
- 비즈니스 로직에 해당하는 여러 개의 UseCase를 갖는다.
    - `ImageSearchUseCase` 프로퍼티 소유
- 사용자의 특정 action에 반응해 사진을 가져와서`item`을 생성하는 `createRecommendationItem` 메서드 호출
    - `createRecommendationItem` 메서드 내부에서 `ImageSearchUseCase`의 `searchImage` 메서드 호출
    - 실제 사진을 가져오는 로직은 UseCase에서 정의
    - 사진을 가져와서 `item`을 만들면, `recommendationItems` 배열에 저장

### UseCase
- 사진을 가져오는 로직(비즈니스 로직) 정의
    - `searchImage` 메서드 내에서 `handleLocationSearch`, `handleLocationPhotoSearch`, `handleGoogleImageSearch` 메서드를 이용해서 사진을 가져오는 로직을 정의
    - `handleLocationSearch`의 응답값이 존재할 경우 `handleLocationPhotoSearch`를 사용해 사진을 가져오고,
존재하지 않을 경우 `handleGoogleImageSearch`를 이용해 사진을 가져오도록 정의
- 로직 구성에 필요한 3개의 Repository를 가지고 있음

### Repository
- 받아온 데이터를 DTO로 가공하는 역할 (예: JSON 디코딩)
- 유즈케이스/엔티티 모델 ↔ DB/웹 데이터 변환

### 최종적으로 구현한 구조
![image](https://github.com/Team-TravelGenie/TripChat/assets/98260324/2fa2ea03-a298-40f0-8bc2-bff9f3bf8c4a)