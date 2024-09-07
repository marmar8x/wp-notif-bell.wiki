With this class, you can delete notifications either individually or in groups.

```php
$remover = wpnb_remover();
```

```php
$remover = new \Irmmr\WpNotifBell\Notif\Remover;
```


Using `ResultTrait`.


> There is an important point in using the update that you should pay close attention to. If you make settings and process without targeting a specific notification, the settings can affect all notifications.

```php
$remover->run();
```

!! The above command removes all notifications.

## delete()

Access query builder for db delete.

return: `NilPortugues\Sql\QueryBuilder\Manipulation\Delete`

```php
$remover->delete()
    ->where()
        ->equals('title', 'my title')
        ->end();
```

## get_query()

Get the query string after build.

return: `string`

```php
$remover->get_query();
```

## find_by_key( `string` $key )

Target a notif for remove by key.

$key: `string`    key [slug]

return: `self`

```php
$updater->find_by_key( 'KEY' );
```

## is_removed()

Check whether the notification has been removed or not?

return: `boolean`

```php
if ($updater->is_removed()) {
    echo 'Removed!';
}
```

## errors()

Get the remover errors.

return: `Stack`

```php
$remover->errors();
```

## run() **\***

Run remover!

return: `void`

```php
$remover->run();
```