Notifications are stored in a tagged format with their specific recipients. For receiving, you can use all tags and various information for receipt.

Package: `Irmmr\WpNotifBell\Notif`

#### Traits

- ConfigTrait

## select()

Access to a query selector specific to the collector with the ability to manipulate and modify the created query.

[nilportugues/php-sql-query-builder SELECT Statement](https://github.com/nilportugues/php-sql-query-builder/tree/master?tab=readme-ov-file#block3.1)

return: [`NilPortugues\Sql\QueryBuilder\Manipulation\Select`](https://github.com/nilportugues/php-sql-query-builder/blob/master/src/Manipulation/Select.php)

> Do not use the `setTable` because the `Collector` sets it by default.

```php
$collector->select()->where()->equals('title', 'hello there')->end();

$collector->select()->orderBy('updated_at', 'DESC');
```

## get_query()

You can receive only its database query after completing all commands and all steps of Collector.

return: `string`

```php
$collector->target( wpnb_receiver_ins('user-id', '2445') );

$collector->select()
    ->where()
        ->like('title', 'hi')
        ->end();

$collector->select()->limit(4);

echo $collector->get_query();
```

```sql
SELECT wp_nb_notifs.* FROM wp_nb_notifs WHERE JSON_CONTAINS( `recipients`, '{"name":"user-id","data":"2445"}' ) AND (wp_nb_notifs.title LIKE %s) LIMIT %d, %d ;
```


