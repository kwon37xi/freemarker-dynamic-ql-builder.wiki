# Getting Started Freemarker Dynamic QL Builder

You can use [freemarker-dynamic-ql-builder](https://github.com/kwon37xi/freemarker-dynamic-ql-builder) to build a query string(SQL, JPQL, HQL and etc.) dynamically  and get the JDBC query binding parameters. In this document, QL means SQL, JPQL, HQL and etc.

After building QL and binding parameters' list/array, you can run the QL with Plain JDBC [PreparedStatement](https://docs.oracle.com/javase/6/docs/api/java/sql/PreparedStatement.html) or [SpringFramework JdbcTemplate](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html), [JDBI](http://jdbi.org/), JPA, [Hibernate](http://hibernate.org/) and etc.

## What Freemarker Dyanmic QL Builder DO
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

## Configure FreemarkerDynamicQlBuilder
First of all, you need to configure a freemarker's `Configuration` object, and create a `FreemarkerDynamicQlBuilder` object with the configuration.

You can register the final `FreemarkerDynamicQlBuilder` object as a SpringFramework's Bean.

`FreemarkerDynamicQlBuilder` objects are thread safe. But, you must not change the state of the freemarker's `Configuration` object after configuration completed.

```java
import freemarker.template.Configuration;
import kr.pe.kwonnam.freemarkerdynamicqlbuilder.FreemarkerDynamicQlBuilder;
import kr.pe.kwonnam.freemarkerdynamicqlbuilder.FreemarkerDynamicQlBuilderFactory;

// ...

// Configure freemarker what ever you want.
Configuration cfg = new Configuration(Configuration.VERSION_2_3_23);
cfg.setClassForTemplateLoading(this.getClass(), "/META-INF/dynamicqls");
cfg.setDefaultEncoding("UTF-8");

// set freemarker number format.
cfg.setNumberFormat("0.######");
// set template update check time period to 1 hour.
cfg.setTemplateUpdateDelayMilliseconds(3600000L); // ms 단위
// cache configuration for performance
cfg.setCacheStorage(new MruCacheStorage(500, 5000));

// create FreemarkerDynamicQlBuilder with the freemarker configuration
FreemarkerDynamicQlBuilder dynamicQlBuilder = new FreemarkerDynamicQlBuilderFactory(cfg)
		// etc...
		.getFreemarkerDynamicQlBuilder();
```

## Simple Dynamic QL Template example
Dynamic QL freemarker template files must be under the directory which is configured in the freemarker `Configuration` object with file extension `.ql.ftl`.

In the previous configuraiton, template home directory was configured as `/META-INF/dynamicqls` in CLASSPATH, let's create `/META-INF/dynamicqls/users/select.ql.ftl`.

```sql
SELECT *
FROM somewhere
<@ql.where>
    <#if user.name?has_content>
    name = ${param(user.name)}
    </#if>
    <#if user.birthyear gt 0>
    AND birthyear = ${param(user.birthyear)}
    </#if>
    <#if user.employeeType??>
    AND employeeType = ${param(user.employeeType, 'enumToName')}
    </#if>
    <#list userIds!>
    AND userId IN (<#items as userId>${param(userId)}<#sep>,</#sep></#items>)
    </#list>
</@ql.where>

ORDER BY userId
LIMIT 10
```
Now in Java code
```java
User user = new User();
user.setName(""); // empty on purpose
user.setBirthyear(2015);
user.setEmployeeType(EmployeeType.FULLTIME);

Map<String,Object> dataModel = new HashMap<String,Object>();
dataModel.put("user", user);
dataModel.put("userIds", new int[]{100, 200, 300});

DynamicQuery dynamicQuery = dynamicQlBuilder.buildQuery("users/select", dataModel);
// you can get query string and query binding parameters from DynamicQuery object.
```
After running this code, you will get `dynamicQuery` object which has SQL string and JDBC binding parameters list/array that will be bound to JDBC positional parameters(question mark, `?`).

```
dynamicQuery.getQueryString() 
==> String
"SELECT *
FROM somewhere
WHERE birthyear = ?
    AND employeeType = ?
    AND userId IN (?,?,?)
ORDER BY userId
LIMIT 10"

dynamicQuery.getParameters()
==> List<Object> : [2015, FULLTIME, 100, 200, 300] 

dynamicQuery.getQueryParameterArray()
==> Object[] : [2015, FULLTIME, 100, 200, 300] 
```

You can use thouse results with to execute query with `PreparedStatement` like the following
```java
PreparedStatement psmt = connection.prepareStatement(dynamicQuery.getQueryString());
dynamicQuery.bindParameters(psmt);

ResultSet rs = psmt.executeQuery();
// ...
```
Of course, you can use  SpringJdbcTemplate, JDBI, Hibernate, JPA and etc instead of plain JDBC `PreapredStatement` to execute the query.

## Parameter Binding
The key feature of this library is not building SQL string but building JDBC binding parameters.

### `${param(variable)}`
`${param(variable)}` is like `#{variable}` in MyBatis.

```freemareker
${param(variable)}
```

This statement just print a question mark(`?`) which is a prepared statement positional parameter.
```
?
```
At the same time, the `variable`'s value is added to a List.
After completing dynamic QL creation, `DynamicQuery.getParameters()` gives binding parameters as a `java.util.List<Object>` object also `DynamicQuery.getParameterArray()` gives the same data as an `Object[]` array.

Now you can bind the parameters List/Array to `PreparedStatement`.

`DynaimcQuery.bindParameters(PreparedStatement)` can bind parameters to `PreparedStatement` automatically.

### JPQL/HQL Positional Parameter
JPA's JPQL and Hibernate's HQL positional parameters form is `?indexnumber`.
HQL support `?` form but that is deperecated.

Set `FreemarkerDynamicQlBuilder#buildQuery()`'s last parameter (`withPositionalIndex`) to `true` the every `?` will be followed by index numbers.

```java
DynamicQuery dynamicQuery = 
    dynamicQlBuilder.buildQuery(queryTemplateName, dataModel, true);
```
When you have the following template,
```sql
${param(firatVariable)}, ${param(secondVariable)}, ${param(thirdVariable)}
```
then the result is
```sql
?1, ?2, ?3
```
### Output string directly
If you need to output the variable values directly, just use freemarker's default place holder form.
```sql
${variable}
```
But this is not good for SQL, because it can cause SQL Injection. Do it only when you know what you are doing.

Freemarker's default number format is like `123,456,789`. You may want to set freemarker configuration's number format as `0..######` through `cfg.setNumberFormat("0.######")` then the numbers will be printed like `123456789`.