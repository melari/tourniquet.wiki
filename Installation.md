*Note: PHP version >= 5.3 is required for Tourniquet to run*

1. Clone or download the repository
2. Move the files onto your PHP enabled web-server. The folder named "htdocs" should line up with your server's corresponding public html directory. The remaining folders should stay in their relative position (ie on the same level as your public html directory, not actually inside it.
3. Confirm that you have the following in your `.htaccess` file. We have included this file already in the repository, but if you already have other settings in there, you may want to add the rules manually:
```
Options +FollowSymLinks
IndexIgnore */*
# Turn on the RewriteEngine
RewriteEngine On
#  Rules
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . index.php
```

## Configuration

To get started building your application, I recommend first reading through the [configuration wiki](https://github.com/melari/tourniquet/wiki/Configuration).


## Upgrading Tourniquet

To upgrade to a newer version of Tourniquet, simply replace the `tourniquet_engine/` directory with the latest Tourniquet engine code.