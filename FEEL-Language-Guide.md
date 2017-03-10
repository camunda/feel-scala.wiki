
## Data Types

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

## Unary Tests

Used for an input entry of a decision table. The value of the input expression is used as the first argument. The result must be a neither true or false.

### Compare Operators

| operator | supported types | example |
|----------|-----------------|---------|
| equal to | _all_ | 2, "foo" |
| less than | number, date, time, date-time, year-month-duration, day-time-duration  | < 4, < 2017-01-01 |
| less than or equal | number, date, time, date-time, year-month-duration, day-time-duration | <= 4, <= P2Y |
| greater than | number, date, time, date-time, year-month-duration, day-time-duration | > 2, > 10:00 |
| greater than or equal | number, date, time, date-time, year-month-duration, day-time-duration | >= 2, >= PT3H |
| interval | number, date, time, date-time, year-month-duration, day-time-duration | (2..7), [3..5] |

### Disjunction

At least of the tests must be true.

```
2,4,6                // must be 2, 4 or 6

"foo","bar"          // must be 'foo' or 'bar'

< 2,> 10             // must be less than 2 or greater than 10
```

### Negation

The test must be false.

```
not(2,4)             // must not be 2 or 4

not("foo")           // must not be 'foo'
```

