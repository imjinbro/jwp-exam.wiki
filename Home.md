## Spring boot 환경설정
* gradle로 빌드
* 초기 디펜던시 설정 : Devtools(소스변경시 자동 재시작), Web(웹개발관련 라이브러리), template engine - mustache
* 톰캣 내장되어있음
  
~~~
/* build.gradle */
dependencies {
    compile('org.springframework.boot:spring-boot-starter-mustache')
    compile('org.springframework.boot:spring-boot-starter-web')
    runtime('org.springframework.boot:spring-boot-devtools')
    testCompile('org.springframework.boot:spring-boot-starter-test')
}
~~~


