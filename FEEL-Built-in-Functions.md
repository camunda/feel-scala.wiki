## Conversion Functions 

| function | parameter | description | example |
|----------|-----------|-------------|---------|
| date(from) | string | convert to date | date("2012-12-25") = 2012-12-25|
| date(from) | date-time | convert to date | date(date and time("2012-12-25T11:00:00")) = 2012-12-25 |
| date(year, month, day) | numbers | convert to date | date(2012, 12, 25) = date("2012-12-25") |
| date_and_time(date, time) | (date/date-time, time) | creates a date time from given date and time | date_and_time(date("2012-12-24"),time("T23:59:00")) = 2012-12-24T23:59:00 |
| date_and_time(from) | string | convert from to date-time | date_and_time("2012-12-24T23:59:00") = 2012-12-24T23:59:00 |
| time(from) | string | convert to time | time("23:59:00") = 23:59:00 |
| time(from) | date-time | convert to time (ignoring date components) | time(date and time("2012-12-25T11:00:00")) = 11:00:00 |
| time(hour, minute, second) | numbers | convert to time | time(23, 59, 0) = 23:59:00 |
| time(hour, minute, second, offset) | (number, number, number, day-time-duration) | convert to time | time(14, 30, 0, duration("PT1H")) = 15:30:00 |
| number(from) | string | convert to number | number("1500.5") = 1500.5|
| string(from) | _any_ | convert to string | string(1.1) = "1.1" |
| duration(from) | string | convert to day-time-/ year-month-duration | duration("P2Y4M") = P2Y4M |
| years_and_months_duration(from, to) | dates | year-month-duration between _from_ and _to_ | years_and_months_duration(date("2011-12-22"), date("2013-08-24")) = P1Y8M |

## Boolean Functions 

## String Functions 

## List Functions 

## Numeric Functions 