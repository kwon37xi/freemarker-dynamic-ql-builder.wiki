# Getting Started Freemarker Dynamic QL Builder

You can use [freemarker-dynamic-ql-builder](https://github.com/kwon37xi/freemarker-dynamic-ql-builder) to build a query string(SQL, JPQL, HQL and etc.) dynamically  and get the JDBC query binding parameters. In this document, QL means SQL, JPQL, HQL and etc.

After building QL and binding parameters' list or array, you can run the QL with Plain JDBC [PreparedStatement](https://docs.oracle.com/javase/6/docs/api/java/sql/PreparedStatement.html) or [SpringFramework JdbcTemplate](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html), [JDBI](http://jdbi.org/), JPA, [Hibernate](http://hibernate.org/) and etc.

## What Freemarker Dyanmic QL Builder do
* Building query string easily with Freemarker template
* Building query binding parameters

## What Freemarker Dynamic QL Builder DON'T DO
* Executing queries
* Mapping the query result to an object.
=> Use JDBC, Spring JdbcTemplate, JDBI, JPA, Hibernate and etc with Freemarker Dynamic QL Builder

## Requirements
* Java 6+
* This library depends on only [freemarker](http://freemarker.org) 2.3.23+ and [slf4j](http://www.slf4j.org/).

## Latest version
[![kr.pe.kwonnam.jspMaven Central](https://maven-badges.herokuapp.com/maven-central/kr.pe.kwonnam.freemarkerdynamicqlbuilder/freemarker-dynamic-ql-builder/badge.svg)](https://maven-badges.herokuapp.com/maven-central/kr.pe.kwonnam.freemarkerdynamicqlbuilder/freemarker-dynamic-ql-builder)

## Dependency
### Groovy
```groovy
compile 'kr.pe.kwonnam.freemarkerdynamicqlbuilder:freemarker-dynamic-ql-builder:{version}'
```
### Maven
```xml
<dependency>
    <groupId>kr.pe.kwonnam.freemarkerdynamicqlbuilder</groupId>
    <artifactId>freemarker-dynamic-ql-builder</artifactId>
    <version>{version}</version>
</dependency>
```