JSON is a convenient format to store application-specific key/value pairs. Furthermore, values are typed, making it an excellent fit for efficient indexing in a data store such as ArangoDB, Hyperdex, MongoDB or ElasticSearch.

The flipside of JSON's flexibility is that it doesn't encourage applications to follow any conventions and log even common properties in a consistent way.

Graylog's [GELF](https://www.graylog.org/resources/gelf/) specification partially solves this, by adding minimal constraints to JSON-based log entries:

* A value MUST contain an UTF-8 string, a boolean (`true`/`false`), a JavaScript number or `null`.
* A message MUST include a timestamp, whose key is `timestamp`, and whose value is a Unix timestamp.
* A message MUST include a source host name, in a string value whose key is `host`.
* A message MAY include a GELF version: `"version":"1.2"`.
* A message MAY include a short description, in a string value whose key is `short_message`.
* A message MAY include a long description, in a string value whose key is `full_message`.
* A message MAY include a severity level, as a number (from 0 to 7, matching syslog-defined levels) whose key is `level`
* A message MAY include any number of additional key/value pairs provided that the key starts with an underscore (`_`), so that application-provided properties cannot collide with reserved properties.

Example of valid GELF message:

```json
{
  "version":"1.1",
  "timestamp": 1385053862.3072,
  "host": "example.org",
  "short_message": "A short message that helps you identify what is going on",
  "full_message": "Backtrace here\n\nmore stuff",
  "level": 1,
  "_user_id": 9001,
  "_some_info": "foo",
  "_some_env_var": "bar"
}
```

The JSON (GELF) decoder can be selected in the `input` section of Flowgger's configuration file:

```toml
[input]
type = "gelf"
```