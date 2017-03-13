The FEEL engine allows to use a Java / Scala pojo as variable. It handles the Java object as context, so that you can access the fields (via path expression) and invoke the methods (via function invocation).

Example: an instance of the class is stored in variable _a_

```scala
class A(val bar: String) 
{ 
    def foo() = "foo" 
}

val a = new A("bar")
```

```
// converted context from object
{
    "bar" : "bar",
    "foo" : function() "foo"    
}

// access field
a.bar                                 // "bar"

// invoke function
a.foo()                               // "foo"
```