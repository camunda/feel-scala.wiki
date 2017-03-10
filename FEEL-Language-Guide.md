
# Data Types

| FEEL type | mapped Java type| examples |
|-----------|-------------------|---------|
| number | java.math.BigDecimal | 1, 2.3, .4 |
| string | java.lang.String | "foo" |
| boolean | java.lang.Boolean | true, false |
| date | java.time.LocalDate | 2017-03-10 _(yyyy-MM-dd)_ |
| time | java.time.LocalTime | 11:45:30, 13:30 _(HH:mm:ss)_ |
| date-time | java.time.LocalDateTime | 2017-03-10T11:45:30 _(yyyy-MM-dd'T'HH:mm:ss)_ |
| day-time-duration | java.time.Duration | P4D, PT2H, PT30M, P2DT12H30M12S |
| year-month-duration | java.time.Period | P2Y, P6M, P1Y6M |
| list | java.util.List | [ ], [1,2,3], ["a","b"] |
| context | java.util.Map | { }, { "a" : 2 }, { "b" : "foo", "c" : { "d" : 42 }}  |
| null | null | null |
