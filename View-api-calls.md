**All arguments must be added into the payload for all POST, PUT, and DELETE http methods.** 

***

## Fetch Views
**uri** = /api/v1/views
**http method** = GET

key | value_type | example_value | default | required
----|------------|----------------------------|---------|---------|
view_context| string  | test | None | False 
parent_view | string | global| false | False
query | str | ^]w+_admin | None | False
count | integer | 30  | 30 | False
offset | integer | 0 | 0 | False
sort | str | asc or desc | asc | False
sort_by | str | view_name | view_name | False

### Example of what this api returns

```json
{
    "count": 1, 
    "vfense_status_code": 1001, 
    "uri": "/api/v1/views", 
    "http_method": "GET", 
    "http_status": 200, 
    "message": "dataset retrieved", 
    "data": [
        {
            "cpu_throttle": "normal", 
            "ancestors": [], 
            "agent_queue_ttl": 10, 
            "parent": null, 
            "token": "uQ7X5ijyovQTkkRuCUraj83l7wuLkr6cAwKwpbgVqcY", 
            "server_queue_ttl": 10, 
            "package_download_url_base": "https://10.0.0.17/packages/", 
            "view_name": "global", 
            "groups": [
                {
                    "group_id": "3b004b3c-2d62-469f-94f6-5b1fda3a2692", 
                    "group_name": "Global Read Only"
                }, 
                {
                    "group_id": "ba9bc494-43b9-4805-9321-a9ed123e3c93", 
                    "group_name": "Global Administrator"
                }
            ], 
            "previous_tokens": [], 
            "net_throttle": 0, 
            "children": [], 
            "users": [
                {
                    "user_name": "global_admin"
                }
            ]
        }
    ]
}
```

## Create User
**uri** = /api/v1/users
**http method** = POST

key | value_type | example_value | default | required
----|------------|----------------------------|---------|---------|
user_name | string  | linuxdynasty |  | True 
password | string | vFense#123 (1 digit, 1 uppercase, 1 lowercase, 1 special, total 8 characters|  | True
full_name | string | Linux Dynasty | None | False
email | str | test@test.org | None | False
is_global | boolean | true or false  | false | False
enabled | boolean | true or false | true | True
group_ids | list | [group_id1, group_id2] | | False
view_context | string | global | current_view | False

### Example of what this api returns


## Delete Users
**uri** = /api/v1/users
**http method** = DELETE

key | value_type | example_value | default | required
----|------------|----------------------------|---------|---------|
user_names | list  | [linuxdynasty, foo, bar] |  | True 

### Example of what this api returns