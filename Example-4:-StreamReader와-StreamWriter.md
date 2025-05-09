# C# StreamReader와 StreamWriter 기본 가이드

이 가이드에서는 C#에서 텍스트 파일을 읽고 쓰는 데 사용되는 `StreamReader`와 `StreamWriter` 클래스에 대해 알아봅니다. 초보자도 쉽게 이해할 수 있는 기본 개념과 예제로 구성되어 있습니다.

## 1. StreamReader와 StreamWriter 개요

### StreamReader
`StreamReader`는 텍스트 파일을 읽기 위한 클래스로, 바이트 스트림을 문자로 변환하여 텍스트를 읽습니다.

주요 특징:
- 다양한 인코딩(UTF-8, ASCII 등) 지원
- 한 줄씩 읽기 가능
- 전체 파일을 한 번에 읽기 가능
- 파일 끝(EOF)까지 자동 감지

### StreamWriter
`StreamWriter`는 텍스트 파일을 쓰기 위한 클래스로, 문자를 바이트 스트림으로 변환하여 파일에 씁니다.

주요 특징:
- 다양한 인코딩(UTF-8, ASCII 등) 지원
- 문자열, 문자, 숫자 등 다양한 데이터 타입 쓰기 가능
- 파일 새로 생성 또는 기존 파일에 추가 가능
- 버퍼링을 통한 효율적인 쓰기 작업

## 2. StreamReader 사용하기

### 기본 사용법

```csharp
// using 문을 사용한 기본 파일 읽기
using (StreamReader reader = new StreamReader("파일경로.txt"))
{
    string content = reader.ReadToEnd(); // 파일 전체 내용 읽기
    Console.WriteLine(content);
}
```

### 한 줄씩 읽기

```csharp
using (StreamReader reader = new StreamReader("파일경로.txt"))
{
    string line;
    // ReadLine()은 파일의 끝에 도달하면 null을 반환
    while ((line = reader.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
```

### 특정 인코딩으로 파일 읽기

```csharp
// 기본 인코딩으로 파일 읽기
using (StreamReader reader = new StreamReader("data.txt"))
{
    string content = reader.ReadToEnd();
    Console.WriteLine(content);
}

// 특정 인코딩 지정하여 읽기
using (StreamReader reader = new StreamReader("data.txt", Encoding.UTF8))
{
    string content = reader.ReadToEnd();
    Console.WriteLine(content);
}
```

### 다른 Stream과 함께 사용하기

```csharp
// FileStream과 함께 사용
using (FileStream fileStream = new FileStream("파일경로.txt", FileMode.Open))
using (StreamReader reader = new StreamReader(fileStream))
{
    string content = reader.ReadToEnd();
    Console.WriteLine(content);
}
```

## 3. StreamWriter 사용하기

### 기본 사용법

```csharp
// using 문을 사용한 기본 파일 쓰기
using (StreamWriter writer = new StreamWriter("결과.txt"))
{
    writer.Write("안녕하세요, "); // 줄바꿈 없이 텍스트 쓰기
    writer.WriteLine("StreamWriter 예제입니다."); // 줄바꿈과 함께 텍스트 쓰기
    writer.WriteLine("이것은 두 번째 줄입니다.");
}
```

### 파일에 추가하기

```csharp
// 기존 파일에 내용 추가 (append = true)
using (StreamWriter writer = new StreamWriter("결과.txt", append: true))
{
    writer.WriteLine("이 내용은 기존 파일에 추가됩니다.");
}
```

### 특정 인코딩으로 파일 쓰기

```csharp
// 기본 인코딩으로 파일 쓰기
using (StreamWriter writer = new StreamWriter("output.txt"))
{
    writer.WriteLine("Hello, StreamWriter example.");
    writer.WriteLine("This is the second line.");
}

// 특정 인코딩 지정하여 쓰기
using (StreamWriter writer = new StreamWriter("output.txt", false, Encoding.UTF8))
{
    writer.WriteLine("Hello, StreamWriter example with UTF-8 encoding.");
    writer.WriteLine("This is the second line.");
}
```

### 버퍼 즉시 비우기

```csharp
using (StreamWriter writer = new StreamWriter("결과.txt"))
{
    writer.WriteLine("첫 번째 줄");
    writer.Flush(); // 버퍼의 내용을 즉시 파일에 쓰기
    writer.WriteLine("두 번째 줄");
}
```

## 4. 실용적인 예제

### 예제 1: CSV 파일 읽기

