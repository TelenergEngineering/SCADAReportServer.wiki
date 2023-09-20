**This page is a list of the available API endpoints.**


***
### report/{format?}
Valid request paths:

* report/json
* report/csv
* report/xml
* report (same as report/json)

In shorter terms, the path is report/{format?}.

Curly braces represent a parameter in the path, "format" can be json, xml or csv. The ? indicates that it is optional and the default is json.

For info on the different serialization formats, see: [Serialization](Serialization)

_Query parameters:_
* _signaltag_: Tag of the signal to report on.
* _from_: DateTime in UTC from which to start the report.
* _to_: DateTime in UTC at which to end the report.
* _step_: Duration of one chunk in the report. The default value is the time between "from" and "to". In other words, if omitted, the report will be only one chunk between to and from.

_Functionality:_<br />
* Returns the average value and extreme points for every chunk in the report.

_Example request_:<br />
* http://localhost:5000/report?signaltag=exampleSignal1&from=2023-08-26T16:03:00&to=2023-08-26T16:28:00&step=0.00:05:00

***
### report/sum/{format?}

_Query parameters:_
* _signaltag_: Tag of the signal to report on.
* _from_: DateTime in UTC from which to start the report.
* _to_: DateTime in UTC at which to end the report.
* _step_: Duration of one chunk in the report. The default value is the time between "from" and "to". In other words, if omitted, the report will be only one chunk between to and from.

_Functionality:_<br />
* The endpoint is called sum, but it supports making any linear combination of signals by adding multipliers in front of each signal tag.

_Example request_:<br />
This request would create a report of -2.5 * exampleSignal1 + 3 * exampleSignal2 - exampleSignal3 + exampleSignal4:<br /> 
* [http://localhost:5000/report/sum?signaltags=-2.5exampleSignal1&signaltags=3exampleSignal2&signaltags=-exampleSignal3&signaltags=exampleSignal4&from=2023-08-26T16:03:00&to=2023-08-26T16:28:00&step=0.00:05:00](http://localhost:5000/report/sum?signaltags=-2.5~exampleSignal1&signaltags=3~exampleSignal2&signaltags=-exampleSignal3&signaltags=exampleSignal4&from=2023-08-26T16:03:00&to=2023-08-26T16:28:00&step=0.00:05:00)

The '~' character represents multiplication.

The syntax for the multiplication is "<numerical value>~<tag of signal to multiply>".

Write the '-' character before the tag of the signal to negate it.

WARNING: DO NOT USE THE '+' CHARACTER AS IT IS JUST A WAY OF ESCAPING THE SPACE CHARACTER IN URL-S.
The plus is implicit from the "sum" part of the path.

***
### report/combine/{format?}
_Query parameters:_
* _signaltags_: List of signal tags to report on and combine.
* _from_: Datetime in UTC from which to start the report.
* _to_: Datetime in UTC at which to end the report.
* _step_: Duration of one chunk in the report. The default value is the time between "from" and "to". In other words, if omitted, the report will be only one chunk between to and from.

_Functionality:_<br />
* Makes reports on multiple signals and combines the corresponding chunks, calculating the combined extremes of each chunk and the combined average of each chunk.

_Example request_:<br />
* http://localhost:5000/report/combine?signaltags=exampleSignal1&signaltags=exampleSignal2&from=2023-08-26T16:03:00&to=2023-08-26T16:28:00&step=0.00:05:00

***
### report/multiple/{format?}
_Query parameters:_
* _signaltags_: List of signal tags to report on.
* _from_: Datetime in UTC from which to start the report.
* _to_: Datetime in UTC at which to end the report.
* _step_: Duration of one chunk in the report. The default value is the time between "from" and "to". In other words, if omitted, the report will be only one chunk between to and from..

_Functionality:_<br />
* Is simply an optimization for making a batch of reports at once with one http request. Will return the report for each signal in a dictionary where the keys are signal tags and the values are the corresponding reports for each signal tag.<br />
Read more: [Serialization#Dictionary serialization examples](Serialization#Dictionary-serialization-examples)

_Example request_:<br />
* http://localhost:5000/report/combine?signaltags=exampleSignal1&signaltags=exampleSignal2&from=2023-08-26T16:03:00&to=2023-08-26T16:28:00&step=0.00:05:00