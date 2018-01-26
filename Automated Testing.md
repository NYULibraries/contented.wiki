To run, specify a domain:

```
rake features DOMAIN=http://localhost:9292
```

To run tests for a specific collection:

```
rake features:about DOMAIN=http://localhost:9292
rake features:departments DOMAIN=http://localhost:9292
rake features:locations DOMAIN=http://localhost:9292
rake features:people DOMAIN=http://localhost:9292
rake features:services DOMAIN=http://localhost:9292
```

## Scheduled Jobs

These tests are run from CircleCI every time the changes are merged to master for pushing to production. This happens every hour at the top of the hour.
