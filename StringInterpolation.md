The string interpolation example is an example on how to combine a 'template string' and variables. [String interpolation](http://haxe.org/manual/lf-string-interpolation.html) is an alternative to the sometimes cumbersome string concatenation.

With string interpolation:  
```haxe
var name:String = "Arthur";
var score:Int = 42;
var output:String = 'Well done $name! You scored $score points';
trace( output ); // traces: Well done Arthur! You scored 42 points
```
Or to construct an SQL query (for SQLite perhaps?)
```haxe
var name:String = "Arthur";
var score:Int = 42;
var sqlQuery:String = 'INSERT INTO scores( name, score ) VALUES ( \'$name\', $score)';
trace( sqlQuery ); // traces: INSERT INTO scores( name, score ) VALUES ( 'Arthur', 42)
```


Without string interpolation:  
```haxe
var name:String = "Arthur";
var score:Int = 42;
var output:String = 'Well done " + name + "! You scored " + score + " points';
trace( output ); // traces: Well done Arthur! You scored 42 points
```