Logging is provided by the built-in [bunyan](https://github.com/trentm/node-bunyan) implementation in restify. Most importantly, an audit log maintains a record of all requests for a duration of seven days. Caught errors are sent to an error log, and debug level log statements are sent to standard out, which is captured to a global log file.

Bunyan creates logs in a nice machine-readable JSON format, making it easy to analyze the logs. To view the logs in a more human-readable format, pipe the contents of the file to the bunyan cli tool:

```
$ tail -f -n 100 /var/log/revisit-server/revisit-server-access.log | bunyan
```

See the [Restify documentation](http://mcavage.me/node-restify/#Bundled-Plugins) related to logging for more info on what is contained in the audit log.

