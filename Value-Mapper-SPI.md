You can configure the FEEL engine by providing a custom value mapper. It is used to convert an input variable to a FEEL data type and to convert the evaluation result to a JVM data type.

## Implement the Value Mapper SPI

Create a class which implements `org.camunda.feel.spi.ValueMapper`. This class may extend the default implementation `DefaultValueMapper`. 

```scala
import org.camunda.feel.spi.ValueMapper
import org.camunda.feel.interpreter._

class CustomValueMapper extends DefaultValueMapper {

  override def toVal(x: Any): Val = x match {
    case c: Custom => ValString(c.getName)
    case _ => super.toVal(x)
  }

  override def unpackVal(value: Val): Any = value match {
    case ValNumber(number) => number.doubleValue // BigDecimal to Double
    case _ => super.unpackVal(value)
  }
	
}
```

## Register the Value Mapper Provider

If you use the FEEL engine in a native / embedded way then you can pass the custom value mapper while creating the instance.

Otherwise, the custom value mapper is loaded via Java ServiceLoader mechanism. So you have to create a new file  _org.camunda.feel.spi.ValueMapper_ in the folder _META-INF/services/_. This file must contain the custom value mapper as full qualified name.

```
org.camunda.feel.example.spi.CustomValueMapper
```
