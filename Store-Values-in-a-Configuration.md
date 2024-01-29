### Setting Values using the `set()` Method
You can utilize the `set(String key, Object value)` method to assign any object to any string key. If the key already had a value set, it will be returned; otherwise, null (or 0) will be returned. For example:
```java
Configuration config = SimpleConfigLib.emptyConfiguration(); // Create a Configuration instance

String s = new String("Hello World!"); // Create an object to store

config.set("key", s); // Store the object with the key "key". Null will be returned because the key had no value assigned previously

System.out.println(config.set("key", "another text")); // Replaces the text and prints "Hello World!" to the console
```
Using this method, you are able to save **any** data type. However, unsupported data types will not be stored persistently by default.

### Setting Values using Specific Setters
The Configuration class also provides several pre-designed setters for specific data types:
```java
config.setString(String key, String value); // for Strings
config.setInt(String key, int value); // for Integers
config.setLong(String key, long value); // for Longs
config.setDouble(String key, double value); // for Doubles
config.setFloat(String key, float value); // for Floats
config.setBoolean(String key, boolean value); // for Booleans
config.setConfiguration(String key, Configuration value); // for Configuration instances
config.setJSONArray(String key, JSONArray value); // for JSONArray instances
config.setEnum(String key, <E extends Enum<E>> E value); // for any kind of Enum
```
These setters can be used to set a specific type of value. _(Recommended when the data type is known)_