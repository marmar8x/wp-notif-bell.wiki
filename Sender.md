The notification is sent using the Sender class. With this class, you can configure all the settings related to the notification and send it.

```php
$sender = wpnb_sender();
```

```php
$sender = new \Irmmr\WpNotifBell\Notif\Sender;
```

Using `ResultTrait`, `DateTrait`.

## get_errors()

Get the sender errors.

return: `Stack`

```php
$sender->errors();
```

## set_sender(`string` $sender) **\***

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

Determining the text format.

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

## set_title(`string` $title) **\***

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
$sender->get_tags();
```

## set_data(`Array<Data>` $data)

Data are pieces of information that you can inject into your notification. This information can include images, code, and various other details. This information can later be received and inserted when displaying the notification.

$data: `Array<Data>`

return: `self`

```php
$sender->set_data([
    wpnb_data_ins('image', 'https://uri.com/image.png'),
    wpnb_data_ins('sub-type', 'Golden')
]);
```

## add_data(`Data` $data)

Add a data to notif.

$data: `Data`

return: `self`

```php
$sender->add_data( wpnb_data_ins('data-key', 'any value that you like in any format') );
```

## get_tags()

Get the notif data.

return: `Array<Data>`

```php
$sender->get_data();
```

## set_content(`string` $content) **\***

Determining the notif content.

$content: `string`

return: `self`

```php
$sender->set_content('<b>Lcv:</b> Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.');
```

## get_content()

Get the notif content.

return: `string`

```php
$sender->get_content();
```

## set_receivers( `Array<Receiver>` $receivers ) **\***

Setting up the list of recipients! Recipients must be entered in a way that you can definitely collect them when using the collector.

$receivers: `Array<Receiver>`

return: `self`

```php
$sender->set_receivers([
    wpnb_receiver_ins('user-id', '23441'),
    wpnb_receiver_ins('user-mail', 'in@gm.com')
]);
```

## add_receiver( `Receiver` $receiver )

Add a receiver to list.

$receiver: `Receiver`

return: `self`

```php
$sender->add_receiver( wpnb_receiver_ins('user-role', 'author') );
```


## get_receivers()

Get the list of notif receivers.

return: `Array<Receiver>`

```php
$sender->get_receivers();
```

## get_key()

Get the notification key after send process.

return: `string`

```php
$sender->get_key();
```

## send() **\***

Send notif.

return: `void`

```php
$sender->send();
```

## is_sent()

Check whether the notification has been sent or not?

return: `boolean`

```php
if ($sender->is_sent()) {
    echo 'sent!';
}
```

