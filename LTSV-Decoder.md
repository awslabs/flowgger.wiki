[Label Tab-separated Values](http://ltsv.org/) is a simple and clever format to encode a set of key/value pairs.

A key/value pair is represented by: `key:value` - The split happens right after the first column (`:`), so it is perfectly valid for a value to contain columns.

Key/value pairs are delimited by TAB characters. Therefore, keys can contain any characters with the exception of `:` and TAB, whereas values can contain any characters with the exception of TAB and the records delimiter (usually `\n`).

Keys and values must be valid UTF-8 strings.

Generating LTSV records is extremely fast and easy. Values containing TAB characters can usually just replace these with spaces.

Flowgger expects LTSV records to match some very basic constraints:

* A message MUST include a timestamp, under a key named `time`. The timestamp can be expressed in RFC 3339 format or in English format.
* A message MUST include a source host name, under the key `host`.
* A message MAY include a description, under the key `message`.
* A message MAY include a severity level, as a number (between 0 and 7, matching syslog severity levels), under the key `level`.
* A message MAY include any number of additional key/value pairs.

Here is an example of valid LTSV record (`\t` must be replaced with actual TAB characters):
```
time:[2015-08-05T15:53:45.637824Z]\thost:testhostname\tname1:value1\tname 2: value 2\tn3:v3
```
