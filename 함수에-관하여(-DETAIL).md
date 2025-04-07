#include <stdio.h>
int  TotalInteger(int start, int end);//선언
int main(void) {
	int sum = 0;

	sum = TotalInteger(1, 50);
	printf("total : %d\n", sum);
} 
int  TotalInteger(int start, int end) {
	int sum = 0;
	for (int i = start; i <= end; ++i) {
		sum = sum + i;
	}
	return sum;
}
//#include <stdio.h>
//int  TotalInteger(int start, int end) {
//	int sum = 0;
//	for (int i = start; i <= end; ++i) {
//		sum = sum + i;
//	}
//	return sum;   
//}
//
//int main(void) {
//	int sum = 0;
//
//	sum = TotalInteger(1, 50);
//	printf("total : %d\n", sum);
//}

//#include <stdio.h>
//void PrintTotalInteger(int start, int end) {
//	int sum = 0;
//	for (int i = start; i <= end; ++i) {
//		sum = sum + i;
//	}
//	printf("sum = %d\n", sum);
//}
//
//int main(void) {
//	PrintTotalInteger(1, 50);
//}

//#include <stdio.h>
//
//int main(void) {
//	int sum = 0;
//	for (int i = 1; i <= 100; ++i) {
//		sum = sum + i;
//	}
//	printf("sum = %d\n", sum);
//}

//#include <stdio.h>
//
//void PrintNumber(int start, int end, int isOdd) {
//	for (int i = start; i <= end; ++i) {
//		if (i % 2 == isOdd) {
//			printf("%d ", i);
//		}
//	}
//	printf("\n");
//}
//
//int main(void) {
//	PrintNumber(1, 100, 1);
//	PrintNumber(200, 300, 0);
//}

//#include <stdio.h>
//void PrintEven(int start, int end) {
//	for (int i = start; i <= end; ++i) {
//		if (i % 2 == 0) {
//			printf("%d ", i);
//		}
//	}
//	printf("\n");
//}
//
//int main(void) {
//	PrintEven(1,100);
//	PrintEven(200, 300);
//}

//#include <stdio.h>
//void PrintEven() {
//	for (int i = 1; i <= 100; ++i) {
//		if (i % 2 == 0) {
//			printf("%d ", i);
//		}
//	}
//	printf("\n");
//}
//
//int main(void) {
//	PrintEven();
//	PrintEven();
//	PrintEven();
//}

//#include <stdio.h>
//
//int main(void) {
//	for (int i = 1; i <= 100; ++i) {
//		if (i % 2 == 0) {
//			printf("%d ", i);
//		}
//	}
//	printf("\n");
//}

//#include <stdio.h>
//int Add(int lhs, int rhs) {
//	int sum = lhs + rhs;
//	return sum;
//}
//
//int main(void) {
//	int a = 10;
//	int b = 20;
//	int result = 0;
//
//	result = Add(a, b);
//	printf("sum  = %d\n", result);
//	printf("sum  = %d\n", Add(10, 50));
//	printf("sum  = %d\n", Add(4,5));
//}

//#include <stdio.h>
//void PrintAdd(int lhs, int rhs) {
//	printf("%d + %d = %d\n", lhs, rhs, lhs + rhs);
//}
//
//int main(void) {
//	int a = 10;
//	int b = 20;
//
//	PrintAdd(a, b);
//	PrintAdd(4, 5);
//	PrintAdd(55, 45);
//}

//#include <stdio.h>
//void PrintAdd(int lhs, int rhs) {
//	printf("%d + %d = %d\n", lhs, rhs, lhs + rhs);
//}
//
//int main(void) {
//	int a = 10;
//	int b = 20;
//
//	PrintAdd(a, b);
//}

//#include <stdio.h>
//void PrintHello(int size) {
//	for (int i = 0; i < size; ++i) {
//		printf("Hello : %d\n", i + 1);
//		printf("\n");
//	}
//	printf("Hello\n");
//}
//
//int main(void) {
//	PrintHello(2); // ()안에 있는 수 : 함수의 인수
//	PrintHello(5);
//	PrintHello(10);
//}

//#include <stdio.h>
//void PrintHello() {
//	for (int i = 0; i < 5; ++i) {
//		printf("Hello : %d\n", i + 1);
//		printf("\n");
//	}
//	printf("Hello\n");
//}
//
//int main(void) {
//	PrintHello();
//	PrintHello();
//	PrintHello();
//}

//#include <stdio.h>
//void PrintHello() {
//	printf("Hello\n");
//	printf("Hello\n");
//	printf("Hello\n");
//}
//
//int main(void) {
//	PrintHello();
//	PrintHello();
//	PrintHello();
//}

//#include <stdio.h>
//
//int main(void) {
//	puts("Hello\n");
//	return 0;
//}

//#include <stdio.h>
//
//int main(void) {
//	printf("Hello\n");
//	printf("int : %d \n", 100);
//	printf("string : %s \n", "Hello");
//	return 0;
//}

//#include <stdio.h>
//
//int main(void) {
//	printf("Hello\n");
//	printf("int : %d \n", 100);
//	printf("string : %s \n", "Hello");
//}