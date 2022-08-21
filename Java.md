# 상수
한번 값이 할당되면 더 이상 변경할 수 없는 변수로, 상수변수의 선언은 final 을 이용합니다.
```
final double PI = 3.14;
```

# String
자바는 문자열을 처리하기위해 String 클래스가 있는 라이브러리를 제공합니다. 원래 class 에는 + 와 같은 연산을 할 수 없지만 자바는 언어차원에서 이를 지원해줍니다. 다만, + 연산자는 새로운 공간을 확보하고 합친 문자열을 넣기 때문에 비용이 소요됩니다.
```
"a" + "b" = "ab"
```

배열은 length 라는 멤버변수를 갖지만 String 은 length 메소드를 갖습니다.

## 특징
### 문자열 객체 풀
String 은 보통 new 로 생성하지 않습니다. 

프로그램이 실행되면 JVM 에서 객체 풀을 힙에 생성하는데, new 를 이용하지 않고 생성된 문자열은 풀에 저장됩니다.

```
String f1 = "a";
String f2 = "a";
Sout(f1 == f2);    // 참조변수의 비교, 즉 주소의 비교이므로 true 출력
```
new 를 이용하지 않고 생성하면 풀에 해당 문자열이 있는지 검사하고, 있으면 해당 변수는 풀에 있는 문자열을 가리키게 됩니다. 해당 풀은 검색을 효율적으로 해야되기 때문에 HashMap 으로 생성됩니다.

new 를 이용할 경우, + 연산자를 이용하여 문자열을 결합하는 경우, 각종 String 메소드에서 반환되는 문자열은 풀을 사용하지 않습니다.

이렇게 객체 풀로 처리할 수 있는 이유는 String 이 불변객체여서 같은 한 문자열을 여러 변수에서 참조하고 있더라도 문제가 없고, 한 응용에서 같은 문자열을 자주 사용하기 때문입니다. 


### 불변객체
String 은 불변객체로, 현재 위치에서 개별문자를 변경할 수 없습니다.

개별문자의 변경이 필요하면 StringBuffer 나 StringBuilder 를 사용합니다.

StringBuffer 는 멀티쓰레드 환경에서도 문제없이 돌아가도록하는 여러 기능을 제공합니다.

멀티쓰레드 환경이 아니면 StringBuffer 를 사용하는 것이 비효율적이라서 StringBuilder 가 생겼습니다.


## 메서드
### charAt(index)
문자열에서 특정 위치에 있는 문자를 얻습니다.

### toCharArray
문자열을 문자배열로 바꾸고 싶으면 toCharArray 로 할 수 있습니다.

### repeat
동일 문자열을 여러번 반복한 문자열을 생성합니다.
```
String s = "123".repeat(3);
```

### substring
### startsWith
### endsWith
### equals
### compareTo

## meta annotation
meta-annotation 은 다른 annation 에서도 사용되는 annotation 의 경우를 말하며 custom-annotation 을 생성할 때 주로 사용됩니다.

### @Target
@Target 은 Java compiler 가 annotation 이 어디에 적용될지 결정하기 위해 사용합니다.

@Target(ElementType.TYPE) 이 붙은 어노테이션은 타입 선언 시에 사용된다는 의미입니다.
```
ElementType.PACKAGE : 패키지 선언
ElementType.TYPE : 타입 선언
ElementType.ANNOTATION_TYPE : 어노테이션 타입 선언
ElementType.CONSTRUCTOR : 생성자 선언
ElementType.FIELD : 멤버 변수 선언
ElementType.LOCAL_VARIABLE : 지역 변수 선언
ElementType.METHOD : 메서드 선언
ElementType.PARAMETER : 전달인자 선언
ElementType.TYPE_PARAMETER : 전달인자 타입 선언
ElementType.TYPE_USE : 타입 선언
```
### @Retention
@Retetion 은 Annotation 이 실제로 적용되고 유지되는 범위를 의미합니다.

커스텀 애노테이션의 생성에서 해당 애노테이션이 선언된 대상(@Target의 속성값)의 메모리를 언제까지 유지 할 것인지 결정하는 애노테이션입니다.

```
RetentionPolicy.RUNTIME
RetentionPolicy.CLASS
RetentionPolicy.SOURCE
    
RetentionPolicy.RUNTIME 은 컴파일 이후에도 JVM 에 의해서 계속 참조가 가능합니다. 주로 리플렉션이나 로깅에 많이 사용됩니다.

RetentionPolicy.CLASS 은 컴파일러가 클래스를 참조할 때가지 유효합니다.

RetentionPolicy.SOURCE 은 컴파일 전까지만 유효합니다. 즉, 컴파일 이후에는 사라지게 됩니다.
```

