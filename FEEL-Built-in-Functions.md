## Conversion Functions 

| function | parameter | description | example |
|----------|-----------|-------------|---------|
| date(from) | string | convert to date | date("2012-12-25") = 2012-12-25 |
| date(from) | date-time | convert to date | date(date and time("2012-12-25T11:00:00")) = 2012-12-25 |
| date(year, month, day) | numbers | convert to date | date(2012, 12, 25) = date("2012-12-25") |
| date_and_time(date, time) | (date/date-time, time) | creates a date time from given date and time | date_and_time(date("2012-12-24"),time("T23:59:00")) = 2012-12-24T23:59:00 |
| date_and_time(from) | string | convert from to date-time | date_and_time("2012-12-24T23:59:00") = 2012-12-24T23:59:00 |
| time(from) | string | convert to time | time("23:59:00") = 23:59:00 |
| time(from) | date-time | convert to time (ignoring date components) | time(date and time("2012-12-25T11:00:00")) = 11:00:00 |
| time(hour, minute, second) | numbers | convert to time | time(23, 59, 0) = 23:59:00 |
| time(hour, minute, second, offset) | number, number, number, day-time-duration | convert to time | time(14, 30, 0, duration("PT1H")) = 15:30:00 |
| number(from) | string | convert to number | number("1500.5") = 1500.5|
| string(from) | _any_ | convert to string | string(1.1) = "1.1" |
| duration(from) | string | convert to day-time-/ year-month-duration | duration("P2Y4M") = P2Y4M |
| years_and_months_duration(from, to) | dates | year-month-duration between _from_ and _to_ | years_and_months_duration(date("2011-12-22"), date("2013-08-24")) = P1Y8M |

## Boolean Functions 

| function | parameter | description | example |
|----------|-----------|-------------|---------|
| not(negand) | boolean | logical negation | not(true) = false |

## String Functions 

| function | parameter | description | example |
|----------|-----------|-------------|---------|
| substring(string, start position) | string, number | return characters starting at _start position_ | substring("foobar",3) = "obar" |
| substring(string, start position, length) | string, number, number | return _length_ characters starting at _start position_ | substring("foobar",3,3) = "oba" |
| string_length(string) | string | return length of string | string_length("foo") = 3 |
| upper_case(string) | string | return uppercased string | upper_case("aBc4") = "ABC4" |
| lower_case(string) | string | return lowercased string | lower_case("aBc4") = "abc4" |
| substring_before(string, match) | string, string | return substring before _match_ or empty string | substring_before("foobar", "bar") = "foo"
| substring_after(string, match) | string, string | return substring after _match_ | substring_after("foobar", "ob") = "ar" |
| replace(input, pattern, replacement) | string, regular expression, replacement | return string with replacement | replace("abcd", "(ab)\|(a)", "[1=$1][2=$2]") = "[1=ab][2=]cd" |
| contains(string, match) | string, string | check if the string contain _match_ | contains("foobar", "of") = false |
| starts_with(string, match) | string, string | check if the string start with _match_ | starts_with("foobar", "fo") = true |
| ends_with(string, match) | string, string | check if the string end with _match_ | ends_with("foobar", "r") = true |
| matches(input, pattern) | string, regular expression | check if the input match the _pattern_ | matches("foobar", "^fo*bar") = true |

## List Functions 

## Numeric Functions 