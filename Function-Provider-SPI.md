You can extend the FEEL engine by providing custom functions. These functions can be used for expressions and unary tests.

## Implement the Function Provider SPI

Create a class which implements `org.camunda.feel.spi.CustomFunctionProvider`. This class can provide functions for a given name. 

The function must be of type `ValFunction` and contains the argument list as first argument and the business logic as second argument. The business logic must be a closure which takes the argument values as input.

```scala
import org.camunda.feel.interpreter._
import org.camunda.feel.spi.FunctionProvider

class MyFunctionProvider extends CustomFunctionProvider {
  
    val functions: Map[String, List[ValFunction]] = Map(
        "foo" -> List(
           ValFunction(
             params = List("x"), 
             invoke = { case List(ValNumber(x)) => ValNumber(x + 1) } )
        )
    )
      
    def getFunction(functionName: String): List[ValFunction] = 
             functions.getOrElse(functionName, List.empty)
  
}
```

You can also provide functions of unary tests which takes the input value as first argument implicitly.

```scala
val functions: Map[String, List[ValFunction]] = Map(
    "isBlack" -> List(
        ValFunction(
            params = List(), 
            invoke = { case List(ValString(s)) => if(s == "black") ValBoolean(true) else ValBoolean(false) }, 
            requireInputVariable = true)
     )
)
```

If you use Java then you might implement `org.camunda.feel.spi.JavaFunctionProvider` instead.

## Register the Custom Function Provider

If you use the FEEL engine in a native / embedded way then you can pass the custom function provider while creating the instance.

Otherwise, the custom function provider is loaded via Java ServiceLoader mechanism. So you have to create a new file  _org.camunda.feel.spi.CustomFunctionProvider_ in the folder _META-INF/services/_. This file must contain all custom function providers by full qualified name.

```
org.camunda.feel.example.spi.MyFunctionProvider
org.camunda.feel.example.spi.AnotherCustomFunctionProvider
```
