Once values are stored in the Configuration object, you can retrieve them using various getter methods corresponding to the data type. Here's how you can retrieve values:
## Using Generic Getter Method
You can use the `get(String key)` method to retrieve a value stored under a specific key. This method returns an Object, so you'll need to cast it to the appropriate data type. For example:
```java
Configuration config = SimpleConfigLib.emptyConfiguration(); // Create a Configuration instance

String s = new String("Hello World!"); // Create an object to store

config.set("key", s); // Store the object with the key "key"

try {
    Object value = config.get("key"); // Retrieve the value stored under the key "key"
    String retrievedString = (String) value; // Cast the value to the appropriate data type
    System.out.println(retrievedString); // Prints "Hello World!" to the console
} catch (JSONException e) {
    e.printStackTrace(); // Handle the JSONException, thrown when the key is not set
}
```

## Using Specific Getter Methods
Alternatively, you can use specific getter methods if you know the data type of the value you're retrieving. Here are some examples:
```java
try {
    String stringValue = config.getString("key"); // Retrieve a String value
    int intValue = config.getInt("key"); // Retrieve an Integer value
    long longValue = config.getLong("key"); // Retrieve a Long value
    double doubleValue = config.getDouble("key"); // Retrieve a Double value
    float floatValue = config.getFloat("key"); // Retrieve a Float value
    boolean booleanValue = config.getBoolean("key"); // Retrieve a Boolean value
    Configuration configurationValue = config.getConfiguration("key"); // Retrieve a Configuration instance
    JSONArray jsonArrayValue = config.getJSONArray("key"); // Retrieve a JSONArray instance
    EnumType enumValue = config.getEnum(<E extends Enum<E>> Class<E> clazz, "key"); // Retrieve an Enum value (clazz Example: Difficulty.class)
} catch (JSONException e) {
    e.printStackTrace(); // Handle the JSONException
}
```
These methods return the value stored under the specified key directly cast to the appropriate data type, eliminating the need for explicit casting.
These methods throw a JSONException if the key is not set or if the value at the key cannot be converted to the specific data type, providing robust error handling.

## Retrieving Values with Default Values
In addition to the standard getter methods, the Configuration object provides `getOrDefault()` methods to retrieve values with default fallback values. These methods return the value stored under the specified key, or a fallback value if the key is not set or if the value cannot be converted to the specified data type (the data type of the provided fallback value, use casting to controll the wanted data type).

### Using Generic Getter Method with Default Value
You can use the `getOrDefault(String key, Object fallback)` method to retrieve a value stored under a specific key. If the key is not set, the method returns the provided fallback value. For example:
```java
Configuration config = SimpleConfigLib.emptyConfiguration(); // Create a Configuration instance

String fallbackValue = "Default Value"; // Define a fallback value

Object value = config.getOrDefault("key", (Object) fallbackValue); // Retrieve the value stored under the key "key", or use the fallback value
String retrievedString = (String) value; // Cast the value to the appropriate data type
System.out.println(retrievedString); // Prints the retrieved value or the fallback value to the console
```

### Using Specific Getter Methods with Default Values
Similarly, specific getter methods with default values are available for each data type. These methods return the value stored under the specified key directly cast to the appropriate data type, or a fallback value if the key is not set or if the value cannot be converted to the specified data type. Here are some examples:
```java
String stringValue = config.getOrDefault("key", (String) null); // Retrieve a String value with a default fallback value of null
int intValue = config.getOrDefault("key", 0); // Retrieve an Integer value with a default fallback value of 0
long longValue = config.getOrDefault("key", 0L); // Retrieve a Long value with a default fallback value of 0L
double doubleValue = config.getOrDefault("key", 0.0); // Retrieve a Double value with a default fallback value of 0.0
float floatValue = config.getOrDefault("key", 0.0f); // Retrieve a Float value with a default fallback value of 0.0f
boolean booleanValue = config.getOrDefault("key", false); // Retrieve a Boolean value with a default fallback value of false
Configuration configurationValue = config.getOrDefault("key", SimpleConfigLib.emptyConfiguration()); // Retrieve a Configuration instance with a default fallback value of an empty Configuration instance
JSONArray jsonArrayValue = config.getOrDefault("key", new JSONArray()); // Retrieve a JSONArray instance with a default fallback value of a new JSONArray instance
// This one is a little bit different:
SomeEnum enumValue = config.getOrDefault(SomeEnum.class, "key", SomeEnum.OPTION_ONE); // Retrieve a SomeEnum value with a default fallback value of SomeEnum.OPTION_ONE. Note that the fallback value has to be of the same Enum as the specified class
```
By using casting in the fallback value, you can specify which specific getter method to use, providing finer control over the retrieval process.

It's generally recommended to use a `getOrDefault()` method over a `get[...]()` one because it avoids exceptions and allows for smoother handling of default values. Even if the default value isn't suitable, you can specify null casted to the desired data type and then insert a not-null check after retrieving the value.
