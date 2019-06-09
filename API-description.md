`* API to get all users`

```
  GET {hostname}/api/users
```

Sample Response

```
{
    "status": "success",
    "resp": [
        {
            "name": "yatender1",
            "inserted_at": "2019-06-09T07:05:36.000000",
            "id": "9a67db32-3f5a-4066-bbcd-846531055e1e"
        },
        {
            "name": "yatender2",
            "inserted_at": "2019-06-09T07:28:17.000000",
            "id": "b4077826-b78f-48f0-b420-d0031ff05130"
        },
        {
            "name": "yatender3",
            "inserted_at": "2019-06-09T13:37:22.000000",
            "id": "d12e1626-0af1-4e05-acfa-6bae4d6c0ee5"
        }
    ]
}
```