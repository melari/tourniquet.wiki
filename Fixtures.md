Fixtures should be located in the `test/fixtures/` directory and have the same name as the model they are representing. Ie the `User` fixtures would have the filename `test/fixtures/User.json`.

All fixtures are written in json with the format below:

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

**Don't forget your commas!**