# Maven import
## Repository
```xml
<repository>
  <id>metacloudservice-releases</id>
  <url>https://repo.metacloudservice.eu/releases</url>
</repository>
```

## Dependencies

**LATEST VERSION:**  1.0.2
***

**This dependency must be taken if you want to develop a module**
```xml
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-driver</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```
***
**This dependency must be taken if you want to develop a module or a plugin**
```xml
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-api</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```
***
**This dependency must be taken if you want to develop a plugin and use our permission system**
```xml
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-permission</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```
***
**This dependency must be taken if you want to develop a plugin and use Command system**
```xml
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-plugin</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```


# Gradle import
## Repository
```gradle
maven {
    name "metacloudserviceReleases"
    url "https://repo.metacloudservice.eu/releases"
}
```

## Dependencies

**LATEST VERSION:**  1.0.2
***

**This dependency must be taken if you want to develop a module**
```gradle
implementation "eu.metacloudservice:metacloud-driver:VERSION eg. 1.0.2"
```
***
**This dependency must be taken if you want to develop a module or a plugin**
```gradle
implementation "eu.metacloudservice:metacloud-api:VERSION eg. 1.0.2"
```
***
**This dependency must be taken if you want to develop a plugin and use our permission system**
```gradle
implementation "eu.metacloudservice:metacloud-permission:VERSION eg. 1.0.2"
```
***
**This dependency must be taken if you want to develop a plugin and use Command system**
```gradle
implementation "eu.metacloudservice:metacloud-plugin:VERSION eg. 1.0.2"
```
