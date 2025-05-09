# 위험률 데이터를 활용한 C# LINQ 기본 가이드

이 가이드에서는 보험 위험률 데이터를 활용하여 LINQ(Language Integrated Query)의 기본 기능을 쉽게 이해할 수 있도록 설명합니다. 초보자도 쉽게 이해할 수 있는 실용적인 예제로 구성되어 있습니다.

## 1. 데이터 모델 이해하기

먼저 예제에서 사용할 데이터 모델인 `RiskRateTable` 클래스를 살펴보겠습니다.

```csharp
// 위험률 테이블 클래스 (교육용으로 단순화)
public class RiskRateTable
{
    public string RiskRateName { get; set; }        // 위험률 이름
    public int F1 { get; set; }                     // 성별 (1=남성, 2=여성)
    public int F2 { get; set; }                     // 급수
    public int F3 { get; set; }                     // 운전자
    public int F4 { get; set; }                     // 금액
    public int F5 { get; set; }                     // 사고연령
    public int F6 { get; set; }                     // 가변 위험률팩터 1
    public int F7 { get; set; }                     // 가변 위험률팩터 2
    public int F8 { get; set; }                     // 가변 위험률팩터 3
    public int F9 { get; set; }                     // 가변 위험률팩터 4
    public string Date { get; set; }                // 기준 일자
    public double Face { get; set; }                // 위험률 계수
    public int Offset { get; set; }                 // 오프셋 값
    public double[] RiskRates { get; set; }         // 연령별 위험률 배열 (0~130세)
}
```

## 2. 데이터 로드 과정

텍스트 파일에서 데이터를 읽어 `List<RiskRateTable>`로 변환하는 과정을 살펴보겠습니다.

```csharp
// RiskRate.txt 파일에서 데이터를 읽어 List<RiskRateTable>로 변환하는 메서드
public List<RiskRateTable> LoadRiskRateData(string filePath)
{
    List<RiskRateTable> riskRates = new List<RiskRateTable>();
    
    using (StreamReader reader = new StreamReader(filePath))
    {
        string line;
        // 첫 줄은 헤더이므로 건너뛰기
        reader.ReadLine();
        
        while ((line = reader.ReadLine()) != null)
        {
            string[] values = line.Split('\t');
            
            RiskRateTable riskRate = new RiskRateTable
            {
                RiskRateName = values[0],
                F1 = string.IsNullOrEmpty(values[1]) ? 0 : int.Parse(values[1]),
                F2 = string.IsNullOrEmpty(values[2]) ? 0 : int.Parse(values[2]),
                F3 = string.IsNullOrEmpty(values[3]) ? 0 : int.Parse(values[3]),
                F4 = string.IsNullOrEmpty(values[4]) ? 0 : int.Parse(values[4]),
                F5 = string.IsNullOrEmpty(values[5]) ? 0 : int.Parse(values[5]),
                F6 = string.IsNullOrEmpty(values[6]) ? 0 : int.Parse(values[6]),
                F7 = string.IsNullOrEmpty(values[7]) ? 0 : int.Parse(values[7]),
                F8 = string.IsNullOrEmpty(values[8]) ? 0 : int.Parse(values[8]),
                F9 = string.IsNullOrEmpty(values[9]) ? 0 : int.Parse(values[9]),
                Date = values[10],
                Face = double.Parse(values[11]),
                Offset = int.Parse(values[12]),
                RiskRates = new double[131]
            };
            
            // 연령별 위험률 값 (13번째 열부터 131개)
            for (int i = 0; i < 131; i++)
            {
                riskRate.RiskRates[i] = string.IsNullOrEmpty(values[13 + i]) 
                    ? 0 
                    : double.Parse(values[13 + i]);
            }
            
            riskRates.Add(riskRate);
        }
    }
    
    return riskRates;
}
```

이제 `RiskRateTable` 리스트에 로드된 데이터를 이용해 LINQ 예제를 살펴보겠습니다.

