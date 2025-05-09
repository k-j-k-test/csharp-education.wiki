# C# LINQ 기본 가이드

이 가이드에서는 보험 위험률 데이터를 활용하여 LINQ(Language Integrated Query)의 기본 기능을 쉽게 이해할 수 있도록 설명합니다. 초보자도 쉽게 이해할 수 있는 실용적인 예제로 구성되어 있습니다.

## 1. 데이터 모델 이해하기

먼저 예제에서 사용할 데이터 모델인 `RiskRateTable` 클래스를 살펴보겠습니다.

```csharp
// 위험률 테이블 클래스
public class RiskRateTable
{
    public string RiskRateName { get; set; }        // 위험률 이름
    public Nullable<int> F1 { get; set; }           // 성별 (1=남성, 2=여성)
    public Nullable<int> F2 { get; set; }           // 급수
    public Nullable<int> F3 { get; set; }           // 운전자
    public Nullable<int> F4 { get; set; }           // 금액
    public Nullable<int> F5 { get; set; }           // 사고연령
    public Nullable<int> F6 { get; set; }           // 가변 위험률팩터 1
    public Nullable<int> F7 { get; set; }           // 가변 위험률팩터 2
    public Nullable<int> F8 { get; set; }           // 가변 위험률팩터 3
    public Nullable<int> F9 { get; set; }           // 가변 위험률팩터 4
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
                F1 = string.IsNullOrEmpty(values[1]) ? null : (int?)int.Parse(values[1]),
                F2 = string.IsNullOrEmpty(values[2]) ? null : (int?)int.Parse(values[2]),
                F3 = string.IsNullOrEmpty(values[3]) ? null : (int?)int.Parse(values[3]),
                F4 = string.IsNullOrEmpty(values[4]) ? null : (int?)int.Parse(values[4]),
                F5 = string.IsNullOrEmpty(values[5]) ? null : (int?)int.Parse(values[5]),
                F6 = string.IsNullOrEmpty(values[6]) ? null : (int?)int.Parse(values[6]),
                F7 = string.IsNullOrEmpty(values[7]) ? null : (int?)int.Parse(values[7]),
                F8 = string.IsNullOrEmpty(values[8]) ? null : (int?)int.Parse(values[8]),
                F9 = string.IsNullOrEmpty(values[9]) ? null : (int?)int.Parse(values[9]),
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
foreach (var info in riskRateInfos.Take(5))
{
    Console.WriteLine($"위험률: {info.Name}, 성별: {info.Gender}");
}

// 결과:
// 위험률: 정기사망, 성별: 남성
// 위험률: 정기사망, 성별: 여성
// 위험률: 간병인사용 질병입원일당, 성별: 남성
// 위험률: 간병인사용 질병입원일당, 성별: 여성
// 위험률: 간병인사용 질병입원일당, 성별: 해당없음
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
foreach (var rate in age30Rates.Take(3))
{
    Console.WriteLine($"위험률: {rate.Name}, 성별: {rate.Gender}, 30세 위험률: {rate.Rate:F6}");
}

// 결과:
// 위험률: 정기사망, 성별: 남성, 30세 위험률: 0.000351
// 위험률: 정기사망, 성별: 여성, 30세 위험률: 0.000233
// 위험률: 간병인사용 질병입원일당, 성별: 남성, 30세 위험률: 0.009662
```

## 4. Where - 데이터 필터링

`Where` 연산자는 조건에 맞는 요소만 선택합니다.

### 예제 1: 남성 데이터만 필터링하기

```csharp
// 남성(F1=1) 데이터만 필터링
var maleRiskRates = riskRates.Where(r => r.F1 == 1);

// 결과 출력
Console.WriteLine($"남성 위험률 데이터 수: {maleRiskRates.Count()}");
foreach (var rate in maleRiskRates.Take(3))
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: 남성");
}

// 결과:
// 남성 위험률 데이터 수: 34
// 위험률: 정기사망, 성별: 남성
// 위험률: 간병인사용 질병입원일당, 성별: 남성
// 위험률: 간병인사용 질병입원일당, 성별: 남성
```

### 예제 2: 특정 조건의 위험률 찾기

```csharp
// 30세 위험률이 0.005 이상인 데이터만 필터링
var highRiskRates = riskRates.Where(r => r.RiskRates[30] >= 0.005);

// 결과 출력
Console.WriteLine($"30세 위험률이 0.005 이상인 데이터 수: {highRiskRates.Count()}");
foreach (var rate in highRiskRates.Take(3))
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: {(rate.F1 == 1 ? "남성" : "여성")}, 30세 위험률: {rate.RiskRates[30]:F6}");
}

// 결과:
// 30세 위험률이 0.005 이상인 데이터 수: 25
// 위험률: 간병인사용 질병입원일당, 성별: 남성, 30세 위험률: 0.009662
// 위험률: 간병인사용 질병입원일당, 성별: 여성, 30세 위험률: 0.009675
// 위험률: 간병인사용 질병입원일당, 성별: 남성, 30세 위험률: 0.032132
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
foreach (var rate in orderedByName.Take(5))
{
    Console.WriteLine($"위험률: {rate.RiskRateName}");
}

// 결과:
// 위험률 이름 기준 정렬 (오름차순):
// 위험률: 간병인사용 기타피부암 및 갑상선암 이외의 암 직접치료입원일당
// 위험률: 간병인사용 기타피부암 및 갑상선암 이외의 암입원일당
// 위험률: 간병인사용, 기타피부암,갑상선암, 제자리암 및 경계성종양 입원일당
// ...
```

