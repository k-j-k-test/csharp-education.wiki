# C# 데이터 타입 종합 가이드

## 1. 값 타입(Value Types)

값 타입은 스택 메모리에 직접 저장되며, 변수가 데이터의 실제 값을 보유합니다.

### 1.1 기본 정수 타입

| 타입 | 크기 | 범위 | 설명 |
|------|------|------|------|
| `sbyte` | 1바이트 | -128 ~ 127 | 부호 있는 8비트 정수 |
| `byte` | 1바이트 | 0 ~ 255 | 부호 없는 8비트 정수 |
| `short` | 2바이트 | -32,768 ~ 32,767 | 부호 있는 16비트 정수 |
| `ushort` | 2바이트 | 0 ~ 65,535 | 부호 없는 16비트 정수 |
| `int` | 4바이트 | -2,147,483,648 ~ 2,147,483,647 | 부호 있는 32비트 정수 |
| `uint` | 4바이트 | 0 ~ 4,294,967,295 | 부호 없는 32비트 정수 |
| `long` | 8바이트 | -9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807 | 부호 있는 64비트 정수 |
| `ulong` | 8바이트 | 0 ~ 18,446,744,073,709,551,615 | 부호 없는 64비트 정수 |

### 1.2 부동 소수점 타입

| 타입 | 크기 | 정밀도 | 범위 |
|------|------|--------|------|
| `float` | 4바이트 | ~7자리 | ±1.5 × 10^-45 ~ ±3.4 × 10^38 |
| `double` | 8바이트 | ~15-16자리 | ±5.0 × 10^-324 ~ ±1.7 × 10^308 |
| `decimal` | 16바이트 | 28-29자리 | ±1.0 × 10^-28 ~ ±7.9 × 10^28 |

```csharp
float f = 1.5f;        // f 접미사 필요
double d = 1.5;        // 기본 실수 타입
decimal m = 1.5m;      // m 접미사 필요
```

### 1.3 문자 타입

| 타입 | 크기 | 설명 |
|------|------|------|
| `char` | 2바이트 | 유니코드 문자, 작은따옴표(`'`) 사용 |

```csharp
char c = 'A';
char koreanChar = '가';
```

### 1.4 논리 타입

| 타입 | 크기 | 설명 |
|------|------|------|
| `bool` | 1바이트 | `true` 또는 `false` 값 |

```csharp
bool isTrue = true;
bool isFalse = false;
```

### 1.5 구조체 (Struct)

사용자 정의 값 타입으로, 여러 데이터를 단일 유형으로 그룹화합니다.

```csharp
struct Point
{
    public int X;
    public int Y;
    
    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }
}

// 사용법
Point p = new Point(10, 20);
```

### 1.6 열거형 (Enum)

명명된 상수 집합을 정의합니다.

```csharp
enum Day
{
    Sunday,     // 0
    Monday,     // 1
    Tuesday,    // 2
    Wednesday,  // 3
    Thursday,   // 4
    Friday,     // 5
    Saturday    // 6
}

// 사용법
Day today = Day.Monday;
```

### 1.7 Nullable 값 타입

값 타입에 `null` 값을 할당할 수 있게 해줍니다.

```csharp
int? nullableInt = null;
bool? nullableBool = null;

// 또는
Nullable<int> anotherNullableInt = null;
```

## 2. 참조 타입(Reference Types)

참조 타입은 힙 메모리에 저장되며, 변수는 데이터의 메모리 주소를 가리키는 참조를 보유합니다.

### 2.1 문자열 (String)

| 타입 | 설명 |
|------|------|
| `string` | 유니코드 문자 시퀀스, 불변(immutable) |

```csharp
string name = "홍길동";
string multiLine = @"여러 줄
문자열";
string interpolated = $"안녕, {name}님!";
```

### 2.2 객체 (Object)

| 타입 | 설명 |
|------|------|
| `object` | 모든 타입의 기본 클래스 |

```csharp
object obj1 = 123;       // 박싱(boxing)
object obj2 = "문자열";   // 참조형은 박싱 없음
```

### 2.3 클래스 (Class)

사용자 정의 참조 타입:

```csharp
class Person
{
    public string Name;
    public int Age;
    
    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }
}

// 사용법
Person person = new Person("홍길동", 30);
```

