The notification is sent using the Sender class. With this class, you can configure all the settings related to the notification and send it.

```php
$sender = wpnb_sender();
```

```php
$sender = new \Irmmr\WpNotifBell\Notif\Sender;
```

## is_sent()

Check whether the notification has been sent or not?

return: `boolean`

```php
if ($sender->is_sent()) {
    echo 'sent!';
}
```

## set_sender(`string` $sender) *****

Determining the sender's name

$sender: `string`    sender name [slug]

return: `self`

```php
$sender->set_sender('system');
```

## get_sender()

Get the sender's name

return: `string`

```php
echo $sender->get_sender();
```

## set_date(`string` $date)

Determining the sender's custom send date. If you do not enter it, the date and exact time of sending will be automatically recorded. This is for entering desired dates.

$date: `string`    sender send date [Y-m-d H:i:s]

return: `self`

```php
$sender->set_date('2009-09-12 12:22:45');
```

## get_date()

Get the sender's **custom** send date.

return: `string`

```php
echo $sender->get_date();
```

## set_format(`string` $format)

Determining the sender's name

default: `pure-text`

$format: `string`    content format [html|markdown|text|pure-text]

return: `self`

```php
$sender->set_format('html');
```

## get_format()

Get the notif content format.

return: `string`

```php
echo $sender->get_format();
```

## set_title(`string` $title) *****

Determining the notif title.

$title: `string`

return: `self`

```php
$sender->set_title('Hello dude!');
```

## get_title()

Get the notif title.

return: `string`

```php
echo $sender->get_title();
```

## set_tags(`Array<string>` $tags)

Determining the notif tags. Tags are optional, but if you add them later, you can categorize notifications with them. You can identify whether a notification is an announcement, a security alert for your account, or something else by the tags attached to the notifications when displayed.

$tags: `Array<string>`    [slug]

return: `self`

```php
$sender->set_tags([ 'account', 'shop' ]);
```

## add_tag(`string` $tag)

Add a tag to notif.

$tag: `string`    [slug]

return: `self`

```php
$sender->add_tag('security');
```

## get_tags()

Get the notif tags.

return: `Array<string>`

```php
echo $sender->get_tags();
```

