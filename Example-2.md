# C# 열거형 자료구조 가이드

C#에서는 다양한 열거형 자료구조(컬렉션)를 제공하여 여러 데이터를 효율적으로 저장하고 관리할 수 있습니다. 여기서는 가장 많이 사용되는 4가지 컬렉션에 대해 간략히 알아봅니다.

## 1. Array (배열)

고정된 크기의 동일한 타입 요소들을 저장하는 기본 자료구조입니다.

### 특징
- 고정 크기 (생성 후 변경 불가)
- 인덱스로 빠른 접근 (O(1))
- 연속된 메모리 공간 사용

### 사용 예시
```csharp
// 선언 및 초기화
int[] numbers = new int[5];           // 5개 요소 배열
int[] scores = { 90, 85, 75, 95 };    // 초기화와 함께 선언

// 접근 및 조작
numbers[0] = 10;                      // 요소 할당
int first = numbers[0];               // 요소 읽기
int length = numbers.Length;          // 배열 길이
Array.Sort(numbers);                  // 정렬
```

### 적합한 상황
- 크기가 고정된 경우
- 단순 데이터 저장
- 인덱스로 빠른 접근 필요

## 2. List\<T\>

동적 크기 조정이 가능한 배열 기반의 컬렉션입니다.

### 특징
- 동적 크기 (자동 크기 조정)
- 요소 추가/삭제 기능
- 인덱스로 빠른 접근 (O(1))

### 사용 예시
```csharp
// 선언 및 초기화
List<string> names = new List<string>();
List<string> fruits = new List<string> { "사과", "바나나" };

// 기본 작업
names.Add("홍길동");                    // 요소 추가
names.Remove("홍길동");                 // 요소 삭제
string first = names[0];               // 인덱스로 접근
bool exists = names.Contains("김철수"); // 존재 여부 확인
int count = names.Count;               // 요소 개수
```

### 적합한 상황
- 크기가 자주 변하는 경우
- 요소 추가/삭제 필요
- 순서 유지 필요

## 3. HashSet\<T\>

중복을 허용하지 않는 고유 요소의 집합을 표현하는 컬렉션입니다.

### 특징
- 중복 요소 없음 (고유 값만)
- 순서 유지하지 않음
- 빠른 검색/삽입/삭제 (O(1))

### 사용 예시
```csharp
// 선언 및 초기화
HashSet<int> numbers = new HashSet<int>();
HashSet<int> primes = new HashSet<int> { 2, 3, 5, 7 };

// 기본 작업
numbers.Add(10);                       // 요소 추가 (중복 시 무시)
numbers.Remove(5);                     // 요소 삭제
bool exists = numbers.Contains(10);    // 존재 여부 확인

// 집합 연산
HashSet<int> set1 = new HashSet<int> { 1, 2, 3 };
HashSet<int> set2 = new HashSet<int> { 2, 3, 4 };
set1.UnionWith(set2);                  // 합집합: {1, 2, 3, 4}
```

### 적합한 상황
- 중복 제거가 필요한 경우
- 집합 연산이 필요한 경우
- 빠른 조회가 필요한 경우

## 4. Dictionary\<TKey, TValue\>

키-값 쌍으로 데이터를 저장하는 컬렉션으로, 각 키는 고유해야 합니다.

### 특징
- 키-값 쌍 저장 (키는 고유함)
- 키로 빠른 값 검색 (O(1))
- 순서 유지하지 않음

### 사용 예시
```csharp
// 선언 및 초기화
Dictionary<string, int> ages = new Dictionary<string, int>();
Dictionary<string, string> capitals = new Dictionary<string, string>
{
    { "한국", "서울" },
    { "일본", "도쿄" }
};

// 기본 작업
ages["홍길동"] = 30;                     // 추가 또는 수정
ages.Remove("홍길동");                  // 삭제
int age = ages["김철수"];                // 키로 값 접근
bool hasKey = ages.ContainsKey("이영희"); // 키 존재 여부

// 안전한 접근
if (ages.TryGetValue("홍길동", out int value))
{
    Console.WriteLine($"홍길동 나이: {value}");
}
```

### 적합한 상황
- 키로 값을 빠르게 조회해야 할 때
- 관련 데이터를 함께 관리해야 할 때
- 고유 식별자가 필요한 경우

## 5. 컬렉션 선택 가이드

| 컬렉션 | 사용 시나리오 |
|--------|-------------|
| Array | 고정 크기, 단순 저장, 성능 중요 |
| List\<T\> | 동적 크기, 인덱스 접근, 순서 중요 |
| HashSet\<T\> | 중복 제거, 집합 연산, 빠른 조회 |
| Dictionary\<K,V\> | 키-값 매핑, 빠른 조회 |

## 6. 성능 비교

| 작업 | Array | List\<T\> | HashSet\<T\> | Dictionary\<K,V\> |
|------|-------|-----------|--------------|-------------------|
| 접근 | O(1) | O(1) | - | O(1) |
| 검색 | O(n) | O(n) | O(1) | O(1) |
| 삽입 | - | O(1)* | O(1) | O(1) |
| 삭제 | - | O(n) | O(1) | O(1) |

\* List의 끝에 추가 시