# Maven import
## Repository
```maven
<repository>
  <id>metacloudservice-releases</id>
  <name> ► MetaCloud - Repository</name>
  <url>https://repo.metacloudservice.eu/releases</url>
</repository>
```

## Dependencies

**LATEST VERSION:**  1.0.2
***

**This dependency must be taken if you want to develop a module**
```maven
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-driver</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```
***
**This dependency must be taken if you want to develop a module or a plugin**
```maven
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-api</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```
***
**This dependency must be taken if you want to develop a plugin and use our permission system**
```maven
<dependency>
  <groupId>eu.metacloudservice</groupId>
  <artifactId>metacloud-permission</artifactId>
  <version>(VERSION eg. 1.0.2)</version>
</dependency>
```
***
**This dependency must be taken if you want to develop a plugin and use Command system**
```maven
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
```maven
implementation "eu.metacloudservice:metacloud-driver:VERSION eg. 1.0.2"
```
***
**This dependency must be taken if you want to develop a module or a plugin**
```maven
implementation "eu.metacloudservice:metacloud-api:VERSION eg. 1.0.2"
```
***
**This dependency must be taken if you want to develop a plugin and use our permission system**
```maven
implementation "eu.metacloudservice:metacloud-permission:VERSION eg. 1.0.2"
```
***
**This dependency must be taken if you want to develop a plugin and use Command system**
```maven
implementation "eu.metacloudservice:metacloud-plugin:VERSION eg. 1.0.2"
```


# CloudAPI

## Cloudplayer
**How to get a CloudPlayer**
```bash
CloudPlayer cloudPlayer = CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME");
```
***
**How to change server from cloudplayer**
```bash
CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME").connect(CloudAPI.getInstance().getServicePool().getService("SERVICE"));
CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME").connectRanked("GROUP");
CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME").connectRandom("GROUP");
```
***
**Send an message to a cloudplayer**
```java
CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME").sendMessage("EXAMPLE");
```
***
**Change the gamemode of an cloudplayer**
```java
CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME").changeGameMode(GameMode.CREATIVE);
```

## Cloudservice
**How to get a CloudService**
```java
CloudService cloudService = CloudAPI.getInstance().getServicePool().getService("SERVICE");
```
***
**How to change the Service State**
```java
CloudAPI.getInstance().getServicePool().getService("SERVICE").setState(ServiceState.IN_GAME);
```
***
**How to stop a Service**
```java
CloudAPI.getInstance().getServicePool().getService("SERVICE").shutdown();
```
***
**How to start a Service**
```bajavash
CloudAPI.getInstance().launchService("GROUP", AMOUNT);
```

## Events

**How looks an Listener class**
```java
public class ExampleEventListener implements ICloudListener {

    @Subscribe(priority = Priority.HIGHEST)
    public void handle(CloudServiceLaunchEvent event){
        
    }
    
}
```
***
**Register an Listener**
```java
     CloudAPI.getInstance().getEventDriver().registerListener(new ExampleEventListener());
```



# Module
## Setup

```java
public class ExampleModule implements IModule {
    @Override
    public void load() {
        
    }

    @Override
    public void unload() {

    }

    @Override
    public void reload() {

    }
}
```

## Use Driver
**Add somthing to the RestAPI**
```Java
Driver.getInstance().getWebServer().addRoute(new RouteEntry(PATHE, JSON_STRING));
```
***
**Update somthing fromthe RestAPI**
```Java
Driver.getInstance().getWebServer().updateRoute(PATHE, JSON_STRING);
```
***
**Create an Config**
```java
new ConfigDriver(LOCATION).save(IConfigAdapter);
```
***
**Read an Config**
```java
IConfigAdapter config = (IConfigAdapter) new ConfigDriver(LOCATION).read(IConfigAdapter.class);
```