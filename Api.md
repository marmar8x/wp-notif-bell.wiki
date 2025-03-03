
## Ajax

### wpnb_add_seen

Set a single notification status to seen.

| Param    | Value                     |
|----------| ------------------------- |
| notif_id | integer                   |
| token    | nonce: wpnb_ajax_add_seen |

## Rest

### **GET** `wpnb/v1/eye/`

Get notifications status: `seen` \| `unseen`

| Param    | Type                | Required |
|----------| ------------------- | -------- |
| id       | array\<int\> \| int | yes      |

### **POST\|PATCH\|PUT** `wpnb/v1/eye/`

Set notifications status: `seen` \| `unseen` \| `seen-all` \| `unseen-all`

| Param  | Type                             | Required | Default | Details                                                                             |
|--------| -------------------------------- | -------- | ------- | ----------------------------------------------------------------------------------- |
| action | seen-all \| unseen-all \| set    | no       | set     | use just in list                                                                    |
| data   | array\<{ [key: int]: boolean }\> | no       | []      | key: notification id <br/> value\<boolean\>: `true` for seen and `false` for unseen |


### **GET** `wpnb/v1/notifs/`

Get user notifications.

| Param      | Type                      | Required | Default | Details                                            |
|----------- | ------------------------- | -------- | ------- | -------------------------------------------------- |
| page       | integer                   | no       | 1       | Pagination: Current page number                    |
| per_page   | integer                   | no       | 10      | Pagination: Every page items limit                 |
| observer   | seen \| unseen \| none    | no       | 'none'  | Filter seen/unseen notifications                   |
| count      | boolean                   | no       |         | Only send counts, not notifications                |
| order      | DESC \| ASC               | no       | DESC    | Fetching order                                     |
| order_by   | string: table columns     | no       | sent_at | Fetching order-by                                  |
| start_date | date                      | no       |         | Filter notifications after this date (YYYY-MM-DD)  |
| end_date   | date                      | no       |         | Filter notifications before this date (YYYY-MM-DD) |
| search     | string                    | no       |         | Search notifications by title or content           |
| tags       | array\<string\>           | no       | []      | Filter notifications using tags                    |
