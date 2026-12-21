# tp-demo-parent

Parent POM for [tp-demo](https://github.com/jaimegag/tp-demo), the middle level of a three-level hierarchy:

```
tp-demo (3lvl-parent branch)
  -> com.example:tp-demo-parent:1.0.0        (this repo, parent branch)
    -> com.example:tp-demo-grandparent:1.0.0 (tp-demo-grandparent repo)
      -> org.springframework.boot:spring-boot-starter-parent:2.7.11
```

- Coordinates: `com.example:tp-demo-parent:1.0.0`
- Extends [`tp-demo-grandparent`](https://github.com/jaimegag/tp-demo-grandparent), which sets `java.version` and `spring-boot.version` and adds `spring-boot-starter-validation`
- Child projects inherit `spring-boot-starter-actuator`

## Install

Install the grandparent first, then this POM:

```bash
mvn -f ../tp-demo-grandparent/pom.xml install
mvn install
```

Child projects reference it by coordinates with an empty `relativePath`:

```xml
<parent>
    <groupId>com.example</groupId>
    <artifactId>tp-demo-parent</artifactId>
    <version>1.0.0</version>
    <relativePath/>
</parent>
```
