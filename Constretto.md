Constretto is as configuration management framework for Java applications.
It allows you to “tag” configuration values, so that Constretto could choose the correct value at runtime.

It also works as a bridge between different configuration formats, and currently Java property files, Ini files, Java Beans, JSON and LDAP are supported.

## How to use
### Add the dependency
As Constretto is distributed through the Sonatype OSS Nexus repository it should be easily available.
```xml
<dependency>
    <groupId>org.constretto</groupId>
    <artifactId>constretto-api</artifactId>
    <version>2.1.1</version>
</dependency>
<dependency>
    <groupId>org.constretto</groupId>
    <artifactId>constretto-core</artifactId>
    <version>2.1.1</version>
</dependency>
```

If you would like to use the Spring support add:

```xml
<dependency>
    <groupId>org.constretto</groupId>
    <artifactId>constretto-spring</artifactId>
    <version>2.1.1</version>
</dependency>
```

### Configure the Constretto context
Two main mechanisms exist for configuring Constretto:
- [The fluent Java API](Configure-Using-The-Java-API)
- [Spring Framwork](Configure-Using-The-Spring-Framework)

### Add Constretto annotations to your POJOs

Short version history:
 - [version 2.1](Constretto-2.1) was released in 2013 dropping support for Spring 2.5.X for the Constretto-Spring module (3.2.X is now required) and adding support for using LDAP for storing configuration.
 - [version-2.0](Constretto-2.0) was released in 2012 dropping the dependency on Spring-Core and adding support for JSON configuration stores (as well as some breaking API changes)
 - version 1.0 was released in 2010 and contained support for Java 1.5+ and Spring 2.5 with support for Java property, Java Beans and INI files