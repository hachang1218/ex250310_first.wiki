C 언어는 구조적이고 절차적 프로그래밍 언어로, 여러 가지 주요 문법 요소를 갖추고 있습니다. C 언어의 주요 문법을 아래와 같이 정리할 수 있습니다:

### 1. **주석 (Comment)**
   - **한 줄 주석**: `//`로 시작
     ```c
     // 이것은 한 줄 주석입니다.
     ```
   - **여러 줄 주석**: `/* */`로 감싸기
     ```c
     /* 여러 줄 주석입니다.
        여러 줄에 걸쳐서 설명할 수 있습니다. */
     ```

### 2. **변수 선언 (Variable Declaration)**
   - 변수 선언은 데이터 타입과 변수 이름으로 구성됩니다.
     ```c
     int a;    // 정수형 변수
     float b;  // 실수형 변수
     char c;   // 문자형 변수
     ```

### 3. **데이터 타입 (Data Types)**
   - 기본 데이터 타입: `int`, `float`, `char`, `double`
   - 사용자 정의 데이터 타입: `struct`, `enum`, `typedef`
     ```c
     int a = 10;        // 정수형
     float b = 3.14;    // 실수형
     char c = 'A';      // 문자형
     ```

### 4. **입력과 출력 (Input/Output)**
   - **출력**: `printf()` 함수 사용
     ```c
     printf("Hello, World!\n");  // 문자열 출력
     printf("정수: %d, 실수: %f\n", 10, 3.14);  // 포맷 출력
     ```
   - **입력**: `scanf()` 함수 사용
     ```c
     int x;
     scanf("%d", &x);  // 정수 입력
     ```

### 5. **조건문 (Control Statements)**
   - **if**: 조건에 따라 실행되는 문장
     ```c
     if (a > b) {
         printf("a는 b보다 큽니다.\n");
     }
     ```
   - **else if**: 여러 조건을 체크
     ```c
     if (a > b) {
         printf("a는 b보다 큽니다.\n");
     } else if (a == b) {
         printf("a와 b는 같습니다.\n");
     } else {
         printf("a는 b보다 작습니다.\n");
     }
     ```
   - **switch**: 여러 경우를 처리
     ```c
     switch (day) {
         case 1:
             printf("월요일\n");
             break;
         case 2:
             printf("화요일\n");
             break;
         default:
             printf("그 외의 요일\n");
     }
     ```

### 6. **반복문 (Looping Statements)**
   - **for**: 반복 횟수가 정해져 있을 때
     ```c
     for (int i = 0; i < 5; i++) {
         printf("i = %d\n", i);
     }
     ```
   - **while**: 조건이 참일 때 반복
     ```c
     int i = 0;
     while (i < 5) {
         printf("i = %d\n", i);
         i++;
     }
     ```
   - **do-while**: 최소한 한 번은 실행되는 반복문
     ```c
     int i = 0;
     do {
         printf("i = %d\n", i);
         i++;
     } while (i < 5);
     ```

### 7. **함수 (Functions)**
   - 함수 선언 및 정의
     ```c
     // 함수 선언
     int add(int a, int b);

     // 함수 정의
     int add(int a, int b) {
         return a + b;
     }
     ```

### 8. **배열 (Arrays)**
   - 동일한 데이터 타입의 여러 값을 저장할 수 있는 자료형
     ```c
     int arr[5] = {1, 2, 3, 4, 5};
     printf("%d\n", arr[0]);  // 1 출력
     ```

### 9. **포인터 (Pointers)**
   - 변수의 메모리 주소를 저장하는 변수
     ```c
     int a = 10;
     int *ptr = &a;  // a의 주소를 ptr에 저장
     printf("%d\n", *ptr);  // ptr이 가리키는 값 (a의 값)을 출력
     ```

### 10. **구조체 (Structs)**
   - 서로 다른 타입의 데이터를 하나의 단위로 묶을 수 있는 사용자 정의 데이터 타입
     ```c
     struct Person {
         char name[50];
         int age;
     };

     struct Person p1;
     p1.age = 30;
     strcpy(p1.name, "John");
     ```

### 11. **메모리 관리 (Memory Management)**
   - 동적 메모리 할당: `malloc()`, `calloc()`
   - 메모리 해제: `free()`
     ```c
     int *arr = (int *)malloc(5 * sizeof(int));  // 5개의 int 배열 동적 할당
     if (arr != NULL) {
         arr[0] = 10;  // 배열에 값 저장
     }
     free(arr);  // 동적 할당된 메모리 해제
     ```

### 12. **헤더 파일 (Header Files)**
   - 외부 라이브러리나 함수들을 호출할 때 필요한 파일
     ```c
     #include <stdio.h>   // 표준 입출력 함수 사용
     #include <stdlib.h>  // 표준 라이브러리 함수 사용
     ```

### 13. **파일 입출력 (File I/O)**
   - 파일 열기: `fopen()`
   - 파일 읽기/쓰기: `fscanf()`, `fprintf()`, `fread()`, `fwrite()`
   - 파일 닫기: `fclose()`
     ```c
     FILE *file = fopen("test.txt", "w");  // 파일 열기
     if (file != NULL) {
         fprintf(file, "Hello, File!\n");  // 파일에 쓰기
         fclose(file);  // 파일 닫기
     }
     ```

### 14. **매크로 (Macros)**
   - `#define`을 사용해 매크로 정의
     ```c
     #define PI 3.14
     printf("%f\n", PI);  // PI는 3.14로 대체됨
     ```

### 15. **오류 처리 (Error Handling)**
   - C 언어에서는 `errno`, `perror()`, `strerror()` 등을 통해 오류를 처리할 수 있습니다.
     ```c
     if (fopen("nonexistent.txt", "r") == NULL) {
         perror("파일 열기 오류");
     }
     ```

위의 항목들은 C 언어의 기초적인 문법을 다룬 내용입니다. C 언어는 다양한 고급 기능들도 제공하지만, 위 내용을 이해하고 나면 기본적인 프로그램을 작성하는 데 큰 도움이 됩니다.