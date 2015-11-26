# freemarker-dynamic-ql-builder 시작하기

freemarker-dynamic-ql-builder 를 사용하면 Java에서 동적으로 SQL, JPQL, HQL 등을 생성하고 JDBC 쿼리 파라미터를 바인딩해줄 수 있다.

의존성이 [freemarker](http://freemarker.org) 2.3.23+와 [slf4j](http://www.slf4j.org/) 단 두개뿐인 가벼운 동적 쿼리 생성 툴이다.

## Gradle 의존성 설정
```groovy
compile 'kr.pe.kwonnam.freemarkerdynamicqlbuilder:freemarker-dynamic-ql-builder:0.2'
```
## Maven 의존성 설정
```xml
<dependency>
    <groupId>kr.pe.kwonnam.freemarkerdynamicqlbuilder</groupId>
    <artifactId>freemarker-dynamic-ql-builder</artifactId>
    <version>0.2</version>
</dependency>
```