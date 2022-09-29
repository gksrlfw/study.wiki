# Gradle

## BootJar, Jar
BootJar, Jar task 가 모두 실행되면 build/libs 에 jar 가 2개 생기므로, Jar 로 생성되는 plain archive 가 필요하지 않다면 Jar task 를 스킵할 수도 있습니다.

참고: https://earth-95.tistory.com/132#SpringBoot%--------%EA%B-%BC%--SpringBoot%-------%--%EC%B-%A-%EC%-D%B-

```
jar {
  enabled = false
}
```

### BootJar
BootJar 로 생성된 jar 는 java-jar [jar파일명] 으로 실행할 수 있는 실행가능한 jar 입니다.

얘는 어플리케이션 실행에 필요한 모든 의존성을 포함합니다.

### Jar
Jar 로 생성된 jar 는 plain archive 라 하며, 실행가능하지 않습니다.

얘는 어플리케이션 실행에 필요한 모든 의존성을 포함하지 않고 클래스파일과 리소스 파일만 포함합니다.