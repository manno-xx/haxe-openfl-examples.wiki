The Singleton pattern is very well explained at [Robert Nystrom's Game Programming Patterns](http://gameprogrammingpatterns.com/singleton.html).

This implementation follows the [Haxe Code Cookbook](http://code.haxe.org/category/design-patterns/singleton.html) example using [Haxe properties](http://haxe.org/manual/class-field-property.html) instead of variables. Main difference between variables and properties is that properties allow for more access control than the private/public predicates alone can provide.

In this example the variable called instance is read-only. This is enforced by the use of the (default, null) directly after the variable name. 'default' means the variable can be read from outside the class and 'null' means the variable cannot be set/written from outside the class. In essence it is a public variable with read only access.

```haxe
// in the singleton class:
public static var instance(default, null):SingletonDemo = new SingletonDemo();

// how to get access to the instance variable from outside the class:
SingletonDemo.instance
```