### 예제 2: 30세 위험률 값으로 정렬하기

```csharp
// 30세 위험률 값으로 내림차순 정렬
var orderedBy30Rate = riskRates
    .OrderByDescending(r => r.RiskRates[30]);

// 결과 출력
Console.WriteLine("30세 위험률 기준 정렬 (내림차순):");
foreach (var rate in orderedBy30Rate.Take(3))
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: {(rate.F1 == 1 ? "남성" : "여성")}, 30세 위험률: {rate.RiskRates[30]:F6}");
}

// 결과:
// 30세 위험률 기준 정렬 (내림차순):
// 위험률: 질병중환자실입원률, 성별: 남성, 30세 위험률: 0.104072
// 위험률: 질병중환자실입원률, 성별: 여성, 30세 위험률: 0.089133
// 위험률: 간병인사용 질병입원일당, 성별: 남성, 30세 위험률: 0.056827
```

### 예제 3: 복합 정렬하기

```csharp
// 위험률 이름으로 먼저 정렬하고, 같은 이름 내에서는 성별로 정렬
var orderedByNameAndGender = riskRates
    .OrderBy(r => r.RiskRateName)
    .ThenBy(r => r.F1);

// 결과 출력
Console.WriteLine("위험률 이름 및 성별 기준 복합 정렬:");
foreach (var rate in orderedByNameAndGender.Take(4))
{
    Console.WriteLine($"위험률: {rate.RiskRateName}, 성별: {(rate.F1 == 1 ? "남성" : (rate.F1 == 2 ? "여성" : "해당없음"))}");
}

// 결과:
// 위험률 이름 및 성별 기준 복합 정렬:
// 위험률: 간병인사용 기타피부암..., 성별: 남성
// 위험률: 간병인사용 기타피부암..., 성별: 여성
// 위험률: 간병인사용 질병입원일당, 성별: 남성
// 위험률: 간병인사용 질병입원일당, 성별: 여성
```

## 6. GroupBy - 데이터 그룹화

`GroupBy` 연산자는 지정한 키를 기준으로 데이터를 그룹화합니다.

### 예제 1: 위험률 이름으로 그룹화하기

```csharp
// 위험률 이름으로 그룹화
var groupedByName = riskRates
    .GroupBy(r => r.RiskRateName);

// 결과 출력
Console.WriteLine("위험률 이름별 그룹화 결과:");
foreach (var group in groupedByName)
{
    Console.WriteLine($"위험률: {group.Key}, 데이터 수: {group.Count()}");
}

// 결과:
// 위험률 이름별 그룹화 결과:
// 위험률: 정기사망, 데이터 수: 2
// 위험률: 간병인사용 질병입원일당, 데이터 수: 2
// 위험률: 간병인사용 질병입원일당(요양병원제외), 데이터 수: 2
// ...
```

### 예제 2: 그룹별 통계 계산하기

```csharp
// 위험률 이름으로 그룹화하고 30세 위험률의 평균 계산
var groupStats = riskRates
    .GroupBy(r => r.RiskRateName)
    .Select(group => new {
        RiskName = group.Key,
        Count = group.Count(),
        AvgRate30 = group.Average(r => r.RiskRates[30])
    })
    .OrderByDescending(g => g.AvgRate30);

// 결과 출력
Console.WriteLine("위험률 이름별 30세 평균 위험률:");
foreach (var stat in groupStats.Take(3))
{
    Console.WriteLine($"위험률: {stat.RiskName}, 데이터 수: {stat.Count}, 30세 평균 위험률: {stat.AvgRate30:F6}");
}

// 결과:
// 위험률 이름별 30세 평균 위험률:
// 위험률: 질병중환자실입원률, 데이터 수: 2, 30세 평균 위험률: 0.096602
// 위험률: 간병인사용 질병입원일당, 데이터 수: 4, 30세 평균 위험률: 0.025669
// 위험률: 간호간병통합서비스사용질병입원일당, 데이터 수: 2, 30세 평균 위험률: 0.023785
```

### 예제 3: 성별 및 위험률 이름으로 복합 그룹화

```csharp
// 성별과 위험률 이름으로 복합 그룹화
var complexGroup = riskRates
    .Where(r => r.F1 == 1 || r.F1 == 2) // 성별이 명확한 데이터만
    .GroupBy(r => new { 
        Gender = r.F1 == 1 ? "남성" : "여성",
        RiskName = r.RiskRateName
    })
    .Select(group => new {
        Gender = group.Key.Gender,
        RiskName = group.Key.RiskName,
        Count = group.Count(),
        AvgRate30 = group.Average(r => r.RiskRates[30])
    })
    .OrderBy(g => g.Gender)
    .ThenByDescending(g => g.AvgRate30);

// 결과 출력
Console.WriteLine("성별 및 위험률 이름별 그룹화:");
foreach (var item in complexGroup.Take(4))
{
    Console.WriteLine($"성별: {item.Gender}, 위험률: {item.RiskName}, 30세 평균 위험률: {item.AvgRate30:F6}");
}

// 결과:
// 성별 및 위험률 이름별 그룹화:
// 성별: 남성, 위험률: 질병중환자실입원률, 30세 평균 위험률: 0.104072
// 성별: 남성, 위험률: 간병인사용 질병입원일당, 30세 평균 위험률: 0.032132
// 성별: 남성, 위험률: 간병인사용 질병입원일당(요양병원), 30세 평균 위험률: 0.009662
// 성별: 남성, 위험률: 간호간병통합서비스사용질병입원일당, 30세 평균 위험률: 0.007769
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