### Importing a collection

To import a database collection, use the [*mongoimport*][1] command:

```
mongoimport -d shernow-dev -c collection_name --type json --file path/to/file.json
```

### Mock data

Mongo dumped collections from APIs data

- [wifis.json](https://gist.githubusercontent.com/mrancourt/5e7e955d7e3ba3f72890/raw/cff1bd851d7c007439aa50615aba482f63061d5b/wifis.json)

  [1]: https://docs.mongodb.org/manual/reference/program/mongoimport/