### Exporting a collection

To export a database collection, you can use the [*mongoexport*][1] command like so:

```
mongoexport -d shernow-dev -c collection_name --out filename.json
```

### Importing a collection

To import a database collection, use the [*mongoimport*][2] command:

```
mongoimport -d shernow-dev -c collection_name --type json --file path/to/file.json
```

Note: for restaurants.json and parkings.json, add `--jsonArray` at the end of the command
### Mock data

Mongo dumped collections from APIs data

- [wifis.json](https://gist.githubusercontent.com/mrancourt/5e7e955d7e3ba3f72890/raw/cff1bd851d7c007439aa50615aba482f63061d5b/wifis.json)
- [garbages.json](https://gist.githubusercontent.com/mrancourt/db92c29b1b1076343e0f/raw/0484987dabf7dd12e722f46fcda8f1c5295058e3/garbages.json)
- [restaurants.json]
(https://gist.githubusercontent.com/lacoursieresimon/c9fe12ff6dde6dde5cc3/raw/c0f55719aad0b155597b6b93afe53717901fe46a/restaurants.json)
- [parkings.json]
(https://gist.githubusercontent.com/lacoursieresimon/533d715ac77a049ae74a/raw/abda9cc89ba56eccc4d146b7c50248e8dfa2f804/parkings.json)
- [events.json]
(https://gist.githubusercontent.com/mrancourt/44f03f8b550f108ea2a2/raw/f615c507ecfc543765d8616f63a0da3aadf7971b/events.json)

  [1]: https://docs.mongodb.org/manual/reference/program/mongoexport/
  [2]: https://docs.mongodb.org/manual/reference/program/mongoimport/