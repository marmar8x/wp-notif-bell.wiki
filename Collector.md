Notifications are stored in a tagged format with their specific recipients. For receiving, you can use all tags and various information for receipt.

Package: `Irmmr\WpNotifBell\Notif`

```php
$collector = wpnb_collector();
```

```php
$collector = new \Irmmr\WpNotifBell\Notif\Collector;
```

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

## get_target_query( `Receiver` $receiver )

**Helper**

Obtaining the JSON search factor form in the database for a receiver. This can help you in constructing custom commands.

$receiver: `Receiver`  Notif Receiver class

return: `string`

```php
$res = new Receiver('user-name', 'marmar8x');

$collector->select()
    ->where()
    ->asLiteral( $collector->get_target_query($res) )
    ->end();
```

## target( `Receiver` $receiver )

Targeting a receiver with a name and a value.

$receiver: `Receiver`  Notif Receiver class

return: `self`

```php
$collector->target( wpnb_receiver_ins('command', 'all') );
```

## targets( `Array<Receiver>` $receivers )

Target collection form, if you want to target in groups, be sure to use this method.

$receivers: `Array<Receiver>`

return: `self`

```php
// using 'OR' subWhere
$collector->target([
    wpnb_receiver_ins('user-id', '113565'),
    wpnb_receiver_ins('user-id', '732352'),
    wpnb_receiver_ins('custom', 'secure'),
]);
```

## target_by_user( `int|WP_User` $user )

Target with user.

$user: `int|WP_User`   user-id or user data
return: `self`

```php
$collector->target_by_user( get_current_user_id() );
```

## target_by_users( `Array<int|WP_User>` $users )

Targeting users collectively.

$users: `Array<int|WP_User>`

return: `self`

```php
$collector->target_by_users([
    14442,
    88821
]);
```

## target_by_key( `string` $key )

$key: `string`    notif unique key

return: `self`

```php
$collector->target_by_key('76422c8ab932a64a2195e3130d5f0d3dfb0a13fdceccec3ea83fee72800a56b4');
```

## errors()

Get all collector errors.

return: `Stack`

## get_errors()

Get all errors from Stack.

return: `Array<Err>`

## pagination()

Pagination module! With this module, you can paginate all the displayed notifications.

return: `Pagination`

```php
$collector->target_by_user( get_current_user_id() );

$pagination = $collector->pagination()
    ->per_page(5)
    ->page( $_GET['page'] ?? 1 )
    ->init();
```

## observer( `WP_User` $user )

Observer module! Ability to filter all notifications based on user and the list of seen and unseen items.

$user: `WP_User`

return: `Observer`

```php
$user = wp_get_current_user()

$collector->target_by_user($user);

$collector->observer($user)->filter('unseen')->apply();
```

## user( `WP_User` $user )

User module! With the ability to execute a series of filters based on the current user.

$user: `WP_User`

return: `User`

```php
$user = wp_get_current_user()

$collector->target_by_user($user);

// show all notification only after user registered!
$collector->user($user)->register_base();
```

## get_count()

Receiving the number of filtered notifications in the collector! It will be helpful when you don't want to change the mode selector to COUNT.

return: `int`

```php
$collector->target_by_user( wp_get_current_user() );

// count of all user notifs
echo $collector->get_count();
```
The following code changes the selector mode. After this, it will no longer be possible to receive notifications because the receiving mode will change to `SELECT COUNT`:
```php
$collector->target_by_user( wp_get_current_user() );

$collector->select()->count();

echo (int) $collector->get_var();
```

## has()

Check the existence of notifications with the available settings.

return: `boolean`

```php
if ($collector->has()) {
    echo "{$collector->get_count()} notifs found!";
}
```