## 3. Select - 데이터 변환/투영

`Select` 연산자는 컬렉션의 각 요소를 새로운 형태로 변환합니다.

### 예제 1: 위험률 이름과 성별만 추출하기

```csharp
// 위험률 데이터 로드
List<RiskRateTable> riskRates = LoadRiskRateData("RiskRate.txt");

// 위험률 이름과 성별만 추출
var riskRateInfos = riskRates.Select(r => new {
    Name = r.RiskRateName,
    Gender = r.F1 == 1 ? "남성" : (r.F1 == 2 ? "여성" : "해당없음")
});

// 결과 출력
foreach (var info in riskRateInfos)
{
    Console.WriteLine($"위험률: {info.Name}, 성별: {info.Gender}");
}

// 결과 예시:
// 위험률: 정기사망, 성별: 남성
```

### 예제 2: 30세 위험률 정보 추출하기

```csharp
// 30세 위험률 정보만 추출
var age30Rates = riskRates.Select(r => new {
    Name = r.RiskRateName,
    Gender = r.F1 == 1 ? "남성" : (r.F1 == 2 ? "여성" : "해당없음"),
    Rate = r.RiskRates[30] // 30세 위험률
});

// 결과 출력
foreach (var rate in age30Rates)
{
    Console.WriteLine($"위험률: {rate.Name}, 성별: {rate.Gender}, 30세 위험률: {rate.Rate:F6}");
}

// 결과 예시:
// 위험률: 정기사망, 성별: 남성, 30세 위험률: 0.000351
```

## 4. Where - 데이터 필터링

`Where` 연산자는 조건에 맞는 요소만 선택합니다.

### 예제 1: 남성 데이터만 필터링하기

```csharp
// 남성(F1=1) 데이터만 필터링
var maleRiskRates = riskRates.Where(r => r.F1 == 1);

// 결과 출력
Console.WriteLine($"남성 위험률 데이터 수: {maleRiskRates.Count()}");
foreach (var rate in maleRiskRates)
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: 남성");
}

// 결과 예시:
// 남성 위험률 데이터 수: 34
```

### 예제 2: 특정 조건의 위험률 찾기

```csharp
// 30세 위험률이 0.005 이상인 데이터만 필터링
var highRiskRates = riskRates.Where(r => r.RiskRates[30] >= 0.005);

// 결과 출력
Console.WriteLine($"30세 위험률이 0.005 이상인 데이터 수: {highRiskRates.Count()}");
foreach (var rate in highRiskRates)
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: {(rate.F1 == 1 ? "남성" : "여성")}, 30세 위험률: {rate.RiskRates[30]:F6}");
}

// 결과 예시:
// 30세 위험률이 0.005 이상인 데이터 수: 25
```

### 예제 3: 복합 조건 필터링

```csharp
// 남성이면서 "정기사망" 위험률 데이터
var maleDeathRates = riskRates
    .Where(r => r.F1 == 1 && r.RiskRateName == "정기사망");

// 결과 출력
Console.WriteLine($"남성 정기사망 위험률 데이터 수: {maleDeathRates.Count()}");
foreach (var rate in maleDeathRates)
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: 남성, 30세 위험률: {rate.RiskRates[30]:F6}");
}

// 결과:
// 남성 정기사망 위험률 데이터 수: 1
// 위험률: 정기사망, 성별: 남성, 30세 위험률: 0.000351
```

## 5. OrderBy - 데이터 정렬

`OrderBy`와 `OrderByDescending` 연산자는 데이터를 지정한 키에 따라 정렬합니다.

### 예제 1: 위험률 이름으로 정렬하기

```csharp
// 위험률 이름으로 오름차순 정렬
var orderedByName = riskRates
    .OrderBy(r => r.RiskRateName);

// 결과 출력
Console.WriteLine("위험률 이름 기준 정렬 (오름차순):");
foreach (var rate in orderedByName)
{
    Console.WriteLine($"위험률: {rate.RiskRateName}");
}

// 결과 예시:
// 위험률 이름 기준 정렬 (오름차순):
```

