# Maven
Add the following Entries to your `pom.xml` at the correct location:
```xml
<repository>
    <id>github</id>
    <name>SimpleConfigLib</name>
    <url>https://maven.pkg.github.com/Drachir000/SimpleConfigLib</url>
</repository>
```
```xml
<dependency>
    <groupId>de.drachir000.utils</groupId>
    <artifactId>simple-config-lib</artifactId>
    <version>VERSION</version>
</dependency>
```
Replace VERSION with the [latest release version](https://github.com/Drachir000/SimpleConfigLib/packages/2053531).
Now we have to relocate the Library, to ensure flawless operation. Add this to your pom.xml in the plugins section, or just modify your configuration of the maven-shade-plugin if you already have it.
```xml
<plugins>
   <plugin>
     <groupId>org.apache.maven.plugins</groupId>
     <artifactId>maven-shade-plugin</artifactId>
     <version>3.4.1</version>
     <executions>
       <execution>
         <id>shade</id>
         <phase>package</phase>
         <goals>
           <goal>shade</goal>
         </goals>
       </execution>
     </executions>
     <configuration>
       <relocations>
         <relocation>
           <pattern>de.drachir000.utils.config</pattern>
           <shadedPattern>YOUR PACKAGE WHERE THE API SHOULD END UP</shadedPattern>
         </relocation>
       </relocations>
     </configuration>
   </plugin>
</plugins>
```
**Dont forget to replace "YOUR PACKAGE WHERE THE API SHOULD END UP"!**

## Common Problems
* To access GitHub Maven Packages, authentication is required. ([More Infos](https://docs.github.com/de/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry))
You must add your credentials providers to the Maven `settings.xml` file, typically found in the `.m2` directory (usually hidden) within the os user directory (if the `settings.xml` doesn't exist just simply create it):
```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 http://maven.apache.org/xsd/settings-1.2.0.xsd">
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>YOUR_ACCESS_TOKEN</password>
    </server>
  </servers>
</settings>
```
* Additionally, please note that the ACCESS_TOKEN is **not** your password; it is, in fact, a token that you must generate initially. ([More Info](https://docs.github.com/de/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens))
* It's crucial to ensure that the `<id>` tag used for the repository in your `pom.xml` matches the `<id>` tag used for the server in the `settings.xml`. While maintaining this consistency, you have flexibility in choosing the identifier (for example, instead of "github").