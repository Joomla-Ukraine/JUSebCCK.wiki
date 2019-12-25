## Bind fields

Save data to cck field:

```php
$data  = 'My new string or data';
$field = 'art_title'; // Demo field for documentation

JUSebCCK\Utils\Data::bind($data, $field, $config, $fields);
```

## Clean cache

Clean all cache from `/cache` folder:

```php
JUSebCCK\Joomla\Cache::clear();
```

Clean cck cache from `/cache/com_cck` folder, `/cache/com_cck/**` and `/cache/com_home`:

```php
JUSebCCK\Joomla\Cache::clear(true);
```