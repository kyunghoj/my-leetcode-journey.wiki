## 컴파일 문제
### `scanf` 등에 대한 보안 경고/에러 안 나오게 하기

Project -> 속성 -> 구성 속성 -> C/C++ -> 일반 -> SDL 검사 -> 아니오 로 변경하면 C4996 에러가 사라진다.

###  

이제 Project -> 속성에서 2가지 설정을 추가해보자.

 - 콘솔창이 안꺼지도록 하기.

 - input값을 직접 입력하지말고, input.txt에 입력해두고 자동으로 입력받기.

Project -> 속성 -> 구성 속성 -> 링커 -> 시스템 -> 하위 시스템 -> 콘솔(/SUBSYSTEM:CONSOLE)로 선택.


출처: https://bloodstrawberry.tistory.com/5?category=947704 [피로물든딸기의 라이브러리]

출처: https://bloodstrawberry.tistory.com/5?category=947704 [피로물든딸기의 라이브러리]
## 표준 출력을 화면이 아닌 파일로 받기

1. Project -> 속성 -> 구성 속성 -> 디버깅 - 명령 인수 에 ">output.txt" 를 입력한다. 
2. 리소스 파일 -> 추가 -> 새 항목
3.  `output.txt`를 만든다. 


출처: https://bloodstrawberry.tistory.com/6 [피로물든딸기의 라이브러리]