### 예제 2: 30세 위험률 값으로 정렬하기

```csharp
// 30세 위험률 값으로 내림차순 정렬
var orderedBy30Rate = riskRates
    .OrderByDescending(r => r.RiskRates[30]);

// 결과 출력
Console.WriteLine("30세 위험률 기준 정렬 (내림차순):");
foreach (var rate in orderedBy30Rate)
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: {(rate.F1 == 1 ? "남성" : "여성")}, 30세 위험률: {rate.RiskRates[30]:F6}");
}

// 결과 예시:
// 30세 위험률 기준 정렬 (내림차순):
```

### 예제 3: 복합 정렬하기

```csharp
// 위험률 이름으로 먼저 정렬하고, 같은 이름 내에서는 성별로 정렬
var orderedByNameAndGender = riskRates
    .OrderBy(r => r.RiskRateName)
    .ThenBy(r => r.F1);

// 결과 출력
Console.WriteLine("위험률 이름 및 성별 기준 복합 정렬:");
foreach (var rate in orderedByNameAndGender)
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: {(rate.F1 == 1 ? "남성" : (rate.F1 == 2 ? "여성" : "해당없음"))}");
}

// 결과 예시:
// 위험률 이름 및 성별 기준 복합 정렬:
```

## 6. List를 Dictionary로 변환하기

기본적인 LINQ의 GroupBy를 이해하기 어려울 수 있으므로, 간단히 List를 Dictionary로 변환하여 그룹화하는 방법을 알아보겠습니다.

### 예제 1: 위험률 이름별로 데이터 그룹화하기

```csharp
// 위험률 이름별로 데이터 그룹화하여 Dictionary 만들기
Dictionary<string, List<RiskRateTable>> riskRatesByName = new Dictionary<string, List<RiskRateTable>>();

// 전통적인 방식으로 그룹화
foreach (var riskRate in riskRates)
{
    // 해당 키가 없으면 새 리스트 생성
    if (!riskRatesByName.ContainsKey(riskRate.RiskRateName))
    {
        riskRatesByName[riskRate.RiskRateName] = new List<RiskRateTable>();
    }
    
    // 리스트에 항목 추가
    riskRatesByName[riskRate.RiskRateName].Add(riskRate);
}

// 결과 출력
Console.WriteLine("위험률 이름별 그룹화 결과:");
foreach (var pair in riskRatesByName)
{
    Console.WriteLine($"위험률: {pair.Key}, 데이터 수: {pair.Value.Count}");
}

// 결과 예시:
// 위험률: 정기사망, 데이터 수: 2
```

### 예제 2: LINQ를 사용하여 Dictionary 만들기 (조금 더 간단한 방법)

```csharp
// LINQ의 ToDictionary를 사용하여 그룹화
// 주의: 이 방식은 중복 키가 있으면 예외 발생
try
{
    var simpleDictionary = riskRates.ToDictionary(
        r => r.RiskRateName,  // 키 선택
        r => r                // 값 선택
    );
    
    Console.WriteLine($"생성된 Dictionary 항목 수: {simpleDictionary.Count}");
}
catch (ArgumentException)
{
    Console.WriteLine("중복 키가 있어 ToDictionary 실패");
}

// 결과 예시:
// 중복 키가 있어 ToDictionary 실패
```

### 예제 3: Dictionary와 LINQ를 활용한 간단한 통계 계산

