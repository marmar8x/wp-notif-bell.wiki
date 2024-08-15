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

## get()

Receiving the result of the database collector notifications. This method provides the database response to you without any changes.

return: `Array`

```php
$notifs = $collector->get();

foreach ($notifs as $notif) {
    echo $notif->title . '<br />';
    echo $notif->content;
}
```

## get_var()

To obtain the database output for the cases you need, use the var query. Here, you only need to receive a response from the database, and there is no need to collect and display notifications.

return: `string`

```php
$collector->select()
    // enable count for selector => COUNT
    ->count()
    ->where()
        ->equals('format', 'html')
        ->end();

echo $collector->get_var();
```

## fetch()

It collects all notifications based on the settings applied in the collector and displays them regularly as an independent notification.

return: `Array<Notification>`

> The main method of collecting notifications.

```php
$notifs = $collector->fetch();

foreach ($notifs as $notif) {
    if ($notif->has_tag('acc')) {
        echo $notif->get_content();
    }
}
```

## fetch_one()

Receive a notification when you target based on the key.

return: `Notification`|`null`

```php
$notif = $collector->fetch_one();
```
