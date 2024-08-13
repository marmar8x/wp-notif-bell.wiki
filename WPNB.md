The `WPNB` plugin includes display menus and notification submissions in the WordPress panel, and you can use them for management.

Where implementation is required by you is the notification display section for users, as well as the automatic sending of notifications.

```html
<div class="dropdown">
  <button type="button" class="btn btn-primary dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false" data-bs-auto-close="outside">
    Notifications
    <span class="badge text-bg-danger">1</span>
  </button>
  <div class="dropdown-menu p-1" style="width: 350px;">
    <ul class="list-group list-group-flush">
      <li class="list-group-item d-flex justify-content-between align-items-between">
        New login identified.
        <span class="badge text-bg-danger rounded-pill">12 min ago</span>
      </li>
      <li class="list-group-item d-flex justify-content-between align-items-between">
        Your email has been verified.
        <span class="badge text-bg-primary rounded-pill">2 days ago</span>
      </li>
      <li class="list-group-item d-flex justify-content-between align-items-between">
        Welcome to the site!
        <span class="badge text-bg-primary rounded-pill">1 month ago</span>
      </li>
    </ul>
  </div>
</div>
```



