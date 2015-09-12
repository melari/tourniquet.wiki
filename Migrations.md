Migrations are used to make changes to the database of your application. This includes creating, dropping, and modifying tables, as well as maintaining the data itself.

# Creating a Migration

Although this can be done manually, there is a small rake task available to create a new migration with the appropriate current timestamp:

`$ rake generate:migration[my_new_migration]`

This will add a new file `migrations/012345_my_new_migration` that looks like:

```
<?php
class NameMe extends Migration
{
  protected function migrate()
  {
  }

  protected function revert()
  {
  }
}
?>
```

- Make sure to rename the class to match the filename. This is how tourniquet will know how to run the code automatically. In the above example, you should rename the class to `MyNewMigration`.
- Fill the `migrate` function with the code you wish to run.
- Fill the `revert` function with code to undo the changes that `migrate()` makes.

# Running migrations

To run migrations, you must uncomment the 3 migration routes in `config/routes.php`:
- `self::match('/migrations', 'MigrationController#index');`
- `self::match('/migrations/run', 'MigrationController#run');`
- `self::match('/migrations/revert/:sha', 'MigrationController#revert');`

Once you have these routes in place, you can visit `/migrations` on your server to run all your pending migrations. The first time you visit this page, a `schema_migrations` table will be created in your database to store the shas of which migrations have been run already. If you ever need to re-run a migration, you will need to first revert it so that the sha is removed from this table, at which point Tourniquet will allow you to rerun the migration.