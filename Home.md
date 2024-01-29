# SimpleConfigLib
A Simple Library for the handling of JSON Configurations. 

## Table of Contents
<details><summary>1. Add the Library to your Project</summary>
<p>

* [Maven](https://github.com/Drachir000/SimpleConfigLib/wiki/1.-Add-the-Library-to-your-Project#maven)
  * [Common Problems](https://github.com/Drachir000/SimpleConfigLib/wiki/1.-Add-the-Library-to-your-Project#common-problems)

</p>
</details> 
<details><summary>2. Creating a Configuration</summary>
<p>

* [Creating a Configuration Starting from Version 1.1](https://github.com/Drachir000/SimpleConfigLib/wiki/2.-Creating-a-Configuration#creating-a-configuration-starting-from-version-11)

</p>
</details>
<details><summary>3. Store Values in a Configuration</summary>
<p>

* [Setting Values using the set() Method](https://github.com/Drachir000/SimpleConfigLib/wiki/3.-Store-Values-in-a-Configuration#setting-values-using-the-set-method)
* [Setting Values using Specific Setters](https://github.com/Drachir000/SimpleConfigLib/wiki/3.-Store-Values-in-a-Configuration#setting-values-using-specific-setters)

</p>
</details> 
<details><summary>4. Working wit Unsupported Data Types and Custom Objects</summary>
<p>

* [setEncoded(String key, Serializable value)](https://github.com/Drachir000/SimpleConfigLib/wiki/4.-Working-wit-Unsupported-Data-Types-and-Custom-Objects#setencodedstring-key-serializable-value)
* [getEncoded(String key)](https://github.com/Drachir000/SimpleConfigLib/wiki/4.-Working-wit-Unsupported-Data-Types-and-Custom-Objects#getencodedstring-key)
* [getEncodedOrDefault(String key, Object defaultValue)](https://github.com/Drachir000/SimpleConfigLib/wiki/4.-Working-wit-Unsupported-Data-Types-and-Custom-Objects#getencodedordefaultstring-key-object-defaultvalue)
* [isEncoded(String key)](https://github.com/Drachir000/SimpleConfigLib/wiki/4.-Working-wit-Unsupported-Data-Types-and-Custom-Objects#isencodedstring-key)
* [toString(boolean encodeUnknownObjects)](https://github.com/Drachir000/SimpleConfigLib/wiki/4.-Working-wit-Unsupported-Data-Types-and-Custom-Objects#tostringboolean-encodeunknownobjects)

</p>
</details>
<details><summary>5. Retrieving Values</summary>
<p>

* [Using Generic Getter Method](https://github.com/Drachir000/SimpleConfigLib/wiki/5.-Retrieving-Values#using-generic-getter-method)
* [Using Specific Getter Methods](https://github.com/Drachir000/SimpleConfigLib/wiki/5.-Retrieving-Values#using-specific-getter-methods)
* [Retrieving Values with Default Values](https://github.com/Drachir000/SimpleConfigLib/wiki/5.-Retrieving-Values#retrieving-values-with-default-values)
  * [Using Generic Getter Method with Default Value](https://github.com/Drachir000/SimpleConfigLib/wiki/5.-Retrieving-Values#using-generic-getter-method-with-default-value)
  * [Using Specific Getter Methods with Default Values](https://github.com/Drachir000/SimpleConfigLib/wiki/5.-Retrieving-Values#using-specific-getter-methods-with-default-values)

</p>
</details>
<details><summary>6. Other Configuration Class Methods</summary>
<p>

* [getKeys()](https://github.com/Drachir000/SimpleConfigLib/wiki/6.-Other-Configuration-Class-Methods#getkeys)
* [hasKey(String key)](https://github.com/Drachir000/SimpleConfigLib/wiki/6.-Other-Configuration-Class-Methods#haskeystring-key)
* [isEncodedObject(String key)](https://github.com/Drachir000/SimpleConfigLib/wiki/6.-Other-Configuration-Class-Methods#isencodedobjectstring-key)
* [toString() and toString(boolean encodeUnknownObjects)](https://github.com/Drachir000/SimpleConfigLib/wiki/6.-Other-Configuration-Class-Methods#tostring-and-tostringboolean-encodeunknownobjects)

</p>
</details>
<details><summary>7. Working with Files</summary>
<p>

* [Saving a Configuration to a File](https://github.com/Drachir000/SimpleConfigLib/wiki/7.-Working-with-Files#saving-a-configuration-to-a-file)
* [Loading a Configuration from a File](https://github.com/Drachir000/SimpleConfigLib/wiki/7.-Working-with-Files#loading-a-configuration-from-a-file)

</p>
</details> 