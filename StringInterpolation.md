The string interpolation example is an example on how to combine a 'template string' and variables. [String interpolation](http://haxe.org/manual/lf-string-interpolation.html) is an alternative to the sometimes cumbersome string concatenation.

With string interpolation:  
```haxe
`var name:String = "Arthur";`   
`var score:Int = 42;`   
`var output:String = 'Well done $name! You scored $score points';`   
`trace( output ); // traces: Well done Arthur! You scored 42 points`  
```

Without string interpolation:  
```haxe
`var name:String = "Arthur";`   
`var score:Int = 42;`   
`var output:String = 'Well done " + name + "! You scored " + score + " points';`   
`trace( output ); // traces: Well done Arthur! You scored 42 points`  
```