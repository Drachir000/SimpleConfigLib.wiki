Here are additional methods available in the Configuration class. These methods provide essential functionalities for managing and inspecting configurations in your application.:

### `getKeys()`
This method returns a set of keys present in the Configuration object. It's useful when you need to iterate over all keys or perform operations based on the keys. Example:
```java
Configuration config = SimpleConfigLib.emptyConfiguration();
config.set("key1", "value1");
config.set("key2", "value2");

Set<String> keys = config.getKeys();
for (String key : keys) {
    System.out.println("Key: " + key);
}
```

### `hasKey(String key)`
Use this method to determine whether a specific key exists in the Configuration object. Example:
```java
Configuration config = SimpleConfigLib.emptyConfiguration();
config.set("key1", "value1");

boolean exists = config.hasKey("key1"); // true
boolean notExists = config.hasKey("key2"); // false
```

### `isEncodedObject(String key)`
This method checks if the value corresponding to the specified key is a Base64 encoded Serializable object. Example:
```java
enum TestEnum {
    
    VALUE_ONE,
    VALUE_TWO,
    VALUE_THREE;
    
}
	
record TestObject(int i, String s, TestEnum e, float f) implements Serializable {
}

[...]

Configuration config = SimpleConfigLib.emptyConfiguration();
TestObject value = new TestObject(123, "Hello World!", TestEnum.VALUE_THREE, 456.78f);

config.set("key1", "some value");
config.setEncoded("key2", value);

boolean isEncoded = config.isEncodedObject("key1"); // false
boolean isEncoded = config.isEncodedObject("key2"); // true
```

### `toString()` and `toString(boolean encodeUnknownObjects)`
These methods convert the Configuration object into a JSON string representation. The second method allows encoding unknown Serializable objects if specified. Example:
```java
enum TestEnum {
    
    VALUE_ONE,
    VALUE_TWO,
    VALUE_THREE;
    
}
	
record TestObject(int i, String s, TestEnum e, float f) implements Serializable {
}

[...]

Configuration config = SimpleConfigLib.emptyConfiguration();
TestObject value = new TestObject(123, "Hello World!", TestEnum.VALUE_THREE, 456.78f);

config.set("key1", "value1");
config.set("key2", value);

String json = config.toString(); // {"key1":"value1","key2":"TestObject[i=123, s=Hello World!, e=VALUE_THREE, f=456.78]"}

String encodedJson = config.toString(true); // (value of key2 is Base64 encoded) {"key1":"value1","key2":"rO0ABXNyADdkZS5kcmFjaGlyMDAwLnV0aWxzLmNvbmZpZy5Db25maWd1cmF0aW9uVGVzdCRUZXN0T2JqZWN0AAAAAAAAAAACAARGAAFmSQABaUwAAWV0ADdMZGUvZHJhY2hpcjAwMC91dGlscy9jb25maWcvQ29uZmlndXJhdGlvblRlc3QkVGVzdEVudW07TAABc3QAEkxqYXZhL2xhbmcvU3RyaW5nO3hwQ+Rj1wAAAHt+cgA1ZGUuZHJhY2hpcjAwMC51dGlscy5jb25maWcuQ29uZmlndXJhdGlvblRlc3QkVGVzdEVudW0AAAAAAAAAABIAAHhyAA5qYXZhLmxhbmcuRW51bQAAAAAAAAAAEgAAeHB0AAtWQUxVRV9USFJFRXQADEhlbGxvIFdvcmxkIQ=="}
```