### 2.4 인터페이스 (Interface)

클래스가 구현해야 할 계약을 정의합니다:

```csharp
interface IDrawable
{
    void Draw();
}

class Circle : IDrawable
{
    public void Draw()
    {
        Console.WriteLine("원을 그립니다.");
    }
}
```

### 2.5 배열 (Array)

같은 타입의 여러 요소를 저장하는 참조 타입:

```csharp
int[] numbers = new int[5];        // 5개 요소를 가진 배열
string[] names = { "철수", "영희", "민수" };  // 초기화와 함께 선언
```

### 2.6 델리게이트 (Delegate)

메서드에 대한 참조를 나타내는 참조 타입:

```csharp
delegate void MyDelegate(string message);

void DisplayMessage(string msg)
{
    Console.WriteLine(msg);
}

// 사용법
MyDelegate del = DisplayMessage;
del("Hello World!");
```

## 3. 특수 타입

### 3.1 동적 타입 (Dynamic)

런타임에 타입 확인이 이루어지는 타입:

```csharp
dynamic dynamicVar = 100;
dynamicVar = "이제 문자열";  // 런타임에 타입 변경 가능
```

### 3.2 var 키워드

컴파일 타임에 타입이 유추되는 암시적 타입:

```csharp
var number = 10;        // int로 유추됨
var name = "홍길동";     // string으로 유추됨
// var invalidVar;      // 초기화 없이 선언 불가
```

## 4. 타입 변환

### 4.1 암시적 변환

작은 크기에서 큰 크기로, 또는 파생 클래스에서 기본 클래스로:

```csharp
int i = 100;
long l = i;     // int에서 long으로 암시적 변환

double d = i;   // int에서 double로 암시적 변환
```

### 4.2 명시적 변환 (캐스팅)

큰 크기에서 작은 크기로, 또는 기본 클래스에서 파생 클래스로 (데이터 손실 가능성):

```csharp
double d = 1234.5;
int i = (int)d;      // double에서 int로 명시적 변환, 소수부 손실

// 참조 타입 캐스팅
object obj = "문자열";
string str = (string)obj;  // 다운캐스팅
```

### 4.3 변환 메서드

```csharp
string numStr = "123";
int num1 = int.Parse(numStr);          // 변환 실패 시 예외 발생
int num2;
bool success = int.TryParse(numStr, out num2);  // 변환 실패 시 false 반환

// Convert 클래스 사용
double d = Convert.ToDouble(numStr);
```

## 5. 값 타입과 참조 타입의 차이점

### 5.1 메모리 할당

- **값 타입**: 스택 메모리에 직접 저장
- **참조 타입**: 힙 메모리에 데이터 저장, 스택에는 참조(주소) 저장

### 5.2 할당 동작

```csharp
// 값 타입 - 값 복사
int a = 10;
int b = a;    // b에 a의 값이 복사됨
a = 20;       // a만 변경, b는 여전히 10

// 참조 타입 - 참조 복사
Person p1 = new Person("홍길동", 30);
Person p2 = p1;    // p2는 p1과 같은 객체를 참조
p1.Name = "김철수";  // p1과 p2 모두 Name이 "김철수"로 변경됨
```

### 5.3 기본값

```csharp
// 값 타입 기본값
int defaultInt = default;      // 0
bool defaultBool = default;    // false

// 참조 타입 기본값
string defaultStr = default;   // null
Person defaultPerson = default; // null
```

## 6. 효율적인 타입 사용 팁

1. **적절한 타입 선택**:
   - 간단한 데이터는 값 타입 사용
   - 복잡한 개체는 참조 타입 사용
   - 금융 계산에는 `decimal` 사용

2. **메모리 효율성**:
   - 작은 구조체(16바이트 미만)는 값 타입으로 설계
   - 큰 데이터 구조는 클래스로 설계

3. **성능 최적화**:
   - 불필요한 박싱/언박싱 피하기
   - 컬렉션에 대량의 값 타입 저장 시 메모리 효율 고려

4. **타입 안전성**:
   - 가능한 `dynamic` 대신 정적 타입 사용
   - 명시적 캐스팅보다 안전한 변환 메서드 사용