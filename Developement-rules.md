# General
* Indentation: **tabs, not spaces**. It is recommended to configure your IDE/Editor so that one tab looks like 4 spaces.
* Line endings: Unix line feeds (LF).
* Encoding: UTF-8.
* Java version: 8.
* Write code in english. Avoids non-ascii characters and put a dot at the end of your sentences.
* Respect Java naming conventions, especially:
    * lowerCamelCase for variables and functions: `Object myVariable` `void myFunction()`
    * UpperCamelCase for class names: `class MyClass`
    * UPPER_CASE for constants: `static final String CONSTANT_STRING`
* **Enjoy coding!** You'll be much better if you enjoy what you're doing :smiley:. 

# Documentation
* Write documentation in english, third-person singular. Example: `"Creates a new vector".`
* Don't over-document. In particular, avoid to repeat yourself. Example: don't add a main description plus a `@return` tag to a simple getter. Just use a `@return` tag and **don't do this**:
```java
/**
* Gets the entity's velocity.
* @return the entity's velocity.
*/
int getVelocity()
```

# Formatting
* Maximum line length: 110.
* Opening brackets: on the same line. Example:
```java
public void function() {
//code
}
```
* One space after each comma.
* One space before and after each operator.
* Keep getters and setters together, the getter before the setter. Example:
```java
int getVelocity();
void setVelocity(int velocity);

int getHP();
void setHP(int hp);
```
* Organize imports.

# Be smart
* Don't repeat yourself.
* Write clear code. In particular, **use clear names and separate different steps** instead of writing monsters like this:
```java
return new BufferedReader(new InputStreamReader(myFactory.createIS(myConfig.getString("path/to/myfile", "path/to/default"), param0))).readLine().split("a")[0];
```
* **Don't blindly follow the minecraft protocol** (nor any mojang's choice). Think and be logical.  
Example: the protocol allows to set the passenger of any entity, even if it isn't a vehicle. Does that make any sense? Not really. So don't add a passenger feature to the Entity base interface. And don't worry about a missing feature: _it will always be possible with the packets._
* **Don't blindly copy bukkit, spongepowered, forge nor any other API for minecraft**. Because:
    1. Plagiarism is bad.
    2. The photon's architecture is unique and the others APIs don't perfectly fit with it.
    3. The photon's implementation only supports a few features, so adding big parts of other APIs in the photon API will make the implementation's programming harder.
* Use the available tools instead of recreating something that already exists in the project.
* Don't try to optimize everything at the beginning. Write clear code, test it and then optimize it.
* But **don't forget optimization** either! There are simple things that can make your code much more efficient, like: avoid thread-safe things when you don't need thread safety (e.g. using StringBuilder instead of StringBuffer), avoid superfluous computations, avoid copying data.

# API Design
* The API is designed for plugins developers. It should (mostly) be simple to understand and to use.
* Don't create useless interfaces. For example, there's no need for one interface per entity in the game because some of them have nothing special. In that case, a higher-level interface (which applies to multiple entities) is enough.
* Angles are in **radians** in order to facilitate calculus. Any conversion that is needed by the protocol is done in the packets' classes.
