## CoreDataService 설계
<img width="800" alt="image" src="https://github.com/Team-TravelGenie/TripChat/assets/98260324/a0e908ee-40ec-4d69-a85e-964b0b1e3188">

### 객체 간 역할 분리
- `ChatStorage` 프로토콜은 채팅 저장소가 해야 할 역할(`save`, `fetchRecentChats`, `fetchChats`, `deleteChat`)을 정의합니다.
- `CoreDataChatStorage`는 `ChatStorage`의 구현체이며, 아래의 역할을 담당합니다.
  - 저장해야 할 `Chat` 객체를 Core Data Entity로 변환하는 로직을 정의합니다.
  - `CoreData`에서 데이터를 가져오는 로직을 `NSFetchRequest`, `NSPredicate`을 활용해 정의합니다.
  - `CoreData`에서 삭제해야 할 데이터를 판단하는 로직을 `NSPredicate`을 활용해 정의합니다.
- `CoreDataService`는 `CoreData`에 데이터를 CRUD 하는 작업만을 담당합니다.

위와 같이 객체 간 역할을 분리함으로써 아래와 같은 이점을 얻을 수 있습니다.
  - 데이터가 저장되는 `CoreDataService` 코드를 변경할 필요 없이 다른 데이터를 저장하는 기능을 추가할 수 있습니다.
  - 실제 `CoreData`에 저장하지 않고 `ChatStorage`의 로직을 테스트 할 수 있습니다.

### save(Create)
```swift
func save(entityName: String, values: [String: Any]) throws -> NSManagedObject? {
  guard let entityDescription = NSEntityDescription.entity(forEntityName: entityName, in: context) else {
    return nil
  }

  let managedObject = NSManagedObject(entity: entityDescription, insertInto: context)
  values.forEach { (key, value) in
    managedObject.setValue(value, forKey: key)
  }
  try self.saveContext()
        
  return managedObject
}
```
저장할 Entity의 이름을 `String` 타입으로, 각 프로퍼티와 프로퍼티의 값을 `[String: Any]` 타입의 딕셔너리로 받아 `NSManagedObject` 객체를 생성합니다. 이로 인해 원본 데이터 타입이 어떤 타입이든, 정의된 Entity와 구성요소가 일치한다면 코어데이터에 저장이 가능합니다.

### fetch(Read)
```swift
func fetch<T>(request: NSFetchRequest<T>, predicate: NSPredicate? = nil) throws -> [T] {
  if let predicate = predicate {
    request.predicate = predicate
  }
        
  let data = try context.fetch(request)
        
  return data
}
```
제네릭을 활용해 코어데이터에서 읽어올 Entity의 타입을 `fetch`를 호출하는 코드에서 결정합니다.

### delete(Delete)
```swift
func delete(object: NSManagedObject) throws {
  context.delete(object)
        
  try saveContext()
}
```
매개변수로 주어진 `NSManagedObject` 객체를 코어데이터에서 삭제합니다. 매개변수로 받는 `NSManagedObject`는 `delete`를 호출한 코드에서 `fetch`를 통해 가져온 객체입니다.