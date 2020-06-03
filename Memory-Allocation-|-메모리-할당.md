EN

* Do not use new/delete. Use New\<T>() and Delete\<T>()
* Objects created with New\<T>() must be paired and deleted with the same type Delete\<T>(). This is because the size of the memory pool to be allocated is determined at compile time.
* Static objects must use standard allocators. Because the memory pool is a static object, the memory pool can be deleted before the object.
* Single object is allocated from pool. Array is allocated by standard allocator.
* Only game (main) thread allocates memory from the pool. Other threads use standard allocator.

KR

* new/delete는 사용하지 말아야 합니다. 대신 New\<T>()와 Delete\<T>()를 사용하세요.
* New\<T>()로 생성한 객체는 동일 타입 Delete\<T>()로 반드시 짝을 맞춰 삭제해야 합니다. 할당/해제할 메모리 풀의 크기가 컴파일 타임에 정해지기 때문입니다.
* 정적 객체에는 반드시 표준 할당자를 사용해야 합니다. 메모리 풀이 정적 객체이기 때문에, 객체보다 메모리 풀이 먼저 삭제될 수 있습니다.
* 단일 객체는 풀에서 할당되며, 배열은 표준 할당됩니다.
* 게임(메인) 스레드에서만 메모리 풀이 사용됩니다. 다른 스레드는 표준 할당을 사용합니다. 이는 자동으로 결정되므로 크게 신경쓸 필요는 없습니다.
