

# CloudAPI

## Cloudplayer
**How to get a CloudPlayer**
```java
CloudPlayer cloudPlayer = CloudAPI.getInstance().getPlayerPool().getPlayer("USERNAME");
```
***
**How to change server from cloudplayer**
```java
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
```java
CloudAPI.getInstance().launchService("GROUP", 5);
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