```csharp
// LINQ를 사용하여 위험률 이름별 30세 위험률 평균 계산
var avgRatesByName = riskRatesByName
    .ToDictionary(
        pair => pair.Key,  // 키는 그대로 유지
        pair => pair.Value.Average(r => r.RiskRates[30])  // 값은 30세 위험률 평균
    );

// 평균값 높은 순으로 정렬하여 상위 3개 출력
var top3 = avgRatesByName
    .OrderByDescending(pair => pair.Value)
    .Take(3);

// 결과 출력
Console.WriteLine("위험률 이름별 30세 평균 위험률 (상위 3개):");
foreach (var pair in top3)
{
    Console.WriteLine($"위험률: {pair.Key}, 30세 평균 위험률: {pair.Value:F6}");
}

// 결과 예시:
// 위험률: 질병중환자실입원률, 30세 평균 위험률: 0.096602
```

## 7. 실용적인 LINQ 사용 예제

### 예제 1: 특정 연령대별 위험률 추세 분석

```csharp
// 정기사망 위험률의 10년 단위 연령대별 추세
var ageGroupTrend = riskRates
    .Where(r => r.RiskRateName == "정기사망")
    .SelectMany(r => Enumerable.Range(0, 10).Select(decade => new {
        Gender = r.F1 == 1 ? "남성" : "여성",
        AgeGroup = $"{decade * 10}대",
        AvgRate = Enumerable.Range(decade * 10, 10)
                  .Where(age => age < r.RiskRates.Length)
                  .Average(age => r.RiskRates[age])
    }))
    .OrderBy(x => x.Gender)
    .ThenBy(x => x.AgeGroup);

// 결과 출력
Console.WriteLine("정기사망 위험률의 연령대별 추세:");
foreach (var trend in ageGroupTrend)
{
    Console.WriteLine($"성별: {trend.Gender}, 연령대: {trend.AgeGroup}, 평균 위험률: {trend.AvgRate:F6}");
}

// 결과:
// 성별: 남성, 연령대: 0대, 평균 위험률: 0.000306
// 성별: 남성, 연령대: 10대, 평균 위험률: 0.000215
// 성별: 남성, 연령대: 20대, 평균 위험률: 0.000322
// ...
```

### 예제 2: 여러 필터 조합으로 특정 위험률 찾기

```csharp
// 남성이면서 30세 위험률이 0.005 이상이고 가장 높은 위험률 3개
var topRiskRates = riskRates
    .Where(r => r.F1 == 1) // 남성만
    .Where(r => r.RiskRates[30] >= 0.005) // 30세 위험률 0.005 이상
    .OrderByDescending(r => r.RiskRates[30]) // 30세 위험률 내림차순
    .Take(3) // 상위 3개
    .Select(r => new {
        RiskName = r.RiskRateName,
        Rate30 = r.RiskRates[30]
    });

// 결과 출력
Console.WriteLine("30세 위험률이 높은 상위 3개 남성 위험률:");
foreach (var rate in topRiskRates)
{
    Console.WriteLine($"위험률: {rate.RiskName}, 30세 위험률: {rate.Rate30:F6}");
}

// 결과:
// 30세 위험률이 높은 상위 3개 남성 위험률:
// 위험률: 질병중환자실입원률, 30세 위험률: 0.104072
// 위험률: 간병인사용 질병입원일당, 30세 위험률: 0.032132
// 위험률: 간병인사용 질병입원일당(요양병원), 30세 위험률: 0.009662
```

## 8. 결론

이 가이드를 통해 LINQ의 기본 연산자들(Select, Where, OrderBy, GroupBy)과 그 활용법을 학습했습니다. LINQ는 코드를 간결하고 가독성 있게 만들어주며, 데이터 처리 작업을 효율적으로 수행할 수 있게 해줍니다.

특히 다음과 같은 장점이 있습니다:
- 선언적 코드 작성이 가능합니다 (어떻게 할지보다 무엇을 할지에 집중)
- 코드의 가독성이 향상됩니다
- 여러 연산자를 체이닝하여 복잡한 쿼리를 간결하게 표현할 수 있습니다
- 컴파일 시간에 타입 검사가 이루어져 오류를 미리 발견할 수 있습니다

LINQ는 데이터 처리가 필요한 모든 C# 프로젝트에서 유용하게 활용될 수 있는 필수 기술입니다.