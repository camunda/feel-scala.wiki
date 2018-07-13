If you use the FEEL engine as plugin for the Camunda BPM engine (or as factory for the Camunda DMN engine) then [Camunda Spin](https://docs.camunda.org/manual/7.8/user-guide/data-formats/) is natively supported.

# Spin JSON

A JSON variable is transform in an identically FEEL context.

From

```json
{ "name": "Kermit", 
  "address": {
      "city": "Berlin", 
      "zip-code": 10961
  }
}
```
To

```
{ name : "Kermit",
  address : {
      city : "Berlin",
      zipCode : 10961
  }
}
```

# Spin XML

A XML variable is transform in a FEEL context with the following rules:

* every XML element is a context entry
* every XML attritute is a context entry with prefix `@` under the element's entry
* multiple XML elements with the same are grouped in the context as list 
* the inner content of an XML element is set as context entry `$content`   
* if the element or the attribute has a namespace then the context entry has the prefix `<NAMESPACE>$`

From

```xml
<customer name="Kermit">
  <address city="Berlin" zipCode="10961" />
</customer>
```
To

```
{ customer : {
    @name : "Kermit",
    address : {
      @city : "Berlin",
      @zipCode : "10961"
    }
  }
}
```