```csharp
// CSV 파일 읽기
List<string[]> records = new List<string[]>();

using (StreamReader reader = new StreamReader("contacts.csv"))
{
    string line;
    // 첫 줄은 헤더일 수 있으므로 따로 처리
    string header = reader.ReadLine();
    Console.WriteLine($"Header: {header}");
    
    // 데이터 행 읽기
    while ((line = reader.ReadLine()) != null)
    {
        string[] values = line.Split(',');
        records.Add(values);
    }
}

// 읽은 데이터 출력
foreach (var record in records)
{
    Console.WriteLine($"Name: {record[0]}, Email: {record[1]}, Phone: {record[2]}");
}
```

### 예제 2: 로그 파일 작성하기

```csharp
// 로그 파일에 기록하기
public void WriteLog(string message)
{
    string logFile = "application.log";
    
    // 기본 인코딩, 추가 모드로 파일 열기
    using (StreamWriter writer = new StreamWriter(logFile, true))
    {
        string timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss");
        writer.WriteLine($"[{timestamp}] {message}");
    }
}

// 사용 예
WriteLog("Application started");
WriteLog("User 'John Doe' logged in");
WriteLog("Connected to 'CustomerDB' database");
WriteLog("Operation completed successfully");
```

### 예제 3: 파일 복사하기

```csharp
// 텍스트 파일 복사하기
public void CopyTextFile(string sourcePath, string destinationPath)
{
    using (StreamReader reader = new StreamReader(sourcePath))
    using (StreamWriter writer = new StreamWriter(destinationPath))
    {
        string line;
        while ((line = reader.ReadLine()) != null)
        {
            writer.WriteLine(line);
        }
    }
    
    Console.WriteLine($"File copied: {sourcePath} -> {destinationPath}");
}

// 사용 예
CopyTextFile("source.txt", "destination.txt");
```

## 5. 주의사항 및 모범 사례

### 자원 관리

- 항상 `using` 문을 사용하여 스트림 리소스를 자동으로 해제하세요.
- `using`을 사용하지 않는 경우, 반드시 `Dispose()` 메서드를 호출하여 리소스를 해제하세요.

```csharp
// 좋은 예시
using (StreamReader reader = new StreamReader("파일.txt"))
{
    // 파일 작업
}

// 나쁜 예시 (리소스 누수 가능성)
StreamReader badReader = new StreamReader("파일.txt");
// 파일 작업
// Dispose 호출 없음
```

### 예외 처리

파일 작업은 다양한 예외가 발생할 수 있으므로, 적절한 예외 처리가 필요합니다.

```csharp
try
{
    using (StreamReader reader = new StreamReader("존재하지않는파일.txt"))
    {
        string content = reader.ReadToEnd();
    }
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"파일을 찾을 수 없습니다: {ex.Message}");
}
catch (IOException ex)
{
    Console.WriteLine($"입출력 오류 발생: {ex.Message}");
}
catch (Exception ex)
{
    Console.WriteLine($"예상치 못한 오류: {ex.Message}");
}
```

### 버퍼링 고려사항

- `StreamWriter`는 기본적으로 버퍼링을 사용합니다. 즉시 디스크에 쓰려면 `Flush()` 메서드를 호출하세요.
- 버퍼링을 사용하지 않으려면 생성자에서 `bufferSize` 매개변수를 0으로 설정할 수 있습니다.

```csharp
// 버퍼링 없이 즉시 디스크에 쓰기
using (StreamWriter writer = new StreamWriter("immediate.txt", false, Encoding.UTF8, bufferSize: 0))
{
    writer.WriteLine("This content will be written to disk immediately.");
    writer.WriteLine("Without buffering, performance may be lower.");
}
```

## 6. 결론

`StreamReader`와 `StreamWriter`는 C#에서 텍스트 파일을 다루는 가장 기본적이고 강력한 도구입니다. 이 클래스들을 효과적으로 사용하면 다양한 파일 작업을 쉽게 처리할 수 있습니다.

주요 포인트:
- `StreamReader`는 텍스트 파일 읽기에 사용
- `StreamWriter`는 텍스트 파일 쓰기에 사용
- 항상 `using` 문으로 리소스 관리하기
- 적절한 예외 처리 구현하기
- 필요에 따라 다양한 인코딩 선택하기

이 가이드의 예제들을 활용하여 C# 프로그램에서 효율적으로 파일을 읽고 쓰는 작업을 구현해보세요.