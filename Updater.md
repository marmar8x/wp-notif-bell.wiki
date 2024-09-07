Updating a notification that has been previously sent is done with this class.

```php
$updater = wpnb_updater();
```

```php
$updater = new \Irmmr\WpNotifBell\Notif\Updater;
```

Using `ResultTrait`, `DateTrait`.

> There is an important point in using the update that you should pay close attention to. If you make settings and process without targeting a specific notification, the settings can affect all notifications.

```php
$updater->set_title('my title')
    ->run();
```

!! The above command changes the title of all notifications to "my title".

## get_errors()

Get the updater errors.

return: `Stack`

```php
$updater->errors();
```

## reset()

Reset updater `setter`.

return: `self`

```php
$updater->reset();
```

## find_by_key( `string` $key )

Target a notif for update by key.

$key: `string`    key [slug]

return: `self`

```php
$updater->find_by_key( 'KEY' );
```

## set_sender(`string` $sender)

Determining the sender's name

$sender: `string`    sender name [slug]

return: `self`

```php
$updater->set_sender('system');
```

## set_title(`string` $title)

Determining the notif title.

$title: `string`

return: `self`

```php
$updater->set_title('Hello dude!');
```

## set_date(`string` $date)

Determining the custom send date. If you do not enter it, the date and exact time of sending will be automatically recorded. This is for entering desired dates.

$date: `string`    sender send date [Y-m-d H:i:s]

return: `self`

```php
$updater->set_date('2009-09-12 12:22:45');
```

## set_format(`string` $format)

Determining the notif text format.

default: `pure-text`

$format: `string`    content format [html|markdown|text|pure-text]

return: `self`

```php
$updater->set_format('html');
```

## set_content(`string` $content)

Determining the notif content.

$content: `string`

return: `self`

```php
$updater->set_content('<b>Lcv:</b> Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.');
```

## set_tags(`Array<string>` $tags)

Determining the notif tags. Tags are optional, but if you add them later, you can categorize notifications with them. You can identify whether a notification is an announcement, a security alert for your account, or something else by the tags attached to the notifications when displayed.

$tags: `Array<string>`    [slug]

return: `self`

```php
$updater->set_tags([ 'account', 'shop' ]);
```

## set_data(`Array<Data>` $data)

Data are pieces of information that you can inject into your notification. This information can include images, code, and various other details. This information can later be received and inserted when displaying the notification.

$data: `Array<Data>`

return: `self`

```php
$updater->set_data([
    wpnb_data_ins('image', 'https://uri.com/image.png'),
    wpnb_data_ins('sub-type', 'Golden')
]);
```

## set( `string` $name, `string|null` $value )

Add a custom column to update `setter`.

$name: `string`

$value: `string|null`

return: `self`

```php
$updater->set('title', 'new title');
```


## unset( `string` $name )

Remove a column from setter.

$name: `string`

return: `self`

```php
$updater->unset('title');
```

## update()

Access query builder for db update.

return: `NilPortugues\Sql\QueryBuilder\Manipulation\Update`

```php
$updater->update()
    ->where()
        ->equals('title', 'my title')
        ->end();
```

## get_query()

Get the query string after build.

return: `string`

```php
$updater->get_query();
```

## is_updated()

Check whether the notification has been updated or not?

return: `boolean`

```php
if ($updater->is_updated()) {
    echo 'Updated!';
}
```

## set_receivers( `Array<Receiver>` $receivers ) **\***

Setting up the list of recipients! Recipients must be entered in a way that you can definitely collect them when using the collector.

$receivers: `Array<Receiver>`

return: `self`

```php
$updater->set_receivers([
    wpnb_receiver_ins('user-id', '23441'),
    wpnb_receiver_ins('user-mail', 'in@gm.com')
]);
```

## run() **\***

Run updater!

return: `void`

```php
$updater->run();
```


