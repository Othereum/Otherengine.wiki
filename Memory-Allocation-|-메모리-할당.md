EN

* Do not use new/delete. Use New\<T>() and Delete\<T>() instead. new[]/delete[] is replaced by NewArr<T>(), DeleteArr<T>().
* Objects created with New\<T>() must be paired and deleted with the same type Delete\<T>(). This is because you have to return the memory to a pool of the same size as the pool you allocated. For the same reason, you must delete an array created with NewArr\<T>() with the same size argument for DeleteArr<T>().
* Static objects must use standard allocators. Because the memory pool is a static object, the memory pool can be deleted before the object.

KR

* new/delete는 사용하지 말아야 합니다. 대신 New\<T>()와 Delete\<T>()를 사용하세요. new[]/delete[]는 NewArr<T>(), DeleteArr<T>()이 대체합니다.
* New\<T>()로 생성한 객체는 동일 타입 Delete\<T>()로 반드시 짝을 맞춰 삭제해야 합니다. 메모리를 할당했던 풀과 같은 크기의 풀에 반환해야 하기 때문입니다. 같은 이유로 NewArr\<T>()로 생성한 배열은 DeleteArr\<T>()를 호출할 때 동일한 크기를 넘겨줘야 합니다.
* 정적 객체에는 반드시 표준 할당자를 사용해야 합니다. 메모리 풀이 정적 객체이기 때문에, 객체보다 메모리 풀이 먼저 삭제될 수 있습니다.
