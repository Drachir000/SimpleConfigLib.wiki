### Creating a Configuration Starting from Version 1.1
To construct a configuration starting from version `1.1`, you can leverage one of the static building methods available in the `de.drachir000.utils.config.SimpleConfigLib` class. Three of these methods are available:
There are three of theese available:
```java
// 1. Create an empty Configuration object
Configuration config = SimpleConfigLib.emptyConfiguration();

// 2. Create a Configuration object using a JSON-String as source
String source = "{\"key\":\"value\"}" // this is an example source string
Configuration config = SimpleConfigLib.buildConfiguration(source);

// 3. Create a Configuration object using a JSONObject as source
JSONObject source = new JSONObject(); // create a new empty JSONObject
Configuration config = SimpleConfigLib.buildConfiguration(source);
```
<details><summary>Creating a Configuration in Version 1.0 (Outdated)</summary>
<p>

In version `1.0`, a Configuration instance was created using the Configuration class's constructor:
```java
// 1. Create an empty Configuration object
Configuration config = new Configuration(new JSONObject());

// 2. Create a Configuration object using a JSON-String as source
String source = "{\"key\":\"value\"}" // this is an example source string
Configuration config = new Configuration(new JSONObject(source));

// 3. Create a Configuration object using a JSONObject as source
JSONObject source = new JSONObject(); // a new empty JSONObject
Configuration config = new Configuration(source);
```

</p>
</details> 