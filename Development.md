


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