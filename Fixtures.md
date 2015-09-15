Fixtures should be located in the `test/fixtures/` directory and have the same name as the model they are representing. Ie the `User` fixtures would have the filename `test/fixtures/User.json`.

All fixtures are written in json with the format below:

```json
    {
      "fixture1_name":
      {
        "id": 1,
        "attribute": "value"
      },

      "fixture2_name":
      {
        "id": 2,
        "attribute": "value"
      }
    }
```

## Representing N-N maps in fixtures

Since the relationship data for N-N mappings is stored in a separate table, these columns won't be automatically loaded when only loading a fixtures file. In order to include this information an additional "nnmap" file must be created to load into the relation table. This file should be located in `fixtures/nnmaps/my_relation_table.json` where "my_relation_table" is the name of the table the data will be loaded into. The format of this table is then a series of fixture IDs you wish to map together:

```json
{
  "columns": ["modelA_id", "modelB_id"],
  "rows": [
    [1, 20],
    [1, 21],
    [2, 22],
    [3, 22]
  ]
}
```

This nnmap file tells Tourniquet that modelA #1 relates to modelB #20 and #21, while modelB #22 relates to modelA #2 and #3.