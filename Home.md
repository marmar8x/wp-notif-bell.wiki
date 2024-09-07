The `WPNB` plugin includes display menus and notification submissions in the WordPress panel, and you can use them for management.

Where implementation is required by you is the notification display section for users, as well as the automatic sending of notifications.

The most important and fundamental part for implementation is the display of notifications, which must be created with the collector.


### Simple example

```php
$current_user = wp_get_current_user();
$unseen_count = wpnb_user_get_unseen_count($current_user);

$collector = wpnb_collector()
    ->target_by_user($current_user);

$collector->select()
    ->limit(3);

$notifs    = $collector->fetch();
```

```html
<div class="dropdown">

  <button type="button" class="btn btn-primary dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false" data-bs-auto-close="outside">
    Notifications
    <span class="badge text-bg-danger"><?= $unseen_count ?></span>
  </button>

  <div class="dropdown-menu p-1" style="width: 350px;">
    <ul class="list-group list-group-flush">

      <?php foreach ($notifs as $notif): ?>
      <li class="list-group-item d-flex justify-content-between align-items-between">
        <?= $notif->title ?>
        <span class="badge text-bg-danger rounded-pill"><?= $notif->send_date ?></span>
      </li>
      <?php endforeach; ?>

    </ul>
  </div>

</div>
```

## Send notifs

If you want notifications to be sent for various events on your website, you need to implement this with a sender. Please refer to the example below:

```php
/**
 * Fires when the comment status is in transition.
 *
 * @since 2.7.0
 *
 * @param int|string $new_status The new comment status.
 * @param int|string $old_status The old comment status.
 * @param WP_Comment $comment    Comment object.
 */
add_action('transition_comment_status', function ($new_status, $old_status, $comment) {
    if ($new_status !== 'approved' || !pm_wpnb_is_enable() || !$comment instanceof WP_Comment) {
        return;
    }

    if ($comment->user_id === 0) {
        return;
    }

    $comment_title = $comment->__get('post_title');

    $sender = wpnb_sender()
        ->set_sender('notify')
        ->set_title('Your comment has been approved.')
        ->set_content('Hello dear [user:display_name], your comment ([data:name]) has been approved and is now visible.')
        ->add_tag('comment')
        ->set_receivers([ wpnb_receiver_ins('user-id', $comment->user_id) ])
        ->set_data([ wpnb_data_ins('name', $comment_title) ]);

    $sender->send();

    if (!$sender->is_sent()) {
        error_log('Failed to send Notif!');
    }
}, 10, 3);
```
