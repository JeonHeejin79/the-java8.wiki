함수형 인터페이스
1.함수형 인터페이스
2.람다 표현식
3.자바에서 함수형 프로그래밍


1. 자바에서 제공하는 함수형 인터페이스
* Java가 기본으로 제공하는 함수형 인터페이스
 - java.lang.function 패키지
 - 자바에서 미리 정의해둔 자주 사용할만한 함수 인터페이스
 - Function<T, R> - T타입을 받아서 R 타입을 리턴하는 함수 인터페이스
 - R apply(T t)
 - 함수 조합용 메소드 (andThen, compose)
 - BiFunction<T, U, R> - 두 개의 값(T, U) 를 받아서 R 타입을 리턴하는 함수 인터페이스
 - R apply(T t, U u)
 - Comsumer<T> - T타입을 받아서 아무값도 리턴하지 않는 함수 인터페이스
 - void Accept(T t)
 - 함수 조합용 메소드 (andThen)
 - Predicate<T> - T 타입을 받아서 boolean 을 리턴하는 함수 인터페이스
 - UnaryOperator<T>
 - BinaryOperator<T>

`java
/*
* 함수형 인터페이스
* 1.함수형 인터페이스
*
* 2.람다 표현식
*
* 3.자바에서 함수형 프로그래밍
* */
@FunctionalInterface // 함수형 인터페이스임을 명시, 위반을하면 컴파일할때 에러가난다.
public interface RamdaExecutor1_Intro {

    // abstract 생각가능 : 추상메서드
    // 2개있으면 함수형 인터페이스가 아니다
    // 한수형인터페이스는 추상메서드를 한개만 갖고있다.
    // abstract : 자식에서 무조건 overriding 해야함
    // 다른 형태의 메서드가 있더라도 추상메서드가 1개이면 무조건 함수형 인터페이스이다.
    abstract void doIt();

    // 인터페이스에 static 메서드 정의 가능
    // 추상메서드가 1개면 Functional Interface 이다.
    static void printName() {
        System.out.println("name");
    }

    default void pringAge() {
        System.out.println("33");
    }

}
`

