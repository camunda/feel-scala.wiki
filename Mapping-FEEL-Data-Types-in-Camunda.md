Currently, not all FEEL data types are supported by the Camunda (DMN) engine. That means that you can't set the type of an expression (e.g. the type of an input expression of a decision table).

In order to fill the gap, the FEEL engine plugin provides [DMN Data Type Transformers](https://docs.camunda.org/manual/latest/user-guide/dmn-engine/embed/#customizing-and-extending-the-dmn-engine) for the following types.

| FEEL type | mapped Java type| type-ref |
|-----------|-------------------|---------|
| date | java.time.LocalDate | feel-date |
| time | java.time.LocalTime | feel-local-time |
| time (with offset) | java.time.OffsetTime | feel-time |
| date-time | java.time.LocalDateTime | feel-local-date-time |
| date-time (with offset) | java.time.OffsetDateTime | feel-date-time |

**Usage:**
If you have an input expression `date("2017-03-10")` in the decision table then you can set the type to `feel-date`. 
