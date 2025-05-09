# C# LINQ 기본 가이드

LINQ(Language Integrated Query)는 C#에서 데이터 쿼리를 위한 통합 기능입니다. 다양한 데이터 소스(배열, 컬렉션, XML, 데이터베이스 등)에 대해 일관된 방식으로 데이터를 쿼리할 수 있습니다.

## LINQ 기본 개념

- 컴파일 시점에 타입 검사로 오류를 미리 발견
- 다양한 데이터 소스에 대해 동일한 문법 사용
- 메서드 체이닝 방식으로 간결한 코드 작성

## 주요 LINQ 연산자

### 1. Select - 데이터 변환/투영

`Select` 연산자는 데이터 소스의 각 요소를 새로운 형태로 변환합니다.

```csharp
// 정수 배열에서 각 숫자의 제곱값 선택
int[] numbers = { 1, 2, 3, 4, 5 };
var squares = numbers.Select(n => n * n);
// 결과: { 1, 4, 9, 16, 25 }

// 객체에서 특정 속성만 선택
var people = new List<Person> {
    new Person { Name = "홍길동", Age = 30 },
    new Person { Name = "김철수", Age = 25 }
};

// 이름만 선택
var names = people.Select(p => p.Name);
// 결과: { "홍길동", "김철수" }

// 익명 타입으로 변환
var formatted = people.Select(p => new { 
    FullName = p.Name, 
    IsAdult = p.Age >= 20 
});
```

### 2. Where - 데이터 필터링

`Where` 연산자는 조건에 맞는 요소만 선택합니다.

```csharp
// 5보다 큰 숫자만 선택
int[] numbers = { 1, 3, 5, 7, 9, 11 };
var largeNumbers = numbers.Where(n => n > 5);
// 결과: { 7, 9, 11 }

// 복합 조건 필터링
var adults = people.Where(p => p.Age >= 20 && p.Name.StartsWith("김"));
// 결과: 20세 이상이고 "김"씨인 사람들
```

### 3. OrderBy / ThenBy - 데이터 정렬

`OrderBy`와 `ThenBy` 연산자는 데이터를 지정한 키에 따라 정렬합니다.

```csharp
// 오름차순 정렬
int[] numbers = { 3, 1, 4, 2, 5 };
var orderedNumbers = numbers.OrderBy(n => n);
// 결과: { 1, 2, 3, 4, 5 }

// 내림차순 정렬
var descendingOrder = numbers.OrderByDescending(n => n);
// 결과: { 5, 4, 3, 2, 1 }

// 다중 정렬 기준
var sortedPeople = people
    .OrderBy(p => p.Age)         // 먼저 나이로 정렬
    .ThenByDescending(p => p.Name); // 같은 나이일 경우 이름 역순
```

## LINQ 연산자 조합 사용하기

LINQ의 강력함은 여러 연산자를 함께 사용할 때 발휘됩니다.

```csharp
// 여러 연산자 조합
var result = people
    .Where(p => p.Age > 20)            // 성인만 필터링
    .OrderBy(p => p.Name)              // 이름으로 정렬
    .Select(p => new { p.Name, Adult = "성인" }); // 결과 변환
```

## 실무 예제

```csharp
List<Product> products = GetProducts(); // 상품 목록 가져오기

// 5만원 이상의 전자제품을 가격 내림차순으로 정렬
var filteredProducts = products
    .Where(p => p.Price >= 50000 && p.Category == "전자제품")
    .OrderByDescending(p => p.Price)
    .Select(p => new {
        p.Name,
        p.Price,
        Discount = p.Price * 0.1 // 10% 할인가 계산
    });
```

## LINQ의 지연 실행과 즉시 실행

### 지연 실행(Deferred Execution)
```csharp
// 쿼리 정의 (아직 실행되지 않음)
var query = numbers.Where(n => n > 3);

// 이 시점에 쿼리가 실행됨
foreach (var item in query) { Console.WriteLine(item); }
```

### 즉시 실행(Immediate Execution)
```csharp
// ToList()로 즉시 실행
var result = numbers.Where(n => n > 3).ToList();
```

## 주요 LINQ 메서드 정리

| 메서드 | 설명 | 예시 |
|-------|------|------|
| Select | 데이터 변환 | `collection.Select(x => x.Property)` |
| Where | 조건 필터링 | `collection.Where(x => x.Age > 20)` |
| OrderBy | 오름차순 정렬 | `collection.OrderBy(x => x.Name)` |
| OrderByDescending | 내림차순 정렬 | `collection.OrderByDescending(x => x.Price)` |
| GroupBy | 데이터 그룹화 | `collection.GroupBy(x => x.Category)` |
| FirstOrDefault | 첫 요소 반환 | `collection.FirstOrDefault(x => x.Id == 1)` |
| Any | 조건 만족 요소 존재 | `collection.Any(x => x.IsActive)` |
| All | 모든 요소 조건 만족 | `collection.All(x => x.Price > 0)` |