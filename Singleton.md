The Singleton pattern is very well explained at [Robert Nystrom's Game Programming Patterns](http://gameprogrammingpatterns.com/singleton.html).

This implementation follows the [Haxe Code Cookbook](http://code.haxe.org/category/design-patterns/singleton.html) example using [Haxe properties](http://haxe.org/manual/class-field-property.html) instead of variables. Main difference between variables and properties is that properties allow for more access control than the private/public predicates alone can provide.

In this example the variable called instance is only readable through the function that has the same name as the variable but with 'get_' prepended to the name: get_instance(). This is enforced by the use of the (get, null) directly after the variable name. 'get' means the variable can be read from outside the class through the function get_instance() and 'null' means the variable cannot be set/written from outside the class. In essence it is a public variable with read only access. When the variable is read, some logic is executed first.

```haxe
// in the singleton class:
public static var instance(get, null):SingletonDemo;

static function get_instance():SingletonDemo
{
	if( instance == null )
		instance = new SingletonDemo();

	return instance;
}

// how to get access to the instance variable from outside the class:
SingletonDemo.instance
```