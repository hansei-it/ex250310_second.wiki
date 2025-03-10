### 📌 **C 언어 주요 문법 정리**  

C 언어는 절차적(Procedural) 프로그래밍 언어로, 시스템 프로그래밍 및 임베디드 시스템에서 널리 사용됩니다. 주요 문법을 정리해 보겠습니다.  

---

## 1️⃣ **기본 문법**
### 📍 `main()` 함수
- C 프로그램은 `main()` 함수에서 시작됩니다.  
```c
#include <stdio.h>

int main() {
    printf("Hello, C!\n");  // 출력 함수
    return 0;  // 프로그램 정상 종료
}
```

### 📍 `#include` 전처리기
- `<stdio.h>`: 표준 입출력 라이브러리 포함 (`printf`, `scanf` 등 사용 가능)
- `<math.h>`: 수학 관련 함수 (`sqrt`, `pow` 등 사용 가능)

---

## 2️⃣ **변수와 데이터 타입**
### 📍 기본 데이터 타입  
| 타입 | 크기 | 설명 |
|------|------|------|
| `char` | 1 byte | 문자(ASCII) 저장 |
| `int` | 4 byte | 정수 |
| `float` | 4 byte | 실수(소수점 표현 가능) |
| `double` | 8 byte | 더 정밀한 실수 |

### 📍 변수 선언 및 초기화
```c
int a = 10;
float b = 3.14;
char c = 'A';
```

---

## 3️⃣ **입출력**
### 📍 출력 (`printf`)
```c
printf("정수: %d, 실수: %.2f\n", 10, 3.14);
```
출력 결과:  
```
정수: 10, 실수: 3.14
```

### 📍 입력 (`scanf`)
```c
int x;
scanf("%d", &x);
```
- `&`(주소 연산자) 사용 필수!

---

## 4️⃣ **연산자**
### 📍 기본 연산자
| 연산자 | 설명 |
|--------|------|
| `+`, `-`, `*`, `/`, `%` | 산술 연산자 |
| `==`, `!=`, `<`, `>`, `<=`, `>=` | 비교 연산자 |
| `&&`, `||`, `!` | 논리 연산자 |
| `=`, `+=`, `-=`, `*=`, `/=` | 대입 연산자 |
| `++`, `--` | 증감 연산자 |

```c
int a = 5, b = 2;
printf("%d\n", a + b);  // 7
printf("%d\n", a % b);  // 1
```

---

## 5️⃣ **조건문**
### 📍 `if`, `else if`, `else`
```c
int num = 10;

if (num > 0) {
    printf("양수\n");
} else if (num < 0) {
    printf("음수\n");
} else {
    printf("0\n");
}
```

### 📍 `switch` 문
```c
char grade = 'B';

switch (grade) {
    case 'A':
        printf("우수\n");
        break;
    case 'B':
        printf("보통\n");
        break;
    default:
        printf("다음 기회에\n");
}
```

---

## 6️⃣ **반복문**
### 📍 `for` 문
```c
for (int i = 1; i <= 5; i++) {
    printf("%d ", i);
}
```
출력: `1 2 3 4 5`

### 📍 `while` 문
```c
int i = 1;
while (i <= 5) {
    printf("%d ", i);
    i++;
}
```

### 📍 `do-while` 문
```c
int i = 1;
do {
    printf("%d ", i);
    i++;
} while (i <= 5);
```

---

## 7️⃣ **배열과 문자열**
### 📍 배열
```c
int arr[3] = {1, 2, 3};
printf("%d\n", arr[0]);  // 1
```

### 📍 문자열 (`char` 배열)
```c
char str[] = "Hello";
printf("%s\n", str);
```

---

## 8️⃣ **함수**
### 📍 함수 정의 및 호출
```c
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("%d\n", result);  // 7
    return 0;
}
```

---

## 9️⃣ **포인터**
### 📍 포인터 기본 개념
```c
int num = 10;
int *ptr = &num;  // num의 주소 저장
printf("%d\n", *ptr);  // 10 (역참조)
```

### 📍 배열과 포인터
```c
int arr[] = {1, 2, 3};
int *ptr = arr;
printf("%d\n", *(ptr + 1));  // 2
```

---

## 🔟 **구조체 (`struct`)**
### 📍 구조체 정의 및 사용
```c
struct Student {
    char name[20];
    int age;
};

int main() {
    struct Student s1 = {"Alice", 20};
    printf("%s, %d\n", s1.name, s1.age);
}
```

---

이제 C 언어의 핵심 문법을 정리해 봤어!  
필요한 부분 더 궁금하면 질문해 줘~ 😊🚀